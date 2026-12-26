# Database indexes and query planning

[Module index](README.md) · [Handbook](../../README.md)

## Part 1 — Foundations

### Start here: intuition and terminology

- A book index helps you find a topic without reading every page. A database index helps locate matching data without necessarily scanning the whole table.
- **Selectivity:** how few rows satisfy a predicate.
- **Composite index:** index of multiple ordered columns.
- **Covering index:** contains values needed by a query, potentially avoiding extra row reads.
- **Query plan:** the database's chosen way to execute a query.
- **B-tree:** ordered tree optimized for page-based lookup; indexes have write/storage costs.

### What, why and where

- An index maps search keys to row locations or stored values, trading extra storage and writes for faster eligible lookups.
- B-tree-style indexes support equality, ordered range scans and sorted retrieval.
- Hash indexes specialize in equality; inverted indexes map terms to documents; bitmap-style structures can suit analytic filtering; support varies by engine.

---

## Part 2 — Engineering deep dive

### Internal working and architecture

- A B+ tree-style layout has a root, internal routing pages and sorted leaf pages.
- A lookup descends using separators, then fetches a row or reads a covering index.
- Inserts locate a leaf and may split pages, propagating separator changes upward.
- High fanout keeps tree height small.
- The optimizer compares estimated I/O and CPU of index scans, full scans and joins; random heap fetches can dominate if selectivity is poor.

```mermaid
flowchart TD
 R[Root: 40 / 80] --> A[Leaf range below 40]
 R --> B[Leaf range 40 to 79]
 R --> C[Leaf range 80 plus]
 A --- B
 B --- C
 B --> T[(Row location or included values)]
```

### Algorithms, design choices and worked example

With fanout ~100, a million entries can be reached in a few page levels (ignoring occupancy/leaf capacity); actual depth depends on page size and key width. Composite (tenant_id, created_at, id) efficiently supports tenant equality plus ordered time range and keyset pagination. A query only on created_at might require another index, scan or engine-specific skip-scan. Covering indexes include selected columns, potentially avoiding heap access subject to MVCC visibility. Partial indexes restrict rows (e.g. status = PENDING); predicates must match optimizer rules. Example: SELECT id,created_at FROM orders WHERE tenant_id=? AND (created_at,id)<(?,?) ORDER BY created_at DESC,id DESC LIMIT 50. The stable tie-breaker prevents ambiguous ordering. Measure with EXPLAIN (ANALYZE, BUFFERS) for safe queries in a controlled environment; actual analysis executes statements.

### Production failures and recovery

| Failure | Diagnosis and fix |
|---|---|
| Planner chooses full scan | Inspect actual/estimated rows and selectivity; refresh statistics, rewrite non-sargable predicate or accept scan when most rows match. |
| Index bloat/slow writes | Check size, churn and unused indexes; vacuum/rebuild according to engine and locking constraints, remove redundant indexes after review. |
| Build blocks traffic | Use supported concurrent/online creation and low-traffic window; monitor locks and replication lag. |
| Deep OFFSET pages slow | Use stable keyset pagination where random page jump isn't required. |

### Interview questions and answers

**Q: B-tree vs hash?** Ordered tree supports equality/range/order; hash is equality-oriented.

**Q: Why left-prefix matters?** Ordered tuples cluster by leading columns; skipping a prefix usually loses efficient contiguous scans, with optimizer-specific exceptions.

**Q: Why index-only isn't always heap-free in PostgreSQL?** MVCC visibility may still require checking heap pages when visibility map cannot establish visibility.

**Q: Does uniqueness require an application read first?** No; use a unique constraint as the concurrency-safe arbiter.

### Related concepts and further reading

[Database fundamentals](database-fundamentals.md) · [Search and autocomplete](../07-core-systems/search-autocomplete.md) · [PostgreSQL index types](https://www.postgresql.org/docs/current/indexes-types.html)
