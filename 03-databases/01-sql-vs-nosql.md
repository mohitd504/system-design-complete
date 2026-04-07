# SQL vs NoSQL

## The Core Distinction

**SQL (Relational) databases** store data in tables with predefined schemas and use SQL to query. They enforce relationships between tables and provide ACID guarantees.

**NoSQL databases** use flexible data models (document, key-value, column-family, graph) with dynamic schemas and are optimized for specific access patterns.

---

## SQL Databases

### Structure
Data is organized in tables (relations) with rows and columns. Relationships between tables are expressed via foreign keys.

```sql
-- Users table
CREATE TABLE users (
    id          SERIAL PRIMARY KEY,
    email       VARCHAR(255) UNIQUE NOT NULL,
    created_at  TIMESTAMP DEFAULT NOW()
);

-- Orders table
CREATE TABLE orders (
    id          SERIAL PRIMARY KEY,
    user_id     INTEGER REFERENCES users(id),   ← foreign key
    total       DECIMAL(10,2),
    status      VARCHAR(50)
);
```

### ACID Guarantees
- **Atomicity**: Transaction completes fully or not at all
- **Consistency**: Database moves from one valid state to another
- **Isolation**: Concurrent transactions don't interfere
- **Durability**: Committed transactions survive crashes

### Strengths
- **Complex queries**: Multi-table JOINs, aggregations, GROUP BY
- **ACID transactions**: Critical for financial data
- **Referential integrity**: Database enforces relationships (can't have an order for a non-existent user)
- **Mature tooling**: Decades of optimization, query planners, ORM support

### Weaknesses
- **Schema rigidity**: Adding columns to large tables requires migrations
- **Horizontal scaling is hard**: JOINs across shards are complex
- **Not ideal for hierarchical data**: Deeply nested JSON is awkward in rows/columns

### Popular SQL Databases
| Database | Best For |
|----------|---------|
| **PostgreSQL** | Feature-rich, JSONB support, complex queries |
| **MySQL** | Web applications, widely used |
| **SQLite** | Embedded, local storage |
| **CockroachDB** | Distributed SQL with strong consistency |
| **Google Spanner** | Global-scale SQL with external consistency |

---

## NoSQL Databases

### 1. Document Databases
Store data as JSON-like documents. Each document can have a different structure.

```json
{
  "_id": "user123",
  "name": "Alice",
  "email": "alice@example.com",
  "addresses": [
    {"type": "home", "city": "New York"},
    {"type": "work", "city": "San Francisco"}
  ],
  "preferences": {
    "newsletter": true,
    "theme": "dark"
  }
}
```

**Strengths:** Natural representation of complex objects, flexible schema, good for content management

**Examples:** MongoDB, CouchDB, Firestore (Firebase)

**Use when:** Catalog data, user profiles, CMS, product data with variable attributes

### 2. Key-Value Stores
The simplest model: a hash map. Extremely fast for lookups by key.

```
SET user:123 → {"name": "Alice", "email": "alice@example.com"}
GET user:123 → {"name": "Alice", ...}
```

**Strengths:** Extremely fast (O(1) reads/writes), simple, scales easily

**Examples:** Redis, DynamoDB (used as KV), Memcached

**Use when:** Session storage, caching, shopping carts, leaderboards

### 3. Column-Family Databases (Wide-Column)
Data is stored in rows, but columns can vary per row and are grouped into column families. Optimized for writes and time-series data.

```
Row key: user:alice
  Column family: profile
    name: "Alice"
    email: "alice@example.com"
  Column family: actions
    2024-01-01 login: "true"
    2024-01-02 purchase: "prod-456"
```

**Strengths:** Extremely fast writes, handles huge datasets, good for time-series

**Examples:** Apache Cassandra, HBase, Google Bigtable

**Use when:** Analytics, IoT telemetry, time-series data, write-heavy workloads

### 4. Graph Databases
Store entities as nodes and relationships as edges. Optimized for traversing relationships.

```
(Alice)──[FOLLOWS]──►(Bob)
(Alice)──[PURCHASED]──►(Product: Laptop)
(Bob)──[REVIEWED]──►(Product: Laptop)
```

**Strengths:** Natural for relationship-heavy queries ("friends of friends", recommendation engines)

**Examples:** Neo4j, Amazon Neptune, JanusGraph

**Use when:** Social networks, fraud detection, knowledge graphs, recommendation engines

---

## Decision Framework: SQL vs NoSQL

### Choose SQL when:
- You need **ACID transactions** (payments, inventory, banking)
- Data is **relational** with complex JOINs
- Schema is **stable and well-defined**
- You need complex **ad-hoc queries**
- Data integrity (foreign keys, constraints) is important
- Team is comfortable with SQL

### Choose NoSQL when:
- You need **massive write throughput** (millions of writes/sec)
- Data is **unstructured or semi-structured** (variable attributes per record)
- You need **horizontal scaling** beyond what one machine can handle
- Access patterns are **simple and known upfront** (no ad-hoc queries)
- **High availability** is more important than strong consistency
- Data is **hierarchical or document-like**

---

## Real-World Database Choices

| Company / Use Case | Database Choice | Reason |
|-------------------|----------------|--------|
| GitHub repositories | MySQL (sharded) | Relational data, transactions |
| Twitter timelines | Cassandra | High write throughput, no complex joins |
| Instagram media metadata | PostgreSQL + Cassandra | SQL for structured, Cassandra for feed |
| Netflix recommendations | Cassandra + DynamoDB | Scale, availability |
| LinkedIn social graph | Espresso (MySQL-based) + graph DB | Mix of relational and graph |
| Facebook messenger | HBase + MySQL | Writes and reads at extreme scale |
| Uber trips | MySQL + Schemaless (Cassandra-like) | Started SQL, scaled to NoSQL |
| Airbnb listings | MySQL | Relational, transactional |

**Most large companies use both SQL and NoSQL** — the right tool for each use case.

---

## The NewSQL Movement

Databases that combine SQL's ACID guarantees with NoSQL's horizontal scalability:

- **Google Spanner**: Global distributed SQL
- **CockroachDB**: Postgres-compatible, globally distributed
- **TiDB**: MySQL-compatible, horizontally scalable
- **YugabyteDB**: PostgreSQL-compatible, distributed

These are increasingly used where you need both consistency and scale.

---

## Key Takeaways

1. **SQL is not dead** — it's still the right choice for most transactional workloads
2. **NoSQL is not universally faster** — it's faster for specific access patterns, not all
3. **Most companies use both** — polyglot persistence is the norm at scale
4. **Choose based on access patterns**, not on hype or trends
5. **NoSQL's flexibility is a double-edged sword** — lack of schema can lead to data quality issues
