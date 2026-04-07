# Design Uber (Ride-Hailing System)

## Problem Statement

Design a ride-hailing service like Uber where riders can request rides and nearby drivers can accept them. The system must match riders with drivers in real time.

---

## Step 1: Clarify Requirements

### Functional Requirements
- Riders can request a ride from their location to a destination
- Drivers can indicate availability and receive ride requests
- System matches available drivers to riders based on proximity
- Real-time location tracking during the ride
- Price estimate before confirmation
- Trip history for both riders and drivers

### Non-Functional Requirements
- Low latency for matching (<3 seconds from request to match)
- Location updates must be processed in real time
- 99.99% availability (can't have system go down during rides)
- Scalability: handle surge events (concerts, airports)

### Scale Estimates
```
Active users: 10M riders, 5M drivers globally
Active drivers at peak: ~1M
Location updates: 1M drivers × 1 update/4 seconds = 250,000 updates/sec
Ride requests: 10M rides/day = ~120 requests/sec
Trip duration average: 20 minutes
```

---

## Step 2: Core Problem — Location-Based Matching

The hardest part: given a rider at location (lat, lng), find the N nearest available drivers within X km.

### Option 1: SQL with Geospatial Queries
```sql
SELECT driver_id, latitude, longitude,
       SQRT(POW(69.1 * (latitude - 37.7749), 2) +
            POW(69.1 * (longitude - (-122.4194)) * COS(37.7749/57.3), 2)) AS distance
FROM active_drivers
WHERE latitude BETWEEN 37.7 AND 37.8
AND longitude BETWEEN -122.5 AND -122.3
ORDER BY distance
LIMIT 10;
```

**Problem:** 1M drivers, 120 ride requests/sec × complex geo queries = DB overloaded.

### Option 2: Geohash ✅ (Better)

**Geohash** divides the earth into a grid. Each cell has a string identifier. Nearby locations share a common prefix.

```
San Francisco (37.7749, -122.4194) → geohash "9q8yy"
Adjacent cells: "9q8yx", "9q8yz", "9q8y8", etc.

Precision:
  Length 4: ~40km × 20km cell
  Length 5: ~5km × 5km cell
  Length 6: ~1.2km × 600m cell
  Length 7: ~150m × 150m cell
```

**Using Redis + Geohash:**
```python
# Driver updates location:
def update_driver_location(driver_id, lat, lng):
    # Store in Redis geo set (Redis handles geohash internally)
    redis.geoadd("active_drivers", lng, lat, driver_id)
    # Also store in driver state: available, on trip, offline
    redis.hset(f"driver:{driver_id}", "status", "available")

# Find nearby drivers:
def find_nearby_drivers(lat, lng, radius_km=5, limit=20):
    # GEORADIUS returns drivers within radius, sorted by distance
    nearby = redis.georadius(
        "active_drivers",
        lng, lat,           # center point
        radius_km, "km",    # search radius
        "WITHCOORD",        # include coordinates
        "WITHDIST",         # include distance
        "ASC",              # sort by distance
        "COUNT", limit      # max results
    )
    return [
        {"driver_id": d[0], "distance_km": d[1], "coords": d[2]}
        for d in nearby
        if redis.hget(f"driver:{d[0]}", "status") == "available"
    ]
```

### Option 3: Quadtree (Uber's Actual Approach)

Uber built their own geospatial index called **S2** (Google S2 geometry library).

S2 divides the earth into a hierarchy of cells at different precision levels. Each cell has a unique 64-bit ID.

```
Level 12 cells: ~3.3 km² each (useful for local search)
Level 14 cells: ~0.2 km² each (fine-grained)

Driver at (37.77, -122.41) → S2 Cell ID at level 12: 3838303647494217728

Find nearby drivers:
  1. Get S2 cells covering search radius
  2. Look up all drivers in those cells
  3. Filter by availability
  4. Sort by distance
```

---

## Step 3: Matching Algorithm

Once nearby drivers are found, which one to assign?

### Simple: Nearest Available Driver
```python
def match_driver(rider_request):
    nearby_drivers = find_nearby_drivers(
        rider_request.pickup_lat,
        rider_request.pickup_lng,
        radius_km=5
    )

    if not nearby_drivers:
        return None  # No drivers available

    # Select nearest
    best_driver = min(nearby_drivers, key=lambda d: d['distance_km'])

    # Try to assign (with lock to prevent double-assignment)
    success = try_assign_driver(best_driver['driver_id'], rider_request.id)
    if success:
        return best_driver
    else:
        # Driver was just assigned to another rider — try next
        return match_driver_from(nearby_drivers[1:], rider_request)
```

### Advanced: ETA-Based Matching
Don't use straight-line distance — use actual **ETA** (estimated time of arrival considering traffic, road network).

```
Nearby drivers (straight line):
  Driver A: 0.5 km (but going opposite direction on a one-way street, ETA 8 min)
  Driver B: 0.8 km (directly approaching, ETA 2 min) ← better match!

Uber uses Google Maps / HERE Maps for ETA calculation.
```

---

## Step 4: Real-Time Location Streaming

### Driver App → Server
Drivers send location every 4 seconds.

```
Driver App → HTTP POST /location { lat, lng, heading, speed }
  or
Driver App → WebSocket connection (persistent)
  → Server receives continuous updates
```

### Location Update Pipeline
```
Driver Location Update
      │
      ▼
Load Balancer
      │
      ▼
Location Service (stateless, horizontally scalable)
      │
      ├── Update Redis GEOADD (for matching queries)
      │
      ├── Publish to Kafka (for:)
      │     ├── Trip tracking (rider sees driver moving)
      │     ├── ETA recalculation
      │     ├── Geofencing (airport zone, surge zones)
      │     └── Analytics
      │
      └── Update trip state if driver is on a trip
```

### Real-Time Push to Rider App (During Trip)
```
Driver location update
      │
      ▼
      Kafka
      │
      ▼
Trip Tracking Service
      │
      ▼ WebSocket / Server-Sent Events
Rider's App (sees driver icon moving on map)
```

---

## Step 5: Surge Pricing

When demand exceeds supply in an area, prices increase to incentivize more drivers.

```
Surge calculation:
  Area: San Francisco Airport
  Demand rate: 200 requests/min
  Supply rate: 100 available drivers nearby

  Supply/Demand ratio: 0.5
  Surge multiplier: 1.0 + (1 - 0.5) × 2.0 = 2.0x

Update surge map every 5 minutes.
Show surge areas on driver app to attract them.
```

---

## Step 6: Data Model

```sql
-- Trips
trips (
    id          UUID PRIMARY KEY,
    rider_id    BIGINT,
    driver_id   BIGINT,
    status      VARCHAR(20),  -- requested, accepted, in_progress, completed, cancelled
    pickup_lat  DECIMAL(10,8),
    pickup_lng  DECIMAL(11,8),
    dropoff_lat DECIMAL(10,8),
    dropoff_lng DECIMAL(11,8),
    fare        DECIMAL(10,2),
    surge_mult  DECIMAL(4,2),
    started_at  TIMESTAMP,
    ended_at    TIMESTAMP,
    route       GEOMETRY      -- GPS path stored
)

-- Driver state (in Redis, not DB)
-- driver:{id} → {status: "available|on_trip|offline", last_lat, last_lng, vehicle_type}
-- active_drivers (Redis GEO set) → driver positions for proximity search
```

---

## Step 7: Complete Architecture

```
Rider App                           Driver App
    │                                    │
    │ Request ride                       │ Location update (every 4s)
    ▼                                    ▼
    ─────────────── Load Balancer ───────────────
                         │
          ┌──────────────┼──────────────┐
          ▼              ▼              ▼
     ┌─────────┐   ┌──────────┐   ┌──────────┐
     │  Ride   │   │ Location │   │  Trip    │
     │ Request │   │ Service  │   │ Tracking │
     │ Service │   └────┬─────┘   │ Service  │
     └────┬────┘        │         └────┬─────┘
          │         Redis GEO          │
          │         Active Drivers     │
          │             │              │
          ▼             ▼              ▼
     ┌──────────────────────────────────────┐
     │              Kafka                   │
     │  Topics: location-update, trip-event │
     └────────────────┬─────────────────────┘
                      │
         ┌────────────┼────────────┐
         ▼            ▼            ▼
    Matching      Surge Pricing  Analytics
    Service       Service
         │
         ▼
    MySQL (sharded)
    + Cassandra (trip history)
```

---

## Summary

| Aspect | Decision |
|--------|---------|
| Geo-indexing | Redis GEO (GEORADIUS) + S2 cells |
| Location updates | WebSocket / HTTP, every 4 seconds |
| Driver state | Redis (low latency, ephemeral) |
| Matching | Nearest driver by ETA, with distributed lock |
| Streaming | Kafka → WebSocket push to rider app |
| Trip data | MySQL (active trips) + Cassandra (history) |
