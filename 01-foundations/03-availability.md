# Availability

## What Is Availability?

Availability is the **percentage of time** a system is operational and able to serve requests. It's typically measured as:

```
Availability = Uptime / (Uptime + Downtime) × 100%
```

Or expressed as "nines":

| Availability | Downtime per Year | Downtime per Month | Downtime per Day |
|-------------|-------------------|--------------------|------------------|
| 90% (1 nine) | 36.5 days | 72 hours | 2.4 hours |
| 99% (2 nines) | 3.65 days | 7.2 hours | 14.4 minutes |
| 99.9% (3 nines) | 8.76 hours | 43.8 minutes | 1.44 minutes |
| 99.99% (4 nines) | 52.6 minutes | 4.38 minutes | 8.6 seconds |
| 99.999% (5 nines) | 5.26 minutes | 26.3 seconds | 0.86 seconds |
| 99.9999% (6 nines) | 31.6 seconds | 2.63 seconds | 86 ms |

**5 nines (99.999%)** is considered the gold standard for mission-critical systems (telecoms, banking).

---

## SLA, SLO, and SLI

These three terms are often confused but have distinct meanings:

### SLI — Service Level Indicator
A **quantitative measure** of some aspect of the level of service. Raw metrics.

Examples:
- Request success rate: `successful_requests / total_requests`
- Latency: P95 response time < 200ms
- Throughput: requests processed per second

### SLO — Service Level Objective
An **internal target** for an SLI. This is what your team aims to achieve.

Examples:
- 99.9% of requests succeed
- P99 latency < 500ms
- Error rate < 0.1%

### SLA — Service Level Agreement
A **contractual commitment** to customers. Usually less aggressive than SLOs (you need headroom). Breaching an SLA typically results in financial penalties or credits.

Examples:
- AWS EC2 promises 99.99% uptime. If availability drops below, customers get service credits.
- Google Cloud SLA: 99.95% for multi-regional services.

```
SLI → measured metric (e.g., 99.97% requests succeeded last month)
SLO → internal target  (e.g., ≥99.9% requests should succeed)
SLA → customer promise (e.g., ≥99.5%, below = refund)
```

**Error Budget:**
```
Error budget = 100% - SLO target
              = 100% - 99.9% = 0.1%

If your SLO is 99.9% over 30 days:
Error budget = 0.1% × 30 × 24 × 60 = 43.2 minutes of allowed downtime
```

Teams use error budgets to decide whether to ship new features or focus on reliability.

---

## Measuring Availability

### MTTR — Mean Time To Recovery
Average time to recover from a failure.

```
MTTR = Total downtime / Number of incidents
```

Lower MTTR = faster recovery = better availability.

### MTBF — Mean Time Between Failures
Average time between failures.

```
MTBF = Total uptime / Number of failures
```

Higher MTBF = more reliable = fewer failures.

### Availability Formula
```
Availability = MTBF / (MTBF + MTTR)
```

To improve availability, either:
1. Increase MTBF (make the system more robust)
2. Decrease MTTR (detect and recover faster)

---

## Availability in Series vs Parallel

### Components in Series
If your system requires **all components** to be available, availabilities multiply:

```
Service A (99.9%) → Service B (99.9%) → Service C (99.9%)

Combined availability = 99.9% × 99.9% × 99.9% = 99.7%
```

Every additional dependency in a call chain reduces total availability. This is why microservice architectures need careful design — a 10-service chain of 99.9% services = 99.0% availability.

### Components in Parallel (Redundancy)
If the system works as long as **at least one component** is available:

```
Service A (99.9%)
     ↓ (parallel)
Service B (99.9%)

Combined availability = 1 - (1 - 99.9%) × (1 - 99.9%)
                      = 1 - 0.001 × 0.001
                      = 1 - 0.000001
                      = 99.9999%
```

**Adding redundancy in parallel dramatically improves availability.**

---

## Achieving High Availability

### 1. Redundancy
Eliminate single points of failure by running multiple instances.

```
Without redundancy:          With redundancy:
┌──────────┐                 ┌──────────┐
│ Database │ ← SPOF          │ Primary  │──┐
└──────────┘                 └──────────┘  │ automatic
                             ┌──────────┐  │ failover
                             │ Replica  │◄─┘
                             └──────────┘
```

### 2. Failover
Automatically switch to a backup system when the primary fails.

**Active-Passive (Hot standby):** Backup is on standby and takes over when primary fails. Slightly slower failover.

**Active-Active:** All nodes serve traffic. If one fails, load is redistributed. Faster, but more complex.

### 3. Health Checks
Load balancers and orchestrators continuously check if instances are healthy. Unhealthy instances are removed from the pool.

```
Health check: GET /health HTTP/1.1
Expected: 200 OK
If 3 consecutive failures → remove from load balancer pool
```

### 4. Graceful Degradation
When part of the system fails, the rest continues with reduced functionality rather than failing completely.

```
Normal:   Full product page with reviews, recommendations, inventory
Degraded: Product page without recommendations (recommendation service is down)
          But checkout still works ✅
```

### 5. Circuit Breakers
Prevent a failing downstream service from causing cascading failures.

```
Request → Circuit Breaker → Downstream Service
                ↓
If failure rate > threshold: Circuit OPENS
All requests immediately fail fast (don't wait for timeout)
After cool-off period: Half-open state → probe with one request
```

### 6. Bulkheads
Isolate failures to prevent them from spreading.

```
Thread pool for Service A: 50 threads
Thread pool for Service B: 50 threads (separate)

If Service A is slow and exhausts its 50 threads,
Service B is unaffected.
```

### 7. Timeouts and Retries
- Always set timeouts on external calls. Without timeouts, slow services can exhaust thread pools.
- Use exponential backoff with jitter for retries to avoid thundering herd.

```python
# Exponential backoff with jitter
delay = min(base_delay * (2 ** attempt) + random(0, jitter), max_delay)
```

---

## Availability vs Reliability

| | Availability | Reliability |
|--|-------------|-------------|
| Definition | % of time system is up | System behaves correctly over time |
| Metric | Uptime % | MTBF, error rate |
| Example | "System was up 99.9% of last month" | "System correctly processed 99.99% of transactions" |
| Can be high while other is low? | Yes — system is up but gives wrong answers | Yes — system always gives correct answers but has planned maintenance windows |

---

## Real-World Availability Targets

| System | Availability Target |
|--------|---------------------|
| E-commerce checkout | 99.99% |
| Payment processing | 99.999% |
| Streaming media | 99.9% |
| Internal analytics dashboard | 99.5% |
| Batch ETL pipeline | 99% |
| Development/staging environment | 95% |

---

## Key Takeaways

1. **"Nines" of availability** are the standard way to communicate uptime targets
2. **SLI → SLO → SLA** is the hierarchy: measure → target → commit
3. **Error budgets** balance reliability work vs feature development
4. **Parallel redundancy** dramatically improves availability vs series composition
5. **High availability requires fault detection + failover + graceful degradation**
