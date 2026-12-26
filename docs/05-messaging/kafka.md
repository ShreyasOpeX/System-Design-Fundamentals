# Kafka & Event-Driven Architecture

[Module index](README.md) · [Handbook](../../README.md)

## Part 1 — Foundations

### Start here: intuition and terminology

- When an order is confirmed, notification, analytics and fulfillment can react independently instead of delaying the response to the shopper.
- **Producer:** publishes records.
- **broker:** Kafka server.
- **topic:** named event stream.
- **partition:** ordered sub-log of that topic.
- **offset:** record's position within a partition.
- **Consumer:** reads records.
- **consumer group:** cooperating consumers sharing partition assignments.
- **commit:** save next read position.
- **lag:** difference between an end position and consumer progress.
- **Replication factor:** number of partition copies.
- **ISR:** in-sync replicas.
- **ACK:** acknowledgement.
- **DLT/DLQ:** dead-letter topic/queue for deliberately quarantined failures.

### Architecture Diagram

```text
Application
    │
    ▼
KafkaTemplate / Producer
    │
    ▼
Serialization
    │
    ▼
Partition Selection
    │
    ▼
Partition Leader
    │
    ▼
Append to Partition
    │
    ├──────────────► Replication / ISR
    │
    ▼
Producer Acknowledgement
    │
    ▼
Consumer Group
    │
    ▼
Partition Assignment
    │
    ▼
Consumer Fetch
    │
    ▼
Processing
    │
    ▼
Offset Commit
```

### What is Kafka?
- Kafka is a distributed event-streaming platform built around durable, append-only logs.
- Applications publish records to Kafka, Kafka stores those records in partitions, and consumers read them at their own pace.

Core mental model:

```text
Producer Application
      ↓
KafkaTemplate / Producer Client
      ↓
Kafka Broker
      ↓
Topic
      ↓
Partition
      ↓
Consumer Group
      ↓
Consumer
      ↓
Offset / commit position
```

The arrows are conceptual. A producer sends a record to the broker that is leader for the chosen partition; the consumer later fetches records from that partition.

### Why Kafka exists
- Synchronous service-to-service calls tightly couple availability and latency.
- If an Order Service calls Payment, Notification, and Analytics synchronously, a slow dependency can slow the original request.

Kafka changes the interaction:

```text
Order Service → Kafka
                    ├── Notification
                    ├── Analytics
                    └── Fraud
```

The producer does not need every consumer to be available at the exact moment the event is produced.

Kafka is especially useful for asynchronous processing, durable event history, high throughput, multiple independent consumers, replay, partition-based parallelism, and buffering traffic spikes.

### Topic, partition, broker, and offset

#### Topic
- A topic is a logical stream such as orders, payments, notifications, or user-events.
- A topic is not the unit of parallelism; partitions are.

#### Partition
A topic is split into partitions. Each partition is an ordered append-only log.

```text
orders
 ├── P0
 ├── P1
 └── P2
```

If P0 contains offsets 100, 101, and 102, their order is preserved inside P0. Kafka does not normally provide one global order across P0, P1, and P2.

Partitions provide parallelism, storage distribution, per-partition ordering, and the basis for consumer-group assignment.

#### Broker
- A broker is a Kafka server responsible for storing and serving partition data.
- Partitions are distributed across brokers so storage and traffic can be distributed.

#### Offset
Every record in a partition has a monotonically increasing offset.

```text
Partition 0
offset 100 → OrderCreated
offset 101 → OrderPaid
offset 102 → OrderShipped
```

- An offset is a consumer position within a partition, not a globally unique message ID.
- Kafka does not delete a record just because a consumer read it; retention controls deletion.

### How Kafka actually works: producer → broker → partition

Suppose an Order Service publishes an OrderCreated event with orderId=123.

#### Step 1 — Application creates the event
The application creates a record containing a topic, optional key, value/payload, headers, and other metadata.

In Spring Boot, KafkaTemplate is a Spring Kafka abstraction over the Kafka producer client:

```text
Order Service
    ↓
KafkaTemplate.send("orders", orderId, event)
```

KafkaTemplate is not the broker. It is a client-side abstraction.

#### Step 2 — Producer serializes the record
The producer converts the key and value into bytes using serializers.

For example:

```text
Java OrderCreated object
        ↓
JSON / Avro / Protobuf bytes
        ↓
Kafka ProducerRecord
```

The serialization format affects payload size, CPU cost, schema evolution, and compatibility.

#### Step 3 — Producer chooses a partition
If a key is provided, the producer's partitioner uses it to choose a partition according to the configured partitioning strategy.

