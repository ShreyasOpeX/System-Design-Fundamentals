# Kafka and Messaging — Interview Question Bank

[Question bank home](README.md) · [Kafka fundamentals](../05-messaging/kafka.md) · [Messaging models](../05-messaging/messaging-models.md)

Start with questions 1–6 from the interview prompt. Questions 7–16 are related follow-ups. For each question, answer the bold summary first, then discuss mechanisms, a concrete failure and the trade-off.

## Core interview questions

### 1. Why choose Kafka over RabbitMQ?

**Interview answer:** I would choose Kafka when events must be retained, replayed, shared by independent consumer groups, and processed at high aggregate throughput. I would choose RabbitMQ when the dominant requirement is routing individual jobs to work queues with delivery acknowledgements and flexible exchange bindings. Neither is universally superior.

| Concern | Kafka (partitioned log) | RabbitMQ (traditional queues) |
|---|---|---|
| Storage | Records retained according to topic policy, independent of consumption | Acknowledged queue deliveries normally become eligible for removal |
| Multiple independent consumers | Separate consumer groups each maintain progress | Separate queues/stream consumers according to routing and model |
| Ordering | Per partition | Queue delivery and processing order depend on concurrency, redelivery, priority |
| Replay | Seek to retained offsets | Traditional acknowledged queue work is not normally replayable; RabbitMQ Streams offer retained-log semantics |
| Routing | Topic, partition key and application routing | Exchanges, routing keys and bindings |
| Typical workload | Order events, CDC, audit, analytics | Email jobs, task dispatch, complex routing |

- A payment-confirmed event may be needed independently by fulfillment, notification, and analytics. Kafka lets each group consume and replay according to its own progress.
- RabbitMQ is natural for distributing one email job to one worker. Publisher confirms and consumer acknowledgements are distinct: broker acceptance does not prove email delivery.
- Kafka still requires monitoring lag, replication, retention and consumer idempotency; RabbitMQ still needs durable queues, suitable replication, confirms and acknowledgement policy for reliability.
- Select based on delivery semantics, retention, throughput, routing, operating cost and team's experience. RabbitMQ also supports Streams, so compare actual queue/stream configurations rather than brand labels.

### 2. How does partitioning work in Kafka?

**Interview answer:** A topic is divided into partitions, each an ordered append-only log. The producer chooses a partition using an explicit partition, configured partitioner or key. Partition leaders are hosted on brokers; followers replicate them. A consumer group distributes partitions across its members, allowing parallelism without promising global ordering.

~~~mermaid
flowchart LR
 P[Producer: KafkaTemplate] --> C[Kafka producer client]
 C -->|key mapped to P0| B1[Broker 1: orders P0 leader]
 C -->|key mapped to P1| B2[Broker 2: orders P1 leader]
 C --> B3[Broker 3: orders P2 leader]
 B1 -->|replica| F[Broker 2: P0 follower]
 B1 --> A[Group G consumer A]
 B2 --> D[Group G consumer B]
 B3 --> D
~~~

- A Spring KafkaTemplate is a wrapper over the producer client; the client serializes records, obtains topic/leader metadata, selects the partition and sends batches.
- The broker appends to the chosen partition, assigns offsets, and follows the configured acknowledgement/replication policy.
- With three partitions and two ordinary group members A and B, A may own P0 while B owns P1/P2. With five members, at most three actively own partitions; two are idle for this topic.
- A stable key such as orderId normally keeps events for one order on one partition, provided the partitioner and topic partition count remain stable. Different keys may land on the same partition.
- More partitions can increase parallelism, but also metadata, file handles, replication, rebalance and operational overhead. Adding partitions can remap keys and disrupt an existing key-ordering assumption.

**Follow-up:** How to choose six vs sixty partitions? Benchmark per-partition sustainable throughput and consumer processing, consider hot-key skew and expected growth, and test failover. Do not size solely from number of brokers.

### 3. What happens when a consumer fails mid-batch?

