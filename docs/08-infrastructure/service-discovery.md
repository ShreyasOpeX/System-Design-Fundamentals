# Service Discovery

[Module index](README.md) · [Handbook](../../README.md)

## Part 1 — Foundations

### Start here: intuition and terminology

- When a new service replica starts, callers need a reliable way to locate it without hardcoding changing IP addresses.
- **Registry:** maps service names to endpoints.
- **Endpoint:** network address/port.
- **Client-side discovery:** caller selects endpoint.
- **server-side discovery:** proxy or LB selects.
- **Readiness:** safe to receive traffic.
- **liveness:** should process be restarted? **Lease/TTL:** how long membership remains valid without renewal.

### Architecture Diagram

```mermaid
flowchart LR
    S1[Service A] --> REG[Service Registry]
    S2[Service B] --> REG
    S3[Service C] --> REG
    REG --> H[Health Checks]
    C[Caller] --> DISC[Discovery / Resolver]
    DISC --> REG
    DISC --> S1
    DISC --> S2
    DISC --> S3
```

### Problem
Microservice instances are dynamic. Hardcoded IP addresses do not scale.

### Registry
Conceptually: service name → healthy instances. Instances register and renew a lease or health state.

### Client-side discovery
Client → Registry → instance list → client chooses instance.

### Server-side discovery
Client → Load Balancer/Proxy → Registry → Service. The client does not need discovery logic.

### Health
Unhealthy or unready instances should stop receiving traffic.

### Kubernetes
Kubernetes Service/DNS provides common service-discovery behavior while the platform manages changing pod addresses.

### Common mistakes
Treating discovery as only DNS; ignoring stale registrations; allowing unready instances to remain routable; creating a registry that is itself a single point of failure.

### Client-side vs server-side

Client-side discovery gives the client the instance list and makes the routing decision itself.

Server-side discovery hides that logic behind a load balancer or proxy.

- Client-side can offer more application-aware routing but increases client complexity.
- Server-side centralizes routing but introduces another infrastructure layer.

### Foundation recap and interview prompts

#### Quick revision
**Service discovery = logical service name → currently usable instances.**

---

## Part 2 — Engineering deep dive

- Continue after you can explain the basic concept and draw the request or data flow.
- The following material covers implementation choices, production failures, and interview follow-ups.

### Advanced topics from the earlier notes

Read these after the core explanations; they build toward the production examples that follow.

#### Failure handling
- The registry needs availability, health checking, and sensible caching.
- Stale registrations can route requests to dead instances.

#### Registration lifecycle

A service instance usually registers itself or is registered by the platform, becomes ready, renews its lease or health status, and is removed when unhealthy or terminated.

Conceptually:

Start → Register → Ready → Heartbeat → Deregister.

A stale registry entry is dangerous because clients can route traffic to an instance that no longer exists.

#### Kubernetes example

- Kubernetes Services and DNS provide a stable logical name while pods can be replaced underneath.
- The application therefore does not need to know individual pod IP addresses.

### What, why and where

- Service discovery maps logical service names to changing healthy endpoints.
- Dynamic replica placement makes static IP lists brittle.
- Client-side discovery selects endpoints itself; server-side uses LB/proxy; DNS and Kubernetes Services abstract endpoint lookup.
- Discovery does not replace health checks, authorization or load balancing.

### Internal working and architecture

- Service registration includes address, port, metadata and lease/health; registry persists membership and exposes watch/lookup.
- Client caches endpoint list and refreshes on changes/failures; load balancer chooses eligible endpoint.
- In Kubernetes, a Service gives stable network identity; EndpointSlices track relevant endpoints; dataplane routes Service traffic, while headless Service returns endpoint addresses through DNS.
- Readiness controls traffic eligibility; liveness controls restart decisions, and startup probes gate initialization.

```mermaid
flowchart LR
 A[Service replica A] --> R[Registry / EndpointSlice controller]
 B[Service replica B] --> R
 R --> L[Client resolver or proxy]
 C[Calling service] --> L
 L --> A
 L --> B
 H[Readiness / endpoint health] -.-> R
```

### Algorithms, design choices and worked example

**Discovery cache:** TTL and watch fallback; avoid refreshing registry synchronously for every request. **Routing:** pick healthy endpoint via round robin/least requests; locality weighting reduces cross-zone latency but preserve failover capacity. **Drain:** withdraw readiness, stop new traffic, honor termination grace and active requests. Kubernetes dataplane behavior varies (kube-proxy or alternatives); do not assume DNS returns all pods for ordinary ClusterIP. Register and route across namespaces with correct DNS name, network policy and service identity.

### Production failures and recovery

| Failure | Handling |
|---|---|
| Stale endpoint | Observe connection refused/timeouts; refresh endpoint state, passive ejection and limited retry on safe operations. |
| Registry fails | Use bounded last-known-good cache, alert; protect against routing indefinitely to dead endpoints. |
| No ready endpoints after deploy | Inspect readiness/probe reason, target port/selectors; roll back rollout. |
| Liveness includes failing shared dependency | Restart storm; separate local liveness from readiness/dependency policy and use breaker. |
| Cross-zone skew | Observe locality and target capacity, test failover and adjust traffic weights. |

### Interview questions and answers

**Q: Does DNS discovery guarantee health?** DNS data may be cached; health and endpoint readiness are separate.

**Q: Client-side vs server-side?** Client chooses endpoint vs proxy chooses; latter centralizes policy, former may reduce hop but spreads logic.

**Q: Why readiness different from liveness?** Readiness asks safe to route, liveness asks whether restart is needed.

### Related concepts and further reading

[Load balancing](../02-traffic/load-balancing.md) · [Kubernetes Services](https://kubernetes.io/docs/concepts/services-networking/service/) · [DNS/TLS/HTTP](../02-traffic/dns-tls-http.md)
