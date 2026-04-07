# Leader Election

## What Is Leader Election?

In a distributed system, multiple nodes need to coordinate — but some actions should only be performed by one node at a time (the "leader"). Leader election is the process of **designating one node as the coordinator** among a group.

**Why do you need a leader?**
- Prevent duplicate work (only one node sends emails, processes a job, writes to the primary DB)
- Coordinate distributed writes
- Manage cluster state changes

---

## The Problem Without Leader Election

```
Worker 1: Processes job #123
Worker 2: Also processes job #123 (duplicate!)

Result: Email sent twice, payment charged twice, etc.
```

---

## Approach 1: Database-Based Lock

Simple approach: use a database row as a mutex.

```sql
-- Lock table
CREATE TABLE leader_election (
    id          VARCHAR(50) PRIMARY KEY,
    leader_id   VARCHAR(50),
    acquired_at TIMESTAMP,
    expires_at  TIMESTAMP
);

-- Try to become leader:
INSERT INTO leader_election (id, leader_id, acquired_at, expires_at)
VALUES ('cluster-leader', 'node-1', NOW(), NOW() + INTERVAL '30 seconds')
ON CONFLICT (id) DO UPDATE
SET leader_id = 'node-1',
    acquired_at = NOW(),
    expires_at = NOW() + INTERVAL '30 seconds'
WHERE leader_election.expires_at < NOW();  -- only if current lock is expired

-- Heartbeat (extend your lease while still leader):
UPDATE leader_election
SET expires_at = NOW() + INTERVAL '30 seconds'
WHERE id = 'cluster-leader' AND leader_id = 'node-1';
```

**Pros:** Simple, uses existing database
**Cons:** Database is a single point of failure; if DB is down, no leader can be elected

---

## Approach 2: Redis-Based Distributed Lock (Redlock)

Use Redis `SET NX EX` (set if not exists, with expiry) for distributed locking.

```python
import redis
import uuid
import time

class LeaderElection:
    def __init__(self, redis_client, lease_ttl=30):
        self.redis = redis_client
        self.ttl = lease_ttl
        self.node_id = str(uuid.uuid4())
        self.lock_key = "cluster:leader"

    def try_become_leader(self):
        # SET key value NX EX ttl (only set if key doesn't exist)
        result = self.redis.set(
            self.lock_key,
            self.node_id,
            nx=True,           # Only set if not exists
            ex=self.ttl        # Auto-expire after TTL
        )
        return result is not None

    def is_leader(self):
        return self.redis.get(self.lock_key) == self.node_id.encode()

    def extend_lease(self):
        """Heartbeat: extend leadership while still alive"""
        script = """
        if redis.call('get', KEYS[1]) == ARGV[1] then
            return redis.call('expire', KEYS[1], ARGV[2])
        else
            return 0
        end
        """
        return self.redis.eval(script, 1, self.lock_key, self.node_id, self.ttl)

    def resign(self):
        """Voluntarily give up leadership"""
        script = """
        if redis.call('get', KEYS[1]) == ARGV[1] then
            return redis.call('del', KEYS[1])
        else
            return 0
        end
        """
        self.redis.eval(script, 1, self.lock_key, self.node_id)

# Usage:
election = LeaderElection(redis.Redis())
while True:
    if election.try_become_leader() or election.is_leader():
        # I'm the leader — do leader work
        do_leader_work()
        election.extend_lease()
    else:
        # I'm a follower — stand by
        time.sleep(5)
```

---

## Approach 3: ZooKeeper (Industry Standard)

ZooKeeper provides distributed coordination primitives. Leader election using **ephemeral sequential znodes** is the classic pattern.

### How ZooKeeper Leader Election Works

```
ZooKeeper /election directory:

1. Each node creates an ephemeral sequential znode:
   /election/candidate-0000000001  (Node A)
   /election/candidate-0000000002  (Node B)
   /election/candidate-0000000003  (Node C)

2. Each node reads all children and finds the one with the lowest ID.
   → Node A (0000000001) is the LEADER

3. Non-leaders watch the node with the next lower ID:
   Node B watches Node A (not a global watch — avoids "herd effect")
   Node C watches Node B

4. If Node A crashes → its ephemeral znode is deleted
   → Node B's watch fires: "predecessor deleted!"
   → Node B reads children: it now has the lowest ID
   → Node B becomes LEADER

5. Node C's watch on Node B is still valid; it remains a follower.
```

