# Database Fundamentals

[Module index](README.md) · [Handbook](../../README.md)

## Part 1 — Foundations

### Start here: intuition and terminology

- A database is where business state survives app restarts. For an order, it should store the order, items and status in a way that respects correctness.
- **Query:** request to read or modify data.
- **Index:** auxiliary structure that can help find rows.
- **Transaction:** a unit of work that commits or rolls back.
- **Constraint:** a database-enforced rule.
- **ACID:** atomicity, consistency, isolation, durability.
- **WAL:** write-ahead log.
- **MVCC:** multiversion concurrency control.
- **Connection pool:** reusable, bounded database connections.
- **Primary:** authoritative writer in a single-leader setup.
- **replica:** a copy.
- **shard:** an owned subset of data. Diagnose a slow database before adding copies or shards.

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

### First principle: do not scale out prematurely

- Slow response does not automatically mean a slow SQL execution. Separate connection wait, query execution, network time and application time.
- Diagnose first, optimize query/index/schema and transaction behavior, then measure again. Apply resource tuning, cache, vertical scaling, read replicas, partitioning or sharding only if they address the remaining bottleneck.
- The full ten-step database performance optimization hierarchy, worked example, SQL and decision diagram are retained in Part 2.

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

### Connection pooling

Creating a DB connection per request is expensive. A pool reuses connections.

Important controls:
- max pool size
- connection timeout
- idle timeout
- max lifetime

An oversized pool can overload the DB.

### Common mistakes

- treating NoSQL as one database
- assuming ACID automatically means distributed global consistency
- making DB pools enormous
- keeping transactions open too long
- ignoring query plans

### Normalization

Normalization reduces unnecessary duplication and update anomalies.

- For example, storing customer information repeatedly in every order row creates repeated data.
- Separating Customer and Order entities lets one customer record represent the customer.

Typical normalization discussions involve 1NF, 2NF, and 3NF, but in system design the important idea is:

> Keep data normalized enough to preserve integrity, then deliberately denormalize when read performance or query simplicity justifies duplication.

### Denormalization

Denormalization stores derived or repeated data to make reads cheaper.

- A read can avoid a join, but updates now have multiple copies to maintain.
- This is acceptable when the consistency requirement is understood.

### Query optimization

Do not optimize SQL by intuition alone. Inspect the query plan.

Look for full table scans, inefficient joins, missing indexes, poor cardinality estimates, large sorts, and excessive rows examined.

An index is useful when it reduces expensive work enough to justify its write and storage cost.

### Connection pooling

A pool is not simply “make the pool huge.”

- If 50 application instances each open 100 DB connections, the database may receive 5,000 concurrent connections.
- The database can become saturated even when each application instance appears healthy.

Pool size should be chosen from DB capacity, query latency, concurrency, and number of application instances.

### Foundation recap and interview prompts

#### Interview point

Start from the invariant:

> What must change atomically, and what concurrent operation must be prevented?

Then choose transactions, constraints, locking, or optimistic concurrency.

#### Quick revision

**DB = durable source of truth. Transactions protect invariants. Isolation controls concurrency visibility. MVCC and WAL support these guarantees.**

---

## Part 2 — Engineering deep dive

- Continue after you can explain the basic concept and draw the request or data flow.
- The following material covers implementation choices, production failures, and interview follow-ups.

### Advanced topics from the earlier notes

Read these after the core explanations; they build toward the production examples that follow.

#### Isolation levels

##### Read Uncommitted
Can permit dirty reads.

##### Read Committed
Reads committed data, but repeated reads can change.

##### Repeatable Read
Repeated reads of the same rows are more stable; exact phantom behavior depends on the database.

##### Serializable
Strongest standard isolation, conceptually equivalent to serial execution, but can reduce concurrency.

#### Anomalies

**Dirty read:** seeing uncommitted data.

**Non-repeatable read:** same row gives different committed values during one logical operation.

**Phantom read:** a predicate query sees a changed set of rows.

#### Locking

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

#### MVCC

- Multi-Version Concurrency Control keeps multiple row versions so readers and writers can often proceed with less blocking.
- Implementation details differ across databases.

#### WAL

- Write-Ahead Logging records changes in a durable log before corresponding data pages are considered safely persisted.
- It supports crash recovery and often replication.

