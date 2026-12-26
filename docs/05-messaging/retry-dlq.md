# Message retries, dead-letter queues and redrive

[Module index](README.md) · [Handbook](../../README.md)

## Part 1 — Foundations

### Start here: intuition and terminology

- A message may fail because a database is temporarily down or because its payload is permanently invalid. These cases need different treatment.
- **Retry:** another attempt.
- **backoff:** increasing delay.
- **jitter:** random variation.
- **poison message:** repeatedly failing record.
- **DLQ/DLT:** quarantine destination.
- **Redrive:** controlled reprocessing after fixing the cause.
- **idempotency:** repeated attempts do not repeat the intended business effect.

### What, why and where

- A dead-letter queue/topic is a controlled quarantine for events or jobs that cannot be processed after a finite policy.
- It is not a magic automatic guarantee or a trash bin.
- Use it to isolate poison messages, preserve evidence, alert operators and allow safe replay after a fix.
- RabbitMQ can dead-letter under configured conditions; Kafka DLT is typically an application/framework-created topic and recovery workflow.

---

## Part 2 — Engineering deep dive

### Internal working and architecture

- Classify errors: deterministic malformed/schema/validation → immediate quarantine where appropriate; transient unavailable dependency → bounded exponential retry; unknown outcome of external action → reconcile by stable idempotency key before repeat.
- Store original topic/queue, partition/offset where applicable, message ID, attempt count, timestamp, error category, schema version and trace ID; avoid leaking secrets/PII.
- In Kafka, publish DLT durably before advancing source offset (or use Kafka transaction for atomic DLT+offset when supported/configured).
- If publication fails, keep original uncommitted and alert.
- In queue broker, verify dead-letter routing and durability semantics; not every configuration guarantees dead lettering under failure.

```mermaid
flowchart TD
 I[Original message] --> P[Process idempotently]
 P -->|success| A[Commit offset or ack]
 P -->|transient| R{Attempts and deadline left?}
 R -->|yes| W[Delay + jitter]
 W --> P
 R -->|no| D[(DLQ or DLT)]
 P -->|permanent| D
 D -->|confirmed quarantine| A
 D --> O[Alert and operator triage]
 O -->|fix + authorized redrive| P
```

### Algorithms, design choices and worked example

- Retry schedule example base 1s, cap 30s, 5 retry attempts: cap delays 1,2,4,8,16 s; full jitter chooses random between zero and that cap.
- Include total age limit and avoid instant loops.
- **Blocking retry** retains order but pauses a Kafka partition; **retry topics** free the original partition but can let later records overtake failed ones.
- If strict per-order sequencing required, pause affected key/partition or enforce business version and reconciliation.
- Redrive select by error/version and message IDs, dry run with sample, cap rate against healthy capacity, use original event ID (not a new logical effect), and monitor outcomes before clearing.
- DLQ retention must allow incident response; archive securely as required.

### Production failures and recovery

| Failure | Runbook |
|---|---|
| DLT grows | Alert on age/count/rate, group by error signature, pause faulty deploy or dependency route, fix and replay selected batch. |
| DLT publish fails | Do not acknowledge original; inspect broker permissions, topic existence, disk/quorum; alert and stop consumer if necessary. |
| Redrive causes repeat side effects | Check dedupe ledger and external provider outcome, halt redrive, reconcile impacted messages. |
| Retry loop overwhelms provider | Cap attempts, jitter, circuit breaker, separate retry budget and delayed scheduling. |
| Ordering violated by DLT skip | Explicitly gate business progression, retain aggregate version and reconcile gap before later state applied. |

### Interview questions and answers

**Q: Does Kafka have a built-in universal DLQ?** No; applications, Kafka Connect or frameworks implement specific dead-letter behavior.

**Q: Why not retry forever?** Permanent failure and outage retries consume resources and prevent healthy work.

**Q: When commit offset for failed message?** Only after successful effect or deliberate durable quarantine under policy; commits must remain contiguous for a partition.

**Q: Why can redrive duplicate?** Original effect may have succeeded before acknowledgement; use stable IDs and reconcile.

### Related concepts and further reading

[RabbitMQ](rabbitmq.md) · [Kafka](kafka.md) · [Idempotency](../06-reliability/idempotency.md) · [Timeouts and retries](../06-reliability/timeouts-retries.md)
