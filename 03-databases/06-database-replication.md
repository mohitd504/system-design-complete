# Database Replication

## What Is Replication?

Replication is the process of **copying data from one database server to one or more others**. The server originating the data is the primary (master); the copies are replicas (slaves/secondaries).

**Why replicate?**
- **High availability**: If primary fails, replica takes over
- **Read scaling**: Distribute read queries across replicas
- **Disaster recovery**: Geographically distributed replicas
- **Analytics**: Run heavy queries on replica without impacting primary

---

## Single-Leader Replication (Master-Slave)

The most common replication model. One server accepts all writes (leader/primary); replicas copy changes from the leader.

```
           ┌─────────────┐
           │   Primary   │ ← All writes go here
           │   (Leader)  │
           └──────┬──────┘
                  │ replication log
        ┌─────────┼─────────┐
        ▼         ▼         ▼
   ┌─────────┐ ┌─────────┐ ┌─────────┐
   │Replica 1│ │Replica 2│ │Replica 3│  ← Read traffic
   └─────────┘ └─────────┘ └─────────┘
```

### How It Works
1. Client writes to primary
2. Primary writes to its commit log (WAL in PostgreSQL, binlog in MySQL)
3. Replicas connect to primary and stream the log
4. Replicas apply the same changes

### Replication Lag
Replicas are eventually consistent with the primary. The lag (seconds or milliseconds) depends on:
- Network speed between primary and replicas
- How busy the replicas are
- Whether replication is sync or async

### Synchronous vs Asynchronous Replication

**Asynchronous (default):**
```
Client → Primary: write → Primary returns success ✅
Primary → Replica: replicate (in background, no waiting)
```
- Low write latency (don't wait for replicas)
- Risk: If primary fails before replica syncs, data is lost
- Replication lag exists

**Synchronous:**
```
Client → Primary: write
Primary → Replica: replicate → Replica: ack ✅
Primary → Client: success ✅
```
- No data loss on primary failure
- Higher write latency (must wait for replica to confirm)
- If replica is slow or down, writes block

**Semi-synchronous (MySQL):**
Wait for at least ONE replica to confirm. Good balance between durability and performance.

### Read-Your-Writes Consistency Problem
```
User posts a comment. Write goes to primary.
User immediately refreshes page. Read goes to replica (replica hasn't synced yet).
User sees their comment is missing! ❌
```

**Solutions:**
1. Read from primary after a user's own writes
2. Remember the replication position after each write; read from replica only if it's caught up
3. Route all reads for a given user to the same replica (sticky sessions)

---

## Multi-Leader Replication (Master-Master)

Multiple servers accept writes. Changes are replicated between all leaders.

```
┌─────────────┐         ┌─────────────┐
│   Leader 1  │◄───────►│   Leader 2  │
│  (US-East)  │         │  (EU-West)  │
└─────────────┘         └─────────────┘
  Writes from               Writes from
  US users                  EU users
```

**Use case:** Geographically distributed deployments where you need local low-latency writes.

**The write conflict problem:**

```
User A (US): UPDATE post SET likes = 10
User B (EU): UPDATE post SET likes = 20
Both operations arrive at different leaders simultaneously.
Which value is correct?
```

**Conflict resolution strategies:**
- **Last Write Wins (LWW)**: Use timestamp; last write wins. Risk: data loss if clocks diverge.
- **Application-level resolution**: Application code merges conflicts.
- **CRDTs**: Data structures designed to merge without conflict.
- **Operational Transformation (OT)**: Used by Google Docs for collaborative editing.

### When Multi-Leader Is Appropriate
- **Multi-datacenter with local writes**: Users write to their local DC; changes sync globally
- **Offline-capable apps**: Mobile app writes offline; syncs when connected
- **Collaborative editing**: Multiple users editing simultaneously

---

## Leaderless Replication (Dynamo-Style)

No designated leader. Any replica can accept writes. Used by Cassandra, DynamoDB, Riak.

```
Client writes to any N replicas:
         Write → Replica A ✅
         Write → Replica B ✅
         Write → Replica C ✅ (optional quorum)
```

### Quorum Reads and Writes
```
N = total replicas
W = replicas that must confirm write
R = replicas that must respond to read

For strong consistency: R + W > N

Example: N=3, W=2, R=2 → R+W=4 > 3 ✅
```

**Tunable consistency:**
- `W=1, R=1` → lowest latency, eventual consistency
- `W=N, R=1` → strong write, fast read
- `W=2, R=2` (N=3) → quorum (strong consistency with fault tolerance)

### Read Repair
When a read detects stale data on some replicas, it updates them in the background.

```
Read from Replica A, B, C:
  A returns version 5
  B returns version 3  ← stale!
  C returns version 5

Client gets version 5.
Read repair: update B to version 5 in the background.
```

---

## Replication for High Availability: Failover

When the primary fails:

1. **Detect failure**: Health checks stop receiving responses from primary
2. **Elect new primary**: Typically the most up-to-date replica
3. **Reconfigure clients**: Update connection strings / DNS to point to new primary
4. **Handle old primary**: If it comes back, prevent split-brain

### Automatic Failover
Tools: **PostgreSQL Patroni**, **Percona XtraDB Cluster (MySQL)**, **MHA (MySQL HA)**

```
Normal:
Client → Primary (1.2.3.4)

Primary fails:
Patroni detects failure → promotes Replica 1 to primary
Patroni updates etcd with new primary IP
Clients automatically reconnect to new primary (1.2.3.5)
```

### Split-Brain Problem
Both the old primary and the new primary think they're the primary and accept writes. This causes data divergence.

**Prevention:**
- **STONITH** (Shoot The Other Node In The Head): Force the old primary to shut down before promoting new primary
- **Fencing tokens**: Only the node with the valid lease token can write
- **Quorum**: Require majority agreement to elect new primary

---

## Replication Topology

### Chain Replication
```
Primary → Replica 1 → Replica 2 → Replica 3
```
Reduces load on primary. Increases replication lag.

### Star Topology
```
       Primary
      /   |   \
   Rep1  Rep2  Rep3
```
All replicas sync directly from primary. More network load on primary.

### Tree Topology
```
        Primary
           │
        Replica 1
       /         \
  Replica 2    Replica 3
```
Hybrid — useful for large deployments.

---

## Replication in Practice

### PostgreSQL Streaming Replication
```bash
# primary postgresql.conf:
wal_level = replica
max_wal_senders = 10
synchronous_commit = on  # set 'remote_apply' for sync

# replica: start streaming
primary_conninfo = 'host=primary_host port=5432 user=replication'
```

### MySQL GTID Replication
```sql
-- On primary:
SET GLOBAL gtid_mode = ON;
SET GLOBAL enforce_gtid_consistency = ON;

-- On replica:
CHANGE MASTER TO
  MASTER_HOST='primary_host',
  MASTER_AUTO_POSITION=1;
START SLAVE;
```

### Cassandra (Leaderless)
```sql
-- Write with quorum consistency:
INSERT INTO users (id, name) VALUES (uuid(), 'Alice')
USING CONSISTENCY QUORUM;

-- Read with quorum:
SELECT * FROM users WHERE id = ? USING CONSISTENCY QUORUM;
```

---

## Key Takeaways

1. **Replicas improve read throughput and availability** but don't help with write scaling
2. **Asynchronous replication** has lower latency but risks data loss on primary failure
3. **Multi-leader** enables low-latency writes across geographies but introduces conflict complexity
4. **Quorum-based writes** (R + W > N) provide strong consistency in leaderless systems
5. **Failover automation** (Patroni, MHA) is essential — manual failover is too slow
