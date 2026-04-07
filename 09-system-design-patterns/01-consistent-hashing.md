# Consistent Hashing

## The Problem with Naive Hashing

When distributing data across N servers using simple modulo hashing:

```
server = hash(key) % N
```

**Problem:** When N changes (add or remove a server), almost all keys map to different servers.

```
With 3 servers:
  user:123  → hash("user:123") % 3 = 2 → Server 2
  user:456  → hash("user:456") % 3 = 0 → Server 0
  user:789  → hash("user:789") % 3 = 1 → Server 1

Add 1 server (N = 4):
  user:123  → hash("user:123") % 4 = 3 → Server 3  ← moved!
  user:456  → hash("user:456") % 4 = 1 → Server 1  ← moved!
  user:789  → hash("user:789") % 4 = 2 → Server 2  ← moved!
```

~75% of keys move! This causes cache invalidation storms, database migration headaches, and hotspots during rebalancing.

---

## Consistent Hashing

Consistent hashing maps both servers and keys onto a **circular hash ring** (0 to 2^32 - 1). A key is stored on the first server encountered moving clockwise from the key's position.

```
Hash ring (0 → 2^32):

              0
         ─────────────
        /   Server A   \
  S_C  /               \
  ●   /                 \
  |  ●  S_A (100)       |
  |                     ●  S_B (200)
  |                     |
  ●  S_C (300)          |
        \               /
         \   Key K2   /
          ─────────────
               S_B ● (K2 → 250 → nearest clockwise = S_B)
```

**Key placement:**
```
Key hashes to position 150:
  Move clockwise → next server is S_B (position 200)
  Key stored on S_B

Key hashes to position 280:
  Move clockwise → next server is S_C (position 300)
  Key stored on S_C
```

---

## Adding/Removing Servers

### Adding a Server
Only keys between the new server and its predecessor move. On average, only **K/N keys** need to move (where K = total keys, N = number of servers).

```
Before (3 servers: A at 100, B at 200, C at 300):
  Keys 0-100 → Server A
  Keys 101-200 → Server B
  Keys 201-300 → Server C

Add Server D at position 150:
  Keys 0-100 → Server A     (unchanged)
  Keys 101-150 → Server D   (NEW: previously went to B)
  Keys 151-200 → Server B   (unchanged)
  Keys 201-300 → Server C   (unchanged)

Only keys 101-150 (1/4 of B's keys) need to move!
```

### Removing a Server
Only keys on the removed server need to be reassigned to its successor.

```
Remove Server B (position 200):
  Keys 101-200 now go to Server C (the next clockwise server)
  All other keys unchanged
```

---

## Virtual Nodes (Vnodes)

Problem with basic consistent hashing: If servers are unevenly spaced on the ring, some servers handle much more data than others (non-uniform distribution).

**Solution:** Each physical server is represented by multiple points on the ring (**virtual nodes**).

```
Physical server A → virtual nodes at positions: 10, 40, 70, 120, 180, 250
Physical server B → virtual nodes at positions: 25, 60, 100, 160, 230, 290
Physical server C → virtual nodes at positions: 5, 50, 85, 140, 200, 270
```

With 150 virtual nodes per server:
- Data distributes much more uniformly
- When a server is added, it takes keys from ALL other servers (not just its neighbors)
- When a server is removed, its keys are distributed to ALL other servers

```
Without vnodes: Add server → takes only from 1-2 neighbors
With 150 vnodes: Add server → takes ~1/4 from each of the 3 existing servers
```

**Cassandra uses 256 virtual nodes per physical node by default.**

---

## Consistent Hashing with Replication

For high availability, store each key on the **next N servers** clockwise on the ring.

```
Replication factor = 3:
Key at position 150 → Store on servers at 200 (B), 300 (C), 100 next cycle (A)

If server B fails, keys are still available on C and A.
```

---

## Hotspot Problem and Solutions

Some keys are accessed far more than others ("hot" keys). A hot key's server gets overloaded even with consistent hashing.

**Solutions:**

1. **Add more vnodes** to the server holding the hot key (temporarily)
2. **Split the hot key**: Instead of `product:iphone` → use `product:iphone:shard-1`, `:shard-2`, `:shard-3`
3. **Cache the hot key** in Redis so the backend doesn't see all reads
4. **Random key suffixes** for write-heavy keys (aggregate reads from all suffixes)

---

## Real-World Usage

### Amazon DynamoDB
Uses consistent hashing to distribute items across partitions. Partition key is hashed and mapped to a node on the ring.

### Apache Cassandra
Uses consistent hashing with virtual nodes. Configurable replication factor (typically 3).

```
# Cassandra ring visualization:
nodetool ring

Address         Rack        Status State   Load     Owns    Token
10.0.0.1        rack1       Up     Normal  120.25 GB  33.6%   3074457345618258602
10.0.0.2        rack1       Up     Normal  118.82 GB  33.2%   6148914691236517204
10.0.0.3        rack1       Up     Normal  121.33 GB  33.2%   9223372036854775806
```

### Load Balancers
Some L7 load balancers use consistent hashing for sticky sessions — same user always goes to same backend, minimizing cache misses.

### Distributed Caches
Consistent hashing is used by Memcached clients to distribute keys across cache nodes. Adding/removing cache nodes doesn't invalidate the entire cache.

---

## Implementation

```python
import hashlib
import bisect

class ConsistentHashRing:
    def __init__(self, nodes=None, replicas=150):
        self.replicas = replicas
        self.ring = {}
        self.sorted_keys = []

        if nodes:
            for node in nodes:
                self.add_node(node)

    def _hash(self, key):
        return int(hashlib.md5(key.encode()).hexdigest(), 16)

    def add_node(self, node):
        for i in range(self.replicas):
            vnode_key = self._hash(f"{node}:{i}")
            self.ring[vnode_key] = node
            bisect.insort(self.sorted_keys, vnode_key)

    def remove_node(self, node):
        for i in range(self.replicas):
            vnode_key = self._hash(f"{node}:{i}")
            del self.ring[vnode_key]
            self.sorted_keys.remove(vnode_key)

    def get_node(self, key):
        if not self.ring:
            return None
        hash_key = self._hash(key)
        # Find the first vnode >= hash_key (clockwise)
        idx = bisect.bisect(self.sorted_keys, hash_key) % len(self.sorted_keys)
        return self.ring[self.sorted_keys[idx]]

# Usage:
ring = ConsistentHashRing(['server1', 'server2', 'server3'])
print(ring.get_node('user:123'))  # → "server2"
print(ring.get_node('user:456'))  # → "server1"

ring.add_node('server4')
# Most keys still go to the same server
print(ring.get_node('user:123'))  # → "server2" (probably unchanged)
```

---

## Key Takeaways

1. **Consistent hashing minimizes key remapping** when servers are added or removed (~1/N keys move)
2. **Virtual nodes** solve uneven distribution and enable graceful load balancing
3. **Adding a new node** takes keys from all existing nodes (with vnodes), not just neighbors
4. **Replication** is implemented by storing each key on the next N clockwise nodes
5. **Hot keys** require additional strategies beyond consistent hashing (caching, sharding the key itself)
