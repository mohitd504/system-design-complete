# Redis Deep Dive

## What Is Redis?

Redis (Remote Dictionary Server) is an open-source, **in-memory data structure store** used as a cache, database, message broker, and more. It's one of the most widely used tools in backend engineering.

**Key characteristics:**
- In-memory: sub-millisecond latency (typically 0.1-1ms)
- Single-threaded (for commands): no lock contention, predictable performance
- Rich data structures: strings, hashes, lists, sets, sorted sets, streams, and more
- Persistence options: can durably store data to disk
- Replication, clustering, pub/sub built-in

---

## Redis Data Structures

### Strings
The simplest type. Can hold text, numbers, or binary data up to 512MB.

```redis
SET user:123:name "Alice"
GET user:123:name           → "Alice"

SET counter 0
INCR counter                → 1
INCRBY counter 5            → 6

SET session:abc123 "{...json...}" EX 3600    # expires in 1 hour
TTL session:abc123                           → 3595 (seconds remaining)
```

**Use cases:** Session storage, counters, rate limiting flags, feature flags

### Hashes
Like a Python dict or JavaScript object. Map of field-value pairs.

```redis
HSET user:123 name "Alice" email "alice@example.com" age 30
HGET user:123 name           → "Alice"
HGETALL user:123             → {name: Alice, email: alice@..., age: 30}
HINCRBY user:123 age 1       → 31
HDEL user:123 age
```

**Use cases:** User profiles, session data, object caching (more memory efficient than JSON strings for partial updates)

### Lists
Ordered list of strings. Push/pop from both ends (O(1)).

```redis
LPUSH queue "task1"         # push to left
LPUSH queue "task2"
RPUSH queue "task3"         # push to right

LRANGE queue 0 -1           → [task2, task1, task3]

LPOP queue                  → "task2" (pop from left)
RPOP queue                  → "task3" (pop from right)

BLPOP queue 5               # blocking pop (wait up to 5 seconds)
```

**Use cases:** Message queues, activity feeds, recent items list

### Sets
Unordered collection of unique strings.

```redis
SADD tags "python" "redis" "backend"
SMEMBERS tags                → {python, redis, backend}
SISMEMBER tags "python"      → 1 (true)
SCARD tags                   → 3 (count)

# Set operations:
SUNION tags1 tags2           # union
SINTER tags1 tags2           # intersection
SDIFF tags1 tags2            # difference
```

**Use cases:** Unique visitors, tags, "who liked this post", mutual friends

### Sorted Sets (ZSets)
Ordered set where each member has a score. Sorted by score.

```redis
ZADD leaderboard 100 "Alice"
ZADD leaderboard 250 "Bob"
ZADD leaderboard 180 "Carol"

ZRANGE leaderboard 0 -1 WITHSCORES   → [(Alice,100), (Carol,180), (Bob,250)]
ZREVRANGE leaderboard 0 2             → [Bob, Carol, Alice] (top 3)
ZRANK leaderboard "Alice"            → 0 (rank from lowest)
ZSCORE leaderboard "Bob"             → 250

ZINCRBY leaderboard 50 "Alice"       → 150 (increment score)
```

**Use cases:** Leaderboards, priority queues, rate limiting (sliding window), time-series indexes

### Streams (Redis 5+)
Append-only log of messages, similar to Kafka. Consumer groups for distributed processing.

```redis
XADD mystream * field1 value1 field2 value2    # append message
XREAD COUNT 10 STREAMS mystream 0-0            # read messages
XGROUP CREATE mystream mygroup $ MKSTREAM      # create consumer group
XREADGROUP GROUP mygroup consumer1 COUNT 1 STREAMS mystream >   # consume
XACK mystream mygroup messageID                # acknowledge
```

**Use cases:** Event sourcing, real-time analytics, activity feeds, audit logs

---

## Redis Persistence

Redis is in-memory, but provides persistence options:

### RDB (Redis Database) — Snapshots
Takes point-in-time snapshots periodically.

```
# redis.conf:
save 900 1     # Save if at least 1 key changed in 900 seconds
save 300 10    # Save if at least 10 keys changed in 300 seconds
save 60 10000  # Save if at least 10000 keys changed in 60 seconds
```

**Pros:** Compact, fast restart, good for backups
**Cons:** Data between last snapshot and crash is lost

### AOF (Append-Only File)
Every write command is logged to a file. On restart, Redis replays the log.

```
# redis.conf:
appendonly yes
appendfsync everysec  # fsync every second (balance of performance/durability)
# options: always (slowest, safest), everysec, no (fastest, least durable)
```

**Pros:** Near-zero data loss (at most 1 second)
**Cons:** AOF file grows large, slower restarts

### Hybrid (Redis 4+)
Best of both: AOF contains RDB snapshot + incremental changes.

---

## Redis Replication

Single-leader replication: one primary, multiple replicas.

```
Primary ──── replication stream ────► Replica 1
                                  └──► Replica 2
```

