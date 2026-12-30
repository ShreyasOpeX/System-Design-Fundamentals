# Database and JPA — Interview Question Bank

[Question bank home](README.md) · [Database fundamentals](../03-databases/database-fundamentals.md) · [Transactions and isolation](../03-databases/transactions-isolation.md)

JPA (Jakarta Persistence) defines an object-relational persistence API; Hibernate is a leading implementation. The following answers use PostgreSQL and Spring Data JPA/Hibernate as illustrative examples, not guarantees shared by every database or provider.

## Core interview questions

### 1. Explain first-level vs second-level cache in Hibernate.

**Interview answer:** The first-level cache is the persistence context scoped to an EntityManager/Session. It tracks managed entities by identity and supports dirty checking. The second-level cache is optional, shared across persistence contexts via a configured cache provider; it stores cached entity/collection state subject to mapping and concurrency strategy. Neither is the same as the database's page cache.

| Property | First-level cache | Second-level cache |
|---|---|---|
| Scope | One persistence context | SessionFactory-level regions, possibly distributed provider |
| Enabled | Inherent to stateful JPA context | Explicit provider/configuration and suitable mappings |
| Stored | Managed entity identity/state | Cached persistent state, collection/natural ID data as configured |
| Lifetime | Context lifetime; often transaction-scoped in Spring | Provider expiry/eviction/invalidation policy |
| Cross-instance | No | Only if provider/configuration supports it |

~~~java
// Within a single persistence context (illustrative):
Product first = entityManager.find(Product.class, 10L);
Product second = entityManager.find(Product.class, 10L);
// Usually same managed Java object for this identity.
// Persistence context tracks it; it need not run another find SELECT.
~~~

- A JPQL query may still issue SQL even when the entities already exist in first-level cache, because it must determine matching rows.
- Second-level caching can help read-mostly product reference data shared across sessions. It is unsuitable as a blind source of truth for rapidly changing inventory or balances.
- Query cache is a separate optional mechanism for query results; behavior depends on Hibernate version and configuration. Cache invalidation and external SQL updates matter.
- When processing large batches, periodically flush and clear as appropriate to prevent the first-level context growing indefinitely. Clearing detaches entities; it does not commit the transaction.
- Compare with Redis application cache: Hibernate manages ORM persistence/cache semantics; Redis is a separate system whose application-level keys and consistency must be designed.

### 2. What is the N+1 problem?

**Interview answer:** N+1 occurs when one query loads N parent records, then accessing associations triggers N additional queries. This increases round trips, pool pressure and total DB work even when each individual query is fast.

Example: read 100 orders and print each customer's name. With lazy customer association, one order query plus up to 100 separate customer loads can occur (fewer if customer identities repeat or cache/batching helps).

~~~java
List<Order> orders = orderRepository.findAll();
for (Order order : orders) {
    System.out.println(order.getCustomer().getName());
}
~~~

Possible fixes:

- Use an intentional fetch join for an association needed by the use case.

~~~java
@Query("select o from Order o join fetch o.customer where o.status = :status")
List<Order> findOrdersWithCustomer(@Param("status") OrderStatus status);
~~~

- Entity graphs describe per-query fetch plans; DTO projections select just required fields.
- Batch fetching reduces repeated trips by loading several associated IDs in one query; it does not inherently produce exactly one query.
- Avoid globally changing all associations to EAGER. Eager loading may still issue secondary queries and can retrieve excessive data.
- Joining multiple to-many associations can multiply rows; collection fetch joins and pagination require care. Page parent IDs first then fetch associated data or use an appropriate projection.

**Diagnosis:** enable SQL statistics/logging selectively in a controlled setting, inspect trace span counts and total SQL time, compare query count and rows returned before/after. Test with realistic parent count and associations; never log sensitive bind values indiscriminately.

### 3. How do you identify and optimize a slow query?

**Interview answer:** First measure whether the bottleneck is SQL execution, connection wait, lock wait, data transfer or application code. Then optimize query shape, indexes, schema/access pattern, transaction scope and resources. Only consider caching, vertical scaling, replicas and sharding for the remaining measurable bottleneck.

