# Redis — Caching, Coordination & High-Speed Data Structures

[Module index](README.md) · [Handbook](../../README.md)

## Part 1 — Foundations

### Start here: intuition and terminology

- Redis is an in-memory data-structure store, not simply another database cache. A shared counter, leaderboard and short-lived session are different use cases.
- **Key/value:** key identifies stored data.
- **TTL:** expiry time.
- **Atomic:** operation has no interleaving at its defined execution boundary.
- **RDB:** snapshot persistence.
- **AOF:** append-only file persistence.
- **slot:** logical Redis Cluster key bucket.
- **PEL:** pending entries list for Streams consumers.

### Architecture Diagram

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

### What is Redis?
- Redis is an in-memory data store designed for very low-latency access to data structures and atomic operations.
- Caching is its most common use case, but it is not its only one.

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

### Redis data structures

#### String
Strings store bytes, text, or numeric values. They are useful for cache entries, counters, tokens, flags, and simple values.

Example: `user:42:name → Shreyas` or `rate:user:42 → 37`.

#### Hash
Hashes store fields inside one Redis key and are useful for object-like state such as a user's small session or profile snapshot.

#### List
- Lists are ordered collections.
- They can support queue-like patterns, although dedicated task systems or Streams may be better for durable workflows.

#### Set
Sets contain unique members and are useful for membership checks, tags, unique users, and deduplication.

#### Sorted Set
- Sorted sets associate members with scores.
- They are a natural fit for leaderboards, rankings, scheduled items, and top-K queries.

#### Streams
- Redis Streams provide an append-oriented structure with IDs and consumer-group capabilities.
- They can support lightweight event/work workloads, but Kafka is often better for large durable event streams, long retention, replay, and partition-based scale.

### Use case 1 — Caching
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

### Use case 2 — Rate limiting
Redis is excellent for distributed rate limiting because it provides shared state, atomic commands, and TTLs.

```text
Client → API Gateway → Redis token bucket → Backend
```

- A Lua script can perform read → calculate → decide → update atomically.
- This is important because two gateway instances must not race while updating the same limit.

- Local counters do not enforce a global limit when requests are spread across many application instances.
- Redis gives those instances shared state.

### Use case 3 — Sessions
Redis can store shared session state so multiple stateless application instances can access it.

Benefits include horizontal application scaling and TTL-based session expiry.

If losing Redis would log everyone out, that failure mode must be acceptable or a durable session strategy must be used.

### Use case 4 — Distributed locks and leases
Redis can coordinate short-lived exclusive work:

```text
Worker A → acquire
Worker B → rejected
Worker A → critical section
Worker A → release
```

- Use an owner identity and expiry/lease.
- For critical correctness, consider fencing tokens because an expired lease does not physically stop a paused process from continuing.

Do not introduce a distributed lock when a database transaction or row lock already protects the invariant.

### Use case 5 — Counters
Atomic increments make Redis useful for high-frequency counters such as views, failed-login attempts, or time-bucketed request counts.

Example: `INCR pageviews:123`.

Important business facts should still be persisted in a durable source of truth when Redis is only being used as a fast counter.

### Use case 6 — Leaderboards
Sorted Sets map naturally to ranking:

```text
Alice → 9800
Bob   → 9200
Eve   → 8700
```

This supports gaming scores, contest rankings, popularity rankings, and top products.

### Use case 7 — Presence
Chat systems often keep ephemeral online state in Redis.

```text
presence:user123
  status = ONLINE
  server = WS17
  TTL = 60s
```

Clients send heartbeats. If heartbeats stop, the TTL expires and the user can be considered offline.

Presence is a good Redis workload because it is temporary state rather than durable message history.

### Use case 8 — WebSocket connection routing
Redis can map users/devices to the WebSocket server holding their connection:

```text
user:A → WS17
user:B → WS42
user:C → WS17
```

When a message arrives for user B, the delivery service can discover that B is connected to WS42.

### Use case 9 — Idempotency and deduplication
Redis can temporarily remember processed request IDs:

`idempotency:payment:abc123 → processed` with a TTL.

A repeated request can be recognized without executing the operation again.

- For financial correctness, Redis should not automatically be the only durable record.
- The authoritative business transaction should remain in the durable transaction store.

