# Reverse proxy

[Module index](README.md) · [Handbook](../../README.md)

## Part 1 — Foundations

### Start here: intuition and terminology

- A browser connects to a public proxy; the proxy forwards its request to a private app server on the browser's behalf and returns the result.
- **Origin/upstream:** the backend the proxy forwards to.
- **TLS termination:** decrypt HTTPS at a trusted endpoint; optionally create another encrypted connection to origin.
- **Forwarded headers:** convey original connection information through trusted intermediaries; they are not independently trustworthy.

### What, why and where

- A reverse proxy is a server-side intermediary representing one or more origin servers to a client.
- The browser addresses the proxy rather than the private application.
- It centralizes TLS, routing, buffering, compression and optional caching; it can load balance but does not have to.
- NGINX in front of multiple Spring Boot replicas is a common example.
- A forward proxy represents clients to external servers; it is a different trust boundary.

---

## Part 2 — Engineering deep dive

### Internal working and architecture

- DNS resolves the public hostname to a reachable proxy endpoint.
- The proxy accepts TCP/TLS, validates hostname and HTTP framing, resolves the configured upstream, optionally reuses a pooled connection, and relays the response.
- The upstream typically sees the proxy's IP; Forwarded or X-Forwarded-For/Proto can carry original context, but trust these only from controlled proxies that strip untrusted incoming headers.
- With streaming or WebSockets, avoid inappropriate response buffering and configure idle timeouts and protocol upgrades.
- TLS can terminate at the edge and be re-established to origin, or pass through at L4; plaintext on an internal network is a conscious security decision.

```mermaid
sequenceDiagram
 participant C as Browser
 participant P as Reverse proxy
 participant A as Private app
 C->>P: HTTPS request host/path
 P->>P: TLS, routing, size validation
 P->>A: HTTP or HTTPS upstream request
 A-->>P: Response
 P-->>C: HTTPS response
```

### Algorithms, design choices and worked example

**Routing:** exact host/path rule before a general default; avoid overlapping routes and test boundary paths. **Connection pooling:** reuse upstream TCP/TLS connections to reduce handshake overhead; size pool to actual app concurrency, not user count. **Buffering:** absorb slow client reads, reducing the time origins hold connections; disable or tune for SSE/streaming. **Cache:** use cache keys that include relevant host/path/query and representation headers, never share personalized responses accidentally. Example: /api/orders forwards to orders upstream, /assets to an object origin; client cannot directly access either private origin. Configure header/body limits and connect/read/send deadlines independently; these are not necessarily full end-to-end deadlines.

### Production failures and recovery

| Failure | Investigation and response |
|---|---|
| 502 Bad Gateway | Connection refused, reset, malformed upstream response or TLS mismatch: inspect upstream status, DNS, connect errors, certificate/SNI, port; roll back route or isolate unhealthy endpoints. |
| 504 Gateway Timeout | Upstream did not produce timely response: compare proxy upstream timings and app traces; fix saturated pools/slow calls, not simply increase all timeouts. A write may already have committed. |
| 413 or large payload failures | Compare client/proxy/application size limits; use authorized direct multipart object upload for large files. |
| WebSocket drops | Check upgrade forwarding and idle timeout at every hop; send heartbeats and reconnect with backoff, restore missed state. |
| Proxy saturation | Check open sockets, file descriptors, CPU/TLS, worker queues; scale horizontally, limit connections and requests, drain on deploy. |
| Spoofed forwarded identity | Strip incoming forwarding headers at trust boundary and rebuild trusted values; never grant admin access based on arbitrary client IP headers. |

### Interview questions and answers

**Q: Reverse proxy vs LB?** A proxy describes direction and mediation; load balancing describes distribution. One component can perform both.

**Q: Reverse proxy vs gateway?** Gateway adds API-oriented policy such as identity, quota, versioning and route-level governance. A simple reverse proxy may only forward requests.

**Q: Why not expose every microservice?** It expands public attack surface and couples clients to deployment topology; private services and a resilient edge simplify control.

**Q: Can you retry 504 indefinitely?** No. The outcome may be unknown; use idempotency for writes and an overall deadline.

### Related concepts and further reading

[Load balancing](load-balancing.md) · [API gateway](api-gateway.md) · [NGINX reverse proxy guide](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/)