```
# On replica:
REPLICAOF primary_host 6379
```

Replicas are asynchronous by default. Add `WAIT 1 100` to wait for at least 1 replica to sync (within 100ms).

### Redis Sentinel
Provides automatic failover for master-replica setups.

```
         Sentinel 1 ──┐
         Sentinel 2 ──┼──► Monitor + Failover
         Sentinel 3 ──┘

Normal:    Primary ──► Replicas
Failover:  Primary fails → Sentinel elects new primary from replicas
```

---

## Redis Cluster

Horizontally sharded Redis. Data is split across 16384 hash slots.

```
Cluster: 3 masters, 3 replicas
  Master 1: slots 0-5460
  Master 2: slots 5461-10922
  Master 3: slots 10923-16383
  (Each master has 1 replica for failover)
```

```
Key routing:
  HASH_SLOT = CRC16(key) % 16384
  → determines which master holds the key
```

**Limitations:**
- Multi-key operations (MGET, MSET) only work if all keys are in the same slot
- Use hash tags `{user123}:session` to ensure related keys are on same slot
- Cluster transactions are limited to keys in the same slot

---

## Common Redis Patterns

### Session Store
```python
def create_session(user_id):
    session_id = generate_uuid()
    redis.setex(
        f"session:{session_id}",
        3600,  # 1 hour TTL
        json.dumps({"user_id": user_id, "created_at": now()})
    )
    return session_id

def get_session(session_id):
    data = redis.get(f"session:{session_id}")
    if data:
        redis.expire(f"session:{session_id}", 3600)  # extend TTL on access
        return json.loads(data)
    return None  # session expired or invalid
```

### Rate Limiting (Sliding Window)
```python
def is_rate_limited(user_id, limit=100, window=60):
    key = f"ratelimit:{user_id}"
    now = time.time()
    window_start = now - window

    pipeline = redis.pipeline()
    pipeline.zremrangebyscore(key, 0, window_start)    # remove old requests
    pipeline.zadd(key, {str(now): now})                # add current request
    pipeline.zcard(key)                                # count requests in window
    pipeline.expire(key, window)                       # auto-cleanup
    results = pipeline.execute()

    request_count = results[2]
    return request_count > limit
```

### Distributed Lock
```python
import redis
import uuid

def acquire_lock(redis_client, lock_name, timeout=10):
    lock_value = str(uuid.uuid4())
    acquired = redis_client.set(
        f"lock:{lock_name}",
        lock_value,
        nx=True,     # only set if not exists
        ex=timeout   # auto-release after timeout seconds
    )
    return lock_value if acquired else None

def release_lock(redis_client, lock_name, lock_value):
    # Use Lua script for atomic check-and-delete
    script = """
    if redis.call('get', KEYS[1]) == ARGV[1] then
        return redis.call('del', KEYS[1])
    else
        return 0
    end
    """
    redis_client.eval(script, 1, f"lock:{lock_name}", lock_value)
```

### Pub/Sub
```python
# Publisher:
redis.publish("notifications:user:123", json.dumps({"type": "message", "text": "Hi!"}))

# Subscriber (in separate process/thread):
pubsub = redis.pubsub()
pubsub.subscribe("notifications:user:123")
for message in pubsub.listen():
    if message['type'] == 'message':
        handle_notification(json.loads(message['data']))
```

### Leaderboard
```python
def update_score(user_id, score_delta):
    redis.zincrby("leaderboard:global", score_delta, str(user_id))

def get_top_players(n=10):
    results = redis.zrevrange("leaderboard:global", 0, n-1, withscores=True)
    return [(user_id.decode(), score) for user_id, score in results]

def get_user_rank(user_id):
    rank = redis.zrevrank("leaderboard:global", str(user_id))
    return rank + 1 if rank is not None else None
```

---

## Redis Performance Tips

1. **Use pipelining for multiple commands**: Reduces round trips
```python
pipe = redis.pipeline()
for key in keys:
    pipe.get(key)
results = pipe.execute()  # 1 round trip instead of N
```

2. **Use SCAN instead of KEYS**: KEYS blocks; SCAN is iterative and non-blocking
```redis
SCAN 0 MATCH user:* COUNT 100
```

3. **Monitor with Redis CLI**:
```bash
redis-cli --latency       # monitor latency
redis-cli monitor         # stream all commands (high overhead)
redis-cli info memory     # memory usage
redis-cli info stats      # keyspace hits/misses
```

4. **Set maxmemory and eviction policy**:
```
maxmemory 4gb
maxmemory-policy allkeys-lru
```

---

## Key Takeaways

1. **Redis data structures are powerful** — use the right one for your access pattern
2. **Sorted sets** are perfect for leaderboards, rate limiting, and time-indexed data
3. **Redis persistence** is configurable — use AOF for durability, RDB for backup
4. **Redis Sentinel** handles HA for single-master setups; **Redis Cluster** for horizontal scale
5. **Pipelining** dramatically reduces latency for batch operations
