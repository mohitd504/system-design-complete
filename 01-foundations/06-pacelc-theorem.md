# PACELC Theorem

## The Limitation of CAP

CAP theorem only describes system behavior **during a network partition**. But what about normal operation when there's no partition? CAP is silent about this.

The PACELC theorem, proposed by Daniel Abadi in 2012, extends CAP to address this gap.

---

## PACELC Defined

> **If there is a Partition (P), a system must trade off between Availability (A) and Consistency (C);**
> **Else (E), when the system is running normally, it must trade off between Latency (L) and Consistency (C).**

```
P → A or C   (same as CAP)
E → L or C   (NEW: latency vs consistency during normal operation)
```

This is the key insight: **even without failures, achieving strong consistency requires coordination between nodes, which adds latency.**

---

## Why Consistency Costs Latency

To guarantee strong consistency (linearizability), a write must be confirmed by multiple nodes before returning to the client:

```
Eventual Consistency (fast, low latency):
Client → Node A writes → immediately returns ✅ (but Node B may not have it yet)

Strong Consistency (slow, higher latency):
Client → Node A writes → Node A contacts Node B → Node B confirms → returns ✅
                                                  (1 extra network round trip)
```

With 3 nodes and quorum writes:
- Write must be confirmed by 2/3 nodes
- Each extra node confirmation = extra network latency

At global scale (e.g., US datacenter ↔ Europe datacenter), this coordination latency can be 100-300ms.

---

## PACELC Classifications

| System | Partition behavior | Normal behavior |
|--------|-------------------|-----------------|
| DynamoDB | PA/EL | Sacrifices consistency for availability AND latency |
| Cassandra | PA/EL | Same — prioritizes availability and low latency |
| MongoDB | PC/EC | Sacrifices availability AND latency for consistency |
| HBase | PC/EC | Same |
| MySQL Cluster | PC/EC | Same |
| PNUTS (Yahoo) | PA/EC | Available during partition, but trades latency for consistency normally |
| Megastore (Google) | PC/EL | Consistent during partition, but trades consistency for latency normally |

---

## Deep Dive: EL vs EC (Normal Operation)

### EL — Else (optimize for) Latency
Writes are acknowledged after writing to one node. Replication happens asynchronously.

```
Write to Cassandra with ConsistencyLevel=ONE:
  Client → Replica 1: write succeeds ✅ (returns immediately)
  Replica 1 → Replica 2, Replica 3: async replication (happens in background)
```

**Result:** Very low write latency (sub-millisecond), but reads from Replica 2 or 3 may be stale.

### EC — Else (optimize for) Consistency
Writes are acknowledged only after a quorum of nodes confirm.

```
Write to MongoDB (w:majority):
  Client → Primary: write
  Primary → Secondary 1: replicate
  Secondary 1 → Primary: ack
  Primary → Client: write confirmed ✅

Total time includes 1+ network round trips to replicas
```

**Result:** Every subsequent read will see the latest write, but higher latency.

---

## Tunable PACELC: Cassandra Example

Cassandra allows you to tune both P and E behavior per query:

```
# Prioritize availability (PA/EL) — lowest latency, eventual consistency
READ  ConsistencyLevel=ONE
WRITE ConsistencyLevel=ONE

# Prioritize consistency (PC/EC) — higher latency, strong consistency
READ  ConsistencyLevel=QUORUM
WRITE ConsistencyLevel=QUORUM

# Highest consistency guarantee (ALL replicas)
READ  ConsistencyLevel=ALL
WRITE ConsistencyLevel=ALL
```

The formula for strong consistency with Cassandra (N nodes):
```
R + W > N

where:
N = number of replicas
R = nodes required for a read to succeed
W = nodes required for a write to succeed

Example: N=3, R=2, W=2 → R+W = 4 > 3 ✅ (read always sees latest write)
```

---

## Real-World Implications

### E-Commerce (Price and Inventory)
- **Price display**: EL acceptable — a slightly stale price visible for 100ms is fine
- **Checkout / inventory deduction**: EC required — must not oversell items

### Social Media
- **Like count on a post**: EL — being off by a few counts is acceptable
- **Friend/follow relationship**: EC — if A follows B, B must see A as a follower

### Banking
- **Account balance display**: EC — must always show current balance
- **Fraud detection**: EC — must see all recent transactions

### Gaming
- **Player position in a multiplayer game**: EL — minor position lag is acceptable
- **Game state (win/lose)**: EC — must be authoritative

---

## PACELC vs CAP: Which Is More Useful?

| Aspect | CAP | PACELC |
|--------|-----|--------|
| Covers partitions? | ✅ | ✅ |
| Covers normal operation? | ❌ | ✅ |
| Addresses latency? | ❌ | ✅ |
| More practical for design? | Less | More |
| Industry adoption | Widely known | Less well-known |

**Verdict:** PACELC is strictly more informative. CAP remains widely known in interviews, but PACELC provides better design guidance.

---

## Key Takeaways

1. **CAP only covers partition scenarios** — PACELC extends it to normal operation
2. **During normal operation, strong consistency requires coordination = higher latency**
3. Most systems are **EL by default** (optimize for latency) and let you opt into EC (consistency)
4. **Cassandra is PA/EL**, **MongoDB is PC/EC** — this drives most DB selection decisions
5. **Tunable consistency** lets you choose the right trade-off per operation rather than globally
