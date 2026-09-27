# Service Discovery

## Architecture Diagram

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


## Problem
Microservice instances are dynamic. Hardcoded IP addresses do not scale.

## Registry
Conceptually: service name → healthy instances. Instances register and renew a lease or health state.

## Client-side discovery
Client → Registry → instance list → client chooses instance.

## Server-side discovery
Client → Load Balancer/Proxy → Registry → Service. The client does not need discovery logic.

## Health
Unhealthy or unready instances should stop receiving traffic.

## Kubernetes
Kubernetes Service/DNS provides common service-discovery behavior while the platform manages changing pod addresses.

## Failure handling
The registry needs availability, health checking, and sensible caching. Stale registrations can route requests to dead instances.

## Common mistakes
Treating discovery as only DNS; ignoring stale registrations; allowing unready instances to remain routable; creating a registry that is itself a single point of failure.

## Quick revision
**Service discovery = logical service name → currently usable instances.**

## Registration lifecycle

A service instance usually registers itself or is registered by the platform, becomes ready, renews its lease or health status, and is removed when unhealthy or terminated.

Conceptually:

Start → Register → Ready → Heartbeat → Deregister.

A stale registry entry is dangerous because clients can route traffic to an instance that no longer exists.

## Client-side vs server-side

Client-side discovery gives the client the instance list and makes the routing decision itself.

Server-side discovery hides that logic behind a load balancer or proxy.

Client-side can offer more application-aware routing but increases client complexity. Server-side centralizes routing but introduces another infrastructure layer.

## Kubernetes example

Kubernetes Services and DNS provide a stable logical name while pods can be replaced underneath. The application therefore does not need to know individual pod IP addresses.
