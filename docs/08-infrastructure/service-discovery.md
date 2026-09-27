# Service Discovery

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