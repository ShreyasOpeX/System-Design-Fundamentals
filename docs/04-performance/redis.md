# Redis — Caching, Coordination & High-Speed Data Structures

## Architecture Diagram

```mermaid
flowchart LR
    APP[Applications] --> R[(Redis)]
    R --> CACHE[Cache]
    R --> RL[Rate Limiting]
    R --> SES[Sessions]
    R --> LOCK[Locks / Leases]
    R --> PRES[Presence]
    R --> WS[WebSocket Routing]
    R --> PUB[Pub/Sub]
    R --> STR[Streams]
    R --> GEO[Geospatial]
    R --> DB[(Durable Source of Truth)]
    R -. optional persistence / replication .-> RP[(Replica)]
```


## What is Redis?
Redis is an in-memory data store designed for very low-latency access to data structures and atomic operations. Caching is its most common use case, but it is not its only one.

Common Redis roles include:
- caching
- distributed rate limiting
- session storage
- counters
- distributed locks and leases
- leaderboards
- queues and lightweight work coordination
- Pub/Sub
- Streams
- presence and heartbeats
- WebSocket connection routing
- idempotency and deduplication state
- feature flags and hot configuration
- geospatial queries

> Choose Redis because the workload benefits from low latency, TTLs, atomic operations, or Redis data structures — not simply because Redis is fast.

## Redis data structures

### String
Strings store bytes, text, or numeric values. They are useful for cache entries, counters, tokens, flags, and simple values.

Example: `user:42:name → Shreyas` or `rate:user:42 → 37`.

### Hash
Hashes store fields inside one Redis key and are useful for object-like state such as a user's small session or profile snapshot.

### List
Lists are ordered collections. They can support queue-like patterns, although dedicated task systems or Streams may be better for durable workflows.

### Set
Sets contain unique members and are useful for membership checks, tags, unique users, and deduplication.

### Sorted Set
Sorted sets associate members with scores. They are a natural fit for leaderboards, rankings, scheduled items, and top-K queries.

### Streams
Redis Streams provide an append-oriented structure with IDs and consumer-group capabilities. They can support lightweight event/work workloads, but Kafka is often better for large durable event streams, long retention, replay, and partition-based scale.

## Use case 1 — Caching
Cache-aside is common:

```text
Application
    ↓
  Redis
  /   \
HIT   MISS
 ↓      ↓
return  DB
          ↓
        Redis
```

Redis reduces latency and database load, but cached data can become stale. Define invalidation, TTL, and failure behavior.

## Use case 2 — Rate limiting
Redis is excellent for distributed rate limiting because it provides shared state, atomic commands, and TTLs.

```text
Client → API Gateway → Redis token bucket → Backend
```

A Lua script can perform read → calculate → decide → update atomically. This is important because two gateway instances must not race while updating the same limit.

Local counters do not enforce a global limit when requests are spread across many application instances. Redis gives those instances shared state.

## Use case 3 — Sessions
Redis can store shared session state so multiple stateless application instances can access it.

Benefits include horizontal application scaling and TTL-based session expiry.

If losing Redis would log everyone out, that failure mode must be acceptable or a durable session strategy must be used.

## Use case 4 — Distributed locks and leases
Redis can coordinate short-lived exclusive work:

```text
Worker A → acquire
Worker B → rejected
Worker A → critical section
Worker A → release
```

Use an owner identity and expiry/lease. For critical correctness, consider fencing tokens because an expired lease does not physically stop a paused process from continuing.

Do not introduce a distributed lock when a database transaction or row lock already protects the invariant.

## Use case 5 — Counters
Atomic increments make Redis useful for high-frequency counters such as views, failed-login attempts, or time-bucketed request counts.

Example: `INCR pageviews:123`.

Important business facts should still be persisted in a durable source of truth when Redis is only being used as a fast counter.

## Use case 6 — Leaderboards
Sorted Sets map naturally to ranking:

```text
Alice → 9800
Bob   → 9200
Eve   → 8700
```

This supports gaming scores, contest rankings, popularity rankings, and top products.

## Use case 7 — Presence
Chat systems often keep ephemeral online state in Redis.

```text
presence:user123
  status = ONLINE
  server = WS17
  TTL = 60s
```

Clients send heartbeats. If heartbeats stop, the TTL expires and the user can be considered offline.

Presence is a good Redis workload because it is temporary state rather than durable message history.

## Use case 8 — WebSocket connection routing
Redis can map users/devices to the WebSocket server holding their connection:

```text
user:A → WS17
user:B → WS42
user:C → WS17
```

When a message arrives for user B, the delivery service can discover that B is connected to WS42.

## Use case 9 — Idempotency and deduplication
Redis can temporarily remember processed request IDs:

`idempotency:payment:abc123 → processed` with a TTL.

A repeated request can be recognized without executing the operation again.

For financial correctness, Redis should not automatically be the only durable record. The authoritative business transaction should remain in the durable transaction store.

