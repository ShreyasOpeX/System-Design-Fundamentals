# Load Balancing

[Module index](README.md) · [Handbook](../../README.md)

## Part 1 — Foundations

### Start here: intuition and terminology

- Think of three identical API servers behind one public address. Rather than sending every request to one server, distribute requests among healthy servers.
- **Backend/target:** an application instance that receives work.
- **Health check:** a probe that informs whether a target can receive work.
- **Drain:** stop new assignments while allowing existing requests to finish.
- **L4:** transport-level flow routing, commonly TCP/UDP.
- **L7:** application-aware routing such as HTTP host/path.
- **Affinity:** keeping a client's or key's traffic on a particular target.

### Architecture Diagram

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

### What is it?

A load balancer distributes incoming traffic across multiple backend instances.

~~~text
Clients
   ↓
Load Balancer
 ├── Service A
 ├── Service B
 └── Service C
~~~

### Why?

Without it, one server can become a bottleneck and a single failure point.

Benefits:
- horizontal scaling
- health-based routing
- better utilization
- instance failure isolation
- optional TLS termination

### L4 vs L7

**L4** works with transport information such as IP and TCP/UDP ports.

**L7** understands application protocols such as HTTP and can route using paths, headers, hostnames, and cookies.

~~~text
/api/orders  → Order Service
/api/users   → User Service
~~~

### Algorithms

#### Round Robin

~~~text
S1 → S2 → S3 → S1
~~~

Good when servers and request costs are similar.

#### Weighted Round Robin

Give stronger servers more traffic.

#### Least Connections

Choose the instance with fewer active connections. Useful for uneven request duration.

#### IP Hash

Maps clients using a hash of IP. Can provide affinity, but distribution can be uneven.

#### Consistent Hashing

- Maps servers and keys onto a hash ring.
- Adding/removing a node remaps fewer keys than hash(key) % N.
- Virtual nodes improve balance.

### Health checks

**Liveness:** is the process alive?

**Readiness:** can it safely receive traffic?

An instance can be alive but not ready because its DB pool is exhausted.

### Sticky sessions

- Sticky sessions keep a client attached to one backend.
- They simplify some stateful designs but hurt failover flexibility and can create uneven load.

Prefer stateless services with shared state where practical.

### Common mistakes

- always choosing Round Robin
- ignoring health checks
- using sticky sessions to hide state-management problems
- forgetting LB failure
- confusing reverse proxy and load balancer responsibilities

### How a load balancer works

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

### Health checks

- A process returning HTTP 200 from a health endpoint is not necessarily ready for production traffic.
- A readiness check should consider dependencies required to serve requests safely.

~~~text
process alive ✓
DB connection pool exhausted ✗
~~~

The instance is alive but not ready.

### Sticky sessions

- Sticky sessions can simplify stateful applications, but they reduce routing flexibility.
- If a server dies, the client's state may disappear unless it was replicated elsewhere.

A more scalable design is usually stateless application instances plus shared durable or ephemeral state.

### Foundation recap and interview prompts

#### Interview point

Choose the algorithm from workload characteristics:

- equal servers → Round Robin
- unequal capacity → Weighted Round Robin
- uneven request duration → Least Connections
- stable key-to-instance mapping → Consistent Hashing

#### Quick revision

**LB = distribute traffic + detect unhealthy instances + enable horizontal scale.**

> Liveness says “alive”; readiness says “safe to receive traffic.”

#### Interview takeaway

- Always connect the algorithm to workload characteristics.
- The correct answer is not “Round Robin because it is simple”; it is “Round Robin because instances have similar capacity and request cost is reasonably uniform.”

---

## Part 2 — Engineering deep dive

- Continue after you can explain the basic concept and draw the request or data flow.
- The following material covers implementation choices, production failures, and interview follow-ups.

### Advanced topics from the earlier notes

Read these after the core explanations; they build toward the production examples that follow.

#### Global load balancing

- Traffic can be directed to a healthy region using DNS-based routing, Anycast, or a global traffic manager.
- A regional LB then distributes within the region.

#### Failure handling

The LB itself can be an SPOF. Production systems use redundant instances, multiple zones, or managed LB infrastructure.

#### Choosing an algorithm

Round Robin assumes requests have roughly similar cost.

Least Connections is more useful when requests remain open for different durations.

Weighted algorithms are useful when instances have different capacity.

- Consistent hashing is useful when a stable key should map to a stable backend set.
- It is not a universal replacement for ordinary load balancing.

#### L4 vs L7 trade-off

