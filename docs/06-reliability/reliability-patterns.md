# Reliability Patterns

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