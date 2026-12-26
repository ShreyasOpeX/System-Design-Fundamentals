# Message queues, pub/sub and event logs

[Module index](README.md) · [Handbook](../../README.md)

## Part 1 — Foundations

### Start here: intuition and terminology

- The order service can finish checkout without waiting for email delivery. An asynchronous message records work or an event for another component to process.
- **Command:** a request to perform an action.
- **Event:** a fact that occurred.
- **Queue:** distributes work.
- **Pub/sub:** sends to independent subscribers.
- **Log:** retains records for replay.
- **Acknowledgement:** confirmation at a defined processing boundary.
- **deduplication:** recognize repeat message IDs.

### What, why and where

- An asynchronous message decouples producer completion from downstream processing, buffers temporary rate mismatch and enables independent workloads.
- A work queue distributes jobs among workers; pub/sub fans out to subscribers; a retained event log stores records for replay and independent offsets.
- Commands request an action; events describe facts already committed.
- Choose messaging for asynchronous effects, not to hide required synchronous correctness.

---

## Part 2 — Engineering deep dive

### Internal working and architecture

- Producer sends an envelope (event ID, type/version, aggregate ID, timestamp, payload/trace context).
- Broker persists/dispatches according to semantics.
- Worker processes and acknowledges; retry policy handles transient failures.
- A log consumer instead tracks offsets per partition/group, and records remain until retention/compaction policy.
- An event like OrderPlaced should originate from committed order state via outbox, not an unsafe DB + broker dual write.

```mermaid
flowchart LR
 P[Order producer] --> L[(Event log)]
 L --> I[Inventory consumer group]
 L --> A[Analytics consumer group]
 L --> N[Notification consumer group]
 J[Job producer] --> Q[(Work queue)]
 Q --> W1[Worker A]
 Q --> W2[Worker B]
```

### Algorithms, design choices and worked example

**At-most-once:** ack/commit before effect, loss possible. **At-least-once:** durable input and acknowledge after effect, duplicates possible. **Effectively once:** transactional unique event ID + durable effect or idempotent external command; only within defined boundary. **Log compaction:** retain latest value for key subject to asynchronous compaction and tombstone rules, not immediate deletion or ordinary TTL. **Queue backpressure:** prefetch/concurrency bound in-flight work; with rate 1,000/s and worker capacity 250/s each, four workers merely match average; use headroom and measure backlog age. Message contracts should evolve compatibly: add optional fields, tolerate unknown fields, version breaking changes and test old/new readers before deploy.

### Production failures and recovery

| Failure | Handling |
|---|---|
| Producer ack ambiguous | Stable event ID, durable outbox and publish retry; downstream dedupe. |
| Consumer crashes after effect | Redelivery; idempotent DB transaction, then ack. |
| Backlog grows | Inspect downstream capacity, prefetch, partition skew; scale and throttle upstream. |
| Schema changes break consumers | Compatibility checks, staged rollout, quarantine incompatible events with original metadata. |
| Replay triggers emails/payments again | Explicit replay mode or dedupe covering replay horizon; do not indiscriminately replay irreversible effects. |

### Interview questions and answers

**Q: What differs Kafka from work queue?** Kafka retains records after consumption and groups track offsets; a traditional queue usually removes acked work.

**Q: Why events not API calls for notifications?** Checkout can commit without waiting for external messaging providers, while reliable publication preserves intent.

**Q: Can queue guarantee business exactly once?** Transport guarantees alone cannot cover external side effects; design idempotency.

### Related concepts and further reading

[Kafka](kafka.md) · [RabbitMQ](rabbitmq.md) · [Retries and DLQ](retry-dlq.md)
