# Distributed ID Generator

## Problem
Many services need unique IDs without asking one central database sequence for every ID.

Requirements may include uniqueness, high throughput, low latency, approximate time ordering, and decentralized generation.

## Options
**Database sequence:** simple and ordered, but centralized.

**UUID:** decentralized and easy, but large/random IDs can be less index-friendly.

**Snowflake-style:** timestamp | worker ID | sequence. Different workers can generate IDs independently.

## Why it scales
Worker identity separates generators; sequence handles multiple IDs in the same time window.

## Clock rollback
Time-based IDs must handle clock rollback. Mitigations include NTP, detecting rollback, waiting, logical adjustment, or stopping generation when safety cannot be guaranteed.

## Base encoding
Numeric IDs can be Base62 encoded for compact user-facing identifiers.

## Trade-offs
| Approach | Strength | Weakness |
|---|---|---|
| DB sequence | simple | centralized |
| UUID | decentralized | large/random |
| Snowflake | scalable/sortable | clock/worker coordination |

## Interview point
Explain worker ID, sequence overflow, timestamp behavior, and clock rollback instead of only saying “use Snowflake”.

## Quick revision
**Distributed ID = unique generation without a single centralized bottleneck.**