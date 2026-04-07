# Rate Limiting

## What Is Rate Limiting?

Rate limiting controls the rate at which a client can make requests to a service. It protects services from:
- **DDoS attacks**: Prevent a single client from overwhelming the service
- **Abuse**: Prevent scraping, brute force, spam
- **Fair usage**: Ensure one user's heavy usage doesn't affect others
- **Cost control**: Limit API usage in paid tiers

---

## Rate Limiting Algorithms

### 1. Token Bucket ✅ (Most Common)

A bucket holds N tokens. Each request consumes one token. Tokens are added at a fixed rate (R per second). If the bucket is empty, requests are rejected.

```
Bucket: [🪙🪙🪙🪙🪙] (5 tokens max)
Refill rate: 2 tokens/second

t=0: Bucket has 5 tokens
t=0: 3 requests → consume 3 tokens → bucket: [🪙🪙]
t=1: 2 requests → consume 2 tokens → bucket: [] (empty)
t=1: Refill 2 → bucket: [🪙🪙]
t=1: 3 requests → consume 2, reject 1 → bucket: []
```

**Pros:**
- Allows bursting (bucket can be full, client can burst up to N requests instantly)
- Smooth average rate enforcement
- Works well for APIs

**Implementation:**
```python
import time
import redis

def is_allowed_token_bucket(user_id, capacity=10, refill_rate=1.0):
    """capacity=10 tokens max, refill_rate=1 token/sec"""
    key = f"ratelimit:token_bucket:{user_id}"
    now = time.time()

    # Lua script for atomic operations
    lua_script = """
    local key = KEYS[1]
    local capacity = tonumber(ARGV[1])
    local refill_rate = tonumber(ARGV[2])
    local now = tonumber(ARGV[3])

    local bucket = redis.call('HMGET', key, 'tokens', 'last_refill')
    local tokens = tonumber(bucket[1]) or capacity
    local last_refill = tonumber(bucket[2]) or now

    -- Add tokens based on time elapsed
    local elapsed = now - last_refill
    tokens = math.min(capacity, tokens + elapsed * refill_rate)

    if tokens >= 1 then
        tokens = tokens - 1
        redis.call('HMSET', key, 'tokens', tokens, 'last_refill', now)
        redis.call('EXPIRE', key, 3600)
        return 1  -- allowed
    else
        redis.call('HMSET', key, 'tokens', tokens, 'last_refill', now)
        redis.call('EXPIRE', key, 3600)
        return 0  -- rejected
    end
    """
    result = redis.eval(lua_script, 1, key, capacity, refill_rate, now)
    return result == 1
```

### 2. Leaky Bucket

A bucket of fixed size. Requests enter the bucket and "leak" (are processed) at a fixed rate. If the bucket is full, new requests are dropped.

```
Incoming requests:
  → enter bucket (queue)
  → processed at fixed rate (1 req/sec)
  → if bucket is full → request dropped

Unlike token bucket: NO bursting. Output rate is always constant.
```

**Pros:** Smooth output rate, prevents traffic spikes from reaching backend
**Cons:** No burst handling, queue delay for requests

**Use when:** You need to smooth traffic to a rate-sensitive backend (e.g., third-party API with strict rate limits)

### 3. Fixed Window Counter

Count requests in a fixed time window (e.g., per minute).

```
Limit: 100 requests/minute

Window 12:00:00 - 12:00:59:
  requests: 100 (limit reached, reject further requests)

Window 12:01:00 - 12:01:59:
  requests: 0 (reset)
```

**Pros:** Simple to implement
**Cons:** Boundary problem — client can send 100 at 12:00:59 and 100 at 12:01:00 = 200 in 2 seconds!

```
12:00:50 → 100 requests ✅
12:01:05 → 100 requests ✅ ← 200 requests in 15 seconds!
```

### 4. Sliding Window Log

Track the timestamp of each request. Count requests within the last N seconds.

```
Limit: 100 requests/minute

At t=12:01:30, request arrives:
  Look at timestamps of last 60 seconds: 12:00:30 - 12:01:30
  Count: 87 requests → 87 < 100 → ALLOWED ✅

At t=12:01:45, request arrives:
  Timestamps in 12:00:45 - 12:01:45: 99 requests → 99 < 100 → ALLOWED ✅

At t=12:01:50, request arrives:
  Timestamps in 12:00:50 - 12:01:50: 100 requests → REJECT ❌
```

**Pros:** No boundary problem, precise
**Cons:** Memory intensive (must store timestamp of every request)

