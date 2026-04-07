# Caching Strategies

## What Is Caching?

Caching stores a copy of data in a fast-access layer (usually memory) so that future requests for the same data are served faster, without fetching from the original (slower) source.

```
Without cache:
Request → Application → Database (10ms) → Response

With cache:
Request → Application → Cache (0.1ms) → Response (cache hit)
Request → Application → Cache miss → Database (10ms) → Cache stores → Response
```

**Cache hit ratio** = cache hits / total requests. A 95%+ hit ratio dramatically reduces database load.

---

## Cache-Aside (Lazy Loading)

The application code manages the cache explicitly. The cache sits "aside" from the database.

```
Read flow:
1. Application checks cache for key
2. Cache miss? Application queries database
3. Application stores result in cache
4. Application returns data

Write flow:
1. Application writes to database
2. Application invalidates or updates cache entry
```

```python
def get_user(user_id):
    # Check cache first
    cached = redis.get(f"user:{user_id}")
    if cached:
        return json.loads(cached)  # Cache hit

    # Cache miss: query database
    user = db.query("SELECT * FROM users WHERE id = ?", user_id)

    # Store in cache with TTL
    redis.setex(f"user:{user_id}", 300, json.dumps(user))  # 5 min TTL
    return user
```

**Pros:**
- Cache only stores requested data (no wasted space)
- Resilient to cache failure (just slower — falls back to DB)
- Works for any data store

**Cons:**
- Cache miss penalty: 3 trips on first access (check cache → miss → DB query → update cache)
- Stale data: Cache and DB can diverge if not carefully invalidated
- Cache stampede: If many users request the same key simultaneously on cache miss (all go to DB)

**Best for:** Read-heavy workloads, data that's expensive to fetch

---

## Read-Through Cache

Similar to cache-aside, but the cache library/layer manages the DB lookup automatically.

```
Read flow:
1. Application requests data from cache
2. Cache checks if data exists
3. Cache miss? Cache fetches from database automatically
4. Cache stores and returns data
```

Application code doesn't know about the database — it only talks to the cache.

```python
# With a read-through cache library:
user = cache.get(f"user:{user_id}")  # Cache handles DB lookup on miss
```

**Pros:** Simpler application code — no explicit cache management
**Cons:** Cache provider must understand your data model

**Used by:** Redis (with REdis-cache middleware), Ehcache (Java), some CDNs

---

## Write-Through Cache

Every write goes to the cache AND the database simultaneously.

```
Write flow:
1. Application writes to cache
2. Cache synchronously writes to database
3. Both updated before returning to application
```

```
Write: user update → Cache (written) → DB (written) → Response ✅
Read:  user request → Cache (always fresh) → Response ✅
```

**Pros:**
- Cache is always in sync with database
- No stale data on reads

**Cons:**
- Every write hits both cache and DB — higher write latency
- Cache is polluted with infrequently read data (write something once, never read)
- Not suitable if cache is much smaller than database

**Best for:** Use alongside read-through cache, data that is frequently read after being written

---

## Write-Behind (Write-Back) Cache

Writes go to cache first; the cache asynchronously flushes to the database in the background.

```
Write flow:
1. Application writes to cache
2. Cache immediately returns success ✅
3. Cache asynchronously writes to database (in background)
```

```
Write: user update → Cache (written immediately) → Response ✅
                         └─► DB (written async, few seconds later)
```

**Pros:**
- Very low write latency (write completes as soon as cache is updated)
- Batches multiple writes → reduces DB load
- Good for write-heavy workloads

**Cons:**
- Risk of data loss: If cache crashes before flushing, recent writes are lost
- Complexity: Cache must be durable (Redis persistence)
- DB may be stale for seconds/minutes

**Best for:** High write throughput, when slight data loss is acceptable (analytics, logging, game scores)

---

## Refresh-Ahead (Read-Ahead)

Cache automatically refreshes popular items before they expire.

