# ACID vs BASE

## ACID — The Traditional Guarantee

ACID is the set of properties that guarantee reliable processing of database transactions.

### Atomicity
A transaction is **all-or-nothing**. If any part fails, the entire transaction is rolled back.

```sql
BEGIN;
  UPDATE accounts SET balance = balance - 500 WHERE id = 1;  -- debit
  UPDATE accounts SET balance = balance + 500 WHERE id = 2;  -- credit
COMMIT;

-- If the credit fails, the debit is also rolled back.
-- Money is never lost or duplicated.
```

### Consistency
A transaction brings the database from **one valid state to another**. All data rules (constraints, cascades, triggers) are enforced.

```sql
-- Constraint: balance cannot go negative
ALTER TABLE accounts ADD CONSTRAINT balance_non_negative CHECK (balance >= 0);

-- Transaction attempting to overdraft will fail:
BEGIN;
  UPDATE accounts SET balance = balance - 1000 WHERE id = 1;  -- balance = -500
  -- Constraint violation! Transaction rolls back.
ROLLBACK;
```

### Isolation
Concurrent transactions execute as if they were **sequential** — they don't interfere with each other.

```
Without isolation:
T1: reads balance = 1000
T2: reads balance = 1000
T1: writes balance = 1500 (deposits 500)
T2: writes balance = 500  (withdraws 500) ← WRONG: ignores T1's write
Final balance: 500 instead of 1000

With serializable isolation:
T1 and T2 execute atomically one after the other.
```

See the [Consistency Models](../01-foundations/04-consistency.md) section for SQL isolation levels.

### Durability
Once a transaction is **committed**, it remains so — even if the system crashes. The commit log (WAL) is flushed to durable storage before acknowledging.

```
Client: COMMIT → Database: writes to WAL on disk → Database: OK ✅

Server crashes.
Server restarts.
Database: replays WAL → transaction is still there ✅
```

---

## Isolation Levels (Deep Dive)

SQL provides multiple isolation levels as a performance/correctness trade-off:

### Read Uncommitted
Reads see **uncommitted changes** from other transactions (dirty reads).

```
T1: UPDATE balance = 1500 (not committed yet)
T2: SELECT balance → 1500 (dirty read!)
T1: ROLLBACK → balance is actually still 1000
T2 made a decision based on wrong data! ❌
```

Almost never used. Not supported by PostgreSQL.

### Read Committed (Default in PostgreSQL, Oracle)
Only see **committed data**. No dirty reads.

```
T1: UPDATE balance = 1500 (not committed)
T2: SELECT balance → 1000 (sees original committed value) ✅
T1: COMMIT
T2: SELECT balance → 1500 (now sees committed value) ✅
```

**Still possible:** Non-repeatable reads (reading same row twice gives different values within one transaction).

### Repeatable Read (Default in MySQL InnoDB)
Within a transaction, **same query returns same rows** (no non-repeatable reads).

```
T1: SELECT balance → 1000
T2: UPDATE balance = 1500; COMMIT
T1: SELECT balance → 1000 (still sees original snapshot!) ✅
T1: COMMIT
```

**Still possible:** Phantom reads (new rows inserted by another transaction appear in range queries).

### Serializable
**Strongest isolation**. Transactions execute as if serially. No anomalies possible.

```sql
-- Example: Two transactions simultaneously doing:
-- T1: SELECT COUNT(*) FROM orders WHERE status='active'; → INSERT into orders
-- T2: SELECT COUNT(*) FROM orders WHERE status='active'; → INSERT into orders

-- With Serializable isolation: one transaction blocks until the other completes
-- With Repeatable Read: both might see the same count and both insert
```

**Cost:** Significant performance overhead due to lock contention or MVCC overhead.

### MVCC (Multi-Version Concurrency Control)
Modern databases (PostgreSQL, MySQL InnoDB) use MVCC instead of read locks to implement isolation:
- Each write creates a new **version** of the row
- Readers see a consistent **snapshot** of the database at the start of their transaction
- Readers and writers don't block each other

---

## BASE — The NoSQL Alternative

BASE is the set of properties that NoSQL/distributed databases optimize for, accepting weaker guarantees in exchange for availability and performance.

### Basically Available
The system appears to work most of the time. During failures or partitions, it may return partial, degraded, or stale data — but it returns something.

```
During a partition:
ACID system: Returns error ❌
BASE system: Returns potentially stale data ✅ (but something)
```

### Soft State
The state of the system may change over time, **even without input**. Data may be inconsistent at any point in time as replicas sync.

```
At t=0: Node A has x=5, Node B has x=3 (replica lag)
At t=2: Both nodes have x=5 (converged)

The state changed "on its own" as replication caught up.
```

### Eventually Consistent
Given no new updates, all replicas will **eventually converge** to the same value.

```
Write x=5 to Node A.
Node B still has x=3 for a few milliseconds.
After replication: Node B also has x=5.
```

---

## ACID vs BASE Comparison

| Property | ACID | BASE |
|---------|------|------|
| Consistency | Strong (immediate) | Eventual |
| Availability | Lower (blocks during conflicts) | Higher (always responds) |
| Partition tolerance | Lower (may become unavailable) | Higher |
| Latency | Higher (coordination needed) | Lower |
| Use case | Financial transactions, inventory | Social feeds, analytics |
| Examples | PostgreSQL, MySQL, Oracle | Cassandra, DynamoDB, CouchDB |

---

## When ACID Is Non-Negotiable

### Financial Systems
```
Bank transfer: debit account A, credit account B.
Without atomicity: A debited but B not credited = money lost.
```

### Inventory Management
```
E-commerce checkout:
  1. Reserve 1 unit of product
  2. Create order
  3. Charge payment
Without ACID: Two customers might buy the last unit simultaneously.
```

### Booking Systems (Hotels, Flights)
```
Double-booking prevention requires serializable isolation.
"Select seat X if available" + "Reserve seat X" must be atomic.
```

---

## When BASE Is Acceptable

### Social Media Likes/Views
Being off by a few counts for a few seconds is acceptable.
```
"Like" counter: 10,423 or 10,424? Doesn't matter.
```

### Shopping Cart
User's cart can be eventually consistent across devices.
```
Cart on phone shows 3 items.
Cart on laptop shows 2 items (not synced yet).
Acceptable.
```

### Analytics Dashboards
Real-time dashboards can show data a few seconds old.
```
DAU = 1,234,567 (showing data from 30 seconds ago — fine)
```

---

## Saga Pattern: ACID for Distributed Systems

When you need ACID-like guarantees across multiple services/databases, use the Saga pattern.

A saga is a sequence of local transactions, each publishing events to trigger the next. If a step fails, compensating transactions undo previous steps.

```
Order Service → Payment Service → Inventory Service

If Inventory fails:
  Compensate: refund Payment
  Compensate: cancel Order
```

See [Saga Pattern](../06-microservices/05-saga-pattern.md) for full details.

---

## Key Takeaways

1. **ACID guarantees correctness** at the cost of availability and latency
2. **BASE guarantees availability** at the cost of consistency
3. **The right choice depends on your use case** — money needs ACID, social feeds can use BASE
4. **MVCC** allows readers and writers to proceed concurrently in ACID databases
5. **Most large systems use both** — SQL (ACID) for critical transactions, NoSQL (BASE) for high-throughput reads
