# Circuit Breaker Pattern

## The Problem: Cascading Failures

In a microservices architecture, services call each other. If a downstream service is slow or failing, upstream services might:
1. Wait for timeouts (thread starvation)
2. Retry and amplify load on the failing service
3. Cause the entire request chain to fail slowly

```
User Request
    → Service A (waits 30s for timeout)
        → Service B (waits 30s for timeout)
            → Service C (failing ❌)

Result: 30 seconds of blocked threads throughout the chain
        Thread pools exhausted
        Service A, B go down too (cascade failure!)
```

---

## The Solution: Circuit Breaker

A circuit breaker monitors calls to a downstream service and, when the failure rate exceeds a threshold, it "opens" the circuit — immediately returning an error instead of attempting the call. This:
- Fails fast (no waiting for timeouts)
- Gives the downstream service time to recover
- Prevents cascading failures

Named after electrical circuit breakers that trip to prevent overloads.

---

## Circuit Breaker States

```
         Success rate OK             Failure rate > threshold
         ┌──────────────────────────────────────────────────┐
         │                                                  │
    ┌────▼────┐    Too many     ┌──────────┐               │
    │ CLOSED  │ ───failures──► │  OPEN    │               │
    │(normal) │                │(fail fast)│               │
    └────▲────┘                └─────┬─────┘               │
         │                          │                      │
         │                    After timeout                │
         │                          │                      │
         │                    ┌─────▼────────┐            │
         └────── Success  ────│ HALF-OPEN    │────Fail ───┘
                              │(probe state) │
                              └──────────────┘
```

### CLOSED (Normal Operation)
Requests pass through to the downstream service. Failures are counted.

```
Failure rate < threshold (e.g., 50%):
  All requests forwarded normally
  Failure counter increments on each failure
```

### OPEN (Failing Fast)
Circuit is tripped. All requests immediately return an error without calling downstream.

```
Failure rate > threshold:
  Circuit opens
  All requests → immediate error ("Service unavailable")
  No requests sent to downstream service
  Timer starts (e.g., 30 seconds)
```

### HALF-OPEN (Recovery Probe)
After the timeout, allow one request through to test if the downstream service has recovered.

```
After 30 seconds in OPEN state:
  One request is allowed through

  If request succeeds → Close circuit (back to CLOSED)
  If request fails → Open circuit again (back to OPEN, reset timer)
```

---

## Configuration Parameters

```python
circuit_breaker = CircuitBreaker(
    failure_threshold=50,      # Open when 50% of requests fail
    success_threshold=2,       # Close after 2 consecutive successes in HALF-OPEN
    timeout=30,                # Stay OPEN for 30 seconds before trying HALF-OPEN
    minimum_calls=10,          # Minimum requests before evaluating failure rate
    sliding_window_size=60,    # Evaluate failure rate over 60 seconds
)
```

---

## Fallback Strategies

When the circuit is open (or the request fails), what should the service return?

### Return Cached Data
```python
def get_product_details(product_id):
    try:
        with circuit_breaker:
            return product_service.get(product_id)
    except CircuitBreakerOpenError:
        # Return cached version (may be slightly stale)
        cached = cache.get(f"product:{product_id}")
        if cached:
            return cached
        return {"id": product_id, "status": "temporarily unavailable"}
```

### Return Default/Degraded Response
```python
def get_recommendations(user_id):
    try:
        with circuit_breaker:
            return recommendation_service.get(user_id)
    except CircuitBreakerOpenError:
        # Return generic popular items instead
        return get_popular_items()
```

### Fail Silently
For non-critical features (ads, recommendations), simply omit them.

```python
recommendations = []
try:
    with circuit_breaker:
        recommendations = recommendation_service.get(user_id)
except CircuitBreakerOpenError:
    pass  # Page still works without recommendations

return render_page(content=main_content, recommendations=recommendations)
```

---

## Implementation Examples

### Python (pybreaker)
```python
import pybreaker

db_circuit_breaker = pybreaker.CircuitBreaker(fail_max=5, reset_timeout=60)

@db_circuit_breaker
def get_user_from_db(user_id):
    return db.query("SELECT * FROM users WHERE id = ?", user_id)

# Usage:
try:
    user = get_user_from_db(123)
except pybreaker.CircuitBreakerError:
    user = get_user_from_cache(123)  # fallback
```

### Java (Resilience4j)
```java
CircuitBreakerConfig config = CircuitBreakerConfig.custom()
    .failureRateThreshold(50)
    .waitDurationInOpenState(Duration.ofSeconds(30))
    .slidingWindowSize(10)
    .minimumNumberOfCalls(5)
    .build();

CircuitBreaker circuitBreaker = CircuitBreaker.of("productService", config);

Supplier<Product> decorated = CircuitBreaker.decorateSupplier(
    circuitBreaker, () -> productService.getProduct(id));

Try<Product> result = Try.ofSupplier(decorated)
    .recover(CircuitBreakerOpenException.class, ex -> getCachedProduct(id));
```

---

## Circuit Breaker + Retry + Timeout Stack

In production, circuit breakers are combined with timeouts and retry logic:

```
Request
  → Set timeout (5s)
    → Retry (max 3 times, exponential backoff)
      → Circuit Breaker (open after 50% failure rate)
        → Downstream Service
```

**Order matters:**
- Timeout wraps the entire operation (including retries)
- Retries are inside the circuit breaker (failed retries count toward circuit state)

---

## Circuit Breaker in Service Mesh (Istio)

Service meshes implement circuit breaking at the infrastructure level, removing the need for per-service implementations.

```yaml
# Istio DestinationRule
apiVersion: networking.istio.io/v1alpha3
kind: DestinationRule
metadata:
  name: product-service
spec:
  host: product-service
  trafficPolicy:
    outlierDetection:
      consecutiveErrors: 5          # open after 5 consecutive errors
      interval: 30s                 # evaluate every 30 seconds
      baseEjectionTime: 30s         # eject for 30 seconds
      maxEjectionPercent: 100       # up to 100% of hosts can be ejected
```

---

## Monitoring Circuit Breakers

Essential metrics to track:
- `circuit_breaker_state` (CLOSED=0, OPEN=1, HALF_OPEN=2)
- `circuit_breaker_calls_total` (by state)
- `circuit_breaker_failure_rate` (rolling average)
- `circuit_breaker_not_permitted_total` (requests rejected while OPEN)

Alert on: circuit breaker state = OPEN for > 5 minutes.

---

## Key Takeaways

1. **Circuit breakers prevent cascading failures** in microservice chains
2. **Three states: CLOSED → OPEN → HALF-OPEN** with automatic recovery
3. **Always define a fallback** — cached data, default response, or graceful omission
4. **Configure thresholds carefully** — too sensitive = nuisance trips; too lenient = slow detection
5. **Service meshes (Istio, Linkerd)** can implement circuit breaking without code changes
