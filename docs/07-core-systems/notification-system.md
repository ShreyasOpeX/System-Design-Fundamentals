# Notification System — HLD

## Architecture Diagram

```mermaid
flowchart LR
    S[Producer Services] --> O[Outbox / Event Publisher]
    O --> K[Kafka]
    K --> N[Notification Service]
    N --> PREF[(Preferences)]
    N --> T[Template Service]
    N --> Q[Channel Queues]
    Q --> E[Email Provider]
    Q --> SMS[SMS Provider]
    Q --> PUSH[Push Provider]
    Q --> DLQ[DLQ / Retry]
```


## Requirements
Support push, email, SMS, in-app notifications, preferences, retries, delivery tracking, provider failures, and deduplication.

## Architecture
Business services → Kafka → Notification Processor → per-channel queues → channel workers → external providers.

## Why asynchronous?
A successful order or payment should not wait for a slow external provider.

## Per-channel queues
Separate queues provide independent scaling, failure isolation, and channel-specific limits. If SMS is down, it should not consume every email worker.

## Retry
Use exponential backoff and jitter. After repeated failures, move to a DLQ.

## Provider failover
A provider router can consider health, rate limits, region, cost, and delivery performance. Circuit breakers stop calls to unhealthy providers.

## Idempotency
A provider may accept a notification while the worker times out. Use notification IDs, idempotent state transitions, and provider idempotency keys where supported.

## State machine
CREATED → QUEUED → PROCESSING → SENT → DELIVERED. Failure path: PROCESSING → FAILED → RETRY → DLQ.

SENT means accepted by the provider. DELIVERED means downstream delivery confirmation.

## Preferences
Durable preferences belong in a DB; hot preferences can be cached in Redis.

## Templates
Store versioned templates by event, channel, language, and version.

## Priority
Use high/medium/low scheduling: security/OTP high, order/payment medium, marketing low. Avoid starving low-priority work.

## Reliable event publication
Use the transactional outbox when business state and notification events must be tied together.

## Interview point
> The notification system is asynchronous, channel-isolated, retryable, idempotent, and independent of the critical business transaction.

## Quick revision
**Kafka buffers → processor decides → channel queues isolate → workers deliver → retries/DLQ handle failures.**

## Why the notification system is asynchronous

Email, SMS, and push providers are external systems. Their latency and availability are outside the application's control.

The business transaction should therefore publish an event and let notification workers handle delivery asynchronously.

## Channel isolation

If SMS is experiencing provider errors, SMS workers may accumulate retries. Separate channel queues prevent those retries from consuming all notification capacity.

This is a direct application of the bulkhead pattern.

## Delivery semantics

A worker can time out after a provider accepted the notification. Retrying may therefore duplicate the message.

Notification delivery normally uses at-least-once processing plus provider idempotency support or internal deduplication where possible.

## SENT vs DELIVERED

SENT means the system or provider accepted the request.

DELIVERED requires a later provider or device acknowledgement.

Those states should not be represented as one boolean.

## Priority

OTP and security alerts should not wait behind millions of promotional emails. Priority scheduling or separate queues can protect high-value traffic.

## Interview takeaway

> Design notifications as an independent asynchronous subsystem with retries, provider isolation, idempotency, priority, and observability.