## Use case 10 — Pub/Sub
Redis Pub/Sub broadcasts ephemeral messages to subscribers:

```text
Publisher
   ↓
Redis channel
 /   |   \
S1   S2   S3
```

Useful for transient notifications and some coordination signals.

Important: Pub/Sub is not equivalent to Kafka durability. A disconnected subscriber can miss messages.

## Use case 11 — Lightweight queues and Streams
Redis Lists and Streams can support queue-like workloads. Streams add IDs and consumer groups.

For large durable event streaming with replay and partitioned scale, Kafka is often a better fit.

## Use case 12 — Feature flags and hot configuration
Small, frequently read configuration can be cached in Redis:

```text
feature:new-checkout → true
feature:recommendations → false
```

Keep an authoritative configuration source elsewhere when Redis is only a distribution/performance layer.

## Use case 13 — Geospatial queries
Redis supports geospatial operations for use cases such as nearby drivers, stores, or users.

For complex spatial analytics, compare Redis with specialized geospatial databases/search systems rather than using it automatically.

## Persistence
Redis can persist data using RDB snapshots and AOF-style logging.

### RDB
Periodic snapshots are compact and useful for recovery, but a crash can lose changes since the latest snapshot.

### AOF
Write operations can be logged for replay. Durability depends on the configured fsync policy and has performance trade-offs.

A pure cache may tolerate losing all Redis state. A coordination or business-state workload may require stronger recovery guarantees.

## Replication
Redis can replicate data for availability and read scaling.

Replication does not automatically mean every read observes the latest write. Understand the consistency guarantees and lag of the deployment.

## Redis Cluster and sharding
Redis Cluster distributes keys across hash slots:

```text
Key → hash slot → Redis shard
```

This lets a dataset and workload exceed one node's capacity.

Cross-key operations become harder when keys are on different shards. Related keys can sometimes be deliberately placed together using hash-tagging features supported by the deployment.

## Hot keys
A hot key can overload one Redis shard even when overall traffic looks reasonable.

Mitigations include local application caching, replicating hot values, request coalescing, splitting the key when semantics allow, and CDN caching for suitable content.

## Cache stampede
When a hot key expires, thousands of requests can miss simultaneously and overload the database.

Use TTL jitter, request coalescing, short locks, stale-while-revalidate, or cache warming.

## Redis failure
Always ask what Redis is responsible for.

If it is only a cache, the DB can potentially serve misses. But a full fallback can overload the DB, so use rate limiting, load shedding, local fallback, and controlled recovery.

If Redis stores sessions, presence, rate-limit state, or coordination data, the failure semantics are different and must be designed explicitly.

## Redis vs database
| Requirement | Redis | Relational DB |
|---|---|---|
| very low latency hot state | strong fit | possible but heavier |
| relational transactions | not its primary role | strong fit |
| joins / complex SQL | no | strong |
| TTL / ephemeral state | excellent | possible |
| distributed rate limiting | excellent | possible but often expensive |
| durable source of truth | workload-dependent | common choice |

## Redis vs Kafka
Redis is commonly used for fast mutable state, atomic operations, TTLs, and ephemeral coordination.

Kafka is designed around durable distributed logs, partitions, consumer groups, retention, and replay.

Redis Pub/Sub should not replace Kafka when durable delivery and replay are requirements.

## Performance considerations
Redis is fast because much of the workload is memory-based and many commands are O(1) or O(log N), although complexity depends on the command and data structure.

Production constraints include memory capacity, network bandwidth, command complexity, large values, hot keys, persistence overhead, replication traffic, and connection count.

A single expensive command or very large value can affect latency for many requests. Keep latency-sensitive Redis workloads away from pathological operations.

## Common mistakes
- saying Redis is only a cache
- storing the only copy of critical business data without a durability plan
- using Redis locks without considering stale owners
- using Pub/Sub when durable replay is required
- ignoring hot keys
- assuming replication means strong consistency
- ignoring memory eviction behavior
- putting unrelated critical workloads into one cluster without considering blast radius

## SDE-1/SDE-2 interview points
For any Redis usage, explain:
1. Why Redis is needed.
2. Which data structure is used.
3. Key design.
4. TTL and expiry behavior.
5. Memory growth and eviction.
6. Hot-key behavior.
7. Replication and sharding.
8. Failure behavior.
9. Consistency requirements.
10. Why Redis is preferable to a DB, local memory, Kafka, or another tool.

## Quick revision
```text
Redis
 ├── Cache
 ├── Rate Limiter
 ├── Session Store
 ├── Distributed Lock / Lease
 ├── Counters
 ├── Leaderboards
 ├── Presence
 ├── WebSocket Routing
 ├── Deduplication / Idempotency State
 ├── Pub/Sub
 ├── Streams / Lightweight Queues
 ├── Feature Flags / Hot Config
 └── Geospatial Queries
```

> Remember: Redis is a high-speed data and coordination tool, not merely a cache.