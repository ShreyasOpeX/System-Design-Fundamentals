# Indexing, Replication & Sharding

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