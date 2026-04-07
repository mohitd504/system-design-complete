# Latency vs Throughput

## Definitions

### Latency
The **time taken** to process a single request from start to finish.

```
Client                  Server
  │──── Request ────────►│
  │                      │ processing time
  │◄─── Response ────────│

Latency = total time from sending request to receiving response
```

Measured in: milliseconds (ms), microseconds (µs), nanoseconds (ns)

Common percentiles:
- **P50 (median)**: 50% of requests are faster than this
- **P95**: 95% of requests are faster than this
- **P99**: 99% of requests are faster than this
- **P99.9 ("three nines")**: 99.9% of requests are faster than this

### Throughput
The **number of operations** a system can handle per unit of time.

```
[Request] [Request] [Request]     1000 req/s
    │          │          │
    ▼          ▼          ▼
┌────────────────────────────┐
│         Server             │
└────────────────────────────┘
         Throughput = 1000 requests/second
```

Measured in: requests per second (RPS), transactions per second (TPS), bytes per second (MB/s)

---

## The Relationship Between Latency and Throughput

They are **related but not the same**. A system can be:
- **High throughput, high latency**: Processes millions of records/sec but each takes 10 seconds (batch processing)
- **Low latency, low throughput**: Responds in 1ms but only handles 100 req/s
- **High throughput, low latency**: The ideal — but hard to achieve (requires careful engineering)

### Little's Law
In a stable system:

```
L = λ × W

L = average number of items in the system (queue + being processed)
λ = average arrival rate (requests per second)
W = average time an item spends in the system (latency)
```

If latency (W) increases while arrival rate (λ) stays the same, the queue (L) grows.
If the queue grows unbounded, the system is unstable.

---

## Latency Numbers Every Engineer Should Know

```
Operation                        Latency
─────────────────────────────────────────
L1 cache reference               0.5 ns
Branch misprediction             5 ns
L2 cache reference               7 ns
Mutex lock/unlock                25 ns
Main memory (RAM) access         100 ns
Send 1 KB over 1 Gbps network    10 µs
Read 1 MB sequentially from RAM  250 µs
Round trip in same datacenter    0.5 ms
Read 1 MB from SSD               1 ms
HDD seek                         10 ms
Read 1 MB from HDD               20 ms
Send packet CA → Netherlands → CA 150 ms
```

**Key insight:** Memory is 200,000x faster than a network call to another datacenter.

---

## Latency Components

Total latency = sum of all delays:

```
Network latency     │ Time for packet to travel (speed of light limit)
Queuing latency     │ Time waiting in server queue
Processing latency  │ Time actually computing the response
Serialization       │ Time to encode/decode (JSON, protobuf)
```

### Reducing Each Component

**Network latency:**
- Deploy servers closer to users (CDN, edge nodes, multi-region)
- Use faster protocols (HTTP/2, QUIC, gRPC)
- Keep connections alive (connection pooling)

**Queuing latency:**
- Scale horizontally (more servers)
- Reduce processing time (faster algorithms)
- Implement load shedding (reject low-priority requests under load)

**Processing latency:**
- Use caching to avoid recomputation
- Use efficient data structures (hash maps vs linear search)
- Precompute results where possible

**Serialization:**
- Use binary protocols (protobuf) instead of text (JSON)
- Compress payloads for large transfers

---

## Bandwidth vs Latency

**Bandwidth**: Maximum data transfer rate (pipe size)
**Latency**: Time for data to travel from source to destination (pipe length)

```
High bandwidth, high latency:
══════════════════════════════════════════════► large data, slow start
(Like a freight train — huge capacity, slow to arrive)

Low bandwidth, low latency:
══► small data, fast start
(Like a motorcycle — small payload, fast arrival)
```

**Example:** Sending 1 TB of data across the country

- Over internet (100 Mbps, 50ms latency): ~22 hours
- AWS Snowball physical device (FedEx): ~1 day

For massive data transfers, physical media can beat the internet!

---

## Throughput Bottlenecks

Every system has a **bottleneck** — the component that limits overall throughput.

```
Web Server (10,000 req/s) → Database (500 req/s) → Cache (100,000 req/s)
                                  ↑
                           Bottleneck here!
                           System throughput = 500 req/s
```

**Finding the bottleneck:**
1. Load test to identify which component saturates first
2. Look for: high CPU, high memory, I/O wait, connection pool exhaustion
3. Fix that bottleneck, then re-test (a new bottleneck will emerge)

---

## Tail Latency (The Long Tail Problem)

The **worst-case latency** (P99, P99.9) matters more than average latency for user experience. Slow requests create poor experiences.

```
P50:  10ms  ← most users experience this
P95:  50ms
P99: 200ms  ← 1% of users (10,000/million) experience this
P99.9: 2s   ← very slow requests
```

### Why Tail Latency Is Hard to Fix
1. Large services make many parallel sub-requests. If any one is slow, the whole request is slow.
2. Garbage collection pauses in Java/Go cause periodic spikes
3. Resource contention (locks, I/O)
4. Network congestion

### Strategies to Reduce Tail Latency
- **Hedged requests**: Send the same request to two replicas simultaneously; use whichever responds first
- **Timeouts + retries**: Don't wait forever for a slow request
- **Connection pooling**: Avoid connection establishment overhead
- **Reduce GC pressure**: Use off-heap storage, tune GC settings
- **Read from multiple replicas**: Spread read load

---

## Throughput Optimization Strategies

### Batching
Process multiple items together instead of one at a time.

```
Without batching: 1000 DB writes × 5ms each = 5000ms
With batching:    1 batch write of 1000 items × 50ms = 50ms (100x faster)
```

Used by: Kafka producers, database batch inserts, S3 multipart uploads

### Pipelining
Send multiple requests without waiting for each response.

```
Without pipelining:
Request 1 → wait → Request 2 → wait → Request 3

With pipelining:
Request 1 ──┐
Request 2 ──┼─► Server processes all, sends responses
Request 3 ──┘
```

Used by: HTTP/2 multiplexing, Redis pipelining

### Asynchronous Processing
Decouple request receipt from request processing.

```
Client → API Server → Queue → Workers (process async)
                  ↓
            Immediate 202 Accepted response
```

High throughput because the API server never blocks waiting for slow operations.

### Connection Pooling
Reuse existing database connections instead of establishing new ones per request.

```
Without pooling: Each request creates/destroys a DB connection (~20ms overhead)
With pooling:    Connections pre-established, reused (~0.1ms overhead)
```

---

## Latency-Throughput Trade-off

Sometimes increasing throughput increases latency:

```
Batch size = 1:   Throughput = 100 req/s, Latency = 10ms
Batch size = 100: Throughput = 500 req/s, Latency = 200ms (waits for batch to fill)
```

And vice versa:

```
Aggressive caching: Latency = 1ms, Throughput = 100,000 req/s (but stale data)
No caching:         Latency = 50ms, Throughput = 5,000 req/s (but fresh data)
```

---

## Key Takeaways

1. **Latency and throughput are different** — optimize for the one that matters for your use case
2. **Tail latency (P99, P99.9)** matters more than averages for user experience
3. **Every system has a bottleneck** — find and fix it, then find the next one
4. **Caching, batching, and pipelining** are the three fundamental throughput optimizations
5. **Little's Law** connects latency, throughput, and queue depth — keep queues short