**Interview answer:** Kafka resumes consumption from the group's durably committed next offset, not from the last record merely fetched into RAM. If a worker dies after writing business state but before committing the offset, messages can be redelivered. Use durable idempotent processing and commit only the contiguous successfully handled progress for each partition.

Assume one partition:

| Step | Record offsets | Business effect | Committed next offset |
|---|---|---|---:|
| Before batch | 100–104 fetched | None yet | 100 |
| Process 100, 101 | Successful DB commits | Applied | 100 |
| Process 102 | Worker crashes before completion | Unknown | 100 |
| New group member takes over | Reads from 100 | 100/101 may repeat | 100 |
| Replay 100–104 safely | Dedupe completed effects; handle 102 onward | All applied or durably quarantined | 105 |

- The offset is a position scoped to one topic-partition and consumer group. Committing 105 means resume at 105, not that 105 was processed.
- If offsets 100 and 101 had already been committed as 102, replay starts at 102.
- For a batch containing several partitions, maintain independent progress. Never commit an offset past an unfinished earlier record within a partition.
- In Spring Kafka, batch listener/error handler behavior depends on acknowledgement mode, transaction configuration and library version. A batch listener can signal the failed record/index using BatchListenerFailedException; configure DefaultErrorHandler and a recoverer intentionally.
- If a DB transaction covers the whole batch and rolls back, the earlier effects may also roll back. If each item commits independently, earlier effects may survive.
- Test crash after effect before offset commit, rebalancing during work and DLT publication failure. An acknowledgement strategy alone cannot make external writes exactly once.

### 4. How do you guarantee message ordering?

**Interview answer:** Kafka guarantees record order within an individual partition. To preserve order for a business entity, publish related events using a stable partition key and process them in order at the consumer. Do not claim total order across partitions or across unrelated producers.

- Use orderId for OrderCreated, OrderPaid, OrderShipped. If all enter P2, their append order defines the partition log order.
- A single group member normally owns P2 at a time. If that member creates multiple worker tasks and processes them concurrently, completion order can differ even though fetch order is correct.
- Use sequential processing per partition/key where required, or a bounded scheduler that only commits contiguous progress and enforces per-key sequence. A version field lets the business layer detect duplicates and gaps.
- Configure producer idempotence and compatible retry/in-flight settings; older or misconfigured producers with retries can reorder batches.
- If several publishers race to emit the same order's events, use authoritative aggregate versioning and, when needed, an ordered outbox relay.
- Non-blocking retry topics can allow a later event to overtake the failed one. Choose blocking retry, key-level gating or reconciliation when order matters.

**Example:** OrderPaid (version 2) arrives before OrderCreated (version 1) due to unsafe retry/routing. Do not blindly overwrite history. Detect the missing version, defer or reconstruct from the authoritative order record, and alert if the gap persists.

### 5. How do you design an idempotent consumer?

**Interview answer:** I persist a stable event identifier and enforce uniqueness for the relevant consumer and event. I write the deduplication record and business effect in the same database transaction, then acknowledge the message. Replaying the same event produces no second effect.

~~~sql
CREATE TABLE processed_events (
  consumer_name VARCHAR(100) NOT NULL,
  event_id UUID NOT NULL,
  processed_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  PRIMARY KEY (consumer_name, event_id)
);
~~~

~~~text
BEGIN
  INSERT processed_events(consumer_name, event_id)
    ON CONFLICT DO NOTHING
  if inserted:
      apply business mutation
COMMIT
acknowledge / commit offset
~~~

- Stable event IDs are created for the logical event, not regenerated on each retry or redrive.
- A SELECT-then-INSERT test is unsafe under concurrency unless atomic uniqueness arbitrates. The constraint is the final guard.
- If the transaction fails, both dedupe and effect roll back, so retry is appropriate. If it succeeds but offset commit fails, replay encounters the unique key and skips the duplicate effect.
- A unique business key or versioned conditional update may also make an operation naturally repeat-safe. A set-status action is not necessarily idempotent if it independently sends an email or increments counters.
- If an external payment/email provider is involved, local dedupe cannot atomically wrap the remote side effect. Persist attempt state, use a stable provider idempotency key where supported, and reconcile ambiguous results.
- Retain dedupe records for the required replay horizon; expiring Redis keys before old records are redriven can repeat consequences.

