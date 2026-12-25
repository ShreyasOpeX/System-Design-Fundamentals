# Distributed ID Generator

[Module index](README.md) · [Handbook](../../README.md)

## What, why and where

Distributed ID generation provides unique stable identifiers across service instances without relying on one central synchronous counter for every request. Requirements differ: uniqueness, roughly chronological ordering, opacity, compactness and human friendliness. Time-based IDs are not proof of real chronological ordering and must never be used as authorization secrets.

## Internal working and architecture

Database sequences centralize allocation; allocate ranges to reduce round trips at cost of gaps. UUIDv4 uses random bits, UUIDv7 includes timestamp with randomness/sequence behavior per implementation; collision probability depends on entropy and generation. Snowflake-style IDs combine time since epoch, node/worker identity and sequence within time unit. Worker IDs must be uniquely leased/fenced or statically provisioned; time rollback needs explicit handling.

```mermaid
flowchart LR
 T[Timestamp since epoch] --> B[Bit pack]
 W[Unique worker ID] --> B
 S[Per-tick sequence] --> B
 B --> I[64-bit ID]
 I --> E[Optional Base62 encoding]
```

## Algorithms, design choices and worked example

Illustrative 63-bit positive layout: 41 timestamp ms, 10 worker bits and 12 sequence bits. 2^41 ms ≈69.7 years, 1,024 workers and 4,096 IDs/ms per worker theoretical. ID = ((time-epoch)<<22) | (worker<<12) | sequence. In same millisecond increment sequence under lock/atomic state; after 4096 wait until next valid tick or reject; do not wrap at same time. If clock moves backward, refuse or wait bounded until last observed time or use durable logical timestamp scheme designed for restart safety. Worker leases must prevent same ID active concurrently; uniqueness also depends on persisting/avoiding reuse of timestamp+sequence across restart. Base62 encodes ID for shorter URLs, does not add entropy. UUIDv4 birthday approximation p ≈ n(n−1)/(2×2^122) for uniform independent 122 random bits, not zero; DB unique constraint still useful.

## Production failures and recovery

| Failure | Handling |
|---|---|
| Clock moves backward | Alert offset/regressions, wait bounded/fail closed or logical monotonic generator with persistence. |
| Worker ID reused | Unique allocator/lease and fencing; avoid reissue until safe conditions, audit collisions. |
| Sequence exhausted | Wait for next tick with latency budget or distribute additional workers. |
| Random collision | DB unique constraint and retry random generation; security tokens need cryptographic randomness separately. |
| Exposed ID enables enumeration | Use access control and opaque random public identifiers where necessary. |

## Interview questions and answers

**Q: Snowflake globally ordered?** Roughly time-sortable, not total real-time order across skewed clocks.

**Q: Why IDs gaps okay?** Range allocation/crash/rollback can skip values; uniqueness not contiguity.

**Q: UUID vs sequence?** UUID decentralized, larger index/storage; sequence compact/locality but centralized allocation unless ranges.

**Q: Can Base62 hide predictable IDs?** Encoding is reversible, not encryption.

## Related concepts and further reading

[URL shortener](../07-core-systems/url-shortener.md) · [Sharding](../03-databases/sharding.md) · [UUID RFC 9562](https://www.rfc-editor.org/rfc/rfc9562)

---

## Additional revision notes and original architecture

The earlier notes below are retained as a companion reference; use the detailed analysis above for operational decisions and the individual chapters for further depth.

### Architecture Diagram

```mermaid
flowchart LR
    C[Client Request] --> S[Service Instance]
    S --> GEN[ID Generator]
    GEN --> W[Worker / Node ID]
    GEN --> CLK[Timestamp]
    GEN --> SEQ[Sequence Counter]
    GEN --> ID[Unique ID]
    ID --> DB[(Database)]
```


### Problem
Many services need unique IDs without asking one central database sequence for every ID.

Requirements may include uniqueness, high throughput, low latency, approximate time ordering, and decentralized generation.

### Options
**Database sequence:** simple and ordered, but centralized.

**UUID:** decentralized and easy, but large/random IDs can be less index-friendly.

**Snowflake-style:** timestamp | worker ID | sequence. Different workers can generate IDs independently.

### Why it scales
Worker identity separates generators; sequence handles multiple IDs in the same time window.

### Clock rollback
Time-based IDs must handle clock rollback. Mitigations include NTP, detecting rollback, waiting, logical adjustment, or stopping generation when safety cannot be guaranteed.

### Base encoding
Numeric IDs can be Base62 encoded for compact user-facing identifiers.

### Trade-offs
| Approach | Strength | Weakness |
|---|---|---|
| DB sequence | simple | centralized |
| UUID | decentralized | large/random |
| Snowflake | scalable/sortable | clock/worker coordination |

### Interview point
Explain worker ID, sequence overflow, timestamp behavior, and clock rollback instead of only saying “use Snowflake”.

### Quick revision
**Distributed ID = unique generation without a single centralized bottleneck.**

### Snowflake-style ID internals

A Snowflake-style ID conceptually combines:

~~~text
timestamp | worker ID | sequence
~~~

The timestamp provides approximate ordering, worker ID prevents different generators from producing the same ID in the same time range, and the sequence handles multiple IDs generated by one worker during the same timestamp unit.

### Sequence overflow

If one worker exhausts its sequence space inside one timestamp unit, it must wait for the next unit or use another safe strategy.

Therefore the sequence width is part of capacity planning.

### Worker ID allocation

Worker IDs must themselves be unique. They can be statically assigned, allocated through coordination, or derived from deployment identity depending on the system.

### Clock rollback

If the system clock moves backward, timestamp-based IDs can become unsafe or lose ordering assumptions.

A production implementation should detect rollback and choose a defined policy: wait, use a logical clock, or stop generation rather than silently producing unsafe IDs.

### Interview takeaway

Do not just say “use Snowflake.” Explain the bit fields, worker identity, sequence capacity, and clock behavior.
