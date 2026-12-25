# Database Fundamentals

[Module index](README.md) · [Handbook](../../README.md)

## What, why and where

Choose a durable source of truth according to data relationships, access patterns, latency, consistency and scale. Relational engines enforce constraints and support flexible joins; document stores favor aggregate-shaped records; key-value and wide-column stores optimize particular access patterns. NoSQL does not automatically mean eventual consistency or unlimited scale; guarantees are product- and configuration-specific.

## Internal working and architecture

An engine parses SQL, optimizes a query using statistics, executes a plan against buffer pages/indexes, and uses concurrency control to coordinate transactions. In a WAL-based engine, changed pages need not reach storage on commit; the required log durability must be achieved before acknowledging a durable commit. Recovery replays necessary log records. The connection pool controls concurrent DB work; too many connections can create more contention.

```mermaid
flowchart LR
 A[Application pool] --> P[Parser and optimizer]
 P --> E[Executor]
 E --> B[Buffer cache / indexes]
 E --> T[Transaction manager]
 T --> W[(Write-ahead log)]
 B --> D[(Data pages)]
```

## Algorithms, design choices and worked example

Example: orders and line_items with foreign keys, unique checkout idempotency key and inventory nonnegative check. Choose normalized transactional tables and a derived search index rather than one huge duplicated document for mutable shared product data. Use EXPLAIN with realistic statistics and check actual execution carefully; a selective index is beneficial when it avoids scanning many pages, but a full scan may be faster for a large fraction of rows. For a 100 ms DB wait at 200 QPS, Little's law predicts roughly 20 concurrent requests (steady state); benchmark service time, lock waits and pool queue wait before choosing pool size. Application retries must roll back the entire failed transaction first.

## Production failures and recovery

| Symptom | Investigation + fix |
|---|---|
| Pool timeout | Inspect active/idle connections, waiters, long transactions and query duration; fix leaked connections or slow queries before raising max pool. |
| Deadlock | Inspect wait graph; enforce consistent lock order and retry aborted transaction with bounded jitter. |
| Disk pressure | Track WAL, index growth, temporary files, replication slots; restore capacity and address retention safely. |
| Corrupt/deleted data | Replication may copy deletion; recover from tested backups and point-in-time recovery into isolated environment. |
| Schema rollout breaks old app | Expand → backfill in batches → switch reads/writes → contract only after old binaries gone. |

## Interview questions and answers

**Q: Why ACID if we have replication?** ACID concerns transaction guarantees; replication concerns additional copies and availability/read scaling.

**Q: Can NoSQL support transactions?** Some engines do; verify scope, isolation and cross-partition implications.

**Q: Why not index all columns?** Indexes cost write amplification, storage and maintenance.

**Q: DB replicas equal backups?** No, replicas reproduce many logical mistakes; backups and restore drills are separate.

## Related concepts and further reading

[Transactions](transactions-isolation.md) · [Indexes](indexing.md) · [Replication](replication.md) · [Sharding](sharding.md)

---

## Additional revision notes and original architecture

The earlier notes below are retained as a companion reference; use the detailed analysis above for operational decisions and the individual chapters for further depth.

### Architecture Diagram

```mermaid
flowchart LR
    APP[Application] --> POOL[Connection Pool]
    POOL --> DB[(Primary Database)]
    DB --> WAL[Write-Ahead Log]
    DB --> REP[(Replica)]
    DB --> BAK[(Backup / Snapshot)]
    APP --> TX[Transaction Boundary]
    TX --> DB
```


### SQL vs NoSQL

#### Relational / SQL

Tables, relationships, schema, constraints, transactions, and expressive relational queries.

Strong fit for:
- transactional systems
- financial/accounting data
- relational reporting
- strong integrity constraints

#### NoSQL

A family of models:

| Model | Typical use |
|---|---|
| Key-value | cache, sessions |
| Document | flexible application objects |
| Wide-column | very large distributed workloads |
| Graph | relationship-heavy queries |