### 6. What is a Dead Letter Queue (DLQ), and when should it be used?

**Interview answer:** A DLQ is controlled quarantine for messages that cannot be handled after a deliberate, bounded retry policy. It isolates poison messages while preserving enough context for diagnosis and safe replay. In Kafka this is typically a dedicated dead-letter topic (DLT) managed by the application/framework, not an automatic global Kafka feature.

~~~mermaid
flowchart TD
 A[Receive event] --> B[Process safely]
 B -->|success| C[Acknowledge]
 B -->|transient failure| D{Retry budget left?}
 D -->|yes| E[Backoff and jitter]
 E --> B
 D -->|no| F[Durable DLQ or DLT]
 B -->|permanent failure| F
 F -->|confirmed quarantine| C
 F --> G[Operator triage and controlled redrive]
~~~

- Transient failures: dependency overloaded, temporary network errors, transient database failure. Retry with capped exponential backoff, jitter, attempts and total age.
- Permanent failures: malformed event, unsupported schema or invalid deterministic input. Depending on contract, quarantine immediately rather than repeat the same error.
- Preserve event ID, source topic/partition/offset, key, schema/version, attempt count, sanitized failure reason and timestamps. Apply access controls/retention; do not leak sensitive data into a DLT.
- Do not advance the source offset until successful processing or a confirmed durable quarantine under the defined policy. Atomic DLT publication plus offset commit can be possible for suitable Kafka transactional configurations; otherwise handle ambiguous publication explicitly.
- Alert on oldest event age, count and failure categories. Fix the root cause, dry-run a sample, replay at a controlled rate using original IDs, and verify outcomes.
- A DLQ is not a substitute for incident handling. Skipping failed order events may violate per-order ordering; define whether to pause, reconcile, or reject later transitions.

## Advanced follow-up questions

### 7. What are at-most-once, at-least-once and exactly-once semantics?

**Interview answer:** At-most-once means an effect/delivery can be lost but not repeated within the defined mechanism. At-least-once means retries/redelivery can repeat work. Exactly-once must name its boundary; Kafka transactions can atomically produce Kafka records and commit offsets for supported read-process-write pipelines, not automatically charge a card once.

- Commit input offset before processing: crash may lose work.
- Commit after durable processing: crash between them may cause duplicate delivery.
- For Kafka-to-Kafka processing, a transactional producer can include input offsets with output records in one Kafka transaction, and consumers configured for read_committed exclude aborted data.
- For DB or payment effects, use durable inbox/outbox, unique constraints, state machine and provider idempotency. Distinguish exactly-once delivery from an effectively-once logical outcome.
- Always test failure windows rather than promising a universal guarantee.

### 8. Explain acknowledgements, replication factor, ISR and min.insync.replicas.

**Interview answer:** Replication factor is how many copies a partition is configured to have; ISR is the set considered in sync by Kafka. Producer acknowledgement controls when the publish succeeds. With acks=all, the leader waits for the required in-sync replica acknowledgement behavior, and min.insync.replicas sets a minimum ISR size for successful writes under that policy.

- acks=0: producer does not wait for broker acknowledgement; weak evidence of delivery.
- acks=1: leader acknowledges after its append; a leader failure before replication can lose that write.
- acks=all: stronger replicated acceptance, not necessarily all configured replicas and not an independent backup.
- Example RF=3, min ISR=2, acks=all. If one replica falls out of ISR with two left, writes can still succeed; with fewer than two, writes fail rather than silently lower durability.
- Monitor offline partitions, under-replicated partitions, ISR shrink rate, broker disk and network. Avoid reducing durability settings merely to hide an incident.