#### Backups

Replication is not a backup. A replica can replicate accidental deletion. Use backups and test restoration.

#### Backup and recovery

Replication protects availability from some node failures; it does not protect against accidental deletes, corrupted writes, or application bugs.

A production backup strategy needs backup frequency, retention, restore procedure, recovery point objective (RPO), and recovery time objective (RTO).

A backup that has never been restored is an assumption, not a tested recovery plan.

### What, why and where

- Choose a durable source of truth according to data relationships, access patterns, latency, consistency and scale.
- Relational engines enforce constraints and support flexible joins; document stores favor aggregate-shaped records; key-value and wide-column stores optimize particular access patterns.
- NoSQL does not automatically mean eventual consistency or unlimited scale; guarantees are product- and configuration-specific.

### Internal working and architecture

- An engine parses SQL, optimizes a query using statistics, executes a plan against buffer pages/indexes, and uses concurrency control to coordinate transactions.
- In a WAL-based engine, changed pages need not reach storage on commit; the required log durability must be achieved before acknowledging a durable commit.
- Recovery replays necessary log records.
- The connection pool controls concurrent DB work; too many connections can create more contention.

```mermaid
flowchart LR
 A[Application pool] --> P[Parser and optimizer]
 P --> E[Executor]
 E --> B[Buffer cache / indexes]
 E --> T[Transaction manager]
 T --> W[(Write-ahead log)]
 B --> D[(Data pages)]
```

### Algorithms, design choices and worked example

- Example: orders and line_items with foreign keys, unique checkout idempotency key and inventory nonnegative check.
- Choose normalized transactional tables and a derived search index rather than one huge duplicated document for mutable shared product data.
- Use EXPLAIN with realistic statistics and check actual execution carefully; a selective index is beneficial when it avoids scanning many pages, but a full scan may be faster for a large fraction of rows.
- For a 100 ms DB wait at 200 QPS, Little's law predicts roughly 20 concurrent requests (steady state); benchmark service time, lock waits and pool queue wait before choosing pool size.
- Application retries must roll back the entire failed transaction first.

### Database performance optimization hierarchy — diagnose before distributing

**A slow database response does not automatically justify sharding or read replicas.** Both introduce architectural and operational complexity: routing, replica lag, ownership, failover, consistency and distributed queries. First measure what is slow, then choose the least complex intervention that addresses the measured bottleneck. Repeat the measurement after each change. This is a diagnostic hierarchy, not a mandatory sequence: an identified resource bottleneck, availability requirement, or data-lifecycle requirement may justify a different order.

```mermaid
flowchart TD
 A[Slow API or database response] --> B[1. Identify actual bottleneck]
 B --> C[2. Inspect and optimize queries]
 C --> D[3. Optimize indexes]
 D --> E[4. Optimize schema and access patterns]
 E --> F[5. Optimize transactions and connections]
 F --> G[6. Tune database resources]
 G --> H{Latency and capacity SLO met?}
 H -->|Yes| Z[Measure again and monitor]
 H -->|No: reusable reads| I[7. Introduce caching where safe]
 H -->|No: resource saturation| J[8. Scale vertically]
 H -->|No: read throughput bottleneck| K[9. Consider read replicas]
 H -->|No: data or write scale bottleneck| L[10. Consider partitioning or sharding]
 I --> Z
 J --> Z
 K --> Z
 L --> Z
 Z -->|SLO still missed| B
```

#### 1. Identify the actual bottleneck

- Before optimizing the database, establish whether the database itself is responsible for the observed request latency.
- Measure the end-to-end request with tracing and correlate it with the database's own timings.
- Query execution time is not the same as connection acquisition time, lock wait, network transfer, or application processing time.

Suppose an API takes 1,000 ms to respond, and the following illustrative times are measured as non-overlapping portions of its critical path:

| Operation | Latency |
|---|---:|
| Acquiring a database connection | 650 ms |
| Executing SQL query | 80 ms |
| Network communication | 70 ms |
| Application processing | 200 ms |

- The primary bottleneck is connection acquisition rather than the query itself.
- Investigate why the pool is exhausted: leaked connections, long transactions, slow queries elsewhere, or excessive concurrent work.
- Adding a replica or increasing pool size blindly may simply move the bottleneck into the database.

