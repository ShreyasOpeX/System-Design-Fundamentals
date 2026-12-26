# URL Shortener — HLD

[Module index](README.md) · [Handbook](../../README.md)

## Start here — problem, contracts, data and scale

### 1. Understand the problem

- Input: a long URL such as `https://example.com/products/101`.
- Output: a stable short URL such as `https://sho.rt/aB92x`. A visit resolves the short code and redirects the browser.
- The essential actions are create, redirect, expire/revoke, and optionally record analytics. Creation writes data; redirection predominantly reads data.
- Non-functional goals (illustrative): fast redirects, durable mappings, alias uniqueness, controlled abuse, and analytics outside the critical path.

### 2. API contracts (illustrative)

| Method and path | Request | Successful response | Important errors |
|---|---|---|---|
| POST /urls | JSON: longUrl, optional customAlias and expiresAt; Idempotency-Key header | 201 Created with code, shortUrl and expiresAt; retry returns same logical creation | 400 invalid URL, 409 alias/key conflict, 429 quota |
| GET /{code} | Short code in path; host identifies domain | 302 Found with Location header for mutable links | 404 unknown code, 410 expired/revoked if disclosed |
| DELETE /urls/{code} | Authenticated owner | 204 No Content after authorized revocation | 403 unauthorized, 404 not found |
| GET /urls/{code}/stats | Authorized owner, optional time range | 200 aggregate clicks (may lag) | 403, 404 |

Example create request and result:

```json
{"longUrl":"https://example.com/products/101","expiresAt":"2027-01-31T00:00:00Z"}
```

```json
{"code":"aB92x","shortUrl":"https://sho.rt/aB92x","expiresAt":"2027-01-31T00:00:00Z"}
```

### 3. Data model and access patterns (illustrative)

```sql
CREATE TABLE url_mapping (
  domain       VARCHAR(255) NOT NULL,
  short_code   VARCHAR(32)  NOT NULL,
  long_url     TEXT         NOT NULL,
  owner_id     BIGINT,
  created_at   TIMESTAMPTZ  NOT NULL DEFAULT now(),
  expires_at   TIMESTAMPTZ,
  revoked_at   TIMESTAMPTZ,
  PRIMARY KEY (domain, short_code)
);
CREATE INDEX url_owner_idx ON url_mapping(owner_id, created_at);
```

- The primary key supports redirect lookups and rejects alias collisions atomically. With a single shared domain the short code alone can be unique.
- Redis key: `url:{domain}:{code}`; value: destination and validity/version metadata. TTL is capped by link expiration; cache is not the authority.
- A separate idempotency table can uniquely constrain (owner or client scope, operation key) and store the request fingerprint and mapping.
- Click events contain stable event ID, domain/code, timestamp and privacy-safe dimensions. Analytics stores aggregated counts independently.

### 4. Storage and throughput estimate

Use the original chapter's illustrative 100M daily active users, 2 creates/user/day and 20 redirects/user/day.

| Quantity | Calculation | Result |
|---|---|---:|
| Writes/day | 100M × 2 | 200M |
| Reads/day | 100M × 20 | 2B |
| Average writes/s | 200M / 86,400 | ~2,315 |
| Average redirects/s | 2B / 86,400 | ~23,148 |
| Peak redirects/s | Average × 5 | ~115,741 |
| Raw mapping storage/day | 200M × assumed 500 bytes/row | ~100 GB |
| Raw mapping storage for 365 days | 100 GB × 365 | ~36.5 TB |
| With three total copies | 36.5 TB × 3 | ~109.5 TB |

- Storage assumes every new mapping is retained for a year, decimal units and 500 logical bytes per row.
- Indexes, row overhead, backups, compression and analytics storage are additional.
- At a 95% redirect cache hit rate, ~5,787 peak redirects/s reach the database before extra refreshes.
- Actual use may be far smaller; estimate with product-specific data before choosing replicas/shards.

- **Key lesson:** a high read-to-write ratio motivates a read-optimized cache path; it does not automatically justify sharding. See [database optimization](../03-databases/database-fundamentals.md).

---

## Original design and detailed working

The earlier architecture and design notes follow. Read the core flow before moving to the production engineering appendix.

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
- Create short URL, redirect, high read throughput, durable mapping.
- Optional: expiration, custom aliases, analytics, authentication.

## Capacity example

This is the same large-workload scenario expanded in the opening sizing table. Keep it as a quick-interview calculation.
- Assume 100M DAU. At 2 creations/user/day: 200M URLs/day ≈ 2.3K writes/sec average ≈ 11.6K at 5× peak.
- At 20 redirects/user/day: 2B redirects/day ≈ 23K reads/sec average ≈ 116K at 5× peak.

## Architecture
Client → LB → Gateway → stateless URL service → Redis + DB. Redirect events flow to Kafka → analytics workers.

## Short-code generation
- Generate a unique numeric ID and Base62 encode it.
- Options include DB sequence, random code plus collision check, hash plus collision handling, or a Snowflake-style distributed ID.