### Use case 10 — Pub/Sub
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

### Use case 11 — Lightweight queues and Streams
Redis Lists and Streams can support queue-like workloads. Streams add IDs and consumer groups.

For large durable event streaming with replay and partitioned scale, Kafka is often a better fit.

### Use case 12 — Feature flags and hot configuration
Small, frequently read configuration can be cached in Redis:

```text
feature:new-checkout → true
feature:recommendations → false
```

Keep an authoritative configuration source elsewhere when Redis is only a distribution/performance layer.

### Use case 13 — Geospatial queries
Redis supports geospatial operations for use cases such as nearby drivers, stores, or users.

For complex spatial analytics, compare Redis with specialized geospatial databases/search systems rather than using it automatically.

### Redis vs database
| Requirement | Redis | Relational DB |
|---|---|---|
| very low latency hot state | strong fit | possible but heavier |
| relational transactions | not its primary role | strong fit |
| joins / complex SQL | no | strong |
| TTL / ephemeral state | excellent | possible |
| distributed rate limiting | excellent | possible but often expensive |
| durable source of truth | workload-dependent | common choice |

### Redis vs Kafka
Redis is commonly used for fast mutable state, atomic operations, TTLs, and ephemeral coordination.

Kafka is designed around durable distributed logs, partitions, consumer groups, retention, and replay.

Redis Pub/Sub should not replace Kafka when durable delivery and replay are requirements.

### Common mistakes
- saying Redis is only a cache
- storing the only copy of critical business data without a durability plan
- using Redis locks without considering stale owners
- using Pub/Sub when durable replay is required
- ignoring hot keys
- assuming replication means strong consistency
- ignoring memory eviction behavior
- putting unrelated critical workloads into one cluster without considering blast radius

### Foundation recap and interview prompts

#### SDE-1/SDE-2 interview points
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

#### Quick revision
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

---

## Part 2 — Engineering deep dive

- Continue after you can explain the basic concept and draw the request or data flow.
- The following material covers implementation choices, production failures, and interview follow-ups.

### Advanced topics from the earlier notes

Read these after the core explanations; they build toward the production examples that follow.

#### Persistence
Redis can persist data using RDB snapshots and AOF-style logging.

##### RDB
Periodic snapshots are compact and useful for recovery, but a crash can lose changes since the latest snapshot.

##### AOF
Write operations can be logged for replay. Durability depends on the configured fsync policy and has performance trade-offs.

- A pure cache may tolerate losing all Redis state.
- A coordination or business-state workload may require stronger recovery guarantees.

#### Replication
Redis can replicate data for availability and read scaling.

- Replication does not automatically mean every read observes the latest write.
- Understand the consistency guarantees and lag of the deployment.

#### Redis Cluster and sharding
Redis Cluster distributes keys across hash slots:

```text
Key → hash slot → Redis shard
```

This lets a dataset and workload exceed one node's capacity.

- Cross-key operations become harder when keys are on different shards.
- Related keys can sometimes be deliberately placed together using hash-tagging features supported by the deployment.

#### Hot keys
A hot key can overload one Redis shard even when overall traffic looks reasonable.

Mitigations include local application caching, replicating hot values, request coalescing, splitting the key when semantics allow, and CDN caching for suitable content.

#### Cache stampede
When a hot key expires, thousands of requests can miss simultaneously and overload the database.

Use TTL jitter, request coalescing, short locks, stale-while-revalidate, or cache warming.

#### Redis failure
Always ask what Redis is responsible for.

- If it is only a cache, the DB can potentially serve misses.
- But a full fallback can overload the DB, so use rate limiting, load shedding, local fallback, and controlled recovery.

If Redis stores sessions, presence, rate-limit state, or coordination data, the failure semantics are different and must be designed explicitly.

#### Performance considerations
Redis is fast because much of the workload is memory-based and many commands are O(1) or O(log N), although complexity depends on the command and data structure.

Production constraints include memory capacity, network bandwidth, command complexity, large values, hot keys, persistence overhead, replication traffic, and connection count.

- A single expensive command or very large value can affect latency for many requests.
- Keep latency-sensitive Redis workloads away from pathological operations.

### What, why and where

