# Caching

## What is caching?
Caching stores frequently accessed data closer to the application.

```text
Request
 ↓
Cache
 ├── HIT → return
 └── MISS → DB → populate cache
```

## Why?
Caching reduces latency, repeated computation, and database load.

## Cache hit ratio
hits / (hits + misses). A high hit ratio is useful, but stale data can still be wrong.

## Cache-aside
The application manages cache population: read cache → on miss read DB → populate cache.

## Other patterns
**Read-through:** cache loads missing values itself.
**Write-through:** writes go through cache and backing store.
**Write-back:** write to cache first and persist later; fast but requires a durability strategy.
**Write-around:** writes bypass cache; future reads populate it.

## TTL
TTL bounds how long an entry remains in cache. It is not a complete invalidation strategy.

## Eviction
LRU removes least recently used entries. LFU removes least frequently used entries. FIFO removes the oldest entry.

## Cache stampede
Many requests miss simultaneously after a popular key expires. Mitigate with request coalescing, locks, TTL jitter, or stale-while-revalidate.

## Cache penetration
Requests repeatedly ask for nonexistent data. Use validation and, where appropriate, negative caching.

## Cache avalanche
Many keys expire together or a cache cluster fails. Use jitter, redundancy, warming, and DB protection.

## Hot keys
One key gets huge traffic. Use local cache, hot-key replication, request coalescing, or CDN when appropriate.

## Redis
Redis is commonly used as a low-latency distributed cache and provides String, Hash, Set, Sorted Set, List, and Streams.

DB = source of truth; Redis = performance layer.

## Local vs distributed cache
Local cache is fastest but each instance has its own copy. Distributed cache is shared but adds a network dependency.

## Cache vs CDN
Redis accelerates application/data access. A CDN accelerates network content delivery from edge locations.

## Interview checklist
1. What is cached? 2. What is the source of truth? 3. What happens on a miss? 4. How stale can it be? 5. What happens when cache dies?

## Quick revision
**Cache = performance layer. The hard part is correctness under invalidation and failure.**