Conceptually: hash(orderId) → partition.

Using a stable key such as orderId means events for the same order can be placed in the same partition, allowing per-order ordering.

#### Step 4 — Producer sends to the partition leader
Every partition has a leader. The producer sends the record to the broker currently hosting that leader.

```text
Producer
   ↓
Broker 2
   ↓
Leader of orders-P2
   ↓
append record
```

Kafka clients maintain metadata about brokers, topics, partitions, and leaders so requests can be routed efficiently.

#### Step 5 — Broker appends the record
The leader appends the record to the partition log.

```text
P2
100  OrderCreated
101  PaymentSucceeded
102  OrderShipped
```

Kafka's append-oriented design, batching, and sequential access patterns are important to its throughput characteristics.

#### Step 6 — Replicas copy the partition
A partition can have multiple replicas.

```text
P2
 ├── Leader → Broker 2
 ├── Replica → Broker 1
 └── Replica → Broker 3
```

- Replication provides fault tolerance.
- ISR (In-Sync Replicas) represents replicas sufficiently caught up according to Kafka's replication rules.

#### Step 7 — Producer acknowledgement
The producer's acks setting controls when the send is considered acknowledged.

| acks | Meaning | Trade-off |
|---|---|---|
| `0` | no broker acknowledgement waited for | lowest latency, weakest delivery guarantee |
| `1` | leader acknowledgement | lower latency, less durable than all |
| `all` | required in-sync acknowledgements according to configuration | stronger durability, more latency |

For important business events, producer durability settings, replication factor, and broker configuration must be considered together.

### How consumers actually work
A consumer generally fetches records from brokers rather than receiving a separate push callback for every record.

```text
Consumer
   ↓ fetch
Broker
   ↓
Partition records
   ↓
Consumer processes batch
```

#### Consumer groups
A consumer group is a set of consumers cooperating to consume a topic.

```text
orders
 ├── P0 → Consumer A
 ├── P1 → Consumer B
 └── P2 → Consumer C
```

If a group has five consumers but the topic has only three partitions, at most three consumers can actively own those partitions at that moment.

Therefore, useful consumer parallelism for a topic is bounded by its partition count.

#### Same group vs different groups
Consumers in the same group share the work. Different groups independently consume the same events.

```text
orders
 ├── Notification Group
 ├── Analytics Group
 └── Fraud Group
```

This is how Kafka supports pub/sub-like fan-out while retaining one durable stream.

### Offset management
Suppose a consumer has successfully processed through offset 102.

```text
P0:
100 ✓
101 ✓
102 ✓
103 ← next
```

- The consumer group stores its committed position.
- If the consumer crashes, another consumer can continue from the committed position.

#### Commit before processing
- If the consumer commits before doing the work and then crashes, the record may not be processed again.
- This can lead to at-most-once behavior and possible loss.

#### Commit after processing
- If the consumer processes first and commits afterward, a crash between processing and commit can cause the record to be processed again.
- This is a common source of at-least-once processing.

> At-least-once processing means consumers should normally be designed to tolerate duplicates.

### Kafka as a durable buffer
Suppose producers create 30K events/sec but consumers can process only 10K/sec temporarily.

```text
30K/sec producers
      ↓
    Kafka
      ↓
10K/sec consumers
      ↓
lag grows temporarily
      ↓
traffic falls
      ↓
consumer catches up
```

Kafka can absorb bursts, but the backlog must remain within acceptable storage and recovery limits.

### Kafka vs RabbitMQ
- Kafka is especially strong for durable event streams, replay, high throughput, partitioned processing, and multiple independent consumer groups.
- RabbitMQ is often a natural fit for task queues, routing, acknowledgements, and work distribution. Choose based on workload.

### Common mistakes
- confusing topic and partition
- assuming global ordering
- thinking KafkaTemplate is the broker
- thinking consumption deletes records
- assuming more consumers always increase throughput
- committing offsets before critical processing unintentionally
- retrying poison messages forever
- treating a DLQ as a garbage bin
- claiming exactly-once for external side effects

### Foundation recap and interview prompts

#### SDE-1/SDE-2 interview flow
Be able to explain this without memorizing it:

```text
Application
   ↓
KafkaTemplate / Producer Client
   ↓
serialize record
   ↓
choose partition using key
   ↓
partition leader
   ↓
append to log
   ↓
replicate
   ↓
producer acknowledgement
   ↓
consumer group
   ↓
partition assignment
   ↓
consumer fetch
   ↓
process
   ↓
commit offset
```

