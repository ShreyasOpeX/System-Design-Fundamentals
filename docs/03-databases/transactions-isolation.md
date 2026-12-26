# Transactions, isolation, MVCC and locking

[Module index](README.md) · [Handbook](../../README.md)

## Part 1 — Foundations

### Start here: intuition and terminology

- If two customers try to buy the last item, reading the stock count and updating it later can create two conflicting reservations.
- **Transaction:** group of changes committed together.
- **Isolation:** rules governing concurrent transactions.
- **Snapshot:** view of data at a particular point under a database's isolation rules.
- **MVCC:** keeps row versions to support concurrent access.
- **optimistic locking:** detect conflicts.
- **pessimistic locking:** block conflicting work until release.
- **Deadlock:** transactions wait cyclically for each other.

### What, why and where

- Transactions group changes into a commit or rollback.
- Atomicity, consistency of declared invariants, isolation from concurrent transactions and durability are separate guarantees.
- Isolation is not replication consistency.
- Use transactions wherever losing only part of a state change would violate a business invariant, such as creating an order and reserving one SKU within the same DB.

---

## Part 2 — Engineering deep dive

### Internal working and architecture

- MVCC tracks versions so reads can observe a snapshot while writers create new versions; old versions are reclaimed when no relevant snapshot needs them.
- PostgreSQL Read Committed takes a fresh statement snapshot; Repeatable Read uses a stable transaction snapshot and prevents phantoms in PostgreSQL, while serialization anomalies such as write skew can remain.
- Serializable can abort transactions to preserve a serializable result.
- Row locks protect updates, but inconsistent lock order can deadlock.
- WAL supports crash recovery; replication and fsync configuration determine broader durability properties.

```mermaid
sequenceDiagram
 participant A as Buyer A
 participant B as Buyer B
 participant D as Inventory DB
 A->>D: Conditional decrement if stock >= 1
 B->>D: Conditional decrement if stock >= 1
 D-->>A: One row updated; commit
 D-->>B: Zero rows updated after current state checked
```

### Algorithms, design choices and worked example

- Atomic SQL update: UPDATE inventory SET available=available-1 WHERE sku=?
- AND available>=1; affected rows determine success.
- For multi-row invariants lock rows in deterministic order, or use serializable with retry.
- Optimistic concurrency uses version in WHERE, increment version; conflict means reread/retry limited times, not blindly repeat stale data.
- Pessimistic SELECT FOR UPDATE serializes conflicting access; keep transaction short, never hold locks while calling payment provider.
- Write skew example: two doctors each see the other on duty and both update separate rows to off under snapshot isolation; enforce invariant with serializable or shared guard row.
- Lost update example: both read 10 then write 9; atomic decrement avoids stale read-modify-write.

### Production failures and recovery

| Failure | Recovery |
|---|---|
| Deadlock | Database kills one transaction; log lock order, retry whole unit with jitter. |
| Serialization abort | Expected contention signal; retry from fresh transaction, cap attempts and preserve idempotency. |
| Long transaction causes bloat | Inspect age of oldest transaction and vacuum progress, shorten scope and eliminate idle-in-transaction sessions. |
| Network lost at commit | Outcome unknown; read durable operation record/idempotency key before retrying. |
| Lock hotspot | Inspect locks and wait duration; simplify invariant-preserving critical section, partition independent resources; shed bursts. |

### Interview questions and answers

**Q: Optimistic vs pessimistic?** Optimistic detects conflicts, good for low contention; pessimistic blocks conflicting access, useful under contention but adds waits/deadlocks.

**Q: What is a phantom?** A predicate re-read finds newly qualifying/deleted rows; exact prevention depends on isolation and engine.

**Q: Can a database transaction span a payment API?** Not as a normal ACID transaction; use saga and idempotent external actions.

**Q: Why rollback a failed serialization from start?** Prior reads may be invalid under the new serial order.

### Related concepts and further reading

[Distributed transactions](../06-reliability/distributed-transactions.md) · [PostgreSQL transaction isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
