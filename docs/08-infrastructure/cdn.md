# CDN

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