### 9. What is a consumer group rebalance, and why is it expensive?

**Interview answer:** A rebalance changes partition ownership after group membership, subscription or relevant metadata changes. Work is reassigned so another consumer can take over. During reassignment, processing may pause and uncommitted records may replay.

- Consumer membership and heartbeat/liveness mechanisms determine when a member disappears. Poll progress is also bounded by max.poll.interval.ms under relevant consumer protocols/settings.
- A long handler or GC pause may cause loss of assignment even if the process is alive.
- Use appropriate max.poll.records and processing bounds, avoid excessive deployment churn, and choose assignment/group protocol options appropriate to your Kafka version.
- Cooperative assignment can reduce unnecessary partition revocation compared with eager revocation; it does not eliminate every pause.
- Commit only completed contiguous offsets before losing ownership where supported. Stop/fence old processing and ensure dedupe because late workers may still finish business effects.
- Alert on rebalance frequency, duration and lag; diagnose slow downstream processing before just increasing timeouts.

### 10. What is consumer lag and how do you fix it?

**Interview answer:** Lag measures how far the consumer's progress trails the partition end, often end offset minus committed offset. Lag count is useful but also measure age of oldest unprocessed event and business freshness.

- Suppose producers generate 10,000 events/s and consumers handle 8,000/s. Backlog grows by 2,000/s, or 7.2M/hour.
- First inspect per-partition lag, throughput, processing duration, batch size, downstream DB/API saturation, GC, errors and rebalances.
- Add consumers up to partition-level parallelism, optimize expensive processing, tune batches, use safe partition-aware concurrency, or increase partitions with an ordering/migration plan.
- A single hot key cannot be solved by adding idle workers if all its events belong to one partition.
- Backpressure upstream if sustained processing capacity is lower than arrival; retention is finite. To drain 600k events with spare 2,000/s capacity takes about 300 seconds.
- Never reset offsets to latest as a routine fix: it intentionally skips work.

### 11. How do you retry failed Kafka messages without causing a retry storm?

**Interview answer:** Classify failures, bound attempts and total deadline/age, introduce exponential backoff with jitter, and quarantine permanent or exhausted messages. Design for order requirements and protect downstream capacity.

- Blocking retries preserve the partition's progression but can delay unrelated messages in that partition.
- Retry topics/delayed reprocessing can free the main path but may reorder a key. They also require controlled routing, due-time management and durable attempts.
- In Spring Kafka, select a compatible error-handler or retry-topic strategy for your listener and transaction mode; non-blocking retry-topic support for batch listeners is not generally available. Verify your version rather than assuming semantics.
- If a payment request timed out, query provider state or retry with the same provider key; do not generate a fresh payment attempt blindly.
- Use a circuit breaker, bounded concurrency, retry budget, retry metrics and alerting on age. Redrive after recovery at limited rate.

### 12. How do you avoid lost events between a database write and Kafka publish?

**Interview answer:** Use the transactional outbox. Write business state and an outbox record in one local transaction. A relay publishes committed events and marks them sent after broker confirmation. A crash after broker acceptance can produce duplicates; consumers must dedupe.

- Publishing before DB commit can expose an event for business state that later rolls back. Publishing after DB commit can be skipped by a crash before the call.
- A durable outbox eliminates that gap for committed intent. Relay can poll indexed pending rows or use change data capture.
- Preserve stable event ID and aggregate version for ordering. If relay crashes after publishing but before marking, republish safely.
- Observe oldest unpublished age, count, DB storage and broker errors. If Kafka stays down, bound backlog growth and throttle noncritical intake.
- See [transactional outbox](../06-reliability/transactional-outbox.md).

### 13. Kafka consumer offset reset: earliest vs latest, retention and replay?

**Interview answer:** auto.offset.reset determines what to do when no valid committed offset exists, such as a new group or an expired offset; it does not normally override existing valid committed progress. Earliest starts at the earliest retained offset, latest starts at the end, and no reset/error behavior can be required where skipping is unacceptable.