- Investigate slow query logs, CPU and memory utilization, disk I/O latency, pool waiters and active connections, lock contention, query execution plans, network latency, and p95/p99 query latency.
- Compare peak and normal traffic, recent deployments, read/write throughput and actual concurrency.
- Use representative data and workload when reproducing the issue; compare the same metrics before and after the fix.

#### 2. Query optimization

- Poorly written queries waste resources even on powerful servers.
- Inspect the query plan using EXPLAIN and, where safe, EXPLAIN ANALYZE.
- The latter actually executes the statement in PostgreSQL; avoid running destructive or expensive commands casually in production.
- Compare estimated versus actual rows, scan and join methods, sort operations, buffer reads and execution time.

Common problems include:

- Retrieving unnecessary columns using SELECT *.
- Fetching thousands of rows when only a few are needed.
- Unnecessary joins or inefficient subqueries.
- The N+1 query problem in an ORM: fetching 100 orders and individually querying each order's related items can issue 101 queries. Use a suitably bounded join, projection, or batch fetch when it fits the access pattern.
- Inefficient pagination using large OFFSET values. For sequential navigation, consider keyset pagination with a deterministic ordering and tie-breaker.
- Performing aggregations or filtering in application memory when the database can do the required work efficiently.

- The goal is to **reduce the amount of work performed**, not simply provide more resources to execute inefficient work.
- Validate rewrites for equivalent results, including NULL handling, join cardinality and transaction semantics.

#### 3. Index optimization

If the database scans millions of records to retrieve a handful of rows, an appropriate index may substantially improve performance.

```sql
SELECT *
FROM orders
WHERE customer_id = 101;

CREATE INDEX idx_customer
ON orders(customer_id);
```

- The index gives the planner a more selective access path; it does not force an index scan.
- For a query returning a large proportion of the table, a sequential scan may still be cheaper.

- Investigate missing indexes, composite indexes aligned to filtering and ordering patterns, covering indexes, index selectivity, unused or redundant indexes, and outdated query planner statistics.
- Check the actual plan and read/write workload before creating an index.
- Excessive indexes consume storage, increase write amplification and maintenance overhead, and index creation can itself affect production traffic.
- Use the database's supported online/concurrent creation mechanism if appropriate.

See [Database indexes](indexing.md).

#### 4. Schema and data-model optimization

- Sometimes the data model creates unnecessary work.
- Normalize data where needed for correctness and maintainability; selectively denormalize projections when a measured read pattern justifies the additional consistency and update costs.

Consider appropriate column data types, separating frequently accessed data from infrequently accessed data, materialized views for expensive aggregations, archiving historical records under retention policy, and precomputing frequently requested results.

- For example, instead of recalculating a customer's lifetime order value by scanning historical transactions on every dashboard request, maintain a precomputed aggregate with explicit update/rebuild logic and a documented freshness guarantee.
- The original order data remains authoritative.

#### 5. Transaction and connection optimization

- Slow responses often result from waiting rather than executing.
- Investigate long-running or idle-in-transaction sessions, deadlocks, row/table lock contention, pool exhaustion, unclosed connections, excessively large transactions and remote API calls inside database transactions.

- For example, holding an inventory row lock while waiting for an external payment provider can block other customers unnecessarily.
- Use a short authoritative inventory reservation transaction and coordinate external payment through a durable workflow rather than holding database locks across network calls.

- Use consistent lock ordering, short transactions, appropriate isolation and bounded retries for retryable transaction aborts.
- Configure connection pools according to measured database capacity; increasing connection count can make contention worse.
- Remember that total connections across application replicas matter, not only the per-instance pool limit.

See [Transactions, isolation and MVCC](transactions-isolation.md).

#### 6. Database resource and configuration tuning

Determine whether the engine is constrained by an insufficient buffer cache, high disk I/O, sorts or hashes spilling to disk, excessive connections, background maintenance, table/index bloat, stale statistics or unsuitable storage/configuration.

- For instance, a disk-bound query with a poor access plan may benefit from query/index optimization; a measured working set that exceeds available RAM may benefit from memory or cache tuning.
- Avoid globally increasing per-query memory limits without considering concurrent queries.
- Apply changes gradually, benchmark with representative load, and monitor regressions, maintenance and recovery behavior.

