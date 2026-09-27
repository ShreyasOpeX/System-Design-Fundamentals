# Distributed Lock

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