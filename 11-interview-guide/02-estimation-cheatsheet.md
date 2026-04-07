# Back-of-Envelope Estimation Cheatsheet

## Latency Numbers

```
Operation                              Latency        Notes
─────────────────────────────────────────────────────────────
L1 cache reference                     0.5 ns
Branch misprediction                   5   ns
L2 cache reference                     7   ns         14x L1
Mutex lock/unlock                      25  ns
Main memory access                     100 ns         200x L1
Compress 1K bytes (Snappy)             3   µs
Send 1KB over 1Gbps network            10  µs
Read 4KB from SSD                      150 µs
Read 1 MB from SSD                     1   ms
Round trip same datacenter             0.5 ms
Read 1 MB from RAM                     0.25ms
HDD seek                               10  ms
Read 1MB from HDD                      20  ms
Send packet CA → EU → CA              150  ms
```

**Key rules of thumb:**
- RAM is **200x faster** than SSD
- SSD is **200x faster** than HDD (for random reads)
- Network within datacenter: **0.5ms**
- Network cross-continent: **150ms**

---

## Powers of Two Cheatsheet

```
Power  | Exact Value    | Approx  | Name
───────┼───────────────┼─────────┼──────────────
2^10   = 1,024          ~1K       Kilobyte (KB)
2^20   = 1,048,576      ~1M       Megabyte (MB)
2^30   = 1,073,741,824  ~1B       Gigabyte (GB)
2^32   = 4,294,967,296  ~4B       (32-bit int max)
2^40   = ~1 trillion    ~1T       Terabyte (TB)
2^63   = ~9.2 × 10^18   ~9.2 × 10^18  (64-bit int max)
```

---

## Data Size Reference

```
Object                      Size
───────────────────────────────────────────
1 ASCII character           1 byte
1 UTF-8 character           1-4 bytes
1 integer (int32)           4 bytes
1 long (int64)              8 bytes
1 UUID (string)             36 bytes
1 URL (average)             100 bytes
1 Tweet (text only)         ~280 bytes
1 short message             ~100 bytes
1 email (text)              ~10 KB
1 icon / small image        ~10 KB
1 thumbnail (100px)         ~10 KB
1 profile photo (400px)     ~100 KB
1 high-res photo (1080p)    ~3 MB
1 second HD video           ~3-10 MB
1 minute HD video           ~180-600 MB
1 hour HD video             ~600 MB - 2 GB
1 4K movie                  ~50 GB
```

---

## Time Conversions

```
1 day    = 86,400 seconds   (≈ 10^5 sec)
1 week   = 604,800 seconds  (≈ 6 × 10^5 sec)
1 month  = 2,628,000 seconds (≈ 2.6 × 10^6 sec)
1 year   = 31,536,000 seconds (≈ 3 × 10^7 sec)

Quick estimate: 1 million requests/day = ~12 requests/sec
                1 billion requests/day = ~12,000 requests/sec
```

---

## QPS Calculations (Quick Reference)

```
Scenario → QPS

1M events/day     → 12 /sec
10M events/day    → 115 /sec
100M events/day   → 1,150 /sec
1B events/day     → 11,500 /sec
10B events/day    → 115,000 /sec

Formula: QPS = events/day ÷ 86,400
```

**Peak QPS rule of thumb:** Peak is usually 2-3x average

---

## Storage Estimation Template

```
Storage = (writes/day) × (object size) × (retention years) × (replication factor)

Example: Design a tweet storage system
  Tweets: 350M/day
  Object size: 300 bytes (text + metadata)
  Retention: 5 years
  Replication: 3x

  Storage = 350M × 300 bytes × 365 × 5 × 3
          = 350,000,000 × 300 × 1825 × 3
          = ~576 TB
```

---

## Network Bandwidth

