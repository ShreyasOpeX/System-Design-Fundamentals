# Notification System — HLD

[Module index](README.md) · [Handbook](../../README.md)

## Start here — problem, contracts, data and scale

### 1. Requirements and boundaries

- Accept a notification intent for one recipient and channel; support preferences, templates, priority, retries and status.
- Separate accepted, provider accepted, delivered (when confirmed), failed, suppressed and expired.
- Email/SMS/push delivery is asynchronous; the originating transaction is authoritative for its own success. Delivery has a freshness deadline.

### 2. API and event contracts (illustrative)

| Interface | Input | Result |
|---|---|---|
| POST /notifications | recipient, channel, template, parameters, dedupe/idempotency key | 202 Accepted with notificationId and state |
| GET /notifications/{id} | authorized sender or recipient | notification state and timestamps |
| POST /webhooks/provider | signed provider status event with external reference | 2xx after verified durable acceptance |
| OrderConfirmed event | eventId, orderId, recipient reference, template inputs | durable notification intent; ACK after commit |

### 3. Logical data model

- Notification(notification_id PK, event_id, recipient_id, channel, template_version, state, created_at, expires_at); unique logical event-recipient-channel-type key.
- DeliveryAttempt(attempt_id PK, notification_id FK, attempt_number, provider_reference, status, next_retry_at).
- Preferences(recipient_id, channel, type, opted_in); unique recipient/channel/type.
- Outbox(event_id PK, payload, state, created_at); per-channel queues hold work, DB owns notification lifecycle.

### 4. Capacity example

- 10M notifications/day / 86,400 ≈ 116/s average; 5× peak ≈ 579/s.
- At 800 bytes of logical metadata each, ~8 GB/day or ~240 GB for 30 days before attempts, indexes and replicas.
- Provider quota 500/s is below the illustrative peak: prioritize time-sensitive messages, buffer only within deadlines, or increase provider capacity. Queue depth alone is not a delivery guarantee.

---

## Original design and detailed working

The earlier architecture and design notes follow. Read the core flow before moving to the production engineering appendix.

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
- Separate queues provide independent scaling, failure isolation, and channel-specific limits.
- If SMS is down, it should not consume every email worker.

## Retry
Use exponential backoff and jitter. After repeated failures, move to a DLQ.

## Provider failover
- A provider router can consider health, rate limits, region, cost, and delivery performance.
- Circuit breakers stop calls to unhealthy providers.

## Idempotency
- A provider may accept a notification while the worker times out.
- Use notification IDs, idempotent state transitions, and provider idempotency keys where supported.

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

- If SMS is experiencing provider errors, SMS workers may accumulate retries.
- Separate channel queues prevent those retries from consuming all notification capacity.

This is a direct application of the bulkhead pattern.

## Delivery semantics

A worker can time out after a provider accepted the notification. Retrying may therefore duplicate the message.

Notification delivery normally uses at-least-once processing plus provider idempotency support or internal deduplication where possible.

## SENT vs DELIVERED

SENT means the system or provider accepted the request.

DELIVERED requires a later provider or device acknowledgement.

Those states should not be represented as one boolean.

## Priority

- OTP and security alerts should not wait behind millions of promotional emails.
- Priority scheduling or separate queues can protect high-value traffic.

## Interview takeaway

> Design notifications as an independent asynchronous subsystem with retries, provider isolation, idempotency, priority, and observability.

---

## Part 2 — Advanced production engineering appendix: Channel routing, delivery guarantees and recovery

### What, why and where

- Notification service accepts durable intent for email/SMS/push/in-app without coupling originating business operation to provider latency.
- Distinguish accepted, enqueued, provider accepted (SENT), delivered when confirmed, failed and suppressed.
- A success from provider API is not proof of end-user receipt.
- Preferences, opt-outs, priority and privacy must be enforced at send time.

### Internal working and architecture

- Origin uses outbox for domain event; notification service deduplicates event and resolves recipients/preferences/template versions.
- Creates notification records and channel-specific jobs.
- Each worker claims job, honors provider rate/concurrency, sends with stable provider reference, updates state, ACKs.
- Provider webhook validates authenticity and idempotently records delivery status.
- Optional provider failover must reconcile ambiguous outcome first.

```mermaid
sequenceDiagram
 participant O as Order service
 participant Q as Event broker
 participant N as Notification service
 participant W as Channel worker
 participant P as Provider
 O->>Q: OrderConfirmed via outbox
 Q->>N: Deliver event
 N->>N: Dedupe + create channel jobs
 N->>W: Deliver job
 W->>P: Send stable attempt reference
 P-->>W: Accepted
 W->>N: Mark SENT then ack
 P-->>N: Verified delivery callback
```

### Algorithms, design choices and worked example

- Use unique (event_id, recipient, channel, notification_type) for dedupe.
- Priority queues or reserved workers prevent bulk marketing from starving OTP/order confirmations.
- Token bucket per provider/account plus concurrency limit; retry only transient failures with jitter; invalid destination is terminal.
- Example 1M notifications/min campaign =16.7k/s; provider quota 2k/s means queued jobs require ~500s if no other traffic, not instant delivery; enforce expiry for OTPs and campaign deadlines.
- Templates must have locale fallback, version pinned for audit, escaping to avoid injection.
- Webhook out-of-order statuses use allowed monotonic transitions and provider event time/reference.

### Production failures and recovery

| Failure | Response |
|---|---|
| Send timeout | Unknown provider outcome; query by stable reference/idempotency if available, otherwise document duplicate tradeoff. |
| Provider outage | Circuit breaker, independent channel workers, delayed retries, approved secondary provider after reconciliation. |
| Invalid address / unsubscribed | Suppress terminally, no infinite retry. |
| Queue lag exceeds OTP expiry | Drop expired jobs, alert critical latency, separate priority capacity. |
| Duplicate webhook | Verify signature, dedupe provider event ID, update state conditionally. |

### Interview questions and answers

**Q: Why asynchronous?** Provider failure should not undo successful order; durable intent still persisted.

**Q: SENT vs DELIVERED?** Provider accepted vs provider/device confirms delivery where available.

**Q: Exactly once notification?** Depends on provider idempotency and reconciliation; local dedupe alone cannot control external effect.

### Related concepts and further reading

[RabbitMQ](../05-messaging/rabbitmq.md) · [Retry and DLQ](../05-messaging/retry-dlq.md) · [Outbox](../06-reliability/transactional-outbox.md)
