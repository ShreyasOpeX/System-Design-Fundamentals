# Database Fundamentals

## SQL vs NoSQL

### Relational / SQL

Tables, relationships, schema, constraints, transactions, and expressive relational queries.

Strong fit for:
- transactional systems
- financial/accounting data
- relational reporting
- strong integrity constraints

### NoSQL

A family of models:

| Model | Typical use |
|---|---|
| Key-value | cache, sessions |
| Document | flexible application objects |
| Wide-column | very large distributed workloads |
| Graph | relationship-heavy queries |

NoSQL does not simply mean faster SQL. Workload and consistency determine the choice.

## ACID

**Atomicity:** all-or-nothing transaction.

**Consistency:** committed state preserves defined database invariants.

**Isolation:** concurrent transactions do not expose intermediate state beyond the chosen isolation guarantees.

**Durability:** committed data survives failures according to the database durability contract.

## Transactions

~~~text
BEGIN
 ↓
operations
 ↓
COMMIT
~~~

On failure:

~~~text
ROLLBACK
~~~

Transactions are used when multiple changes must behave as one logical operation.

## Isolation levels

### Read Uncommitted
Can permit dirty reads.

### Read Committed
Reads committed data, but repeated reads can change.

### Repeatable Read
Repeated reads of the same rows are more stable; exact phantom behavior depends on the database.

### Serializable
Strongest standard isolation, conceptually equivalent to serial execution, but can reduce concurrency.

## Anomalies

**Dirty read:** seeing uncommitted data.

**Non-repeatable read:** same row gives different committed values during one logical operation.

**Phantom read:** a predicate query sees a changed set of rows.

## Locking

Shared locks support readers; exclusive locks protect writes.

**Pessimistic locking:** assume conflicts and lock.

**Optimistic locking:** assume conflicts are less common and detect them using a version.

Example:

~~~sql
UPDATE account
SET balance = ?, version = version + 1
WHERE id = ? AND version = ?;
~~~

Zero updated rows means the version changed first.

## MVCC

Multi-Version Concurrency Control keeps multiple row versions so readers and writers can often proceed with less blocking. Implementation details differ across databases.

## WAL

Write-Ahead Logging records changes in a durable log before corresponding data pages are considered safely persisted. It supports crash recovery and often replication.

## Connection pooling

Creating a DB connection per request is expensive. A pool reuses connections.

Important controls:
- max pool size
- connection timeout
- idle timeout
- max lifetime

An oversized pool can overload the DB.

## Backups

Replication is not a backup. A replica can replicate accidental deletion. Use backups and test restoration.

## Common mistakes

- treating NoSQL as one database
- assuming ACID automatically means distributed global consistency
- making DB pools enormous
- keeping transactions open too long
- ignoring query plans

## Interview point

Start from the invariant:

> What must change atomically, and what concurrent operation must be prevented?

Then choose transactions, constraints, locking, or optimistic concurrency.

## Quick revision

**DB = durable source of truth. Transactions protect invariants. Isolation controls concurrency visibility. MVCC and WAL support these guarantees.**