- Trace a slow request: if 650 ms is pool wait and SQL takes 80 ms, the query itself is not the main delay.
- Find expensive SQL using slow-query logs, aggregated DB statement statistics and query timings. Check frequency: a 10 ms query repeated 1,000 times can dominate a request.
- Inspect the execution plan. In PostgreSQL, EXPLAIN estimates a plan; EXPLAIN ANALYZE actually executes it. Use it on safe queries with realistic data and controlled load.
- Compare estimated/actual rows, sequential vs index scans, join type, sorting, buffers/disk reads, spill and lock/connection wait separately.
- Reduce unnecessary columns/rows, eliminate N+1, rewrite predicates to allow useful index access, choose keyset pagination where appropriate and batch work.
- Check selective composite indexes, statistics, unused indexes, long transactions, resource saturation and maintenance. Re-measure latency, throughput and write overhead.

~~~sql
-- Query shape
SELECT id, created_at, total
FROM orders
WHERE customer_id = 101
ORDER BY created_at DESC, id DESC
LIMIT 20;

-- Candidate index (validate with measured plan)
CREATE INDEX idx_orders_customer_time
ON orders (customer_id, created_at, id);
~~~

A sequential scan is not always bad. If a query reads most of a small table, the optimizer may correctly prefer it. Indexes add storage/write amplification, so validate actual workload before adding many. Do not start by adding read replicas or sharding: they do not repair inefficient execution and can complicate correctness. The full [ten-step optimization hierarchy](../03-databases/database-fundamentals.md) covers the escalation path.

### 4. How do you handle concurrent updates to the same row?

**Interview answer:** Identify the business invariant first. Use an atomic conditional mutation where possible, optimistic version checks for low contention, pessimistic row locks where conflicts must be serialized, or a suitable serializable transaction for multi-row invariants. Protect the invariant in the authoritative database, not just the application.

Suppose available stock = 1. Two buyers read 1 and both write 0. If each believes it reserved one item, the business oversold even though the final numeric value is 0.

~~~sql
UPDATE inventory
SET available = available - 1
WHERE sku_id = :sku AND available >= 1;
~~~

- Check affected row count: 1 means reservation succeeded; 0 means the predicate was not satisfied (or row missing). Store a reservation record in the same transaction where needed.
- Optimistic locking with JPA @Version detects a concurrent change on update.

~~~java
@Entity
class Inventory {
    @Id
    private Long id;
    private int available;
    @Version
    private Long version;
}
~~~

- A conflicting flush/commit can raise OptimisticLockException (or Spring translated exception). Retry the whole transaction from a fresh context if business policy permits; never retry with stale entities and unlimited attempts.
- Pessimistic locking requests a database lock, e.g. LockModeType.PESSIMISTIC_WRITE or SELECT FOR UPDATE, with transaction scope and timeout. Use consistent lock order, keep transactions short.
- A version on one row does not automatically protect multi-row constraints. Use an appropriate DB constraint, guard row/lock or serializable isolation with retries.
- In a distributed service, local synchronized/mutex only protects one JVM. Database-level enforcement works across replicas accessing the same owner.

## Related interview questions

### 5. Explain ACID and transaction isolation with real examples.

**Interview answer:** Atomicity groups changes into all-or-nothing; consistency preserves declared invariants when transactions are valid; isolation controls how concurrent transactions observe each other; durability protects acknowledged commits under configured recovery guarantees.

- Dirty read: read uncommitted changes that may roll back.
- Non-repeatable read: a row changes between two reads in one transaction.
- Phantom: a repeated predicate finds a new/removed qualifying row.
- Lost update: one transaction overwrites another's work from stale data.
- Write skew: transactions read a shared invariant but update separate rows, violating it under certain snapshots.

| Level (SQL concept) | Broad intent |
|---|---|
| Read uncommitted | Weak isolation; some engines treat as read committed |
| Read committed | No dirty reads; later statements may see new commits |
| Repeatable read | Stable repeated reads according to engine semantics |
| Serializable | Concurrent result equivalent to some serial order; transactions may abort/retry |

PostgreSQL Read Committed uses a statement snapshot, while its Repeatable Read uses a stable transaction snapshot and can still permit serialization anomalies such as write skew. Do not assume every engine implements each level identically. Stronger isolation has coordination/retry costs. Use the appropriate invariant, not the highest level by default.

### 6. Optimistic vs pessimistic locking — when should you use each?

**Interview answer:** Optimistic locking assumes conflicts are relatively uncommon and detects stale writes using a version; pessimistic locking reserves conflicting access in the DB before modifying data. Pick based on contention, transaction duration and invariant scope.

