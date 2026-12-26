# Rate Limiting

[Module index](README.md) · [Handbook](../../README.md)

## Part 1 — Foundations

### Start here: intuition and terminology

- Suppose a user can make 100 requests per minute. A rate limiter rejects excess work before it consumes expensive downstream resources.
- **Rate:** allowed requests per time interval.
- **Burst:** short surge above long-term rate.
- **Quota:** total allowance over a period.
- **Concurrency:** work currently in progress.
- **Token bucket:** tokens accumulate up to capacity and are spent to admit requests.
- **Atomic update:** concurrent callers cannot both spend the same tokens.

### Architecture Diagram

```text
                         Internet
                            │
                            ▼
                    ┌───────────────┐
                    │      DNS      │
                    └───────┬───────┘
                            │
                            ▼
                    ┌───────────────┐
                    │   CDN / WAF   │
                    └───────┬───────┘
                            │
                            ▼
                 ┌──────────────────────┐
                 │ Load Balancer /      │
                 │    API Gateway       │
                 └──────────┬───────────┘
                            │
                            ▼
                    ┌───────────────┐
                    │ Rate Limiter  │
                    └───────┬───────┘
                            │
                       ┌────┴────┐
                       │         │
                    ALLOW      REJECT
                       │         │
                       │         ▼
                       │      HTTP 429
                       │
                       ▼
                  ┌───────────┐
                  │   Redis   │
                  │ Counters  │
                  │ / Tokens  │
                  │ / Timestamps
                  └─────┬─────┘
                        │
                        ▼
                   Decision
                        │
                 ┌──────┴──────┐
                 │             │
               ALLOW         REJECT
                 │             │
                 ▼             ▼
          Backend Services   HTTP 429
           ┌────┼────┐
           ▼    ▼    ▼
        Server Server Server
           1    2    3
             │
             ▼
         Database
```

### What is it?
- Rate limiting controls how many requests an identity can make.
- Identity can be user, IP, API key, tenant, endpoint, or the whole system.

### Why?
Protect availability, fairness, security, cost, and downstream dependencies.

### Fixed Window
Example: 100 requests/minute. Simple, but boundary bursts can occur when one window ends and the next begins.

### Sliding Window Log
Store recent timestamps. Accurate but memory-heavy at high traffic.

### Sliding Window Counter
Approximate a sliding window using neighboring counters. Less memory than a full log.

### Token Bucket
- Maintain capacity = burst limit and refill rate = sustained rate.
- A request consumes a token. This supports controlled bursts while enforcing a long-term rate.

### Leaky Bucket
Requests enter a queue and leave at a controlled rate. Useful for smoothing, but queueing can add latency.

### Rate limiting vs load shedding
- Rate limiting rejects traffic because a policy limit was exceeded.
- Load shedding rejects work because the system is overloaded and needs protection.

### Rate limiting vs backpressure
Backpressure slows upstream producers when downstream cannot keep up. Rate limiting is an explicit policy boundary.

### Common mistakes
Local counters for global limits; non-atomic token updates; ignoring hot keys; retrying 429 aggressively; using one limit for every endpoint.

### Foundation recap and interview prompts

#### Interview point
A distributed token bucket commonly looks like Client → Gateway → Redis atomic token bucket → Backend.

#### Quick revision
**Token Bucket = burst capacity + refill rate.** Distributed state and failure behavior are as important as the algorithm.

---

## Part 2 — Engineering deep dive

- Continue after you can explain the basic concept and draw the request or data flow.
- The following material covers implementation choices, production failures, and interview follow-ups.

### Advanced topics from the earlier notes

Read these after the core explanations; they build toward the production examples that follow.

#### Distributed limiting
- With many service instances, local counters can be bypassed by distributing requests.
- Use shared state such as Redis for global limits.

#### Atomicity
- A token bucket often requires read → calculate → decide → update.
- That sequence must be atomic.
- Redis Lua scripting is one practical approach.

#### Fail-open vs fail-closed
Fail-open allows traffic if the limiter is unavailable: better availability, weaker protection. Fail-closed rejects traffic: stronger protection, but limiter failure can become an outage. Choose per endpoint.

#### Multi-level limits
A system can apply global → tenant → user → endpoint limits. Different operations may need different limits.

#### Token bucket internals

