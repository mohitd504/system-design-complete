# Scalability

## What Is Scalability?

Scalability is the ability of a system to handle increased load by adding resources. A scalable system maintains acceptable performance as demand grows, whether that's more users, more data, or more requests per second.

**Load** can mean different things depending on the system:
- Requests per second (web servers)
- Ratio of reads to writes (databases)
- Number of active users (chat apps)
- Volume of data being processed (analytics pipelines)

---

## Vertical Scaling (Scale Up)

Add more resources to a single machine — more CPU, more RAM, faster disks.

```
Before:                    After:
┌─────────────┐            ┌─────────────────────┐
│ Server      │            │ Server (upgraded)   │
│ 4 CPU cores │   ──────►  │ 32 CPU cores        │
│ 16 GB RAM   │            │ 256 GB RAM          │
│ 500 GB SSD  │            │ 4 TB NVMe SSD       │
└─────────────┘            └─────────────────────┘
```

### Pros
- Simple — no application changes needed
- No distributed systems complexity
- Lower latency (no network hops between nodes)
- Useful for stateful workloads (e.g., databases)

### Cons
- Hard ceiling (you can't add infinite CPU/RAM to one machine)
- Single point of failure — if the machine goes down, everything goes down
- Expensive — high-end hardware costs disproportionately more
- Downtime often required during upgrades

### When to Use
- Early-stage startups where simplicity matters
- Databases that are hard to distribute (e.g., PostgreSQL with complex joins)
- Stateful services that are difficult to shard

---

## Horizontal Scaling (Scale Out)

Add more machines to share the load. The application runs on many servers, and a load balancer distributes traffic between them.

```
Before:                    After:
                           ┌─────────┐
                     ┌────►│ Server1 │
┌─────────────┐      │    └─────────┘
│   Server    │      │    ┌─────────┐
│ All traffic │──────┼───►│ Server2 │
└─────────────┘      │    └─────────┘
              Load   │    ┌─────────┐
              Balancer└───►│ Server3 │
                           └─────────┘
```

### Pros
- No theoretical upper limit — just add more machines
- High availability — if one server fails, others continue
- Commodity hardware is cheap
- Can scale down when load decreases (cost efficiency)

### Cons
- Requires application to be stateless (or state must be externalized)
- Added complexity: load balancers, service discovery, distributed data
- Consistency challenges when multiple nodes hold shared state
- Network latency between nodes

### When to Use
- Web servers and API servers
- Stateless microservices
- Read replicas for databases
- Distributed caches

---

## Stateless vs Stateful Design

For horizontal scaling to work, servers should ideally be **stateless** — meaning each request carries all the information needed to process it, and no server-local state is required.

### Stateful (Bad for scaling)
```
Request 1 → Server A (stores session in memory)
Request 2 → Server B (doesn't know about session) ❌
```

### Stateless (Good for scaling)
```
Request 1 → Server A (reads session from Redis) ✅
Request 2 → Server B (reads session from Redis) ✅

State is externalised to: Redis, a database, or a JWT token
```

**Common externalized state solutions:**
- Session data → Redis or Memcached
- User authentication → JWT (stateless tokens)
- Shopping carts → Cookie + database
- File uploads → S3 / object storage

---

## Scaling Dimensions (The 3-Axis Scale Cube)

From *The Art of Scalability* by Martin Abbott:

```
                         Z-axis
                     (Data Partitioning)
                          ↑
                          │
         ─────────────────┼─────────────────
        /                 │                /
       /   Y-axis         │               /
      / (Functional       │              /
     /   Decomposition)   │             /
    /                     │            /
   ─────────────────────────────────────
                      X-axis
               (Horizontal Duplication)
```

- **X-axis**: Run multiple identical copies behind a load balancer
- **Y-axis**: Split by function — different services handle different things (microservices)
- **Z-axis**: Split by data — each node handles a subset of data (sharding)

Most large systems use all three dimensions.

---

## Auto-Scaling

Modern cloud platforms support **auto-scaling** — automatically adding or removing instances based on metrics.

```
CPU > 70% for 5 min  →  Add 2 more instances
CPU < 30% for 10 min →  Remove 1 instance
```

**Types:**
- **Reactive auto-scaling**: Responds to current metrics (CPU, memory, request rate)
- **Scheduled auto-scaling**: Pre-scales before expected traffic spikes (e.g., Black Friday)
- **Predictive auto-scaling**: Uses ML to forecast load

**AWS Auto Scaling Group**, **GCP Managed Instance Groups**, and **Kubernetes HPA (Horizontal Pod Autoscaler)** all implement this.

---

## Real-World Scaling Strategies

### Twitter
- Started as a Ruby monolith on a single server
- Moved to horizontal scaling with Scala (Finagle) microservices
- Timeline fanout went from push (write to all followers' feeds) to pull (fetch at read time) for high-follower accounts

### Netflix
- Runs entirely on AWS
- Uses horizontal scaling with stateless microservices
- Each service scales independently
- Chaos engineering (Chaos Monkey) tests resilience

### Instagram
- Scaled from 1 engineer + 1 server to billions of users
- PostgreSQL for early persistence, then added Cassandra for high-write workloads
- Heavy use of CDN for media delivery
- Sharded user data across many PostgreSQL instances

---

## Scalability vs Performance

These are related but distinct:

| | Performance | Scalability |
|--|------------|------------|
| Definition | How fast the system responds to a single request | How the system behaves under increasing load |
| Measured by | Latency (ms), throughput | Requests/sec at P99, resource utilization |
| Fixed by | Faster algorithms, better hardware, caching | Adding more servers, distributing load |
| Example problem | A query takes 2 seconds | The system slows down when 10,000 users connect |

A system can be **performant but not scalable** (fast for one user, crashes with 1,000).
A system can be **scalable but not performant** (handles millions of requests, but each is slow).

---

## Key Takeaways

1. Start with vertical scaling for simplicity, move to horizontal as you grow
2. Stateless design is a prerequisite for horizontal scaling
3. Every scaling decision involves a trade-off between complexity and capacity
4. Measure before scaling — premature optimization is the root of all evil
5. Auto-scaling is the modern default for production systems