Then explain what changes when a broker dies, a consumer crashes, lag grows, a message fails repeatedly, a partition becomes hot, a duplicate is processed, ordering is required, or Kafka is temporarily unavailable.

#### Quick revision
**Kafka = durable distributed log + partitions + replication + consumer groups + offsets + replay.**

Remember:
1. Topic = logical stream.
2. Partition = ordering + parallelism.
3. Key = useful for per-entity partitioning/order.
4. Broker = server storing/serving partitions.
5. Consumer group = consumers sharing partitions.
6. Offset = position within a partition.
7. Retention ≠ acknowledgement.
8. At-least-once means duplicates are possible.
9. DLQ isolates repeatedly failing records.
10. Idempotency is essential around external side effects.

---

## Part 2 — Engineering deep dive

- Continue after you can explain the basic concept and draw the request or data flow.
- The following material covers implementation choices, production failures, and interview follow-ups.

### Advanced topics from the earlier notes

Read these after the core explanations; they build toward the production examples that follow.

#### Rebalancing
- A group can rebalance when consumers join, leave, crash, or when partition ownership changes.
- Partitions may move between consumers and processing can pause during reassignment.

Production consumers therefore need stable membership, appropriate poll/processing configuration, and monitoring for rebalance frequency.

#### Consumer lag
Lag is the distance between the latest available offset and the consumer group's position.

```text
Latest offset: 10,000
Consumer offset: 9,700
Lag ≈ 300
```

- Growing lag can mean traffic increased, consumers are slow, downstream dependencies are slow, or there is insufficient parallelism.
- Lag is both an operational metric and a scaling signal.

#### Delivery semantics

##### At-most-once
A record may be skipped after failure. This can be appropriate when occasional loss is acceptable.

##### At-least-once
- Processing happens before the offset is safely committed.
- A crash can cause duplicate processing.
- This is common in production systems.

##### Exactly-once
- Exactly-once must have a defined boundary.
- Kafka transactions can provide stronger guarantees for Kafka-to-Kafka workflows, but they do not magically make an external DB or payment provider exactly-once.

External side effects usually require idempotency keys, deduplication, transactional state transitions, or outbox/inbox patterns.

#### Retry strategy
Transient failures should not cause an immediate infinite retry loop.

```text
failure
 ↓
backoff
 ↓
retry
 ↓
backoff
 ↓
retry
```

Use exponential backoff plus jitter so many consumers do not retry simultaneously and create a retry storm.

#### DLQ / Dead Letter Topic
- In Kafka, a DLQ is commonly implemented as a dead-letter topic (DLT).
- It stores records that cannot be successfully processed after the normal retry policy or are classified as permanently problematic.

```text
orders
  ↓
Consumer
  ↓ failure
Retry Topic
  ↓ repeated failure
orders.DLT
```

##### Why a DLQ exists
- A poison message can otherwise fail repeatedly and consume consumer capacity.
- For example, one malformed record should not permanently block healthy records behind it.

##### What should be preserved?
A useful DLQ record usually preserves the original topic, partition, offset, key, payload, failure reason, retry count, failure timestamp, and enough service/version metadata to diagnose the problem.

##### DLQ is not delete-and-forget
- A production DLQ needs monitoring, alerting, investigation, root-cause correction, and a safe replay process.
- After fixing a consumer bug, events can sometimes be replayed from the DLQ.

##### Retry topic vs DLQ
- Retry topics are for failures that may succeed later.
- A DLQ is for records that exhausted retry policy or are considered permanently problematic.
- Not every exception should immediately go to a DLQ.

#### Retention and replay
Kafka retention is independent of consumer acknowledgement.

```text
Consumer reads record
       ↓
record still exists
       ↓
retention policy eventually removes it
```

This is why a consumer can often reset its position and replay retained records.

#### Ordering
Ordering is guaranteed within a partition. If order matters for an entity, use a stable key such as orderId.

- More partitions increase parallelism but make global ordering harder.
- Never claim that a whole topic is globally ordered unless the design explicitly enforces a single ordered path.

#### Scaling Kafka
- More partitions can increase producer and consumer parallelism, but partitions also add metadata and operational overhead.
- More brokers distribute storage and traffic.
- More consumers help only when there are unowned partitions.

Partition count should be selected from expected throughput, consumer parallelism, and future growth rather than an arbitrary large number.

### What, why and where

- Kafka is a replicated partitioned append-only event log.
- Producers publish to a topic partition; a consumer group reads partitions independently of other groups.
- The group does not sit between topic and partition: partitions are physical/logical subdivisions of topics, and the coordinator assigns them to members.
- Use for durable replay, independent downstream consumers and high-throughput event streams; not as a synchronous RPC replacement.

