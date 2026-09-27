# API Gateway

## Architecture Diagram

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


## What is it?

An API Gateway is the centralized entry point for client traffic.

~~~text
Client
  ↓
API Gateway
 ├── Order Service
 ├── User Service
 └── Payment Service
~~~

## Why?

Without a gateway, clients need service locations and may duplicate authentication, rate limiting, and routing logic.

## Core responsibilities

### Routing

~~~text
/orders/*   → Order Service
/users/*    → User Service
/payments/* → Payment Service
~~~

### Authentication and authorization

Authentication asks **who are you?**

Authorization asks **are you allowed to do this?**

### Rate limiting

Protects backend capacity and downstream dependencies.

### Request validation

Reject malformed requests early.

### TLS termination

The gateway can terminate TLS according to the security architecture.

### API versioning

~~~text
/v1/orders
/v2/orders
~~~

### Observability

Propagate request IDs and tracing context.

## Retries and timeouts

Gateways can enforce timeouts and sometimes retries.

Never blindly retry state-changing operations. Payments and other mutations require idempotency.

## Circuit breaker

~~~text
CLOSED → failures → OPEN
OPEN → cooldown → HALF-OPEN
HALF-OPEN → healthy → CLOSED
~~~

The breaker stops repeatedly calling a failing dependency.

## Gateway vs Load Balancer

A load balancer primarily distributes traffic.

A gateway understands application requests and may apply auth, rate limits, routing, transformations, and policy.

They can coexist:

~~~text
Client → LB → Gateway → Services
~~~

## Gateway vs Service Mesh

Gateway handles mostly **north-south** traffic: outside → system.

Service mesh handles mostly **east-west** traffic: service → service.

## What should not live here?

Avoid domain logic such as calculating order totals or deciding payment state. Otherwise the gateway becomes a God Service.

## Scaling

Keep gateway instances stateless and scale horizontally.

## Common mistakes

- putting business logic in the gateway
- making one gateway a SPOF
- blindly retrying POST/payment requests
- confusing authentication and authorization

## Interview point

> The gateway is the edge policy and routing boundary; domain logic stays in domain services.

## Quick revision

**Gateway = routing + edge policy + auth + rate limiting + observability.**


## Request lifecycle through a gateway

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

## Authentication vs authorization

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

## Retry danger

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

## Gateway scaling

Keep gateway instances stateless so they can be horizontally scaled:

~~~text
LB
 ├── Gateway A
 ├── Gateway B
 └── Gateway C
~~~

Shared rate-limit state, authentication keys, and configuration can live outside individual instances.

## Gateway vs service mesh

A gateway is mainly the north-south boundary between clients and the platform.

A service mesh mainly manages east-west service traffic, often providing service identity, mTLS, retries, traffic policies, and telemetry.

Do not duplicate business logic across both.

## Interview takeaway

The gateway should centralize cross-cutting edge concerns while domain services remain responsible for business decisions.