#### 7. Introduce caching

If the same expensive read is executed repeatedly and the result can safely be reused, caching can significantly reduce origin demand.

At 10,000 read requests/second and a 95% cache hit rate, approximately 9,500 requests/second are served by cache and 500 reach the database (assuming one DB read per miss and no extra refresh traffic).

- Caching does not eliminate correctness requirements.
- Choose cache-aside or another policy appropriate to the data, explicit TTL/invalidation and staleness guarantees.
- Handle stampedes, hot keys, evictions and cache failure.
- Protect the DB with bounded fallback capacity and gradual cache warmup; a cache outage in the example can increase origin read demand twentyfold.
- Financial balances or inventory mutations should still enforce invariants at the authoritative store.

See [Caching](../04-performance/caching.md) and [Redis](../04-performance/redis.md).

#### 8. Vertical scaling

- If profiling demonstrates hardware or resource saturation after appropriate optimization, consider more RAM, CPU capacity, faster storage or higher IOPS.
- Vertical scaling is often simpler operationally than distributing a database, though it has cost, hardware limits and possible migration downtime.
- Benchmark against the required p99 latency, peak throughput and failure capacity; more hardware will not fix a logical correctness bug or arbitrary lock contention.

#### 9. Read replicas

- Introduce read replicas when the bottleneck is sustained read throughput on the primary, and the relevant reads can tolerate the replica's consistency/lag guarantees or use an explicit freshness mechanism.
- Replication may also be required for availability independently of performance.

- Replicas contain copies of data, so they can distribute read traffic but do not generally solve single-primary write throughput or per-query inefficiency.
- Use primary or suitable read-your-writes mechanisms for freshness-sensitive requests.
- Monitor replication lag, failover, routing capacity and resource cost.

See [Replication](replication.md).

#### 10. Partitioning or sharding

- Consider table partitioning to improve data pruning, retention and maintenance when the access patterns support it.
- It can be useful earlier in the optimization process and does not necessarily distribute work across machines.
- Sharding distributes data ownership across machines for data volume, storage capacity or write throughput that cannot be handled adequately by a single node.

- A sharded architecture introduces shard-key selection, hot shards, cross-shard queries/joins, distributed transactions, rebalancing, routing/ownership management and additional operational failure modes.
- Choose shard keys from access patterns and load distribution, not just record count.
- Benchmark and test migration, fault tolerance and correctness before committing to the design.

See [Sharding](sharding.md) and [Indexing, replication and sharding comparison](indexing-replication-sharding.md).

#### Interview-level answer

**If a database becomes slow, I would not immediately introduce sharding or read replicas. I would first identify the bottleneck using query execution plans, slow query logs, resource metrics, connection pool statistics and lock contention analysis. I would optimize queries, indexes, schema design, transactions and database configuration. Based on the remaining bottleneck, I would consider caching, vertical scaling, read replicas for read scalability, or sharding for data and write scalability. My objective would be to solve the performance problem with the least architectural complexity necessary.**

### Production failures and recovery

| Symptom | Investigation + fix |
|---|---|
| Pool timeout | Inspect active/idle connections, waiters, long transactions and query duration; fix leaked connections or slow queries before raising max pool. |
| Deadlock | Inspect wait graph; enforce consistent lock order and retry aborted transaction with bounded jitter. |
| Disk pressure | Track WAL, index growth, temporary files, replication slots; restore capacity and address retention safely. |
| Corrupt/deleted data | Replication may copy deletion; recover from tested backups and point-in-time recovery into isolated environment. |
| Schema rollout breaks old app | Expand → backfill in batches → switch reads/writes → contract only after old binaries gone. |

### Interview questions and answers

**Q: Why ACID if we have replication?** ACID concerns transaction guarantees; replication concerns additional copies and availability/read scaling.

**Q: Can NoSQL support transactions?** Some engines do; verify scope, isolation and cross-partition implications.

**Q: Why not index all columns?** Indexes cost write amplification, storage and maintenance.

**Q: DB replicas equal backups?** No, replicas reproduce many logical mistakes; backups and restore drills are separate.

### Related concepts and further reading

[Transactions](transactions-isolation.md) · [Indexes](indexing.md) · [Replication](replication.md) · [Sharding](sharding.md)