- Optimistic version 7: two clients read it. A updates and increments to 8. B's update conditioned on version 7 affects zero rows and conflicts. Business logic must re-read, recompute and retry or return conflict.
- Pessimistic lock: A selects a row FOR UPDATE in a transaction. B competing for conflicting lock waits or receives a timeout depending on policy. A's commit releases its locks.
- Pessimistic suits short, high-contention operations requiring serialized access, but lock waits and deadlocks may reduce throughput. Avoid holding a row lock across calls to external services.
- Optimistic suits read-heavy updates but many concurrent retries can overwhelm a hot row. For decrementing stock, a direct conditional SQL update may be simpler than either explicit lock pattern.
- For both, test multiple app instances, failure/retry and boundary conditions; lock acquisition is not a replacement for database constraints.

### 7. What is @Transactional? Why might it not work on a self-invocation?

**Interview answer:** Spring's declarative transaction management typically uses an AOP proxy around eligible method invocations. The proxy begins/joins a transaction, invokes the target, and commits/rolls back according to outcome and policy. A direct self-invocation normally does not traverse the proxy in standard proxy mode.

~~~java
@Service
class OrderService {
    public void outer() {
        inner(); // direct self-call: normally no new proxy interception
    }
    @Transactional
    public void inner() {
        // database operations
    }
}
~~~

- If outer already runs in a transaction, inner still executes in that context, but its own propagation/rollback configuration is not separately applied by the self-call.
- Prefer structuring transaction boundaries on externally called service methods; move a separately transactional operation to another Spring bean or use TransactionTemplate where appropriate.
- Default Spring rollback convention typically includes unchecked exceptions and Errors; checked exceptions need configured rollback rules unless your setup changes defaults. Catching an exception may prevent intended rollback, or the transaction may already be marked rollback-only.
- Transaction scope is normally thread-bound for imperative JDBC/JPA; launching async work does not automatically propagate that context.
- Keep business transactions short and do not assume a network call to another service participates in the local DB transaction.

### 8. REQUIRED vs REQUIRES_NEW vs NESTED transaction propagation?

**Interview answer:** REQUIRED joins an existing transaction or creates one; REQUIRES_NEW suspends the outer context and starts an independent transaction; NESTED uses nested/savepoint behavior where supported by the transaction manager and resource.

- Example: order creation and order items normally share REQUIRED so both commit or roll back together.
- REQUIRES_NEW audit entry can commit independently even if order creation rolls back. Use only when intentional; it is unsuitable for records that must be atomic with the order.
- Independent transactions may acquire additional connections while the outer one holds its connection. Excessive REQUIRES_NEW at high concurrency can exhaust the pool or create locks.
- NESTED can roll back to a savepoint while the outer transaction proceeds, depending on support; JPA persistence context semantics and JDBC savepoints need careful attention.
- Transaction isolation and timeouts apply when a new transaction begins; don't assume an inner REQUIRED method overrides the outer transaction.
- In default proxy mode, calls must pass through the relevant interceptor as in question 7.

### 9. What is the persistence context, and how do persist, merge, flush and commit differ?

**Interview answer:** A persistence context maintains managed entity identity and detects changes. Persist makes a new entity managed; merge copies state into a managed instance and returns it; flush synchronizes pending changes to SQL within the transaction; commit determines the durable transaction outcome according to configuration.

- New/transient: ordinary object not managed. Managed: associated with context. Detached: no longer managed. Removed: scheduled for deletion.
- In a transaction, changing managed entity fields can be detected at flush without explicit repository save. It still needs a successful commit.
- merge returns the managed result; the supplied detached object does not automatically become the managed instance. Take care not to overwrite current values from stale partial objects.
- Flush can execute INSERT/UPDATE/DELETE before commit; constraints or locking failures can surface then. A later rollback can undo those uncommitted changes.
- Identity-generated IDs may require INSERT earlier than expected, depending on provider/strategy. Do not assume every SQL statement waits for commit.
- Bulk JPQL or native DML may bypass ordinary dirty checking and leave managed entities stale; coordinate context clear/refresh and version handling deliberately.

### 10. Explain LAZY vs EAGER fetching and LazyInitializationException.

