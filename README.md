# 📐 System Design — Complete Reference

> A comprehensive, production-grade reference covering every major system design concept — from first principles to real-world architectures used by companies like Netflix, Uber, Twitter, and Google.

---

## 🎯 Who Is This For?

- Engineers preparing for **system design interviews** (FAANG / top-tier companies)
- Backend engineers building **scalable, reliable distributed systems**
- Anyone who wants to deeply understand **how the internet works at scale**

---

## 📚 Table of Contents

### 1. [Foundations](./01-foundations/)
| File | Topic |
|------|-------|
| [01-scalability.md](./01-foundations/01-scalability.md) | Vertical vs Horizontal Scaling, Stateless Design |
| [02-reliability.md](./01-foundations/02-reliability.md) | Fault Tolerance, Redundancy, MTTR/MTBF |
| [03-availability.md](./01-foundations/03-availability.md) | Nines of Availability, SLA/SLO/SLI |
| [04-consistency.md](./01-foundations/04-consistency.md) | Strong, Eventual, Causal Consistency Models |
| [05-cap-theorem.md](./01-foundations/05-cap-theorem.md) | CAP Theorem with real-world examples |
| [06-pacelc-theorem.md](./01-foundations/06-pacelc-theorem.md) | PACELC — extending CAP |
| [07-latency-vs-throughput.md](./01-foundations/07-latency-vs-throughput.md) | Latency, Throughput, Bandwidth trade-offs |

### 2. [Networking](./02-networking/)
| File | Topic |
|------|-------|
| [01-http-https.md](./02-networking/01-http-https.md) | HTTP/1.1 vs HTTP/2 vs HTTP/3, TLS, WebSockets |
| [02-tcp-udp.md](./02-networking/02-tcp-udp.md) | TCP vs UDP, Three-way handshake |
| [03-dns.md](./02-networking/03-dns.md) | DNS resolution, TTL, GeoDNS |
| [04-cdn.md](./02-networking/04-cdn.md) | CDN architecture, edge caching, push vs pull |
| [05-load-balancing.md](./02-networking/05-load-balancing.md) | L4/L7 load balancing, algorithms, health checks |
| [06-api-gateway.md](./02-networking/06-api-gateway.md) | API Gateway, reverse proxy, rate limiting |

### 3. [Databases](./03-databases/)
| File | Topic |
|------|-------|
| [01-sql-vs-nosql.md](./03-databases/01-sql-vs-nosql.md) | When to use SQL vs NoSQL |
| [02-relational-databases.md](./03-databases/02-relational-databases.md) | PostgreSQL, MySQL internals |
| [03-nosql-databases.md](./03-databases/03-nosql-databases.md) | Document, Key-Value, Column, Graph DBs |
| [04-database-indexing.md](./03-databases/04-database-indexing.md) | B-Tree, LSM, composite indexes |
| [05-database-sharding.md](./03-databases/05-database-sharding.md) | Horizontal partitioning, shard keys, hotspots |
| [06-database-replication.md](./03-databases/06-database-replication.md) | Master-Slave, Multi-Master, Raft |
| [07-acid-vs-base.md](./03-databases/07-acid-vs-base.md) | Transactions, isolation levels |
| [08-caching-layer.md](./03-databases/08-caching-layer.md) | Read/write-through, write-behind |
| [09-time-series-databases.md](./03-databases/09-time-series-databases.md) | InfluxDB, TimescaleDB, use cases |

### 4. [Caching](./04-caching/)
| File | Topic |
|------|-------|
| [01-caching-strategies.md](./04-caching/01-caching-strategies.md) | Cache-aside, read/write-through, write-behind |
| [02-redis.md](./04-caching/02-redis.md) | Redis deep dive — data structures, persistence, clustering |
| [03-cache-invalidation.md](./04-caching/03-cache-invalidation.md) | TTL, LRU/LFU eviction, cache stampede |

### 5. [Messaging & Streaming](./05-messaging/)
| File | Topic |
|------|-------|
| [01-message-queues.md](./05-messaging/01-message-queues.md) | Queues, async processing, dead-letter queues |
| [02-kafka.md](./05-messaging/02-kafka.md) | Kafka architecture, partitions, consumer groups |
| [03-pub-sub-pattern.md](./05-messaging/03-pub-sub-pattern.md) | Pub/Sub, event-driven systems |

### 6. [Microservices & Architecture Patterns](./06-microservices/)
| File | Topic |
|------|-------|
| [01-microservices-vs-monolith.md](./06-microservices/01-microservices-vs-monolith.md) | Trade-offs, when to decompose |
| [02-service-discovery.md](./06-microservices/02-service-discovery.md) | Client-side vs server-side discovery, Consul, etcd |
| [03-api-design.md](./06-microservices/03-api-design.md) | REST vs GraphQL vs gRPC |
| [04-circuit-breaker.md](./06-microservices/04-circuit-breaker.md) | Circuit breaker, retry, timeout patterns |
| [05-saga-pattern.md](./06-microservices/05-saga-pattern.md) | Saga pattern for distributed transactions |
| [06-event-driven-architecture.md](./06-microservices/06-event-driven-architecture.md) | Event sourcing, CQRS |

