# Transactional outbox, CDC and inbox

[Module index](README.md) · [Handbook](../../README.md)

## Part 1 — Foundations

### Start here: intuition and terminology

- If an order commits but event publication fails, the notification system may never hear about it. A durable pending-event row in the same transaction preserves the intent.
- **Outbox:** durable events awaiting publication.
- **relay:** publishes those rows.
- **CDC:** streams committed database changes.
- **inbox:** durable consumer deduplication record.
- **Dual write:** independent updates to database and broker, which may fail between writes.

### What, why and where

- The outbox pattern solves unsafe dual writes between a database and message broker.
- Commit business change and an outbox event together within the same transaction; a relay publishes later.
- It ensures intent survives a crash after commit, assuming reliable relay and retention.
- It does not guarantee no duplicate delivery.

---

## Part 2 — Engineering deep dive

### Internal working and architecture

- API transaction inserts/updates business row and outbox row (event ID, aggregate ID/version, type, payload, created time).
- Polling relay claims batches with lease/lock (e.g.
- SKIP LOCKED where supported), publishes, records success after broker acknowledgement.
- CDC reads committed change log, connector offsets track progress; CDC also can duplicate under failures.
- Consumer inbox has unique event ID and business effect in same local transaction then broker ACK.
- Never hold DB locks through slow broker publishing unless intentionally bounded and modeled.

```mermaid
sequenceDiagram
 participant A as Order service
 participant D as Order DB
 participant R as Relay
 participant K as Broker
 participant C as Consumer
 A->>D: Commit order + outbox row
 R->>D: Claim committed event
 R->>K: Publish stable event ID
 K-->>R: Broker acknowledgment
 R->>D: Mark published
 K->>C: Deliver event
 C->>C: Atomic inbox dedupe + effect
 C-->>K: ACK or commit offset
```

### Algorithms, design choices and worked example

- Polling design: index (status, next_attempt_at, id); bound batch and lease, publish outside claim transaction, mark only matching ownership token.
- Crash after broker accept before marking → republish same event ID; expected and safe with dedupe.
- CDC avoids polling scans but requires log retention, connector health, schema evolution and offset recovery.
- Ordering per aggregate: event sequence and partition key, avoid multiple relay workers sending later versions ahead of earlier; enforce consumer version checks and gaps.
- For 500 events/s with relay down 10 minutes backlog 300k; if recovery relay processes 1,000/s and new 500/s continue, drain ~600s.
- Monitor oldest unpublished age as well as count; purge/archive published records after audit/replay policy.

### Production failures and recovery

| Failure | Response |
|---|---|
| DB commit succeeds broker down | Event remains in outbox; relay backoff, alert on age, protect DB storage. |
| Publish succeeds status update fails | Republish same ID, consumer inbox unique constraint. |
| Relay stuck claim | Lease expiry and fenced takeover; do not delete uncertain records. |
| CDC slot/log grows | Monitor connector lag and disk, restore connector or controlled snapshot; avoid deleting required WAL. |
| Out-of-order aggregate events | Key by aggregate, sequence field, ordered relay or allow consumer gap detection/reconciliation. |

### Interview questions and answers

**Q: Why not send Kafka then commit DB?** DB may rollback after event visible; reverse order can leave committed state without event.

**Q: Does outbox guarantee exactly once?** No, atomic intent commit and at-least-once relay; dedupe effect separately.

**Q: Polling vs CDC?** Polling is simple and controllable but DB query/load; CDC follows log with operational complexity.

### Related concepts and further reading

[Kafka](../05-messaging/kafka.md) · [Saga](saga.md) · [Idempotency](idempotency.md)
