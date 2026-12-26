# API Gateway

[Module index](README.md) · [Handbook](../../README.md)

## Part 1 — Foundations

### Start here: intuition and terminology

- A mobile app should not need to know the private addresses of order, user and catalog services. It can send requests to one gateway that applies API policies and routes traffic.
- **Authentication:** verify who the caller is.
- **Authorization:** decide what that identity may do.
- **JWT:** signed token format.
- **JWKS:** published verification keys.
- **Route:** a rule selecting an upstream service.
- **Quota:** allowed consumption over a period.
- **BFF:** backend for a specific frontend.

### Architecture Diagram

```mermaid
flowchart LR
    C[Client] --> LB[Load Balancer]
    LB --> GW[API Gateway]
    GW --> AUTH[AuthN / AuthZ]
    GW --> RL[Rate Limiter]
    GW --> ROUTE[Routing / Validation]
    ROUTE --> U[User Service]
    ROUTE --> O[Order Service]
    ROUTE --> P[Payment Service]
    U --> DB[(Databases)]
    O --> DB
    P --> PG[Payment Provider]
```

### What is it?

An API Gateway is the centralized entry point for client traffic.

~~~text
Client
  ↓
API Gateway
 ├── Order Service
 ├── User Service
 └── Payment Service
~~~

### Why?

Without a gateway, clients need service locations and may duplicate authentication, rate limiting, and routing logic.

### Core responsibilities

#### Routing

