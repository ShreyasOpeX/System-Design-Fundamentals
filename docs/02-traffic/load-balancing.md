# Load Balancing

## What is it?

A load balancer distributes incoming traffic across multiple backend instances.

~~~text
Clients
   ↓
Load Balancer
 ├── Service A
 ├── Service B
 └── Service C
~~~

## Why?

Without it, one server can become a bottleneck and a single failure point.

Benefits:
- horizontal scaling
- health-based routing
- better utilization
- instance failure isolation
- optional TLS termination

## L4 vs L7

**L4** works with transport information such as IP and TCP/UDP ports.

**L7** understands application protocols such as HTTP and can route using paths, headers, hostnames, and cookies.

~~~text
/api/orders  → Order Service
/api/users   → User Service
~~~

## Algorithms

### Round Robin

~~~text
S1 → S2 → S3 → S1
~~~

Good when servers and request costs are similar.

### Weighted Round Robin

Give stronger servers more traffic.

### Least Connections

Choose the instance with fewer active connections. Useful for uneven request duration.

### IP Hash

Maps clients using a hash of IP. Can provide affinity, but distribution can be uneven.

### Consistent Hashing

Maps servers and keys onto a hash ring. Adding/removing a node remaps fewer keys than hash(key) % N. Virtual nodes improve balance.

## Health checks

**Liveness:** is the process alive?

**Readiness:** can it safely receive traffic?

An instance can be alive but not ready because its DB pool is exhausted.

## Sticky sessions

Sticky sessions keep a client attached to one backend. They simplify some stateful designs but hurt failover flexibility and can create uneven load.

Prefer stateless services with shared state where practical.

## Global load balancing

Traffic can be directed to a healthy region using DNS-based routing, Anycast, or a global traffic manager. A regional LB then distributes within the region.

## Failure handling

The LB itself can be an SPOF. Production systems use redundant instances, multiple zones, or managed LB infrastructure.

## Common mistakes

- always choosing Round Robin
- ignoring health checks
- using sticky sessions to hide state-management problems
- forgetting LB failure
- confusing reverse proxy and load balancer responsibilities

## Interview point

Choose the algorithm from workload characteristics:

- equal servers → Round Robin
- unequal capacity → Weighted Round Robin
- uneven request duration → Least Connections
- stable key-to-instance mapping → Consistent Hashing

## Quick revision

**LB = distribute traffic + detect unhealthy instances + enable horizontal scale.**

> Liveness says “alive”; readiness says “safe to receive traffic.”
