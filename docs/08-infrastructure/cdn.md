# CDN

## Architecture Diagram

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


## What is it?
A Content Delivery Network caches content at geographically distributed edge locations.

User → nearest Edge → cache hit or Origin on miss.

## Why?
Frequently accessed content can be served closer to users, reducing latency and origin bandwidth.

## Good content
Images, CSS/JS, videos, downloads, and public static assets. Some APIs can be cached when semantics are safe.

## Cache hit and miss
Hit = valid content already exists at the edge. Miss = edge fetches from origin and may cache it.

## Invalidation
**Purge:** explicitly remove cached content.

**Versioned URLs:** use names such as app.abc123.js so changed content gets a new cache key.

## CDN + object storage
Client → CDN → Object Storage. CDN distributes; object storage remains the origin.

## Private content
Use signed URLs/cookies and correct cache controls. Never accidentally cache one user's private response as publicly reusable content.

## CDN vs Redis
CDN = edge/network content cache. Redis = application-side distributed in-memory store.

## Quick revision
**CDN = move cacheable content closer to users and reduce origin traffic.**

## CDN request lifecycle

The first request for an object may be a cache miss:

User → Edge → Origin → Edge cache → User.

Later requests can be:

User → Edge cache → User.

The performance improvement comes from reducing both geographic distance and origin traffic.

## Cache-control

The CDN needs to know whether content can be cached and for how long.

Public immutable assets can often have long cache lifetimes when URLs are versioned.

Private user-specific responses need strict cache controls and must not accidentally be shared across users.

## Cache invalidation

Purging a URL works but can be expensive at very large scale.

Versioned assets avoid many invalidation problems:

app.v1.js → old version

app.v2.js → new version

Clients request a different cache key, so old content can naturally age out.

## CDN failure

If an edge is unhealthy, traffic can be routed elsewhere or fetched from origin depending on the provider and configuration.

Origin protection still matters because a large cache miss event can create a sudden origin traffic spike.