A token bucket has two important parameters:

- **capacity:** maximum tokens, which determines burst size
- **refill rate:** tokens added per unit time, which determines sustained throughput

If capacity is 100 and refill is 10 tokens/sec, a client can consume a burst of up to 100 tokens when the bucket is full, but cannot sustain more than roughly 10 requests/sec indefinitely.

The implementation can store the last refill timestamp and token count and calculate the new state on every request.

#### Distributed atomicity

Without atomicity:

~~~text
A reads 1 token
B reads 1 token
A allows
B allows
A writes 0
B writes 0
~~~

Two requests were allowed even though only one token existed.

A Redis Lua script or equivalent atomic server-side operation can combine the state transition.

#### Failure policy

For login or payment-protection limits, fail-closed may be safer.

For a non-critical recommendation endpoint, fail-open may preserve availability.

The decision should follow business risk, not a universal rule.

### What, why and where

- A rate limiter controls admission over time based on keys such as authenticated tenant, user, endpoint or IP.
- It differs from concurrency limits (simultaneous work), quota (long-period allowance) and overload shedding (protect capacity under observed pressure).
- Apply at multiple boundaries when appropriate; per-user limit does not replace a global dependency budget.

### Internal working and architecture

- Request resolves a trusted key and cost.
- A local or shared algorithm atomically updates state, decides allow/deny and emits retry guidance.
- For exact distributed limits a shared atomic operation is commonly needed; sharded counters offer throughput but approximate totals unless coordinated.
- A gateway should usually return HTTP 429 for client-specific quota exhaustion and 503 for service overload, with appropriate retry advice.

```mermaid
flowchart TD
 C[Request] --> K[Identity + route + cost]
 K --> R[Atomic rate-limit state]
 R --> D{Allowed?}
 D -->|yes| S[Service and concurrency gate]
 D -->|no| E[429 + retry guidance]
 R --> M[Metrics by policy]
```

### Algorithms, design choices and worked example

**Fixed window:** key=floor(now/W), increment atomically, expire; 100 requests at end of one minute + 100 at start of next may permit 200 in a short interval. **Sliding log:** remove timestamps older than W, count then append if below limit; sorted set member must be unique even at same timestamp; memory O(requests in window). **Sliding counter:** current + previous×fraction remaining, approximation. **Token bucket:** tokens=min(capacity,tokens+elapsed×rate); if tokens≥cost subtract cost. Capacity 10, refill 2/s; after burst of 10, a request at 250 ms has only 0.5 token and must wait ~250 ms more. Use consistent time source, atomic timestamp and token update, handle backward clocks. **Leaky bucket:** queue/drain at configured rate (or equivalent meter); bounded queue, reject overflow, not arbitrary unbounded smoothing. In Redis use a Lua script/transaction with proper atomicity on a single shard; TTL long enough that recreation does not reset active limits. Cluster multi-key scripts require co-location or redesign.

### Production failures and recovery

| Failure | Handling |
|---|---|
| INCR succeeds before separate EXPIRE and client crashes | Atomic command/script for counter + expiry; monitor no-TTL keys, avoid memory leak. |
| Redis down | Choose explicit policy per endpoint: bounded local emergency quotas for low-risk, fail closed for paid/security operations where needed. |
| Hot quota key | Isolate heavy tenant, allocate bounded sub-budgets to gateways (accuracy tradeoff), measure shard load. |
| Clock skew | Use authoritative time or monotonic elapsed locally; clamp negative elapsed, test clock regression. |
| 429 retry storm | Retry-After where feasible, exponential jitter and bounded retry budget; client-side throttling. |

### Interview questions and answers

**Q: Which algorithm allows bursts?** Token bucket, bounded by token capacity and refill.

**Q: Why not per-replica 100/s for global 100/s?** N replicas can allow N×100/s; coordinate or explicitly allocate budgets.

**Q: Is IP adequate identity?** Shared NAT and spoofable forwarding headers make it imperfect; prefer authenticated tenant for quotas plus edge IP abuse controls.

**Q: Can rate limiting prevent all overload?** No, request cost varies; pair with concurrency limits and load shedding.

### Related concepts and further reading

[Redis](redis.md) · [Backpressure](../06-reliability/backpressure-load-shedding.md) · [API gateway](../02-traffic/api-gateway.md)
