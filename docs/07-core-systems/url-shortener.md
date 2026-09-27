# URL Shortener — HLD

## Architecture Diagram

```text
                         ┌──────────┐
                         │  Client  │
                         └────┬─────┘
                              │
                              ▼
                         ┌──────────┐
                         │   DNS    │
                         └────┬─────┘
                              │
                              ▼
                    ┌──────────────────┐
                    │ Load Balancer    │
                    └────────┬─────────┘
                             │
                             ▼
                    ┌──────────────────┐
                    │   API Servers    │
                    └───────┬──────────┘
                            │
                    ┌───────┴────────┐
                    ▼                ▼
              ┌──────────┐     ┌──────────┐
              │  Redis   │     │ Database │
              └────┬─────┘     └────┬─────┘
                   │ HIT             │ MISS
                   │                 │
                   ▼                 ▼
                302 Redirect      Load mapping
                                      │
                                      ▼
                                   Redis

API Servers
     │
     ▼
   Kafka
     │
     ▼
 Analytics Workers
     │
     ▼
 Analytics DB
```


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

## Why the system is read-heavy

URL creation happens much less frequently than redirects, so the redirect path should be extremely cheap.

A Redis hit can return a mapping without touching the database. The database remains the durable source of truth.

## ID generation trade-off

Sequential database IDs are simple but introduce a central dependency.

Random codes remove the sequence dependency but require collision handling.

A distributed numeric ID followed by Base62 encoding gives a compact user-facing identifier. The short code does not need to contain the original URL.

## Analytics should be asynchronous

A redirect should not wait for analytics storage. Publish a click event and process it asynchronously. This keeps analytics latency outside the critical redirect path.

## Hot links

A viral link can make one short code extremely hot. A normal cache can still overload one Redis key.

Local caching, replicated hot values, CDN caching, or request coalescing can reduce that concentration.

## Interview takeaway

> Keep redirect latency on a short, read-optimized path and move analytics and non-critical processing off that path.