~~~text
/orders/*   → Order Service
/users/*    → User Service
/payments/* → Payment Service
~~~

#### Authentication and authorization

Authentication asks **who are you?**

Authorization asks **are you allowed to do this?**

#### Rate limiting

Protects backend capacity and downstream dependencies.

#### Request validation

Reject malformed requests early.

#### TLS termination

The gateway can terminate TLS according to the security architecture.

#### API versioning

~~~text
/v1/orders
/v2/orders
~~~

#### Observability

Propagate request IDs and tracing context.

### Gateway vs Load Balancer

A load balancer primarily distributes traffic.

A gateway understands application requests and may apply auth, rate limits, routing, transformations, and policy.

They can coexist:

~~~text
Client → LB → Gateway → Services
~~~

### What should not live here?

Avoid domain logic such as calculating order totals or deciding payment state. Otherwise the gateway becomes a God Service.

### Scaling

Keep gateway instances stateless and scale horizontally.

### Common mistakes

- putting business logic in the gateway
- making one gateway a SPOF
- blindly retrying POST/payment requests
- confusing authentication and authorization

### Request lifecycle through a gateway

A typical request passes through several policy stages:

~~~text
Client
 ↓
TLS / connection handling
 ↓
Authentication
 ↓
Rate limit
 ↓
Validation
 ↓
Routing
 ↓
Backend
 ↓
Response / observability
~~~

Not every gateway performs every step, but the sequence shows why it is useful as a centralized edge policy layer.

### Authentication vs authorization

Authentication establishes identity.

For example:

~~~text
JWT → userId=42
~~~

Authorization evaluates permissions:

~~~text
user 42 + DELETE /accounts/7
        ↓
      allowed?
~~~

A valid JWT does not automatically mean the user can perform every operation.

### Foundation recap and interview prompts

#### Interview point

> The gateway is the edge policy and routing boundary; domain logic stays in domain services.

#### Quick revision

**Gateway = routing + edge policy + auth + rate limiting + observability.**

#### Interview takeaway

The gateway should centralize cross-cutting edge concerns while domain services remain responsible for business decisions.

---

## Part 2 — Engineering deep dive

- Continue after you can explain the basic concept and draw the request or data flow.
- The following material covers implementation choices, production failures, and interview follow-ups.

### Advanced topics from the earlier notes

Read these after the core explanations; they build toward the production examples that follow.

#### Retries and timeouts

Gateways can enforce timeouts and sometimes retries.

Never blindly retry state-changing operations. Payments and other mutations require idempotency.

#### Circuit breaker

~~~text
CLOSED → failures → OPEN
OPEN → cooldown → HALF-OPEN
HALF-OPEN → healthy → CLOSED
~~~

The breaker stops repeatedly calling a failing dependency.

#### Gateway vs Service Mesh

Gateway handles mostly **north-south** traffic: outside → system.

Service mesh handles mostly **east-west** traffic: service → service.

#### Retry danger

Suppose the gateway retries a payment request:

~~~text
POST /pay
 ↓
provider charges card
 ↓
response lost
 ↓
gateway retries
 ↓
second charge
~~~

The retry policy must therefore be designed together with idempotency.

#### Gateway scaling

Keep gateway instances stateless so they can be horizontally scaled:

~~~text
LB
 ├── Gateway A
 ├── Gateway B
 └── Gateway C
~~~

Shared rate-limit state, authentication keys, and configuration can live outside individual instances.

#### Gateway vs service mesh

A gateway is mainly the north-south boundary between clients and the platform.

A service mesh mainly manages east-west service traffic, often providing service identity, mTLS, retries, traffic policies, and telemetry.

Do not duplicate business logic across both.

### What, why and where

- The gateway is the external API trust and policy boundary.
- It validates identity, routes to versioned service endpoints and applies limits, request normalization and instrumentation.
- Put endpoint-specific business invariants in owning services; every service still enforces authorization to its data, especially for calls that bypass the gateway.

### Internal working and architecture

- An incoming request is matched to a route by host/method/path; authenticate (JWT issuer, audience, expiry, signature and key rotation), authorize route scope, enforce quotas, validate request shape and body limits, then select the upstream through discovery/load balancing.
- Attach trace context and a bounded remaining deadline; return standardized errors without exposing internals.
- A BFF may aggregate client-specific data, but parallel calls need independent deadlines and explicit partial-response semantics.

```mermaid
flowchart TD
 C[Web or mobile client] --> E[External load balancer]
 E --> G[Gateway replicas]
 G --> A[Auth and route policy]
 A --> R[Quota and validation]
 R --> S{Route}
 S --> O[Order service]
 S --> P[Catalog service]
 S --> U[User service]
 R --> K[(Shared quota store)]
```

### Algorithms, design choices and worked example

**Route matching:** prioritize specific patterns and methods; default deny unknown routes. **JWT verification:** cache JWKS with rotation overlap, validate expected signing algorithm, claims and issuer; do not trust decoded JSON alone. **Rate limit:** token bucket per tenant/route plus global concurrency limit; apply appropriate cost units for expensive endpoints. **Aggregation:** independent catalog and review requests of 80 and 120 ms can run concurrently at approximately max(80,120) plus overhead versus 200 ms serial, but tail latency and dependency failure still matter. **API versioning:** route explicit versions and retire old contracts with a documented migration. Preserve idempotency keys and request IDs, but treat caller-supplied IDs as untrusted data. Use route-level timeout/retry policy; payment POST is not safely retryable merely because a gateway exists.

### Production failures and recovery

| Symptom | Diagnostic sequence and handling |
|---|---|
| Every request fails 401 | Check issuer/audience, clock skew and JWKS rotation; retain valid cached public keys within policy; never disable signature checks as a fix. |
| All tenants throttled | Inspect quota key construction, Redis errors and route configuration; isolate per-tenant budget, bounded local fallback for low-risk endpoints; fail closed for sensitive routes. |
| 503 after config push | Compare route health and discovery endpoints; validate config before rollout, canary and roll back atomically. |
| Fan-out slow/down | Use per-call deadline, concurrency bounds and explicit optional fallback; protect essential checkout operations from recommendation failures. |
| Gateway bottleneck | Measure CPU, connection pools, TLS, response sizes and queue depth per route; scale redundant gateway replicas rather than storing sessions in-process. |
| Cross-tenant data leak | Check authorization and cache key scope; invalidate bad cached data, stop rollout and enforce ownership at services. |

### Interview questions and answers

**Q: Why have both LB and gateway?** A transport/edge LB distributes to gateway replicas; gateway performs API policy. A single product can combine roles.

**Q: Can internal service traffic bypass gateway?** Yes; use service identity, network policy and authorization at internal boundaries.

**Q: Where to implement retries?** Prefer one layer that understands operation safety and remaining deadline; otherwise retry multiplication occurs.

**Q: Is gateway a single point of failure?** A single instance is; use multiple fault domains and tested config rollbacks.

### Related concepts and further reading

[Rate limiting](../04-performance/rate-limiting.md) · [Reverse proxy](reverse-proxy.md) · [Timeouts and retries](../06-reliability/timeouts-retries.md)