- Kafka retention is controlled by topic time/size settings and cleanup policy, not whether one consumer has acknowledged a record.
- A replay uses a separate group or deliberate offset reset/seek within retained data. For production, document start/end offsets and target group.
- Never replay payment/notification effects blindly; use stable IDs and audit boundaries. Rebuild read-model projections in a separate target when practical.
- Log compaction eventually retains latest values per key under policy; it does not promise a full history or immediate removal of all old versions.
- If retained data is insufficient, recover from source snapshots/backups and reconcile missing events.

### 14. How do schema evolution and serialization work?

**Interview answer:** Producers serialize key/value into bytes and consumers deserialize with an agreed contract. Schema evolution prevents independently deployed services from breaking when messages change.

- Prefer explicit versioned schemas (Avro, Protobuf, JSON with validation). A schema registry, if used, can enforce selected compatibility policy.
- Add fields in a compatible way with appropriate defaults/options and preserve identifiers/meaning. Never reuse Protobuf field numbers for unrelated fields.
- Deploy compatible readers before incompatible writers and test old/new combinations, including replay of older events.
- Deserialization may fail before the business listener runs. Configure error-aware deserializers/recovery and keep raw metadata appropriate to the framework, rather than expecting a try/catch inside business logic to catch every format failure.
- Do not include passwords/payment secrets or unnecessarily sensitive payloads. Use references and access controls.

### 15. How would you handle a broker outage and a hot partition?

**Interview answer:** Distinguish unavailable infrastructure from skewed workload. Broker failure needs replica/leader recovery and producer backpressure; a hot partition needs key/workload-aware design and downstream capacity.

- Broker outage: check leader availability, ISR, controller quorum, disk, network and producer errors. With RF=3 and suitable ISR policy, healthy replicas may elect leaders. Buffer intent in outbox, bound retries, and recover without silently dropping durability.
- Hot partition: compare per-partition ingress, bytes, processing duration and lag. A celebrity SKU or large tenant may dominate one key.
- Consider finer independent keys, isolate hot tenant, precompute/fan-out work, or serialize a strict invariant at its authoritative owner. Salting a key changes ordering; only use it if semantics permit.
- Scale consumers and brokers based on measurement, not total QPS alone. Test broker/zone loss at peak and ensure retained backlog fits disk and recovery time.

### 16. How do RabbitMQ exchange, queue, publisher confirms and consumer acknowledgements work?

**Interview answer:** A producer publishes to an exchange; bindings choose destination queues. Workers receive messages from queues, process them and acknowledge successful completion. Publisher confirms indicate broker-side acceptance separately from consumer acknowledgements.

- Direct exchange uses exact routing key; topic exchange uses patterns; fanout sends to bound queues; headers exchange uses header rules.
- A durable queue, persistent message, suitable replication and publisher confirm address different failure windows. Confirm alone does not prove a message reached the intended queue if unroutable; handle return/routing policy where appropriate.
- Manual acknowledgement after durable effect gives replay/redelivery on worker death; use idempotency. Prefetch bounds unacknowledged deliveries so a single worker does not hoard all work.
- A negative acknowledgement with requeue can create a tight poison-message loop. Finite retry and a configured dead-letter route are safer. Verify quorum queue and dead-letter durability policy.
- Example: payment-confirmed routes to notification and audit queues via bindings, with independent consumer groups/workers and status tracking.

## Further reading

- [Kafka documentation](https://kafka.apache.org/documentation/)
- [Kafka consumer API](https://kafka.apache.org/44/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html) (match to your deployed version)
- [Spring Kafka error handling](https://docs.spring.io/spring-kafka/reference/kafka/annotation-error-handling.html)
- [RabbitMQ publisher confirms and consumer acknowledgements](https://www.rabbitmq.com/docs/confirms)
- [Retry and dead-letter notes](../05-messaging/retry-dlq.md)
- [Idempotency](../06-reliability/idempotency.md)
