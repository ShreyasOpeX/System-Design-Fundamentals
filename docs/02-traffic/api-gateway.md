# API Gateway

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
