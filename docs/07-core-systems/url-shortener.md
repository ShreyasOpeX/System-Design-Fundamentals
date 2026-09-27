# URL Shortener — HLD

## Requirements
Create short URL, redirect, high read throughput, durable mapping. Optional: expiration, custom aliases, analytics, authentication.

## Capacity example
Assume 100M DAU. At 2 creations/user/day: 200M URLs/day ≈ 2.3K writes/sec average ≈ 11.6K at 5× peak. At 20 redirects/user/day: 2B redirects/day ≈ 23K reads/sec average ≈ 116K at 5× peak.

## Architecture
Client → LB → Gateway → stateless URL service → Redis + DB. Redirect events flow to Kafka → analytics workers.

## Short-code generation
Generate a unique numeric ID and Base62 encode it. Options include DB sequence, random code plus collision check, hash plus collision handling, or a Snowflake-style distributed ID.

## Create flow
POST /urls → validate → generate ID → Base62 → DB → Redis → return short URL.

Enforce a unique constraint on short_code.

## Redirect flow
GET /aB92x → Redis. On hit, redirect. On miss, read DB, populate Redis, redirect. This is cache-aside.

## Hot URL
A viral link can become a hot cache key. Mitigate with local cache, hot-key replication, request coalescing, or CDN where appropriate.

## Analytics
Do not update click counters synchronously on every redirect. Publish an event to Kafka and process it asynchronously.

## Expiration
Store expiration in the DB and mirror it as a cache TTL where useful.

## Idempotency
Client retries after a timeout can create duplicate logical operations. An idempotency key can make creation safe.

## Sharding
If the URL dataset outgrows one DB, shard using a key aligned with lookup, commonly a hash of short_code.

## Failures
Redis down → DB fallback with stampede protection. DB down → cached hot URLs may still work; writes and cache misses are affected. Kafka down → redirects can continue if analytics is non-critical.

## Interview point
Distributed ID → Base62 → DB source of truth → Redis read cache → Kafka async analytics.

## Quick revision
**DB = durable mapping. Redis = fast mapping. Kafka = asynchronous analytics.**