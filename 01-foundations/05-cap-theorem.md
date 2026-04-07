# CAP Theorem

## The Theorem

Proposed by Eric Brewer in 2000 and formally proven by Gilbert & Lynch in 2002:

> **In any distributed data store, you can only guarantee two of the following three properties simultaneously:**
> - **C**onsistency
> - **A**vailability
> - **P**artition Tolerance

```
            Consistency
               /\
              /  \
             /    \
            /  CA  \
           /        \
          /          \
         /────────────\
        / CP        AP \
       /________________\
  Partition          Availability
  Tolerance
```

---

## Defining the Three Properties

### Consistency (C)
Every read receives the **most recent write** or an error. All nodes in the distributed system see the same data at the same time.

This is **not** the same as ACID consistency. CAP consistency = **linearizability**.

```
Client A writes: x = 5
Client B reads:  x = ?

Consistent system: x = 5 ✅
Inconsistent:      x = 3 (stale) ❌
```

### Availability (A)
Every request receives a **response** (not necessarily the latest data) — the system never returns an error or times out due to the unavailability of nodes.

```
Node 1 is down.

Available system:   Node 2 responds with data (may be stale) ✅
Unavailable system: Request times out or returns error ❌
```

### Partition Tolerance (P)
The system **continues to operate** even when network partitions occur — i.e., when messages between nodes are lost or delayed.

```
┌──────────┐         ┌──────────┐
│  Node A  │ ─ ✂ ─  │  Node B  │
└──────────┘         └──────────┘
  Network partition between A and B
```

---

## Why You Must Choose P

In real distributed systems, **network partitions are inevitable**. Hardware fails, switches drop packets, datacenters lose connectivity. A system that can't tolerate partitions can't be distributed.

Therefore, the real choice is between:
- **CP** — Consistency + Partition Tolerance
- **AP** — Availability + Partition Tolerance

The "CA" category (Consistent + Available but not Partition Tolerant) only applies to single-node or tightly coupled systems — not true distributed systems.

---

## CP Systems — Consistency + Partition Tolerance

When a partition occurs, a CP system **blocks or returns errors** rather than serving stale data.

```
                  Network Partition
                  ─────────────────
Client → Node A  ✂  Node B (replica)

CP behavior: Node A refuses to respond until
             it can confirm Node B is in sync
             OR returns an error.
```

**Examples:**
- **HBase** — refuses reads/writes during partition
- **Zookeeper** — stops serving if quorum is lost
- **MongoDB** (with strong reads) — primary-only reads
- **Redis** (with Redlock) — distributed lock behavior

**Use when:** Financial systems, inventory management, any system where correctness > availability

---

## AP Systems — Availability + Partition Tolerance

When a partition occurs, an AP system **continues to serve requests** from potentially stale data, achieving eventual consistency.

```
                  Network Partition
                  ─────────────────
Client → Node A  ✂  Node B (replica)

AP behavior: Both Node A and Node B continue
             serving requests independently.
             They reconcile when partition heals.
```

**Examples:**
- **Cassandra** — multi-master, always available
- **DynamoDB** — eventual consistency by default
- **CouchDB** — replication with conflict resolution
- **DNS** — always responds, may have stale records

**Use when:** Social media feeds, product catalogs, shopping carts, DNS

---

## Real-World Examples

### Amazon DynamoDB (AP by default)
DynamoDB prioritizes availability. During a partition, nodes continue serving requests even with potentially stale data. You can opt into stronger consistency at higher latency cost.

```
Write to DynamoDB:
  → Succeeds immediately (written to 1 node)
  → Propagates to replicas asynchronously

Eventually consistent read: May return old value
Strongly consistent read:  Waits for quorum (higher latency)
```

### Apache Cassandra (AP)
Cassandra uses a "last write wins" strategy with vector clocks. During partitions, all nodes remain writable. Conflicts are resolved after the partition heals.

**Tunable consistency:** Cassandra lets you configure consistency per query:
- `ANY` — lowest consistency, highest availability
- `ONE` — reads/writes succeed if 1 replica responds
- `QUORUM` — majority of replicas must agree (N/2 + 1)
- `ALL` — all replicas must agree (highest consistency)

### HBase (CP)
HBase is built on HDFS with a single Region Server owning each partition. If the Region Server is unreachable, that data is unavailable. No stale reads are possible.

### Google Spanner (pushing CP boundaries)
Spanner uses GPS clocks and atomic clocks (`TrueTime`) to achieve external consistency while remaining available across global datacenters. It effectively challenges the theorem by using synchronized time to minimize uncertainty windows.

---

## Misconceptions About CAP

### "CA is a valid option"
No. In a distributed system, partitions will occur. Saying "CA" just means your system becomes unavailable or inconsistent during partitions — which is usually worse.

### "You have to pick one, forever"
No. Modern systems allow **tunable consistency**. Cassandra, DynamoDB, and others let you configure per-operation how consistent you need the response to be.

### "CAP covers everything"
No. CAP doesn't model:
- Latency (PACELC extends this)
- Partial failures (some nodes fail, not the network)
- Byzantine failures (nodes behave maliciously)

---

## CAP in Interviews

When asked "which database would you use?", mention CAP to frame your choice:

> "For a payment system, I'd choose a CP database like PostgreSQL or CockroachDB because correctness is critical — I'd rather return an error than show a user an incorrect balance."

> "For a social media 'like' counter, I'd use an AP database like Cassandra. It's fine if the count is off by a few milliseconds. Availability is more important."

---

## Summary Table

| Property | CP | AP |
|----------|----|----|
| Consistency | ✅ Strong | ❌ Eventual |
| Availability | ❌ May block | ✅ Always responds |
| Partition behavior | Rejects writes/reads | Serves stale data |
| Examples | HBase, Zookeeper, CockroachDB | Cassandra, DynamoDB, CouchDB |
| Best for | Financial, inventory, auth | Social feeds, analytics, DNS |
