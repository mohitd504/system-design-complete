# Database Sharding

## What Is Sharding?

Sharding (horizontal partitioning) is the process of splitting a large database into **smaller pieces** (shards) distributed across multiple servers. Each shard holds a **subset of the data**.

```
Without sharding:
┌────────────────────────┐
│ Single DB              │
│ Users: 1 → 1,000,000   │  ← 1TB of data, overwhelmed
└────────────────────────┘

With sharding (3 shards):
┌──────────────┐   ┌──────────────┐   ┌──────────────┐
│ Shard 1      │   │ Shard 2      │   │ Shard 3      │
│ Users: 1-333K│   │ Users: 333K-666K│  │ Users: 666K-1M│
│ ~333GB       │   │ ~333GB       │   │ ~333GB       │
└──────────────┘   └──────────────┘   └──────────────┘
```

---

## When to Shard

Sharding is complex — only use it when necessary.

**Signals you need sharding:**
- Single DB server is CPU/memory/disk bound
- Replication lag is growing (writes outpacing replica sync)
- Query latency is increasing despite indexing and caching
- Dataset exceeds what a single machine can hold economically

**First, exhaust these options:**
1. Optimize queries and add indexes
2. Add read replicas
3. Add caching (Redis)
4. Upgrade to a larger server
5. Consider vertical partitioning (different tables on different DBs)

Only shard after exhausting the above.

---

## Sharding Strategies

### 1. Range-Based Sharding

Assign rows to shards based on a range of values.

```
Shard 1: user_id 1 to 1,000,000
Shard 2: user_id 1,000,001 to 2,000,000
Shard 3: user_id 2,000,001 to 3,000,000
```

**Pros:**
- Simple to understand and implement
- Range queries are efficient (all users in a range hit one shard)
- Good for time-series data (shard by date range)

**Cons:**
- **Hotspots**: Recent data (latest IDs) all go to the last shard
- Uneven distribution — some ranges may have more active users

**Use for:** Time-series data, historical archives

### 2. Hash-Based Sharding

Apply a hash function to the shard key, then modulo by the number of shards.

```
shard = hash(user_id) % num_shards

hash(123)  % 3 = 0  → Shard 0
hash(456)  % 3 = 1  → Shard 1
hash(789)  % 3 = 2  → Shard 2
```

**Pros:**
- Uniform data distribution (no hotspots)
- Simple deterministic routing

**Cons:**
- **Resharding is painful**: Adding a new shard changes the formula, requiring massive data migration
- Range queries are inefficient (data for user_ids 1-100 is spread across all shards)

**Solved by:** Consistent Hashing (see System Design Patterns section)

### 3. Directory-Based Sharding

A lookup table (directory) maps each record to its shard.

```
Shard directory:
user_id 1-500       → Shard A
user_id 501-1000    → Shard B
user_id 1001-5000   → Shard C  ← can have any range
```

**Pros:**
- Maximum flexibility — can rebalance shards arbitrarily
- Easy to move individual records to different shards

**Cons:**
- **Directory becomes a SPOF** and bottleneck
- Extra lookup on every request
- Must keep directory consistent

### 4. Geographic Sharding

Route data to shards based on geography.

```
US users  → US shard (AWS us-east-1)
EU users  → EU shard (AWS eu-west-1)
Asia users → Asia shard (AWS ap-southeast-1)
```

**Pros:**
- Data residency compliance (GDPR: EU data stays in EU)
- Lower latency (users near their data)

**Cons:**
- Uneven distribution if one region has more users
- Cross-shard queries are slow (cross-continent)

---

## Choosing a Shard Key

The shard key is the most important sharding decision. A bad shard key causes:
- **Hotspots**: All traffic hitting one shard
- **Uneven distribution**: Some shards store 90% of the data
- **Inefficient queries**: Every query hits all shards (scatter-gather)

**Good shard key properties:**
1. **High cardinality**: Many distinct values (user_id > country)
2. **Uniform distribution**: Values spread evenly
3. **Aligns with query patterns**: Most queries filter by this key
4. **Immutable**: Value doesn't change after creation

**Bad shard keys:**
- `country` — too few values, US users overwhelm US shard
- `timestamp` — all new writes go to "latest" shard (hotspot)
- `user_type` — if 99% are "regular" users, one shard is huge
- Any column you frequently update (data moves between shards)

**Good shard keys:**
- `user_id` — high cardinality, uniform, immutable, most queries filter by user
- `hashed_user_id` — even better distribution

---

## Cross-Shard Operations

The hardest part of sharding.

### Cross-Shard Queries
If a query doesn't include the shard key, you must query ALL shards and merge results.

```
SELECT * FROM orders WHERE status = 'pending'
→ Query Shard 1 + Shard 2 + Shard 3 + merge results

This is called "scatter-gather" and is expensive.
```

**Mitigation:** Always include the shard key in critical queries.

### Cross-Shard Joins
Joining data across shards requires pulling data to the application layer.

```
# Two queries instead of one JOIN:
users = db_shard_for_user(user_id).query("SELECT * FROM users WHERE id = ?", user_id)
orders = db_shard_for_user(user_id).query("SELECT * FROM orders WHERE user_id = ?", user_id)
# Then join in application code
```

### Distributed Transactions (Cross-Shard)
Updating data across multiple shards in a single transaction requires distributed coordination (2PC or Saga pattern). This is complex and slow.

**Best practice:** Design your data model to minimize cross-shard operations. Most queries should be single-shard.

---

## Resharding (Adding More Shards)

When a shard becomes too large, you need to split it.

**The resharding problem with modulo hashing:**
```
hash(user_id) % 3  → works for 3 shards
hash(user_id) % 4  → ALL data in wrong shards! Must move everything.
```

**Solution: Consistent Hashing** (see patterns section) — only ~1/N keys need to move when adding the Nth shard.

**Solution: Virtual shards** — create many more logical shards than physical servers. Start with 1024 virtual shards on 4 physical servers (256 virtual each). When adding a 5th server, move 200 virtual shards from existing servers.

---

## Sharding in Practice

### Instagram's Sharding
- PostgreSQL sharded by `user_id`
- 512 logical shards initially mapped to fewer physical servers
- Each photo is associated with the user who uploaded it — single-shard access

### Discord's Sharding
- Started with one MongoDB instance
- Sharded messages by channel_id
- Eventually migrated to Cassandra for better write scaling

### Uber's Sharding (Schemaless)
- MySQL sharded by `UUID`
- "Schemaless" layer on top of MySQL provides flexible schema
- Each shard is a MySQL database with a generic rows table

---

## Alternatives to Sharding

| Alternative | When to Use |
|------------|-------------|
| Read Replicas | Read-heavy workloads |
| Caching (Redis) | Frequently accessed hot data |
| Vertical Partitioning | Different tables on different DBs |
| NewSQL (CockroachDB, Spanner) | Need SQL + horizontal scale |
| Cassandra / DynamoDB | Can change data model to NoSQL |

---

## Key Takeaways

1. **Shard only when necessary** — try replicas, caching, and better hardware first
2. **The shard key is everything** — bad shard key = hotspots and cross-shard queries
3. **Cross-shard operations are expensive** — design your data model to avoid them
4. **Consistent hashing** solves the resharding problem better than modulo hashing
5. **Virtual shards** provide flexibility to rebalance without full data migration
