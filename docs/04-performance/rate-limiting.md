# Rate Limiting

## Architecture Diagram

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


## What is it?
Rate limiting controls how many requests an identity can make. Identity can be user, IP, API key, tenant, endpoint, or the whole system.

## Why?
Protect availability, fairness, security, cost, and downstream dependencies.

## Fixed Window
Example: 100 requests/minute. Simple, but boundary bursts can occur when one window ends and the next begins.

## Sliding Window Log
Store recent timestamps. Accurate but memory-heavy at high traffic.

## Sliding Window Counter
Approximate a sliding window using neighboring counters. Less memory than a full log.

## Token Bucket
Maintain capacity = burst limit and refill rate = sustained rate. A request consumes a token. This supports controlled bursts while enforcing a long-term rate.

## Leaky Bucket
Requests enter a queue and leave at a controlled rate. Useful for smoothing, but queueing can add latency.

## Distributed limiting
With many service instances, local counters can be bypassed by distributing requests. Use shared state such as Redis for global limits.

## Atomicity
A token bucket often requires read → calculate → decide → update. That sequence must be atomic. Redis Lua scripting is one practical approach.

## Fail-open vs fail-closed
Fail-open allows traffic if the limiter is unavailable: better availability, weaker protection. Fail-closed rejects traffic: stronger protection, but limiter failure can become an outage. Choose per endpoint.

## Multi-level limits
A system can apply global → tenant → user → endpoint limits. Different operations may need different limits.

## Rate limiting vs load shedding
Rate limiting rejects traffic because a policy limit was exceeded. Load shedding rejects work because the system is overloaded and needs protection.

## Rate limiting vs backpressure
Backpressure slows upstream producers when downstream cannot keep up. Rate limiting is an explicit policy boundary.

## Common mistakes
Local counters for global limits; non-atomic token updates; ignoring hot keys; retrying 429 aggressively; using one limit for every endpoint.

## Interview point
A distributed token bucket commonly looks like Client → Gateway → Redis atomic token bucket → Backend.

## Quick revision
**Token Bucket = burst capacity + refill rate.** Distributed state and failure behavior are as important as the algorithm.

## Token bucket internals

A token bucket has two important parameters:

- **capacity:** maximum tokens, which determines burst size
- **refill rate:** tokens added per unit time, which determines sustained throughput

If capacity is 100 and refill is 10 tokens/sec, a client can consume a burst of up to 100 tokens when the bucket is full, but cannot sustain more than roughly 10 requests/sec indefinitely.

The implementation can store the last refill timestamp and token count and calculate the new state on every request.

## Distributed atomicity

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

## Failure policy

For login or payment-protection limits, fail-closed may be safer.

For a non-critical recommendation endpoint, fail-open may preserve availability.

The decision should follow business risk, not a universal rule.