**Interview answer:** LAZY defers fetching an association until needed, subject to JPA/provider behavior. EAGER requests that the association be fetched as part of loading, not necessarily a single joined SQL statement. LazyInitializationException occurs when an uninitialized Hibernate proxy/collection is accessed outside its usable persistence context.

- Model associations according to access patterns rather than globally setting all relationships eager.
- Load what the DTO/API needs inside the transaction using fetch joins, entity graphs, batch fetch or projections. Do not return managed entities and let JSON serialization accidentally traverse the graph.
- Opening a context across a web request can conceal lazy loads and N+1; it is not a substitute for intentional fetch plans and transaction boundaries.
- Avoid paginating a collection fetch join blindly; row multiplication can complicate result limits. Page root IDs and load children separately if appropriate.
- Test with data volume and inspect actual generated SQL, not just annotation settings.

### 11. What are cascade types and orphan removal?

**Interview answer:** Cascading propagates selected persistence operations from an entity to associated entities; orphanRemoval deletes a dependent entity when it is removed from an owning relationship according to mapping semantics. They should reflect lifecycle ownership.

- Example: an Order owns OrderItem rows; cascading persist may be reasonable, and removing an item before the order is finalized may remove the dependent if the domain permits.
- An Order references Customer. Deleting an order should not delete a customer shared with other orders; avoid cascading REMOVE across shared associations.
- Cascading JPA operations is not the same as database ON DELETE CASCADE; their execution and persistence-context behavior differ.
- For bidirectional relationships, update both sides in memory, and know which side owns the join column.
- Use explicit constraints and authorization for deletion; production historical records often require retention, status or tombstones rather than hard delete.

### 12. How do indexes work, and when can an index make performance worse?

**Interview answer:** An index provides an alternative path to locate rows. Ordered B-tree-style indexes help with selective equality/range and sorting; composite keys are ordered tuples. They cost storage, write amplification and maintenance.

- Example index on (tenant_id, created_at, id) supports one tenant's ordered timeline. A query across all tenants by created_at alone may not efficiently use the leading ordering, depending on engine/plan.
- A covering index can avoid extra row access under suitable query and visibility rules. A low-selectivity index on a common boolean may be less useful than scanning or a selective partial index.
- Applying a function to an indexed column or implicit type conversion may prevent a normal index access path; use suitable predicates or expression index where supported.
- Check EXPLAIN rather than assume. Creating too many indexes makes inserts/updates slower and consumes memory/disk.
- Remove unused indexes cautiously after observing real workload; unique constraints or foreign-key maintenance implications may matter.
- For large tables plan online/concurrent creation as supported and monitor locks/replication lag.

### 13. How do OFFSET pagination and keyset pagination differ?

**Interview answer:** OFFSET asks the database to skip N ordered rows before returning the page; deep offsets may cost increasing work and shifting data can cause missing/duplicate results. Keyset pagination continues from the last ordered key and usually benefits from matching indexes.

~~~sql
SELECT id, created_at, total
FROM orders
WHERE customer_id = :customer
  AND (created_at, id) < (:last_time, :last_id)
ORDER BY created_at DESC, id DESC
LIMIT 20;
~~~

- Use a deterministic ordering and unique tie-breaker (id), not timestamp alone.
- Return an opaque cursor containing validated ordering values and query context. Ensure authorization and filters remain the same.
- Keyset is efficient for next/previous navigation, but direct jump to arbitrary page is harder; mutable ordering fields can still shift items and require appropriate snapshot semantics.
- Count queries may also be expensive; if total count isn't required, consider a bounded slice. Validate plan and indexes under realistic volume.

### 14. What is connection pooling, and how do you diagnose pool exhaustion?

**Interview answer:** A pool reuses limited DB connections across requests, amortizing connection setup and bounding database concurrency. Exhaustion means all available connections are busy while more callers wait; raising pool size without measuring DB capacity can worsen contention.

- HikariCP (common in Spring Boot) tracks active, idle, pending and acquisition timing. Check query duration, transaction length, leaks, thread dumps, DB wait events and connection limits.
- 10 app replicas × pool size 20 can open up to 200 connections; account for every instance, migrations and other services.
- Little's law: 200 requests/s with average 100 ms connection residence requires about 20 in-flight connections in steady state under simplified assumptions; use headroom and load tests, not a universal formula.
- Fix leaks, long transactions, costly queries and downstream calls inside transactions. Limit request concurrency/batches, use proper acquisition deadlines.
- A database may be CPU/disk/lock-bound. Increasing connections can increase queueing rather than useful throughput. Diagnose before scaling.

