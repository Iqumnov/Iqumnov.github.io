---
title: "Defense-in-depth SQL guardrails: static CTE parsing + sqlite3.set_authorizer"
date: "2026-11-29"
draft: false
---

Giving an LLM or web gateway direct database access creates a classic failure mode: relying solely on prompt instructions (`"Please only write SELECT queries"`) inevitably breaks on edge cases, multi-statement payloads, or SQLite metadata probing (`sqlite_master`).

In **QueryGate**, untrusted SQL passes through both a static AST/regex validator and SQLite's C-level authorizer callback before executing.

---

### 1. Static Pre-Flight Validation

Before a query ever touches the database handle, `validate_readonly_sql` strips trailing semicolons cleanly, rejects comments (`--`, `/*`) and stacked statements, permits only `SELECT` or `WITH`, tracks declared CTE aliases so legitimate CTEs are not blocked as unknown tables, and enforces table allowlists plus `LIMIT` / `OFFSET` clamping:

```python
ALLOWED_TABLES = frozenset({"finance_kpis", "logistics_otif", "incident_tickets"})

def validate_readonly_sql(sql: str, *, max_limit: int = 100) -> str:
    cleaned = (sql or "").strip().rstrip(";").strip()
    if not cleaned:
        raise SqlSafetyViolation("Empty SQL query rejected")
    if _COMMENT_OR_STACK_RE.search(cleaned):
        raise SqlSafetyViolation("SQL comments or stacked statements are blocked")
    if not re.match(r"^(?:SELECT|WITH)\b", cleaned, re.I):
        raise SqlSafetyViolation("Only SELECT / WITH read-only statements are permitted")
    if _FORBIDDEN_SQL_RE.search(cleaned):
        raise SqlSafetyViolation("Mutating, administrative, or system-introspection SQL is prohibited")

    declared_ctes = {m.group(1).lower() for m in _CTE_DECL_RE.finditer(cleaned)}
    disallowed = _extract_referenced_tables(cleaned) - ALLOWED_TABLES - declared_ctes
    if disallowed:
        raise SqlSafetyViolation(f"Access denied to non-allowlisted relation(s): {sorted(disallowed)}")
    return _clamp_limit_and_check_offset(cleaned, max_limit)
```

---

### 2. Engine-Level Authorizer Callback

Even if a crafted SQL expression bypassed text heuristics, SQLite invokes the registered authorizer during query compilation:

```python
def _readonly_sqlite_authorizer(action: int, arg1: str | None, arg2: str | None, _db: str | None, _trigger: str | None) -> int:
    if action == sqlite3.SQLITE_SELECT:
        return sqlite3.SQLITE_OK
    if action == sqlite3.SQLITE_READ:
        return sqlite3.SQLITE_OK if (arg1 or "").lower() in ALLOWED_TABLES else sqlite3.SQLITE_DENY
    if action == sqlite3.SQLITE_FUNCTION:
        return sqlite3.SQLITE_DENY if (arg2 or "").lower() in {"load_extension", "randomblob", "zeroblob"} else sqlite3.SQLITE_OK
    return sqlite3.SQLITE_DENY
```

Any attempt to execute `ATTACH`, `PRAGMA`, `INSERT`, or invoke allocation functions (`randomblob`, `load_extension`) fails deterministically at prepare time before any rows are touched.

