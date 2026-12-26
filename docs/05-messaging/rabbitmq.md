# RabbitMQ exchanges, queues and acknowledgments

[Module index](README.md) · [Handbook](../../README.md)

## Part 1 — Foundations

### Start here: intuition and terminology

- An email job can be routed into a queue, picked by a worker, and retried independently of the originating API.
- **Exchange:** routes messages.
- **binding:** exchange-to-queue routing rule.
- **routing key:** published routing value.
- **queue:** holds work.
- **Publisher confirm:** broker confirms producer-side publication.
- **consumer ACK:** worker confirms completion.
- **prefetch:** bounds outstanding deliveries.
- **DLX:** dead-letter exchange.

### What, why and where

- RabbitMQ is a broker for routing messages to queues and delivering work to consumers (also supports streams and other protocols).
- AMQP 0-9-1 classic/quorum queue workflows suit notifications, background jobs, request dispatch and routing patterns.
- Kafka's retained partition log fits independent replay and large event streams; choose based on retention, routing and workload rather than brand.

---

## Part 2 — Engineering deep dive

### Internal working and architecture

- Producer publishes to exchange with routing key; bindings determine destination queues.
- Direct matches exact keys, topic uses dot-separated wildcard patterns (* one word, # zero or more), fanout copies to bound queues, headers selects based on header match.
- Broker delivers to workers with bounded prefetch; unacked deliveries remain pending until ack/nack or channel/connection loss.
- Publisher confirms tell publisher broker accepted responsibility under configured queue semantics; consumer acknowledgments are separate and say processing is done.
- Durable queues, persistent messages, publisher confirms and appropriate replication together improve durability; none alone promises all data survives.

```mermaid
flowchart LR
 P[Producer] --> E[Topic exchange]
 E -->|order.created| Q1[(Email quorum queue)]
 E -->|order.#| Q2[(Audit queue)]
 Q1 --> C1[Worker 1]
 Q1 --> C2[Worker 2]
 C1 -.->|consumer ack| Q1
 E -.->|publisher confirm| P
 Q1 -->|dead-letter policy| DLX[DL exchange]
 DLX --> D[(DL queue)]
```

### Algorithms, design choices and worked example

**Work fairness:** set prefetch to bound unacked messages. Prefetch 20 and 5 workers means roughly 100 outstanding deliveries under per-consumer prefetch, not a throughput guarantee. Large prefetch can hoard tasks and worsen tail latency. Manual ack only after effect durably completes; nack/reject with requeue=false can dead-letter when configured, while repeated requeue=true can cause tight infinite retry. Delayed retry can use separately routed retry queues with TTL/dead-lettering or scheduler; verify delivery guarantees and ordering limitations. Mandatory publishing plus return handling detects unroutable messages where applicable; confirms alone may not prove routing to desired queue.

### Production failures and recovery

| Failure | Response |
|---|---|
| Confirm times out | Outcome ambiguous; retry with stable message ID, ensure consumer dedupe. |
| Unroutable message | Handle publisher return/alternate exchange and inspect bindings; alert rather than assume delivered. |
| Queue grows / RAM or disk alarm | Observe ready/unacked separately, worker duration, prefetch; scale consumers, throttle publisher and clear root bottleneck. |
| Poison-message loop | Classify, finite attempts, route to DLX/DLQ; inspect and controlled redrive. |
| Worker crashes after email accepted | Reconcile provider ID and idempotency if supported; store durable state before ack. |
| Broker partition | Use replicated quorum queues where appropriate, monitor quorum availability and restore nodes; no majority means unavailable, not safe forced writes. |

### Interview questions and answers

**Q: Exchange vs queue?** Exchange routes; queue holds messages for delivery.

**Q: Publisher confirm vs consumer ACK?** Confirm concerns producer→broker acceptance; ACK concerns consumer processing, independent.

**Q: Why prefetch?** Bounds outstanding unacknowledged deliveries and improves fairness/throughput tradeoff.

**Q: Is RabbitMQ ordering global?** Multiple queues, workers, redelivery and priority can change observed order; single active processing may trade throughput for ordering.

### Related concepts and further reading

[RabbitMQ confirms documentation](https://www.rabbitmq.com/docs/confirms) · [Kafka](kafka.md) · [Retries and DLQ](retry-dlq.md)