L4 can be faster and more protocol-agnostic because it does not need to understand HTTP semantics.

- L7 can make richer decisions because it can inspect HTTP hostnames, paths, headers, and cookies.
- The additional processing and application awareness come with complexity.

### What, why and where

- A load balancer chooses among healthy endpoints; it is not a database partitioner or a guarantee of equal CPU utilization.
- Use regional load balancing for horizontally scaled stateless web servers, gateways and TCP services; use global steering above it when geographic latency or regional availability matters.
- A single proxy increases capacity only if the proxy and downstream dependencies can themselves handle the load.

### Internal working and architecture

- At L4, the decision commonly occurs when a transport flow is established using source/destination addresses and ports; subsequent packets must follow the flow.
- At L7, the proxy terminates HTTP (and possibly TLS), parses the request, selects a route, selects an eligible instance, and sends the request via a separate upstream connection.
- Persistent connections and HTTP/2 streams mean connection count is not necessarily request count.
- Active checks test a configured readiness endpoint; passive checks observe real connection errors and response failures.
- Membership changes must drain existing requests rather than simply kill sockets.

```mermaid
flowchart LR
 C[Client] --> D[Regional endpoint]
 D --> L[LB route and health pool]
 H[Active probes and passive errors] -.-> L
 L -->|new requests| A[Healthy A]
 L -->|new requests| B[Healthy B]
 L -.->|drain existing only| E[Draining C]
 A --> DB[(Shared state)]
 B --> DB
```

### Algorithms, design choices and worked example

**Round robin:** keep a cursor and assign the next eligible node, e.g. A B C A B C; use when capacities and costs are similar. **Smooth weighted RR:** add each node's weight to its current score, choose highest, subtract total weight from chosen score; weights 5:3:2 give 50%, 30%, 20% over time, with less burstiness than repeating A five times. **Least requests/connections:** track outstanding requests or connections; choose minimum normalized by capacity. HTTP/2 multiplexing favors request counts over TCP connections. **Power of two choices:** sample two healthy servers randomly, choose lower estimated load; inexpensive compared with scanning every endpoint. **Hash affinity:** hash a session or tenant key; modulo N remaps many keys when N changes, while consistent hashing with virtual nodes limits movement (approximately 1/(N+1) for balanced addition). Rendezvous hashing chooses the highest hash(key,node), also minimizing remaps. A 3-node pool at 600 requests/s each needs headroom: at 1,400 peak, after losing one node capacity is 1,200, so N-1 is unsafe. Add capacity or shed load before failover.

### Production failures and recovery

| Symptom | Mechanism | Diagnosis and mitigation |
|---|---|---|
| 502/503 spike after rollout | No ready targets; eager health check or misconfigured port | Compare target health reason and deployment events; stop rollout, restore ready pool, require startup/readiness gates. |
| p99 rises despite balanced request counts | Expensive routes or long-lived sockets skew work | Inspect per-target in-flight requests, CPU, queue depth and route latency; use least outstanding requests/weights and separate costly routes. |
| Failover melts surviving zone | Insufficient N-1 capacity | Estimate traffic per surviving node, shed optional requests, raise capacity and restore gradually. |
| Reset during deploy | Target removed before in-flight work finishes | Remove from new routing, wait for drain timeout and application shutdown grace; handle long-lived sockets explicitly. |
| All targets fail readiness during shared DB outage | Probe amplifies common dependency failure | Use cheap local readiness with considered dependency checks, avoid probing DB on every request, apply circuit breakers and deliberate failover policy. |
| LB itself unreachable | Edge or zone SPOF | Redundant managed/multi-zone endpoints, tested failover and configuration rollback; DNS TTL is not instant failover. |

### Interview questions and answers

**Q: L4 or L7 for HTTP/gRPC?** L7 if protocol-aware routing, observability and application policies are required; L4 when transport transparency is desired. Ensure HTTP/2 support for gRPC if terminating it.

**Q: Why not always least connections?** Idle keep-alive sessions can look busy while one multiplexed connection carries many requests; measure the actual constrained resource.

**Q: Does sticky routing guarantee state survives?** No, failure can remap clients; put durable state outside the application or explicitly replicate it.

**Q: How do you safely deploy?** Ready new endpoints before routing, gradually increase traffic, drain old ones, and compare error/latency canary metrics.

### Related concepts and further reading

[Reverse proxy](reverse-proxy.md) · [API gateway](api-gateway.md) · [Service discovery](../08-infrastructure/service-discovery.md) · [NGINX load-balancing guide](https://nginx.org/en/docs/http/load_balancing.html)