```
At t=0: Key K is cached with TTL=300s
At t=250: K is accessed, cache detects TTL < threshold
           Cache asynchronously refreshes K from DB in background
At t=300: TTL expires but K was already refreshed at t=250
           No cache miss!
```

**Pros:** Eliminates cache miss spikes at TTL expiry
**Cons:** May refresh items that aren't re-requested

---

## Cache Eviction Policies

When the cache is full, something must be evicted. Common policies:

### LRU (Least Recently Used)
Evict the item that was accessed least recently.
```
Cache: [A, B, C, D] → Access A → [B, C, D, A] → Full, add E: evict B → [C, D, A, E]
```
Best for general-purpose caching. Redis default.

### LFU (Least Frequently Used)
Evict the item that has been accessed least frequently.
```
A accessed 100 times, B accessed 5 times → B evicted first
```
Better for workloads with a stable hot set. Avoids evicting popular items.

### TTL (Time To Live)
Items expire after a set time, regardless of access.
```
SET key value EX 300  # expires in 300 seconds
```
Used in combination with LRU/LFU.

### FIFO (First In First Out)
Evict the oldest item regardless of access. Rarely optimal.

### Random
Evict a random item. Surprisingly effective at scale.

---

## Cache Stampede (Thundering Herd)

When a popular cached item expires, many simultaneous requests all miss the cache and hit the database at once.

```
1000 users request item X simultaneously.
Item X's TTL just expired.
All 1000 requests go to the database at once → DB overloaded! ❌
```

**Solutions:**

1. **Lock on cache miss**: First thread acquires a lock and refills the cache. Others wait.
```python
with redis.lock(f"lock:{key}", timeout=5):
    data = db.query(...)
    redis.setex(key, 300, data)
```

2. **Probabilistic Early Expiration (PER)**: Randomly refresh before TTL expires.

3. **Stale-While-Revalidate**: Return the stale value while refreshing in the background.

4. **Cache warming**: Pre-populate cache before deploying. No cold-start problem.

---

## Cache Invalidation

"There are only two hard things in Computer Science: cache invalidation and naming things." — Phil Karlton

**Strategies:**

1. **TTL-based expiry**: Set a short TTL. Simple but may serve stale data up to TTL.

2. **Write-through invalidation**: When data changes, delete or update the cache entry.
```python
def update_user(user_id, data):
    db.update("users", user_id, data)
    redis.delete(f"user:{user_id}")  # Invalidate cache
```

3. **Event-driven invalidation**: Publish a "data changed" event; cache listener invalidates.

4. **Cache versioning**: Include a version number in the cache key.
```
Key: user:123:v5 (old version keys automatically become orphaned)
```

---

## Cache Architecture Patterns

### Client-Side Cache
Browser cache, OS page cache. Ultra-fast but limited size.

### Server-Side Local Cache (In-Process)
Cache within the application process memory (e.g., Guava Cache, Caffeine in Java, dict in Python).
- **Fastest** — no network hop
- Not shared between application instances
- Lost on restart

### Distributed Cache (Remote)
Shared cache across all application instances. Redis, Memcached.

```
App Instance 1 ─┐
App Instance 2 ─┼──► Redis Cluster ──► DB
App Instance 3 ─┘
```

### Multi-Level (L1 + L2) Cache
```
Request → L1 (local in-process cache) → L2 (Redis) → DB
```
- L1 hit: ~microseconds
- L2 hit: ~1ms (network)
- DB: ~10ms+

---

## Key Takeaways

1. **Cache-aside is the most flexible** and most common pattern
2. **Write-through keeps cache fresh** but adds write latency
3. **Write-behind reduces write latency** but risks data loss — use only for non-critical data
4. **Cache stampede** is a real production problem — use locks or probabilistic expiry
5. **Cache invalidation is hard** — prefer short TTLs or event-driven invalidation over complex logic