### 15. How do you detect and handle deadlocks?

**Interview answer:** A deadlock occurs when transactions wait cyclically for resources locked by one another. The database detects the cycle and normally aborts a victim. The app should roll back the failed transaction and retry only if safe.

- Example: transaction A locks accounts 1 then 2; B locks account 2 then 1. Each waits for the other's lock.
- Standardize lock order, e.g. always ascending account ID; keep transactions short and narrow.
- Inspect engine deadlock reports, lock waits and query/transaction traces. A long lock wait is not necessarily a deadlock; there may be no cycle.
- Retry from a new transaction after bounded backoff/jitter and reread state; do not continue an aborted transaction or repeat an external irreversible operation without idempotency.
- A distributed locking service can introduce similar cycles and lease failure; use the database owner when invariant is local.

### 16. When would you use Spring Data JPA vs JDBC or native SQL?

**Interview answer:** JPA is valuable for domain entity lifecycles, associations and transactional CRUD. JDBC/native SQL can be better for explicitly tuned bulk mutations, complex analytics or SQL-specific capabilities. Both can participate in correctly configured database transactions; choose per workload.

- JPA: rich modeling, dirty checking and query abstraction; watch N+1, unexpected flushes, change tracking memory and generated queries.
- JDBC/native: precise statements, batching and fewer managed-object costs; developer owns mapping, parameter binding and correctness. Use prepared parameters, not string concatenation.
- Example: reserve stock with atomic conditional update in JDBC or a modifying repository query rather than read/update stale entities. Clear/refresh affected persistence context where necessary.
- For bulk inserts, configure batching compatible with ID generation and driver; measure round trips and memory. Periodic flush/clear within bounded transactions can help large imports.
- Do not consume all DB resources with one giant operation. Batch and checkpoint when atomic whole-job semantics are not required.

### 17. How do read replicas, sharding and database-per-service differ?

**Interview answer:** Read replicas copy data for read capacity/availability; sharding divides data ownership across nodes; database-per-service means each service owns its domain data and transaction boundary. They solve different problems.

- A slow query should first be diagnosed and optimized. A replica can reduce primary read load but a single inefficient query remains inefficient. Read-after-write routes may require the primary or freshness mechanism.
- Sharding addresses measured storage or write capacity, with routing, skew, cross-shard queries, rebalancing and transaction complexity. Local table partitioning can aid maintenance/pruning without distributing machines.
- Database-per-service does not mean every service needs a separate physical machine; ownership/access contracts and isolation boundaries are the critical design properties.
- Cross-service reads use API composition, derived materialized views or analytical pipelines. Avoid treating every service DB as a shared schema.
- Choose mechanisms based on measured bottleneck and consistency requirements; see [sharding](../03-databases/sharding.md) and [replication](../03-databases/replication.md).

### 18. How do you deploy a database schema change with no avoidable downtime?

**Interview answer:** Use backward-compatible expand-and-contract migrations. Add new structures without breaking existing code, backfill safely, deploy compatible application versions, switch usages after verification and remove old structures only once no active readers/writers need them.

- Example rename a column: add new column; deploy compatible write/read behavior; backfill in bounded batches; validate completeness; switch reads; after rollback window remove old column.
- Do not execute a blocking table alteration blindly during high traffic. Check lock requirements, migration execution plans, table size, replica lag, disk headroom and engine support.
- Use versioned migrations (e.g. Flyway) with controlled execution and migration locking. Coordinate app rollout with schema compatibility; multiple replicas should not run conflicting migrations.
- A rollback of application code does not automatically reverse a schema or data change. Plan forward fixes, backups and tested restore.
- Validate on representative data; alert on lock waits, error rates and p99 during backfill. Stop/throttle backfill when user SLOs burn.

## Further reading

- [Hibernate ORM user guide](https://docs.hibernate.org/stable/orm/userguide/html_single/) (select the version in use)
- [Spring declarative transaction management](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative.html)
- [PostgreSQL execution plans](https://www.postgresql.org/docs/current/using-explain.html)
- [PostgreSQL transaction isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
- [Database optimization hierarchy](../03-databases/database-fundamentals.md)
