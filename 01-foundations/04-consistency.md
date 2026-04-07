# Consistency Models

## What Is a Consistency Model?

A consistency model defines the **rules about when a write becomes visible to readers** in a distributed system. Different consistency models offer different trade-offs between correctness and performance/availability.

---

## The Consistency Spectrum

```
Strong ◄────────────────────────────────────► Weak
  │                                              │
Linearizability → Sequential → Causal → Eventual
(Strictest)                              (Weakest)
```

Stronger consistency = easier to reason about, but higher latency and lower availability.
Weaker consistency = better performance, but applications must handle anomalies.

---

## 1. Linearizability (Strong Consistency)

The strongest consistency model. Once a write completes, **all subsequent reads** from any node must return that value. The system behaves as if there is only one copy of the data.

```
Timeline:
  t1: Client A writes x = 5
  t2: Client B reads x  → must return 5 (or later value)
  t3: Client C reads x  → must return 5 (or later value)
```

**Key property:** Every operation appears to take effect at a single point in time. The system is indistinguishable from a non-distributed (single-node) system.

**Cost:** Requires coordination between nodes (Paxos, Raft). Higher latency. Not available during partitions.

**Used by:** Google Spanner, etcd, Zookeeper, HBase

---

## 2. Sequential Consistency

All nodes see operations in the **same order**, but that order doesn't have to match real time. Each process's operations appear in the order they were issued.

```
Process A: writes x=1, then x=2
Process B: reads x → sees 1, then 2 (in order)
           but NOT 2 then 1

This is valid under sequential consistency:
Real time: A writes x=1, B reads x=3, A writes x=2
Seen by C: x=1, x=2, x=3 (any total order that preserves per-process order)
```

Weaker than linearizability because it doesn't require real-time ordering.

**Used by:** Some multi-processor systems, certain distributed databases

---

## 3. Causal Consistency

Operations that are **causally related** must be seen in the same order by all nodes. Concurrent (unrelated) operations may be seen in different orders on different nodes.

```
A posts a message: "Question: What is 2+2?"
B replies: "Answer: 4"

All nodes must see the question BEFORE the answer.
But concurrent unrelated posts can appear in any order.
```

**Causal relationships:**
- A reads a value written by B → A's subsequent writes are causally dependent on B's write
- Messages in a thread are causally ordered

**Tools to implement:** Vector clocks, version vectors

**Used by:** MongoDB (causal sessions), some CRDTs

---

## 4. Eventual Consistency

If no new updates are made, **eventually** all nodes will converge to the same value. No guarantee about how long this takes.

```
t1: Node A has x = 5
    Node B has x = 3 (stale)

Read from A: x = 5 ✅
Read from B: x = 3 (stale, but valid under eventual consistency)

t2 (later): Both nodes synced
Read from A: x = 5 ✅
Read from B: x = 5 ✅
```

**The problem:** The window of inconsistency can vary from milliseconds to minutes. Applications must be tolerant of stale data.

**Real-world example:** DNS propagation. When you update a DNS record, it takes minutes to hours to propagate globally.

**Used by:** DynamoDB (default), Cassandra, CouchDB, Amazon S3

---

## 5. Read-Your-Writes Consistency

A user always sees their own writes. You might not see other users' recent writes, but you always see your own.

```
User posts a photo.
User immediately navigates to their profile.
They should see their own photo. ✅
```

Without this guarantee, a user might post something and immediately not see it — which is very confusing UX.

**Implementation:** Route the same user's reads and writes to the same replica, or use sticky sessions, or read from the primary after a write.

**Used by:** Most social media apps as a minimum consistency guarantee

---

## 6. Monotonic Read Consistency

Once a client reads a value, subsequent reads by the same client will never return an older value.

```
t1: Client reads x = 5
t2: Client reads x → must return 5 or higher (never 3)
```

Without this, a client might read a newer value, then a stale replica returns an older value — time appears to go backwards.

**Implementation:** Route reads from the same client to the same replica, or track which replica version the client last read.

---

## 7. Monotonic Write Consistency

Writes from a single client are applied in the order they were issued.

```
Client issues: write(x, 1), then write(x, 2)
System must apply them in that order.
```

Without this, a later write might be overwritten by an earlier one.

---

## Consistency in SQL Databases (Isolation Levels)

SQL databases have their own consistency spectrum called **isolation levels**, which govern what anomalies are visible to concurrent transactions.

| Isolation Level | Dirty Read | Non-Repeatable Read | Phantom Read |
|----------------|------------|---------------------|--------------|
| READ UNCOMMITTED | ✅ Possible | ✅ Possible | ✅ Possible |
| READ COMMITTED | ❌ Prevented | ✅ Possible | ✅ Possible |
| REPEATABLE READ | ❌ Prevented | ❌ Prevented | ✅ Possible |
| SERIALIZABLE | ❌ Prevented | ❌ Prevented | ❌ Prevented |

**Anomalies explained:**
- **Dirty Read**: Reading data written by an uncommitted transaction
- **Non-Repeatable Read**: Re-reading the same row returns different data (another transaction committed between reads)
- **Phantom Read**: Re-running a query returns different rows (another transaction inserted/deleted between reads)

Most databases default to `READ COMMITTED`. PostgreSQL's default is `READ COMMITTED`. MySQL InnoDB defaults to `REPEATABLE READ`.

---

## Choosing the Right Consistency Model

| Use Case | Recommended Model |
|----------|------------------|
| Bank transfers | Linearizability (strong) |
| User profile display | Read-your-writes |
| Social media feed | Eventual consistency |
| Shopping cart | Eventual (with merge on conflict) |
| Comment threads | Causal consistency |
| Like/view counters | Eventual consistency |
| Distributed locks | Linearizability |
| Search indexes | Eventual consistency |

---

## Conflict Resolution in Eventual Consistency

When two nodes independently update the same value, a conflict arises. Common resolution strategies:

### Last Write Wins (LWW)
Use timestamps to pick the latest write. Simple but can lose data if clocks are not perfectly synchronized.

### Multi-Value (Siblings)
Store both conflicting values and surface the conflict to the application or user.
*Used by: CouchDB, Riak*

### CRDTs (Conflict-free Replicated Data Types)
Data structures mathematically designed to merge without conflicts. Examples:
- **G-Counter**: Only increments (counters)
- **LWW-Register**: Last write wins register
- **OR-Set**: Add/remove set with unique tags

*Used by: Redis (some types), Riak, collaborative editors like Google Docs*

---

## Key Takeaways

1. **Stronger consistency = higher latency + lower availability**
2. **Eventual consistency** is common in large-scale systems because it allows availability during partitions
3. Many systems offer **tunable consistency** — choose per operation
4. Applications built on eventual consistency must handle **stale reads** and **conflict resolution**
5. For user-facing writes, at minimum implement **read-your-writes** consistency to avoid confusing UX
