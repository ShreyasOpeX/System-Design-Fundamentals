# CDN

[Module index](README.md) · [Handbook](../../README.md)

## Part 1 — Foundations

### Start here: intuition and terminology

- A user in Bengaluru should not need to fetch a public image from a faraway origin on every request. A nearby edge can serve a reusable copy.
- **CDN:** content delivery network.
- **Edge:** distributed cache endpoint.
- **Origin:** authoritative content server.
- **Cache key:** identity of a representation.
- **TTL:** freshness lifetime.
- **purge:** invalidate cache.
- **revalidation:** check whether stale content still matches origin.

### Architecture Diagram

```mermaid
flowchart LR
    U[Users] --> DNS[DNS / Global Routing]
    DNS --> EDGE[CDN Edge]
    EDGE -->|HIT| U
    EDGE -->|MISS| ORIGIN[Origin Load Balancer]
    ORIGIN --> APP[Application / Origin]
    APP --> OBJ[(Object Storage)]
    ORIGIN --> EDGE
```

### What is it?
A Content Delivery Network caches content at geographically distributed edge locations.

User → nearest Edge → cache hit or Origin on miss.

### Why?
Frequently accessed content can be served closer to users, reducing latency and origin bandwidth.

### Good content
Images, CSS/JS, videos, downloads, and public static assets. Some APIs can be cached when semantics are safe.

### Cache hit and miss
Hit = valid content already exists at the edge. Miss = edge fetches from origin and may cache it.

### Invalidation
**Purge:** explicitly remove cached content.

**Versioned URLs:** use names such as app.abc123.js so changed content gets a new cache key.

### CDN + object storage
Client → CDN → Object Storage. CDN distributes; object storage remains the origin.

### CDN vs Redis
CDN = edge/network content cache. Redis = application-side distributed in-memory store.

### CDN request lifecycle

The first request for an object may be a cache miss:

User → Edge → Origin → Edge cache → User.

Later requests can be:

User → Edge cache → User.

The performance improvement comes from reducing both geographic distance and origin traffic.

### Cache-control

The CDN needs to know whether content can be cached and for how long.

Public immutable assets can often have long cache lifetimes when URLs are versioned.

Private user-specific responses need strict cache controls and must not accidentally be shared across users.

### Foundation recap and interview prompts

#### Quick revision
**CDN = move cacheable content closer to users and reduce origin traffic.**

---

## Part 2 — Engineering deep dive

- Continue after you can explain the basic concept and draw the request or data flow.
- The following material covers implementation choices, production failures, and interview follow-ups.

### Advanced topics from the earlier notes

Read these after the core explanations; they build toward the production examples that follow.

#### Private content
- Use signed URLs/cookies and correct cache controls.
- Never accidentally cache one user's private response as publicly reusable content.

#### Cache invalidation

Purging a URL works but can be expensive at very large scale.

Versioned assets avoid many invalidation problems:

app.v1.js → old version

app.v2.js → new version

Clients request a different cache key, so old content can naturally age out.

#### CDN failure

If an edge is unhealthy, traffic can be routed elsewhere or fetched from origin depending on the provider and configuration.

Origin protection still matters because a large cache miss event can create a sudden origin traffic spike.

### What, why and where

- A CDN serves content from geographically distributed edges, reducing origin latency and egress pressure.
- It can accelerate static assets, media segments and appropriately cacheable API responses; personalized or sensitive responses require strict cache controls and usually bypass shared cache.
- A CDN is not a replacement for application authorization or database correctness.

### Internal working and architecture

- DNS/Anycast or provider steering directs clients to an edge.
- Edge computes cache key from configured host/path/query and representation variation, checks freshness and origin policy.
- On miss or stale entry it fetches from origin (possibly through origin shield), stores eligible response, and returns to client.
- Conditional requests use ETag/If-None-Match or Last-Modified, and 304 permits reuse.
- Cache-Control private/no-store, s-maxage and Vary influence shared cache behavior; verify provider configuration.

```mermaid
flowchart LR
 U[User] --> E[Nearest suitable edge]
 E -->|hit| C[(Edge cache)]
 E -->|miss or revalidate| S[Origin shield]
 S --> O[Origin LB or object storage]
 O -->|cacheable response| S
 S --> E
```

### Algorithms, design choices and worked example

**Cache key design:** immutable assets /app.abc123.js with long max-age, versioned paths for releases. Dynamic product API may use short TTL and explicit invalidation, but customer-specific cart never shares generic key. **Request collapsing:** coalesce simultaneous misses for one cache key to avoid burst origin fetch. **Range requests:** video/download clients request byte ranges if origin/CDN support; segmented streaming uses manifests and small media segments with separate caching policies. Example 10,000 requests/s at 90% hit ratio yields ~1,000 origin requests/s; origin shield and stale-if-error where approved protect during regional edge misses. Signed URLs/cookies must be validated according to cache authorization strategy; never cache private content publicly because URL is signed.

### Production failures and recovery

| Failure | Response |
|---|---|
| Origin CPU spike after purge | Examine hit ratio miss reason, use versioned assets, stagger rollout, shield/collapse misses, rate-limit origin. |
| Private content leaked | Disable/evict affected route, investigate cache key/authorization and response directives; enforce ownership before serving. |
| Stale content | Check age, TTL, revalidation, purge propagation; publish new versioned URL where possible. |
| Edge outage | Provider failover/secondary origin/edge route as designed; avoid directing all traffic to unprepared origin. |
| Origin TLS/DNS failure | Check origin SNI, certificate, DNS and health; serve bounded stale only where policy permits. |

### Interview questions and answers

**Q: Cache vs CDN?** CDN distributes edge cache near users; Redis is commonly regional application data cache.

**Q: Why versioned URLs better than purging every release?** Immutable versions avoid propagation races and support rollback.

**Q: Does CDN cache authenticated response safely by default?** Must explicitly reason about key and authorization; private data should not be shared.

**Q: Can CDN reduce write requests?** Generally cacheable reads benefit, writes still go authoritative origin.

### Related concepts and further reading

[Caching](../04-performance/caching.md) · [Object storage](object-storage.md) · [HTTP caching RFC 9111](https://www.rfc-editor.org/rfc/rfc9111)