### Internal working and architecture

- In Spring, application calls KafkaTemplate.send; the template wraps producer client, serializes key/value, batches records and obtains broker metadata.
- Client chooses partition (explicit partition, key partitioner or implementation-dependent null-key strategy), sends batch to partition leader broker, leader appends to log segments and followers fetch asynchronously.
- With acks=all, leader waits for all current in-sync replicas required by protocol, subject to min.insync.replicas.
- A broker can host leaders/followers for many partitions.
- KRaft controllers manage replicated cluster metadata and broker/partition leadership; they do not carry all record data.
- Consumers join group, receive assignments, poll/fetch records from brokers, process and commit next offsets (per group and partition).
- Group coordinator stores offsets in internal topic __consumer_offsets.
- After crash/rebalance, new member starts at committed offset or configured reset if missing/out of range.

```mermaid
flowchart LR
 P[Spring producer service] --> T[KafkaTemplate]
 T --> K[KafkaProducer serialize batch partition]
 K --> B[Broker 1: topic orders P0 leader]
 K --> C[Broker 2: topic orders P1 leader]
 B -->|replicate| F[Broker 3: P0 follower]
 C -->|replicate| G[Broker 1: P1 follower]
 B -->|fetch offsets| X[Consumer A group G1]
 C -->|fetch offsets| Y[Consumer B group G1]
 B --> Z[Consumer C group G2]
 C --> Z
 X --> O[(Business DB)]
 Y --> O
 X -.->|commit next offset| CO[Group coordinator / offsets]
 Y -.-> CO
```

### Algorithms, design choices and worked example

**Partitioning / ordering:** same key normally goes to same partition under stable partitioning configuration; ordering is per partition, not global. Changes in partition count or partitioner can alter mapping. **Replication:** with RF=3, min ISR=2, acks=all, one replica may leave ISR and writes still succeed if two remain; under min ISR producer fails rather than accepting reduced durability. acks=all is not all configured replicas or a backup. **Idempotent producer:** broker tracks producer IDs, epochs and sequence numbers to deduplicate eligible retried batches; not duplicate business calls across independent sends. **Transactions:** Kafka producer can atomically commit output records and consumed offsets, with read_committed consumers excluding aborted records; external DB/payment effects still need idempotency/outbox. **Offset:** processed 40–43 then commit 44; crash after durable effect at 43 but before commit → replay. Commit contiguous finished work, not the largest completed offset if parallel jobs remain. Tune batch size/linger/compression for throughput and latency. Estimate 20k records/s × 1 KiB × 24h ≈1.77 TB/day before compression; RF=3 ~5.3 TB/day physical payload across replicas. Consumer lag is end offset minus committed/processed position, monitor age as well as count.

### Production failures and recovery

| Failure | Diagnosis and recovery |
|---|---|
| Not enough replicas | Monitor ISR and under-replicated/offline partitions; restore broker/network/disk; do not lower min ISR casually. |
| Consumer lag rising | Compare ingress/egress per partition, processing duration, GC and downstream pool; add consumers up to partition count or redesign hot key. |
| Rebalance loop | Check session/poll timeout, slow handlers and deploy churn; decouple bounded work carefully, heartbeat/poll regularly, commit only finished work before revoke. |
| Poison record blocks partition | Classify permanent vs transient; bounded retry, quarantine record in DLT via confirmed publish and safe offset policy; ordering tradeoffs explicit. |
| Duplicate after crash | Unique processed-event ID in same DB transaction as effect, then offset commit; reconcile external side effects. |
| Retention removes old offsets | Detect earliest available offset; restore/rebuild from source/snapshot, reset deliberately, not silently to latest. |

### Interview questions and answers

**Q: 3 partitions, 5 consumers same group?** Under normal group assignment at most 3 members actively own partitions, two idle; other groups independently read the log.

**Q: Why commit after processing?** Commit before processing risks loss on crash; after effect risks replay, resolved by idempotency.

**Q: Exactly once Kafka vs external DB?** Kafka transactions cover Kafka records and offsets; a separate DB needs atomic dedupe with effect or coordinated design.

**Q: What is high watermark?** The replicated visibility boundary for ordinary consumer reads; transactional read_committed can be additionally constrained by last stable offset.

### Related concepts and further reading

[Messaging models](messaging-models.md) · [Retries and DLQ](retry-dlq.md) · [Transactional outbox](../06-reliability/transactional-outbox.md) · [Kafka documentation](https://kafka.apache.org/documentation/)
