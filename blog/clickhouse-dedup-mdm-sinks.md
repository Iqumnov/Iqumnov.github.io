---
title: "Preventing double-counting in ClickHouse ReplacingMergeTree and TAX-ID MDM"
date: "2026-11-18"
draft: false
---

Two common silent failure modes distort commercial revenue reports: string-based fuzzy customer merging across unrelated regions, and querying an unmerged ClickHouse `ReplacingMergeTree` table before background compaction finishes.

In **Commercial DWH**, both failure modes are structural invariants checked in automated reconciliation.

---

### 1. Deterministic Blocking by TAX ID (`inn_tax_id`)

Fuzzy string matching (`Levenshtein` / `SequenceMatcher`) without a hard Tax-ID block risks merging distinct legal entities that share generic commercial names across different cities.

We reverse the pipeline: first partition records strictly by normalized 10/12-digit TAX ID (`inn_tax_id`), normalize noisy legal forms (`ООО`, quotes, spacing), select a canonical golden record, and log every merge score into `mdm_merge_audit`. In the synthetic multi-source batch, 18 fragmented aliases resolve cleanly to 8 canonical customers without false collisions.

---

### 2. Avoiding Pre-Merge Duplicates in ClickHouse

In ClickHouse, `ReplacingMergeTree(_version)` deduplicates rows *asynchronously* during background merges. A naive `SUM(revenue_rub)` rollup before compaction will double-count replayed orders.

When immediate consistency is required on raw facts we query `FINAL`; for incremental rollup materializations we store `uniqExactState(order_id)` inside an `AggregatingMergeTree` target so counts never inflate across unmerged parts:

```sql
CREATE TABLE IF NOT EXISTS commercial_dwh.mart_monthly_rollup
(
    order_month      FixedString(7),
    region           LowCardinality(String),
    therapy_line     LowCardinality(String),
    unique_orders    AggregateFunction(uniqExact, String),
    latest_rev_sum   AggregateFunction(sum, Decimal(16, 2)),
    latest_margin    AggregateFunction(sum, Decimal(16, 2)),
    otif_rate        AggregateFunction(avg, Float64)
)
ENGINE = AggregatingMergeTree()
PARTITION BY order_month
ORDER BY (order_month, region, therapy_line);
```

Downstream plan-vs-actual variance queries then agree across SQLite, PostgreSQL, Excel formulas, and ClickHouse within `< 0.01 RUB`.

