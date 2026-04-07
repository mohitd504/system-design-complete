# Design a URL Shortener (TinyURL / Bitly)

## Problem Statement

Design a URL shortening service like TinyURL. Given a long URL, return a short URL (e.g., `tinyurl.com/abc123`). When the short URL is accessed, redirect to the original URL.

---

## Step 1: Clarify Requirements

### Functional Requirements
- Given a long URL, generate a unique short URL
- When a short URL is accessed, redirect to the original URL
- Custom aliases (optional): user can choose their own short code
- Short URLs expire after a configurable time (optional)

### Non-Functional Requirements
- System is read-heavy (100:1 read:write ratio)
- High availability (service must not go down)
- Low latency redirects (<10ms)
- Short codes must be unique

### Scale Estimates
```
Writes: 100M new URLs per day = ~1,200 writes/sec
Reads:  10B redirects per day = ~116,000 reads/sec (read-heavy!)

Storage:
  URL avg length: 100 bytes
  Short code: 7 characters
  Per record: ~500 bytes (with metadata)
  100M URLs/day × 365 days × 5 years = ~180B URLs
  Storage: 180B × 500 bytes = ~90 TB

Bandwidth:
  Reads: 116,000 req/s × 500 bytes = ~58 MB/s
```

---

## Step 2: High-Level Design

```
Client
  │
  ▼
Load Balancer
  │
  ├──────────────────┐
  ▼                  ▼
URL Shortener     URL Redirector
API Service        Service
  │                  │
  ▼                  ▼
Database          Cache (Redis)
(write)              │
                     ▼ (cache miss)
                  Database
                  (read)
```

---

## Step 3: Core Design Decision — Short Code Generation

### Option A: Random ID Generation
Generate a random 7-character alphanumeric string.

```
Characters: [a-z, A-Z, 0-9] = 62 chars
7 chars: 62^7 = 3.5 trillion combinations (enough for our 5-year storage)
```

**Problem:** Collisions. Must check if the code already exists.

```python
import random
import string

def generate_short_code():
    chars = string.ascii_letters + string.digits  # 62 characters
    return ''.join(random.choices(chars, k=7))

def create_short_url(long_url):
    for _ in range(10):  # retry up to 10 times on collision
        code = generate_short_code()
        if not db.exists(code):
            db.insert(code, long_url)
            return f"https://tinyurl.com/{code}"
    raise Exception("Failed to generate unique code")
```

### Option B: Hash-Based Generation (MD5/SHA-256)
Hash the long URL, take the first 7 characters of the hash.

```python
import hashlib
import base64

def generate_short_code(long_url):
    hash_bytes = hashlib.md5(long_url.encode()).digest()
    code = base64.urlsafe_b64encode(hash_bytes)[:7].decode()
    return code
```

**Problem:** Different URLs hashing to the same code (MD5 collision is unlikely, but truncating to 7 chars increases collision probability). Also: same URL always generates same code, preventing two users from creating different short codes for the same long URL.

### Option C: Counter-Based with Base62 Encoding ✅ (Best)

Use a global counter. Encode the counter value in base62.

```
Counter: 1 → "0000001"
Counter: 2 → "0000002"
...
Counter: 3,521,614,606,208 → "zzzzzzz"
```

```python
BASE62 = "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ"

def base62_encode(num):
    if num == 0:
        return BASE62[0]
    result = []
    while num:
        result.append(BASE62[num % 62])
        num //= 62
    return ''.join(reversed(result)).zfill(7)

def create_short_url(long_url):
    counter = db.increment("global_counter")  # atomic increment
    code = base62_encode(counter)
    db.insert(code, long_url, ttl=None)
    return f"https://tinyurl.com/{code}"
```

**Problem with single counter:** Single point of failure, bottleneck.

**Solution:** Range-based ID generation. Each API server claims a range of IDs (e.g., 1-1000) from a central store, then uses them locally.

---

## Step 4: Data Model

