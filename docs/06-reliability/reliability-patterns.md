# Reliability Patterns

## Architecture Diagram

```mermaid
flowchart LR
    C[Client] --> LB[Load Balancer]
    LB --> S[Service]
    S --> CB[Circuit Breaker]
    CB --> TO[Timeout]
    TO --> DEP[Dependency]
    S --> RET[Retry + Backoff]
    S --> RL[Rate Limit / Load Shedding]
    S --> FB[Fallback]
    DEP --> OBS[Metrics / Logs / Traces]
    S --> OBS
```


## Timeout
A timeout answers: how long will I wait? Every network call should have a bounded timeout.

## Retry
A retry answers: should I try again? Retry transient failures, not permanent failures. Use exponential backoff and jitter.

### Retry + idempotency
Never blindly retry state-changing operations. If a payment succeeds but its response is lost, a retry can charge twice. Use an idempotency key or equivalent mechanism.

## Circuit breaker
A circuit breaker moves through CLOSED → OPEN → HALF-OPEN and stops repeatedly calling a failing dependency.

## Bulkhead
Separate resource pools so one dependency cannot consume everything. For example, isolate payment, notification, and reporting workers.

## Graceful degradation
Keep the core feature working while dropping optional features. Example: recommendations fail, but checkout continues.

## Backpressure
Slow or queue upstream work when downstream cannot keep up.

## Load shedding
Reject lower-priority work under overload to protect critical operations.

## Idempotency
An idempotent operation can be repeated without changing the intended business effect. A common pattern is Idempotency-Key → stored operation/result → same key returns the same logical result.

## Failure chain
Dependency slow → requests wait → threads/connections exhaust → retries increase traffic → dependency gets slower → system-wide outage.

Timeouts, bounded retries, backoff, circuit breakers, and bulkheads break this feedback loop.

## Interview point
> Timeout bounds waiting. Retry handles transient errors. Backoff/jitter controls retry pressure. Circuit breaker stops calls to a failing dependency. Bulkhead limits blast radius.

## Quick revision
**Reliability means controlled behavior when components fail, slow down, or become overloaded.**

## How the patterns work together

Reliability patterns are most effective as a chain rather than isolated features.

Timeout bounds waiting. Retry handles transient failure. Exponential backoff and jitter control retry pressure. Circuit breakers stop calls to a dependency that is repeatedly failing. Bulkheads prevent one dependency from consuming every resource. Graceful degradation and load shedding protect the most important functionality.

A timeout without a retry policy can fail transient requests unnecessarily. A retry without a timeout can wait indefinitely. A retry without backoff can create a retry storm.

## Retry classification

Usually retryable failures include temporary network failures, connection resets, transient dependency overload, and selected 5xx responses.

Usually non-retryable failures include invalid requests, authentication failures, authorization failures, and deterministic validation failures.

State-changing operations need idempotency before retries are introduced.

## Circuit breaker states

**Closed:** requests flow normally and failures are counted.

**Open:** calls are rejected quickly because the dependency is considered unhealthy.

**Half-open:** a small number of test requests are allowed. Success closes the circuit; failure opens it again.

The breaker protects the caller from wasting threads, connections, and latency on a dependency that is already failing.

## Bulkhead example

Imagine one service has 100 worker threads. If all 100 can call a slow reporting API, reporting can consume every thread and prevent payment requests from running.

Separate pools for payment, notification, and reporting reduce the blast radius of a failure.

## Interview takeaway

> Reliability is about controlling failure propagation, not pretending failures will never happen.