**Implementation with Redis sorted set:**
```python
def is_allowed_sliding_window_log(user_id, limit=100, window_seconds=60):
    key = f"ratelimit:sliding_log:{user_id}"
    now = time.time()
    window_start = now - window_seconds

    pipeline = redis.pipeline()
    pipeline.zremrangebyscore(key, 0, window_start)    # Remove old entries
    pipeline.zadd(key, {str(now): now})                # Add current timestamp
    pipeline.zcard(key)                                # Count in window
    pipeline.expire(key, window_seconds + 1)
    results = pipeline.execute()

    count = results[2]
    return count <= limit
```

### 5. Sliding Window Counter ✅ (Best Balance)

Combines fixed window simplicity with sliding window accuracy.

```
Limit: 100 requests/minute

At t=12:01:15 (15 seconds into minute 12:01):
  Current window (12:01): 40 requests
  Previous window (12:00): 80 requests

  Requests in rolling window:
    = previous × (1 - elapsed/window) + current
    = 80 × (1 - 15/60) + 40
    = 80 × 0.75 + 40
    = 60 + 40 = 100 → exactly at limit!
```

**Pros:** Accurate, memory-efficient (only store two counters per user)
**Cons:** Slightly less accurate than log (approximates)

```python
def is_allowed_sliding_window_counter(user_id, limit=100, window_seconds=60):
    key_current = f"ratelimit:{user_id}:{int(time.time() // window_seconds)}"
    key_previous = f"ratelimit:{user_id}:{int(time.time() // window_seconds) - 1}"

    now = time.time()
    elapsed_in_window = now % window_seconds
    weight_previous = 1 - elapsed_in_window / window_seconds

    pipeline = redis.pipeline()
    pipeline.incr(key_current)
    pipeline.expire(key_current, window_seconds * 2)
    pipeline.get(key_previous)
    results = pipeline.execute()

    current_count = results[0]
    previous_count = int(results[2] or 0)

    estimated_count = previous_count * weight_previous + current_count
    return estimated_count <= limit
```

---

## Algorithm Comparison

| Algorithm | Memory | Burst | Accuracy | Complexity |
|-----------|--------|-------|----------|------------|
| Token Bucket | Low | ✅ Allows | High | Medium |
| Leaky Bucket | Low | ❌ No | High | Medium |
| Fixed Window | Very low | ❌ Boundary issue | Low | Low |
| Sliding Window Log | High | ❌ No | Very high | Medium |
| Sliding Window Counter | Very low | ❌ No | High | Low |

**Best general choice:** **Token Bucket** (allows bursting) or **Sliding Window Counter** (simplest accurate)

---

## Rate Limiting Dimensions

Rate limiting can be applied at multiple dimensions simultaneously:

```
Per user:        user:123 → 100 req/min
Per IP:          ip:1.2.3.4 → 60 req/min
Per API key:     key:abc123 → 10,000 req/hour
Per endpoint:    POST /login → 5 req/min per IP (brute force protection)
Global:          Total system → 1M req/min (circuit breaker)
```

---

## HTTP Response for Rate Limited Requests

```http
HTTP/1.1 429 Too Many Requests
Content-Type: application/json
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1704067200
Retry-After: 47

{
  "error": "rate_limit_exceeded",
  "message": "Too many requests. Please wait before retrying.",
  "retry_after_seconds": 47
}
```

---

## Distributed Rate Limiting

When multiple API server instances are behind a load balancer, rate limiting must be centralized.

```
Without centralized rate limiting:
  User → Server 1 (100 req limit) → uses 100 req on Server 1
  User → Server 2 (100 req limit) → uses 100 req on Server 2
  Total: 200 requests (bypass!)

With Redis as central counter:
  User → Server 1 → incr Redis counter → 100 req globally
  User → Server 2 → incr Redis counter → 100 (rejected!)
```

**Use Redis** for distributed rate limiting. It's fast enough (single Redis can handle 500K+ INCR ops/sec).

---

## Rate Limiting in Practice

### Nginx Rate Limiting
```nginx
# Limit each IP to 10 requests/sec with burst of 20
limit_req_zone $binary_remote_addr zone=api:10m rate=10r/s;

server {
    location /api/ {
        limit_req zone=api burst=20 nodelay;
        limit_req_status 429;
    }
}
```

### AWS API Gateway
```json
{
  "throttle": {
    "burstLimit": 5000,
    "rateLimit": 2000
  }
}
```

### Stripe API Rate Limits
Stripe uses token bucket per API key:
- 100 req/sec in test mode
- 100 req/sec in live mode (per key)
- Specific endpoints have lower limits (fraud-sensitive endpoints)

---

## Key Takeaways

1. **Token bucket is the most flexible** — allows bursting while enforcing average rate
2. **Sliding window counter** is the best balance of accuracy and simplicity for most cases
3. **Redis is the standard backend** for distributed rate limiting
4. **Multi-dimensional limiting** (per user + per endpoint + per IP) provides comprehensive protection
5. **Return proper 429 responses** with Retry-After headers so clients can handle throttling gracefully
