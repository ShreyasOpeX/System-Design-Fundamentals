# Caching

## Architecture Diagram

```mermaid
flowchart LR
    C[Client] --> APP[Application]
    APP --> R[(Redis Cache)]
    R -->|HIT| APP
    R -->|MISS| DB[(Database)]
    DB --> R
    APP --> C
    R -. invalidation / TTL .-> R
```


## What is caching?
Caching stores data closer to the code that needs it so repeated requests avoid expensive work or distant storage.

```text
Request
   ↓
Cache
 ├── HIT  → return quickly
 └── MISS → DB / computation → populate cache
```

## Why caching exists
A database may be durable and correct, but repeatedly querying it for the same hot value wastes latency and resources.

Caching can reduce response latency, database QPS, repeated computation, and pressure during bursts.

Caching is a performance optimization, so every cache design must define what happens when the cache is stale, empty, or unavailable.

## Cache hit and miss
A hit means a usable value exists in cache. A miss means the application must obtain the value elsewhere.

Hit ratio = hits / (hits + misses). A high hit ratio does not prove correctness because a cached value can still be stale.

## Cache-aside
The application explicitly manages the cache.

```text
Read
 ↓
Redis
 ├── HIT → return
 └── MISS
       ↓
      DB
       ↓
    populate
       ↓
     Redis
```

Cache-aside is popular because the application controls what is cached. The trade-off is more application logic and possible stale-data bugs.

## Read-through
The application asks the cache layer for data, and the cache layer loads a missing value from the backing store. This simplifies application code but requires a cache layer capable of loading data.

## Write-through
A write goes through the cache and backing store. This can keep the cache populated, but makes cache/database coordination part of the write path.

## Write-back
The application writes to cache first and persistence happens later. It can make writes very fast, but cache loss can lose acknowledged data unless durability is explicitly designed.

## Write-around
Writes go directly to the backing store. Future reads populate the cache. Useful when data is written frequently but not immediately read.

## TTL
TTL limits how long an entry remains cached. TTL bounds staleness but is not a complete invalidation strategy.

If business correctness requires immediate invalidation, explicitly invalidate or update the key.

## Cache invalidation
The difficult question is: when the source of truth changes, how do we make the cached copy stop being wrong?

Strategies include deleting the key after an update, updating the cache, short TTLs, event-driven invalidation, and versioned keys.

Be careful about failures between DB and cache operations because a crash can leave stale data.

## Eviction
LRU removes least recently used data. LFU removes least frequently used data. FIFO removes oldest inserted data. Choose based on access patterns.

## Cache stampede
If a hot key expires, many requests can miss simultaneously and overwhelm the backing DB.

Mitigate with request coalescing, short locks, TTL jitter, stale-while-revalidate, or cache warming.

## Cache penetration
Clients repeatedly request nonexistent data, causing repeated DB misses. Use validation, negative caching, Bloom filters where appropriate, and rate limiting for abusive patterns.

## Cache avalanche
Many keys expire together or an entire cache cluster becomes unavailable. Use randomized TTLs, redundancy, gradual warming, and database protection.

## Hot keys
One key can receive enormous traffic and overload a single Redis shard. Use local cache, hot-key replication, request coalescing, key splitting where semantics allow, or a CDN for suitable content.

## Local vs distributed cache
Local cache is extremely fast but each instance has its own copy and invalidation is harder. Distributed cache is shared but adds a network dependency and can create hot-key/sharding concerns.

## Redis is more than caching
Redis can also provide rate limiting, sessions, distributed locks, counters, leaderboards, presence, WebSocket routing, idempotency state, Pub/Sub, Streams, feature flags, and geospatial operations. See [Redis](redis.md).

## Cache vs CDN
Redis usually accelerates application data access. A CDN caches content at geographically distributed edges.

```text
Redis: Application → Redis → DB
CDN: User → Edge → Origin
```

## Cache vs database
The database owns durable business state when it is the source of truth. A cache should normally be disposable and rebuildable.

## Failure handling
Ask: what happens if Redis disappears right now? If Redis is only a cache, the DB may serve misses, but blindly falling back can overload it.

Use rate limiting, load shedding, local fallback, circuit breakers, and controlled cache recovery where needed.

## Performance considerations
Caching improves read latency but serialization, network calls, large values, and cache misses still cost resources.

Measure hit ratio, P95/P99 latency, memory utilization, evictions, miss rate, and hot-key behavior.

## Common mistakes
- caching everything
- treating TTL as complete consistency control
- forgetting invalidation
- ignoring stampedes
- assuming Redis failure is harmless
- caching sensitive data without considering access control

## Interview checklist
1. What data is cached?
2. Why is it expensive to fetch?
3. What is the source of truth?
4. Which cache pattern is used?
5. What is the TTL?
6. How is invalidation handled?
7. What happens on a miss?
8. What happens if cache dies?
9. What happens for hot keys?
10. How are stampedes prevented?

## Quick revision
**Cache = performance layer. The difficult part is maintaining acceptable correctness and protecting the backing system during misses and failures.**