NoSQL does not simply mean faster SQL. Workload and consistency determine the choice.

### ACID

**Atomicity:** all-or-nothing transaction.

**Consistency:** committed state preserves defined database invariants.

**Isolation:** concurrent transactions do not expose intermediate state beyond the chosen isolation guarantees.

**Durability:** committed data survives failures according to the database durability contract.

### Transactions

~~~text
BEGIN
 ↓
operations
 ↓
COMMIT
~~~

On failure:

~~~text
ROLLBACK
~~~

Transactions are used when multiple changes must behave as one logical operation.

### Isolation levels

#### Read Uncommitted
Can permit dirty reads.

#### Read Committed
Reads committed data, but repeated reads can change.

#### Repeatable Read
Repeated reads of the same rows are more stable; exact phantom behavior depends on the database.

#### Serializable
Strongest standard isolation, conceptually equivalent to serial execution, but can reduce concurrency.

### Anomalies

**Dirty read:** seeing uncommitted data.

**Non-repeatable read:** same row gives different committed values during one logical operation.

**Phantom read:** a predicate query sees a changed set of rows.

### Locking

Shared locks support readers; exclusive locks protect writes.

**Pessimistic locking:** assume conflicts and lock.

**Optimistic locking:** assume conflicts are less common and detect them using a version.

Example:

~~~sql
UPDATE account
SET balance = ?, version = version + 1
WHERE id = ? AND version = ?;
~~~

Zero updated rows means the version changed first.

### MVCC

Multi-Version Concurrency Control keeps multiple row versions so readers and writers can often proceed with less blocking. Implementation details differ across databases.

### WAL

Write-Ahead Logging records changes in a durable log before corresponding data pages are considered safely persisted. It supports crash recovery and often replication.

### Connection pooling

Creating a DB connection per request is expensive. A pool reuses connections.

Important controls:
- max pool size
- connection timeout
- idle timeout
- max lifetime

An oversized pool can overload the DB.

### Backups

Replication is not a backup. A replica can replicate accidental deletion. Use backups and test restoration.

### Common mistakes

- treating NoSQL as one database
- assuming ACID automatically means distributed global consistency
- making DB pools enormous
- keeping transactions open too long
- ignoring query plans

### Interview point

Start from the invariant:

> What must change atomically, and what concurrent operation must be prevented?

Then choose transactions, constraints, locking, or optimistic concurrency.

### Quick revision

**DB = durable source of truth. Transactions protect invariants. Isolation controls concurrency visibility. MVCC and WAL support these guarantees.**


### Normalization

Normalization reduces unnecessary duplication and update anomalies.

For example, storing customer information repeatedly in every order row creates repeated data. Separating Customer and Order entities lets one customer record represent the customer.

Typical normalization discussions involve 1NF, 2NF, and 3NF, but in system design the important idea is:

> Keep data normalized enough to preserve integrity, then deliberately denormalize when read performance or query simplicity justifies duplication.

### Denormalization

Denormalization stores derived or repeated data to make reads cheaper.

A read can avoid a join, but updates now have multiple copies to maintain. This is acceptable when the consistency requirement is understood.

### Query optimization

Do not optimize SQL by intuition alone. Inspect the query plan.

Look for full table scans, inefficient joins, missing indexes, poor cardinality estimates, large sorts, and excessive rows examined.

An index is useful when it reduces expensive work enough to justify its write and storage cost.

### Connection pooling

A pool is not simply “make the pool huge.”

If 50 application instances each open 100 DB connections, the database may receive 5,000 concurrent connections. The database can become saturated even when each application instance appears healthy.

Pool size should be chosen from DB capacity, query latency, concurrency, and number of application instances.

### Backup and recovery

Replication protects availability from some node failures; it does not protect against accidental deletes, corrupted writes, or application bugs.

A production backup strategy needs backup frequency, retention, restore procedure, recovery point objective (RPO), and recovery time objective (RTO).

A backup that has never been restored is an assumption, not a tested recovery plan.