### 7. [Storage](./07-storage/)
| File | Topic |
|------|-------|
| [01-storage-types.md](./07-storage/01-storage-types.md) | Block, Object, File storage |
| [02-distributed-file-systems.md](./07-storage/02-distributed-file-systems.md) | HDFS, GFS, S3 architecture |

### 8. [Security](./08-security/)
| File | Topic |
|------|-------|
| [01-authentication.md](./08-security/01-authentication.md) | Session, JWT, OAuth2, SSO |
| [02-authorization.md](./08-security/02-authorization.md) | RBAC, ABAC, ACLs |
| [03-rate-limiting.md](./08-security/03-rate-limiting.md) | Token bucket, leaky bucket, sliding window |

### 9. [System Design Patterns](./09-system-design-patterns/)
| File | Topic |
|------|-------|
| [01-consistent-hashing.md](./09-system-design-patterns/01-consistent-hashing.md) | Virtual nodes, ring topology |
| [02-bloom-filters.md](./09-system-design-patterns/02-bloom-filters.md) | Probabilistic membership, false positives |
| [03-rate-limiting-algorithms.md](./09-system-design-patterns/03-rate-limiting-algorithms.md) | Token bucket, fixed/sliding window |
| [04-leader-election.md](./09-system-design-patterns/04-leader-election.md) | Bully algorithm, Raft, Zookeeper |
| [05-distributed-transactions.md](./09-system-design-patterns/05-distributed-transactions.md) | 2PC, 3PC, compensating transactions |

### 10. [Real-World System Designs](./10-real-world-designs/)
| File | System |
|------|--------|
| [01-url-shortener.md](./10-real-world-designs/01-url-shortener.md) | TinyURL / Bitly |
| [02-twitter.md](./10-real-world-designs/02-twitter.md) | Twitter / X feed & timeline |
| [03-youtube.md](./10-real-world-designs/03-youtube.md) | YouTube video platform |
| [04-uber.md](./10-real-world-designs/04-uber.md) | Uber ride-matching & dispatch |
| [05-whatsapp.md](./10-real-world-designs/05-whatsapp.md) | WhatsApp messaging |
| [06-netflix.md](./10-real-world-designs/06-netflix.md) | Netflix streaming platform |
| [07-instagram.md](./10-real-world-designs/07-instagram.md) | Instagram feed & media storage |
| [08-search-engine.md](./10-real-world-designs/08-search-engine.md) | Web crawler & search indexing |
| [09-notification-system.md](./10-real-world-designs/09-notification-system.md) | Push/email/SMS notification service |
| [10-payment-system.md](./10-real-world-designs/10-payment-system.md) | Payment processing & ledger |

### 11. [Interview Guide](./11-interview-guide/)
| File | Topic |
|------|-------|
| [01-how-to-approach.md](./11-interview-guide/01-how-to-approach.md) | Step-by-step interview framework |
| [02-estimation-cheatsheet.md](./11-interview-guide/02-estimation-cheatsheet.md) | Back-of-envelope calculations |

---

## 🧠 Key Concepts At a Glance

```
Scale         → Horizontal Scaling, Sharding, Consistent Hashing
Speed         → Caching (Redis), CDN, Indexes, Connection Pooling
Reliability   → Replication, Circuit Breaker, Retries, Idempotency
Communication → REST, gRPC, Kafka, WebSockets
Storage       → SQL, NoSQL, Object Storage, Time-Series
Coordination  → Leader Election, Distributed Locks, Consensus (Raft)
```

---

## 🏗️ How to Use This Repo

1. **Start with [Foundations](./01-foundations/)** if you're new to distributed systems
2. **Jump to [Real-World Designs](./10-real-world-designs/)** to see concepts in action
3. **Use the [Interview Guide](./11-interview-guide/)** before mock interviews
4. **Bookmark individual files** for deep dives on specific topics

---

## ⭐ Quick Reference: Numbers Every Engineer Should Know

| Operation | Latency |
|-----------|---------|
| L1 cache reference | 0.5 ns |
| L2 cache reference | 7 ns |
| Main memory (RAM) access | 100 ns |
| SSD random read | 150 µs |
| HDD seek | 10 ms |
| Round trip within same datacenter | 0.5 ms |
| Round trip US → Europe | 150 ms |

| Storage | Size |
|---------|------|
| 1 char | 1 byte |
| 1 tweet | ~280 bytes |
| 1 photo (compressed) | ~300 KB |
| 1 min of HD video | ~10 MB |
| 1 hour of HD video | ~600 MB |

---

*Maintained for engineers who want to go beyond tutorials and understand systems at depth.*
