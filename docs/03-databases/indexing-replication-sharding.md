# Indexing, Replication & Sharding

[Module index](README.md) · [Handbook](../../README.md)

## Part 1 — Foundations

### Start here: intuition and terminology

- Three problems, three tools: indexes find data faster, replicas copy data for suitable reads/availability, and shards divide data ownership.
- Start with [database fundamentals](database-fundamentals.md) and the dedicated [index](indexing.md), [replication](replication.md), and [sharding](sharding.md) notes. Use this chapter for comparison and revision, not as an additional prerequisite.

### Architecture Diagram

```mermaid
flowchart LR
    APP[Application] --> Router[DB Router]
    Router --> S1[(Shard 1)]
    Router --> S2[(Shard 2)]
    Router --> S3[(Shard 3)]
    S1 --> R1[(Read Replica)]
    S2 --> R2[(Read Replica)]
    S3 --> R3[(Read Replica)]
    S1 --> IDX1[Indexes]
    S2 --> IDX2[Indexes]
    S3 --> IDX3[Indexes]
```

### Indexes
An index is an auxiliary data structure that helps a database locate rows without scanning the entire table.

#### B-tree
Keeps keys ordered in a balanced tree. Useful for equality, ranges, and ordered scans.

#### Hash index
Useful for equality lookups in systems that support it; generally not suitable for range queries.

### Composite indexes
For a query filtering by user_id and a range on created_at, an index such as (user_id, created_at) can be effective.
The leftmost-prefix principle means the index is most naturally useful when predicates or ordering begin with the earlier indexed columns.

### Index trade-offs
- Indexes improve reads but cost storage, memory, write/update work, and maintenance.
- Use EXPLAIN/query plans rather than guessing.

### Replication
A common layout is Primary → Replica 1, Replica 2. Writes commonly go to the primary; reads may use replicas.
- Synchronous replication waits for required replica acknowledgement: stronger guarantees, higher write latency.
- Asynchronous replication acknowledges earlier: lower latency, but replicas can lag.

### Read-after-write
- A user can write to the primary and immediately read stale data from a replica.
- Solutions include reading from the primary for critical immediate reads or using a consistency-aware read strategy.

### Partitioning vs sharding
- Partitioning splits data into logical partitions, often within one database system.
- Sharding distributes those partitions across independent database nodes.

### Shard key
- A good shard key distributes storage, requests, and writes while matching common access patterns.
- Example: hash(user_id) → shard.

### Query optimization and indexes

An index is useful only when the query planner can use it effectively. Always inspect the query plan for important queries.

An index on (user_id, created_at) is generally useful for queries beginning with user_id, while a query filtering only by created_at may not benefit from that composite index in the same way.

Indexes also slow writes because every insert or update may require index maintenance.

### Foundation recap and interview prompts

#### Interview point
> Choose the shard key from the dominant access pattern, not simply from uniqueness.

#### Quick revision
**Indexes optimize access. Replication creates copies. Sharding distributes the dataset across nodes.**

---

## Part 2 — Engineering deep dive

- Continue after you can explain the basic concept and draw the request or data flow.
- The following material covers implementation choices, production failures, and interview follow-ups.

### Advanced topics from the earlier notes

Read these after the core explanations; they build toward the production examples that follow.

#### Hot shards
- If one entity receives disproportionate traffic, its shard can become overloaded.
- Mitigations include better key distribution, salting where appropriate, isolating hot entities, or splitting workloads.

#### Cross-shard queries
A scatter-gather query asks multiple shards and merges results. This increases latency and complexity.

#### Cross-shard transactions
Avoid where possible. If unavoidable, use an appropriate distributed workflow or transaction strategy.

#### Rebalancing
- Adding or removing shards requires moving data.
- The strategy depends on the database; consistent hashing is useful in some distributed stores but is not a universal database solution.

#### Replication lag

With asynchronous replicas:

~~~text
Primary
  ↓
replication stream
  ↓
Replica
~~~

If the primary accepts a write at time T and the replica receives it at T+100 ms, a read during that interval can be stale.

This matters for flows such as “update profile → immediately display profile.”

#### Shard-key selection

A good shard key should avoid concentration of both data and traffic.

- For example, monotonically increasing IDs can create a write hotspot in some range-partitioned designs.
- Hashing can distribute load better, but makes range queries harder.

There is no perfect shard key; choose based on dominant queries.

#### Rebalancing cost

- Sharding is not free scaling.
- When a shard becomes too large, data has to move.
- During rebalancing, systems must control bandwidth, consistency, and availability.

#### Cross-shard query cost

A query such as “top 100 users across all shards” can require:

~~~text
Coordinator
 / | \
S1 S2 S3
 \ | /
 merge + sort
~~~

This increases latency and operational complexity, which is why query patterns should influence shard design from the beginning.

### What, why and where

- Indexing reduces the work to find records; replication makes copies; sharding divides ownership.
- These address different bottlenecks.
- A primary with two read replicas has three copies of the same logical data, whereas a two-shard database has two subsets.
- Each shard may itself be replicated.
- Start with query plans and data model, then scale reads or storage/write throughput as the bottleneck demands.

### Internal working and architecture

- App selects a shard by key or consults routing metadata, then uses the shard primary for writes and a replica for reads if staleness is acceptable.
- Each DB uses its local index to find the row efficiently.
- A cross-shard query must fan out, sort/merge and tolerate or expose partial failure.

```mermaid
flowchart TD
 C[Client] --> R[Shard router]
 R --> A[Shard A primary]
 R --> B[Shard B primary]
 A --> I[(Local B-tree)]
 B --> J[(Local B-tree)]
 A --> AR[(Replica A)]
 B --> BR[(Replica B)]
```

### Algorithms, design choices and worked example

- Example: 80% reads on a 100M-row order table.
- Composite index (customer_id, created_at) supports one customer's timeline; replica offloads stale-tolerant reads; range or hash shard by customer when data/write capacity requires it.
- Do not shard by timestamp alone for a high-volume append workload without handling the hot latest range.
- Hashing by customer distributes many customers, not one extremely active customer.
- A cross-shard global latest query uses a k-way merge of per-shard top K rows; stable tie-breaker (timestamp, order_id) avoids page duplicates.

### Production failures and recovery

| Failure | Response |
|---|---|
| Slow indexed query | Inspect cardinality, row fetches, sort, stale stats; index query shape rather than every field. |
| Stale read immediately after purchase | Use primary/session consistency for this read; distinguish replication lag from cache lag. |
| One shard overloaded | Measure per-key and per-shard QPS; isolate hot tenant, split or salt only if access semantics allow it. |
| Moving shard loses updates | Copy snapshot plus change stream, verify, fence source writes and atomically switch routing epoch. |

### Interview questions and answers

**Q: Can indexes increase write throughput?** Usually they add write work; they can accelerate update predicates, but index maintenance remains a cost.

**Q: Can replicas scale writes?** Single-leader replicas generally do not remove write bottleneck; sharding may.

**Q: Does a distributed DB make cross-shard joins free?** No; network shuffle and coordination remain.

### Related concepts and further reading

[Indexing](indexing.md) · [Replication](replication.md) · [Sharding](sharding.md) · [Consistent hashing](consistent-hashing.md)
