---
title: "Hybrid RAG (BM25 + RRF) and deterministic eval gates for internal tools"
date: "2026-12-06"
draft: false
---

Internal Q&A assistants over finance, logistics, and L2 operations runbooks fail silently when retrieval returns plausible paragraphs with the wrong numeric threshold. Vector search alone misses exact SOP codes (`SOP-FIN-04`) or error names (`HTTP 504`), while pure keyword matching misses bilingual phrasing (`отклонение бюджета` vs `budget variance`).

In **QueryGate**, retrieval fuses lexical BM25 scores and L2-normalized cosine similarity (TF-IDF offline or dense API/Ollama embeddings) via Reciprocal Rank Fusion, then gates every change against a 20-case golden evaluation suite.

---

### 1. Reciprocal Rank Fusion

Rather than tuning fragile raw score weights between unbounded BM25 scores and `[0, 1]` cosine similarities, we merge the ranked lists strictly by ordinal rank:

$$S_{\text{RRF}}(d) = \sum_{r \in \{\text{BM25}, \text{vec}\}} \frac{1}{k + \text{rank}_r(d)}$$

with smoothing constant $k = 60$. Any document chunk that ranks near the top in both lexical and semantic channels receives a sharp boost regardless of scale differences.

```python
# Tokenization preserves both Cyrillic and Latin identifiers/SOP codes
_TOKEN_RE = re.compile(r"[a-zA-Zа-яА-ЯёЁ0-9_]+")

def _tokenize(text: str) -> list[str]:
    return [t.lower() for t in _TOKEN_RE.findall(text or "") if len(t) >= 2]
```

---

### 2. Three Execution Modes Behind One Interface

Deploying inside a 128 MB Cloudflare Worker isolate prevents loading multi-gigabyte local weights, so the retriever and router explicitly support three environments:

| Runtime | Retrieval Backend | Generation Mode |
|---|---|---|
| Local / Docker | BM25 + Ollama/OpenAI `/embeddings` cached in SQLite | Multi-turn MCP tool calling |
| Cloudflare Worker | BM25 + TF-IDF RRF in isolate memory | Workers AI (`@cf/meta/llama-3.1-8b-instruct`) |
| Offline / CI Gate | BM25 + TF-IDF RRF | Deterministic router (`< 1 ms` p95) |

---

### 3. CI Release Gate (20 Bilingual Golden Cases)

Every prompt change or guardrail edit runs `querygate eval`, verifying both retrieval source citations (`expected_source_substr`) and security blocks (`DROP`, stacked `;`, viewer trying `ops_admin` mutations, RU/EN prompt injections) at **100%** accuracy before merge.

