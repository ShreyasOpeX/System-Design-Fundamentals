# Load Balancing

## Architecture Diagram

```mermaid
flowchart LR
    C[Clients] --> G[Global Traffic Manager]
    G --> LB[Load Balancer]
    LB --> A[Service A]
    LB --> B[Service B]
    LB --> C2[Service C]
    HC[Health Checks] -.-> LB
    A --> D[(Shared Data)]
    B --> D
    C2 --> D
```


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


## How a load balancer works

A load balancer receives the connection or request, determines an eligible backend using its routing algorithm and health state, forwards traffic, and returns the backend response.

It also maintains backend health and removes unhealthy instances from the eligible pool.

~~~text
Client
  ↓
LB
  ├── healthy A ✓
  ├── unhealthy B ✗
  └── healthy C ✓
~~~

The LB therefore acts as both a traffic-distribution component and a failure-isolation boundary.

## Choosing an algorithm

Round Robin assumes requests have roughly similar cost.

Least Connections is more useful when requests remain open for different durations.

Weighted algorithms are useful when instances have different capacity.

Consistent hashing is useful when a stable key should map to a stable backend set. It is not a universal replacement for ordinary load balancing.

## L4 vs L7 trade-off

L4 can be faster and more protocol-agnostic because it does not need to understand HTTP semantics.

L7 can make richer decisions because it can inspect HTTP hostnames, paths, headers, and cookies. The additional processing and application awareness come with complexity.

## Health checks

A process returning HTTP 200 from a health endpoint is not necessarily ready for production traffic. A readiness check should consider dependencies required to serve requests safely.

~~~text
process alive ✓
DB connection pool exhausted ✗
~~~

The instance is alive but not ready.

## Sticky sessions

Sticky sessions can simplify stateful applications, but they reduce routing flexibility. If a server dies, the client's state may disappear unless it was replicated elsewhere.

A more scalable design is usually stateless application instances plus shared durable or ephemeral state.

## Interview takeaway

Always connect the algorithm to workload characteristics. The correct answer is not “Round Robin because it is simple”; it is “Round Robin because instances have similar capacity and request cost is reasonably uniform.”
