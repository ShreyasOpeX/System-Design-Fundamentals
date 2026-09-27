# Indexing, Replication & Sharding

## Architecture Diagram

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


## Indexes
An index is an auxiliary data structure that helps a database locate rows without scanning the entire table.

### B-tree
Keeps keys ordered in a balanced tree. Useful for equality, ranges, and ordered scans.

### Hash index
Useful for equality lookups in systems that support it; generally not suitable for range queries.

## Composite indexes
For a query filtering by user_id and a range on created_at, an index such as (user_id, created_at) can be effective.
The leftmost-prefix principle means the index is most naturally useful when predicates or ordering begin with the earlier indexed columns.

## Index trade-offs
Indexes improve reads but cost storage, memory, write/update work, and maintenance. Use EXPLAIN/query plans rather than guessing.

## Replication
A common layout is Primary → Replica 1, Replica 2. Writes commonly go to the primary; reads may use replicas.
Synchronous replication waits for required replica acknowledgement: stronger guarantees, higher write latency. Asynchronous replication acknowledges earlier: lower latency, but replicas can lag.

## Read-after-write
A user can write to the primary and immediately read stale data from a replica. Solutions include reading from the primary for critical immediate reads or using a consistency-aware read strategy.

## Partitioning vs sharding
Partitioning splits data into logical partitions, often within one database system. Sharding distributes those partitions across independent database nodes.

## Shard key
A good shard key distributes storage, requests, and writes while matching common access patterns. Example: hash(user_id) → shard.

## Hot shards
If one entity receives disproportionate traffic, its shard can become overloaded. Mitigations include better key distribution, salting where appropriate, isolating hot entities, or splitting workloads.

## Cross-shard queries
A scatter-gather query asks multiple shards and merges results. This increases latency and complexity.

## Cross-shard transactions
Avoid where possible. If unavoidable, use an appropriate distributed workflow or transaction strategy.

## Rebalancing
Adding or removing shards requires moving data. The strategy depends on the database; consistent hashing is useful in some distributed stores but is not a universal database solution.

## Interview point
> Choose the shard key from the dominant access pattern, not simply from uniqueness.

## Quick revision
**Indexes optimize access. Replication creates copies. Sharding distributes the dataset across nodes.**

## Query optimization and indexes

An index is useful only when the query planner can use it effectively. Always inspect the query plan for important queries.

An index on (user_id, created_at) is generally useful for queries beginning with user_id, while a query filtering only by created_at may not benefit from that composite index in the same way.

Indexes also slow writes because every insert or update may require index maintenance.

## Replication lag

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

## Shard-key selection

A good shard key should avoid concentration of both data and traffic.

For example, monotonically increasing IDs can create a write hotspot in some range-partitioned designs. Hashing can distribute load better, but makes range queries harder.

There is no perfect shard key; choose based on dominant queries.

## Rebalancing cost

Sharding is not free scaling. When a shard becomes too large, data has to move. During rebalancing, systems must control bandwidth, consistency, and availability.

## Cross-shard query cost

A query such as “top 100 users across all shards” can require:

~~~text
Coordinator
 / | \
S1 S2 S3
 \ | /
 merge + sort
~~~

This increases latency and operational complexity, which is why query patterns should influence shard design from the beginning.