- Choose Redis for low-latency shared state and server-side atomic data-structure operations, not just GET/SET caching.
- It can handle sessions, counters, quotas, deduplication hints, leaderboards, presence, pub/sub, Streams, job metadata, feature flags, geospatial indexes, Bloom filters/probabilistic membership, approximate distinct counts (HyperLogLog), bitmaps, and supported search/vector/time-series/JSON capabilities depending on distribution/version.
- Durable checkout and financial state require guarantees beyond a default cache deployment.

### Internal working and architecture

- A client sends RESP commands over pooled connections.
- Many core commands execute serially on a shard's command-processing path; network I/O and maintenance may use additional threads/processes.
- Atomic execution does not turn multiple client commands into one transaction.
- MULTI/EXEC queues commands for sequential execution without interleaved client commands; it does not provide general rollback on command errors.
- WATCH provides optimistic check-and-set; Lua scripts execute atomically with respect to other commands, but long scripts block other work on the executing shard.
- Cluster maps keys to 16,384 hash slots; hash tags co-locate related keys when appropriate.
- Sentinel monitors and orchestrates failover for non-cluster deployments; Cluster also redistributes slot ownership.
- Asynchronous replication can lose acknowledged writes on failover.

```mermaid
flowchart LR
 A[App replicas] --> C[Redis client / slot map]
 C --> P1[(Primary slots A)]
 C --> P2[(Primary slots B)]
 P1 --> R1[(Replica A)]
 P2 --> R2[(Replica B)]
 P1 --> D1[(Optional RDB/AOF)]
 P2 --> D2[(Optional RDB/AOF)]
```

### Algorithms, design choices and worked example

**Choose type by operation:** strings + INCR for quotas/counters; hashes for object fields; sorted sets (score ordering) for top-N leaderboards and sliding logs; sets for exact membership; HLL for approximate cardinality; bitmaps for dense boolean IDs; GEO for geographic proximity, Streams for retained messages and group pending entries. Pub/Sub is ephemeral with no replay for disconnected subscribers. Streams use XREADGROUP, XACK after processing, XPENDING/XAUTOCLAIM for abandoned work; trimming and persistence must match retention requirement. Pipelining amortizes RTT but is not atomic; script or transaction for compound operations. Memory: 1M 500-byte values require at least 500 MB payload, plus key/object/allocator, replication buffers and fragmentation. RDB snapshots may lose changes since snapshot; AOF fsync policy trades durability vs latency; background rewrite/fork can increase copy-on-write memory pressure. Separate volatile caches from non-evictable quotas and critical leases; fencing is required for correctness beyond a lease.

### Production failures and recovery

| Failure | Detection + mitigation |
|---|---|
| p99 spikes during large command | SLOWLOG, latency, key size; avoid KEYS/full scans or huge collection operations on production path, bound scripts and use paged SCAN where suitable. |
| Memory near maxmemory | Measure used_memory, evictions, fragmentation, backlog; choose explicit eviction policy, quota/bound keys, reduce large values. |
| Cluster MOVED/ASK | Use cluster-aware client refreshing slot map and migration redirections; avoid indefinite retries. |
| Failover loses lock/counter | Redis async replication is not strict consensus; use DB invariant/consensus and fencing for sensitive state; treat cache misses as rebuildable. |
| Pub/Sub consumer offline | Messages gone; if replay needed publish to durable stream/log and persist cursor. |
| Stream PEL growing | Track pending age, recover abandoned entries with claim, idempotent processing and bounded retention. |

### Interview questions and answers

**Q: Is Redis single-threaded?** Core command execution is typically serialized per shard, not every Redis activity; threads and background tasks vary by version/configuration.

**Q: Does pipeline guarantee atomicity?** No; it batches network sends.

**Q: Sentinel vs Cluster?** Sentinel monitors and fails over primary/replicas without sharding; Cluster distributes slots and manages shard failover.

**Q: Why Redis lock insufficient for money?** Lease expiration, pause, failover and stale owners can permit conflicting actions; enforce invariant at resource using fencing/transaction.

### Related concepts and further reading

[Redis data types](https://redis.io/docs/latest/data-types/) · [Redis persistence](https://redis.io/docs/latest/management/persistence/) · [Distributed locks](../08-infrastructure/distributed-lock.md) · [Caching](caching.md)