**Ephemeral znodes**: Automatically deleted when the session (connection) is lost. If a node dies, its lock is automatically released.

---

## Approach 4: Raft Consensus Algorithm

Raft is a consensus algorithm that elects a leader and ensures replicated log consistency. Used by etcd, CockroachDB, TiDB, and Kafka (KRaft mode).

### Raft Leader Election

```
All nodes start as FOLLOWERS
Each follower has a random election timeout (150-300ms)

If no heartbeat received from leader within timeout:
  → Convert to CANDIDATE
  → Increment current term
  → Vote for self
  → Send RequestVote to all other nodes

If candidate receives majority votes:
  → Become LEADER
  → Send heartbeats to all followers

If receives heartbeat from valid leader:
  → Remain/become FOLLOWER

If election timeout fires again without majority:
  → Start new election with higher term
```

```
Initial (3 nodes):
  Node 1: FOLLOWER, timeout 150ms
  Node 2: FOLLOWER, timeout 200ms
  Node 3: FOLLOWER, timeout 280ms

Node 1's timeout fires first:
  Node 1: CANDIDATE, term=1, votes={node1}
  Node 1 → Node 2: RequestVote(term=1)
  Node 1 → Node 3: RequestVote(term=1)
  Node 2 → Node 1: VoteGranted ✅
  (majority: 2/3)
  Node 1: LEADER, term=1
  Node 1 → heartbeats → Node 2, Node 3
```

**Split vote scenario**: If two candidates start simultaneously, neither gets majority → wait for timeout → new election with higher term.

---

## Approach 5: etcd (Used in Kubernetes)

etcd is a distributed key-value store built on Raft. Kubernetes uses etcd for all cluster state.

```python
import etcd3

client = etcd3.client()

# Create lease (auto-expires if not renewed)
lease = client.lease(ttl=30)

# Try to acquire leadership
success = client.put_if_not_exists('/service/leader', 'node-1', lease=lease)

if success:
    print("I am the leader!")
    # Renew lease periodically
    while True:
        lease.refresh()
        do_leader_work()
        time.sleep(10)
else:
    # Watch for leader change
    events, cancel = client.watch('/service/leader')
    for event in events:
        print("Leader changed, trying to acquire...")
        success = client.put_if_not_exists('/service/leader', 'node-1', lease=lease)
        if success:
            break
```

---

## The Split-Brain Problem

When the network partitions, two leaders might think they're both the leader.

```
Network partition:
  Cluster A (3 nodes): Node 1 is leader
  Cluster B (2 nodes): Network cut → they elect Node 4 as their leader!

Now two leaders: Node 1 and Node 4 both writing.
Data diverges! ❌
```

**Solution: Quorum**
A leader is only valid if it has acknowledgment from a **majority** (N/2 + 1) of nodes.

```
5-node cluster:
  If 3 nodes are partitioned from 2:
    3 nodes: Can elect a leader (3 > 5/2 + 1 = 3) ✅
    2 nodes: Cannot elect a leader (2 < 3) ❌ — remain leaderless

Only one partition can ever form a quorum at a time.
```

---

## When to Use What

| Approach | When to Use |
|----------|------------|
| Database lock | Simple, small-scale, already have a DB |
| Redis Redlock | Moderate scale, need fast failover |
| ZooKeeper | Enterprise, need multiple primitives (locks, queues) |
| Raft (etcd) | Building distributed systems, need strong consistency |

---

## Key Takeaways

1. **Leader election solves the duplicate work problem** in distributed systems
2. **Ephemeral locks** (Redis TTL, ZooKeeper ephemeral znodes) auto-release on node death
3. **Heartbeats** keep the leader lock alive; if they stop, another node takes over
4. **Quorum** prevents split-brain — only a majority partition can elect a leader
5. **Raft is the modern standard** — used by etcd (Kubernetes), CockroachDB, Kafka (KRaft)