```sql
CREATE TABLE urls (
    short_code    VARCHAR(10) PRIMARY KEY,
    long_url      TEXT NOT NULL,
    user_id       INTEGER,          -- if logged in
    created_at    TIMESTAMP DEFAULT NOW(),
    expires_at    TIMESTAMP,        -- NULL = never expires
    click_count   BIGINT DEFAULT 0
);

CREATE INDEX idx_urls_user_id ON urls(user_id);
CREATE INDEX idx_urls_expires_at ON urls(expires_at) WHERE expires_at IS NOT NULL;
```

For high scale, use a NoSQL store (DynamoDB, Cassandra) keyed on `short_code` — simple key-value lookup.

---

## Step 5: Redirect Service Design

```python
def redirect(short_code):
    # Check cache first (Redis)
    long_url = redis.get(f"url:{short_code}")

    if not long_url:
        # Cache miss: query database
        record = db.get(f"SELECT long_url, expires_at FROM urls WHERE short_code = ?", short_code)

        if not record:
            return 404

        if record.expires_at and record.expires_at < now():
            return 410  # Gone — expired

        long_url = record.long_url
        redis.setex(f"url:{short_code}", 86400, long_url)  # cache 24 hours

    # Async: increment click count (don't block redirect)
    analytics_queue.publish({"short_code": short_code, "timestamp": now()})

    return 301 if permanent else 302, Location=long_url
```

### 301 vs 302 Redirect

**301 Moved Permanently**: Browser caches the redirect. Future clicks go directly to destination. No load on our server after first click. **But:** Click counting breaks (browser doesn't request our server again).

**302 Found (Temporary)**: Every click goes through our server. Enables accurate click tracking. **But:** More load on our servers.

**Choose 302** if you need analytics. **Choose 301** if you want minimal load and don't need per-click tracking.

---

## Step 6: Caching Strategy

**What to cache:** short_code → long_url mappings (high read, rarely changes)

**Cache**: Redis with LRU eviction (most URLs are accessed once or twice; popular ones get cached)

```
Cache ratio: 80% of traffic goes to 20% of URLs (Pareto principle)
Cache ~20% of daily reads → dramatically reduces DB load

Cache size: 116,000 req/s × 20% × 500 bytes = ~10 GB/day of hot data
Redis with 20 GB RAM handles this easily
```

---

## Step 7: Complete Architecture

```
┌─────────────┐
│   Clients   │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│  CDN/DNS    │  ← Global load balancing
└──────┬──────┘
       │
       ▼
┌─────────────────────────────────────────┐
│           Load Balancer                 │
└────────────────┬────────────────────────┘
                 │
     ┌───────────┴───────────┐
     ▼                       ▼
┌──────────┐          ┌──────────────┐
│ Shortener│          │  Redirector  │
│  API     │          │  Service     │
│ (write)  │          │ (read, 100x) │
└────┬─────┘          └─────┬────────┘
     │                      │
     │               ┌──────▼──────┐
     │               │  Redis Cache │
     │               │  (20GB hot  │
     │               │   data)     │
     │               └──────┬──────┘
     │                      │ cache miss
     ▼                      ▼
┌─────────────────────────────────────────┐
│      Database (Cassandra / DynamoDB)    │
│  Primary Key: short_code               │
│  Replicated across 3 availability zones│
└─────────────────────────────────────────┘
         │
         ▼
┌────────────────┐
│ Analytics      │
│ (Kafka → S3 →  │
│  Spark/Athena) │
└────────────────┘
```

---

## Step 8: Handling Expiration

**Option 1: Lazy deletion** — check `expires_at` on each read; serve 410 if expired. Clean up with background job.

**Option 2: Eager deletion** — TTL in Redis automatically expires cache; scheduled job deletes from DB.

```sql
-- Background cleanup job (runs nightly):
DELETE FROM urls WHERE expires_at < NOW() - INTERVAL '1 day';
```

---

## Summary

| Aspect | Decision |
|--------|---------|
| Short code generation | Counter + Base62 encoding |
| Database | Cassandra (key-value lookup, scale) |
| Cache | Redis (LRU, 24h TTL) |
| Redirect type | 302 (for analytics) |
| Scale | ~116K redirects/sec, 10TB/year |
| Availability | 99.99% (multi-AZ deployment) |
