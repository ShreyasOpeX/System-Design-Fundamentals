# Kafka & Event-Driven Architecture

## What is Kafka?
Kafka is a distributed event-streaming platform built around durable logs.

## Topic vs partition
A topic is the logical stream. A partition is the unit of ordering and parallelism. Ordering is normally guaranteed within a partition, not globally across a topic.

## Producers
Producers publish records. A key can determine the partition, so a key such as orderId can keep related events ordered.

## Brokers and replication
Brokers store partitions. Partitions have leaders and replicas. If a leader fails, a suitable in-sync replica can take leadership.

## ISR
ISR means In-Sync Replicas. These replicas are sufficiently caught up to participate in safe leader election according to cluster configuration.

## Producer acknowledgements
acks=0: no broker acknowledgement. acks=1: leader acknowledgement. acks=all: required in-sync acknowledgements according to configuration. Stronger durability generally costs more latency.

## Consumers and offsets
Consumers track offsets, representing their position. Kafka retains records according to retention policy even after a consumer reads them.

## Consumer groups
Within one group, consumers share partitions. Different groups independently consume the topic.
Same group = competing consumers/load balancing. Different groups = independent consumption.

## Rebalancing
When group membership changes, partition ownership may be reassigned. Rebalances can temporarily interrupt processing.

## Consumer lag
Lag shows how far a consumer is behind available records. Growing lag can indicate traffic spikes, slow processing, downstream slowness, or insufficient parallelism.

## Delivery semantics
At-most-once may lose records. At-least-once can duplicate processing. Exactly-once must define the boundary: Kafka transactions can help within Kafka, while external DB/provider effects still need idempotency or another correctness mechanism.

## Retry and DLQ
Main topic → consumer → retry → DLQ after repeated failure. Use exponential backoff and jitter.

## Backpressure
Kafka can absorb bursts. Consumer lag becomes a scaling or throttling signal.

## Kafka vs RabbitMQ
Kafka is strong for durable streams, replay, high throughput, partitioned processing, and independent consumer groups. RabbitMQ is often a natural fit for task/queue-oriented messaging, routing, acknowledgements, and work distribution. Choose based on workload.

## Common mistakes
Confusing topic and partition; assuming global ordering; assuming consumption deletes a record; forgetting consumer groups; ignoring lag; assuming at-least-once means no duplicates.

## Interview checklist
Explain partition key, partition count, consumer groups, ordering, retention, delivery semantics, retry/DLQ, and failure handling.

## Quick revision
**Kafka = durable distributed log + partitions + consumer groups + replay.** Partitions determine parallelism; keys determine where related events land.