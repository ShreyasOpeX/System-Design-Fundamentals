# Distributed Lock

## Architecture Diagram

```mermaid
flowchart LR
    A[Worker A] --> L[Lock / Lease Service]
    B[Worker B] --> L
    L --> R[(Redis / Coordination Store)]
    L -->|grant| A
    L -->|reject / wait| B
    A --> CS[Critical Section]
    CS --> DB[(Shared Resource)]
    A --> REL[Release / Renew]
    REL --> L
```


## Problem
Multiple processes may attempt the same exclusive operation. A distributed lock coordinates ownership.

## Lifecycle
ACQUIRE → RENEW lease → CRITICAL SECTION → RELEASE.

## Lease/TTL
A lock should expire if the owner crashes. But TTL alone does not solve stale-owner problems.

## Stale owner problem
A gets token 10, pauses, lease expires, B gets token 11, then A resumes and writes. The old owner may still act.

## Fencing tokens
Give each successful acquisition a monotonically increasing token. The protected resource rejects stale tokens.

## Implementations
Common coordination systems include Redis, etcd, ZooKeeper, and Consul. Guarantees depend on the implementation.

## When not to use it
If a DB transaction or row lock already protects the invariant, a distributed lock can be unnecessary complexity.

## Common mistakes
No expiration; releasing another owner's lock; assuming lease expiration stops the old process; ignoring fencing; locking work that a local transaction can protect.

## Quick revision
**A distributed lock coordinates ownership; fencing protects the resource from stale owners.**

## Why a lock needs ownership

A lock should not be released merely because a caller knows the lock key.

A safer pattern associates the lock with an owner token:

Acquire → owner token → renew → release only if owner still matches.

Otherwise a delayed process could accidentally release a lock acquired by another worker.

## Lease expiration is not cancellation

Suppose Worker A acquires a lease and pauses because of a long GC pause. The lease expires and Worker B acquires the lock.

Worker A can later resume and continue its critical section.

This is why fencing tokens are important for critical shared resources.

## When a DB lock is enough

If the invariant is entirely inside one relational database, a transaction and row-level locking may be simpler and safer than adding Redis or another distributed lock service.

Use distributed coordination when ownership spans resources or processes that cannot be protected by one local transaction.