## Create flow
POST /urls → validate → generate ID → Base62 → DB → Redis → return short URL.

Enforce a unique constraint on short_code.

## Redirect flow
GET /aB92x → Redis. On hit, redirect. On miss, read DB, populate Redis, redirect. This is cache-aside.

## Hot URL
- A viral link can become a hot cache key.
- Mitigate with local cache, hot-key replication, request coalescing, or CDN where appropriate.

## Analytics
Do not update click counters synchronously on every redirect. Publish an event to Kafka and process it asynchronously.

## Expiration
Store expiration in the DB and mirror it as a cache TTL where useful.

## Idempotency
Client retries after a timeout can create duplicate logical operations. An idempotency key can make creation safe.

## Sharding
If the URL dataset outgrows one DB, shard using a key aligned with lookup, commonly a hash of short_code.

## Failures
- Redis down → DB fallback with stampede protection.
- DB down → cached hot URLs may still work; writes and cache misses are affected.
- Kafka down → redirects can continue if analytics is non-critical.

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

- A distributed numeric ID followed by Base62 encoding gives a compact user-facing identifier.
- The short code does not need to contain the original URL.

## Analytics should be asynchronous

- A redirect should not wait for analytics storage.
- Publish a click event and process it asynchronously.
- This keeps analytics latency outside the critical redirect path.

## Hot links

A viral link can make one short code extremely hot. A normal cache can still overload one Redis key.

Local caching, replicated hot values, CDN caching, or request coalescing can reduce that concentration.

## Interview takeaway

> Keep redirect latency on a short, read-optimized path and move analytics and non-critical processing off that path.

---

## Part 2 — Advanced production engineering appendix: Production reasoning: redirect and creation

### What, why and where

- URL shortener is read-heavy: create durable mapping once, resolve short code on redirects, emit analytics independently.
- A redirect must not depend on analytics availability.
- Define custom domain, alias uniqueness, expiry, abuse prevention and redirect semantics; use 302/307 for mutable or analytics-sensitive cases, permanent 301/308 only when durable client caching is intended.

### Internal working and architecture

- Create validates URL scheme/size and abuse policy, generates unique code or claims requested alias with DB constraint, stores owner/expiry and returns link.
- Redirect checks cache then authoritative mapping; validate expiry and policy, respond Location header.
- Publish analytics asynchronously without blocking redirect, using best-effort or durable intent depending business requirement.

```mermaid
sequenceDiagram
 participant U as Browser
 participant S as Shortener
 participant C as Redis
 participant D as Mapping DB
 participant Q as Analytics events
 U->>S: GET short code
 S->>C: Lookup
 alt Miss
 S->>D: Resolve unexpired code
 D-->>S: Mapping
 S->>C: Populate TTL bounded by expiry
 end
 S-->>U: Redirect with Location
 S-->>Q: Asynchronous click event
```

### Algorithms, design choices and worked example

> The 100M redirects/day sizing example below is a separate smaller workload from the 2B redirects/day introductory estimate.

- Base62 7 characters has 62^7≈3.52 trillion possibilities.
- Random allocation collision probability increases with occupied fraction; enforce UNIQUE(code) and bounded regenerate.
- Sequential unique ID + Base62 avoids random collisions but predictable aliases; public random codes are not authorization.
- Cache by host+code if custom domains; never cache mapping longer than expiry.
- Estimate 100M redirects/day ≈1,157 avg QPS, 5× peak≈5,787; 95% cache hit gives ~289 origin reads/s peak.
- Hot celebrity link can still overload single cache shard: local caching with bounded TTL, CDN for immutable/public redirect logic, protect DB misses.
- Analytics batch counts by event id/time window and define duplicates tolerance.

### Production failures and recovery

| Failure | Response |
|---|---|
| Alias collision | DB unique constraint; custom alias return conflict, random retry. |
| Redis outage | Cap DB fallback, negative cache short TTL, load shed noncritical requests. |
| Link revoked but cached | Explicit invalidate all tiers, short TTL, authoritative checks for sensitive redirects. |
| Analytics unavailable | Do not block redirect; bounded event buffer/outbox according to loss tolerance, alert dropped analytics. |
| Spam/malicious destination | Policy validation/abuse reporting, block and purge revoked aliases; do not fetch arbitrary URL from internal network without SSRF protections. |

### Interview questions and answers

**Q: Why Base62?** Compact URL-safe encoding; not hashing/encryption by itself.

**Q: 301 vs 302?** Permanent may be cached by clients bypassing service; temporary allows mutable routing and analytics.

**Q: How handle hot URL?** Cache nearer clients, single-flight misses, local replicas and origin protection.

### Related concepts and further reading

[Distributed IDs](../08-infrastructure/distributed-id-generator.md) · [Caching](../04-performance/caching.md) · [Consistent hashing](../03-databases/consistent-hashing.md)