```
Bandwidth = QPS × average response size

Example: Twitter read timeline
  QPS: 100,000 reads/sec
  Response size: 1 KB (20 tweet metadata)

  Bandwidth = 100,000 × 1024 bytes = ~100 MB/s = ~0.8 Gbps
```

---

## Database Sizing

```
Single MySQL server can handle:
  Read QPS:   ~5,000 - 10,000 simple queries/sec
  Write QPS:  ~1,000 - 5,000 simple writes/sec

With read replicas:
  Read QPS:   scales linearly with replicas

When to shard:
  > 100M rows in a heavily queried table
  > 1TB data per table
  > 10,000 writes/sec sustained
```

---

## Cache Sizing

```
Rule: Cache the "hot" 20% of data (Pareto principle: handles 80% of traffic)

Example: Instagram photos
  1M photos requested per day
  Cache 20%: 200,000 photos
  Average photo (thumbnail): 100 KB
  Cache size: 200,000 × 100KB = 20 GB

Redis server: 64-128 GB RAM handles most use cases
```

---

## Real System Reference Numbers

```
System           | Scale
─────────────────┼────────────────────────────────
Twitter          | 350M tweets/day, 500M users
Instagram        | 100M photos/day, 2B users
Facebook         | 3.5B users, 100B messages/day
Netflix          | 250M subscribers, 250M hours/day viewed
YouTube          | 500 hours of video uploaded/min
WhatsApp         | 100B messages/day
Uber             | 25M trips/day
Amazon           | 1.6B items in catalog, $1.3M revenue/min at peak
Google Search    | 8.5B searches/day
Spotify          | 456M users, 100M songs
```

---

## Common Interview Estimations

### "Design a Photo Sharing App (Instagram)"
```
Users: 1B registered, 500M DAU
Photo uploads: 100M/day = ~1,160 uploads/sec
Photo views: 2B/day = ~23,000 views/sec
Storage: 100M × 3 MB avg = 300 TB/day (!)
  → After compression: ~100 TB/day new storage
  → 5 years: ~180 PB

CDN bandwidth: 23,000 views × 50 KB (thumbnail) = 1.15 GB/s outbound
```

### "Design a Chat System (WhatsApp)"
```
Users: 2B, 100M active simultaneously at peak
Messages: 100B/day = ~1.16M messages/sec
Message size: 100 bytes (text) avg
Storage: 100B × 100 bytes = 10 TB/day
Connections: 100M concurrent WebSocket connections needed
  → Need ~1M WebSocket servers (each handles 100 connections efficiently)
  → Actually efficient servers handle 100K connections each → 1,000 servers
```

### "Design a Search Engine"
```
Web pages indexed: 30B
Index size: 30B × 500 bytes avg URL+content = 15 TB
  → Inverted index much smaller with compression: ~1-2 TB
Queries: 8.5B/day = ~100,000 queries/sec
Response SLA: P99 < 200ms
```

---

## The Estimation Mindset

1. **Round numbers aggressively**: 86,400 → 10^5, 1B × 300 bytes → 300 GB
2. **Get the order of magnitude right**: 100 MB vs 100 GB matters; 90 GB vs 110 GB doesn't
3. **Show your work**: "I'm estimating 100M users × 10 KB per user = 1 TB"
4. **State assumptions**: "Assuming 80/20 read-write ratio..."
5. **Connect to architecture**: "With 10,000 writes/sec, we'll need sharding; a single MySQL can handle ~5,000"

---

## Rule of Thumb: When to Use What

| Situation | Solution |
|-----------|---------|
| Reads > 10x writes | Add read replicas |
| Writes > 5,000/sec | Shard database |
| Latency < 5ms required | Add cache (Redis) |
| Users in multiple continents | CDN + multi-region |
| > 1TB data per table | Shard or use NoSQL |
| Event-driven integration | Kafka |
| Simple task queue | SQS/RabbitMQ |
| Searching text | Elasticsearch |
| ML/recommendations | Separate ML service |
| Images/videos | Object storage + CDN |
