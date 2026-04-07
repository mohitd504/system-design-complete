# Database Indexing

## What Is a Database Index?

An index is a data structure that allows the database to find rows quickly **without scanning the entire table**. It's a copy of a column (or columns) with a pointer to the full row.

```
Without index: SELECT * FROM users WHERE email = 'alice@example.com'
→ Scan every row until email matches (O(n))
→ 1 million rows = 1 million comparisons

With index on email:
→ B-Tree lookup: O(log n)
→ 1 million rows = ~20 comparisons
```

**The trade-off:** Indexes speed up reads but slow down writes (index must be updated on INSERT/UPDATE/DELETE).

---

## B-Tree Index (The Default)

The most common index type. Data is stored in a balanced tree structure.

```
               [50]
              /    \
          [25]      [75]
         /    \    /    \
      [10]  [30] [60]  [90]
```

- **Range queries**: Efficient (`WHERE age BETWEEN 20 AND 30`)
- **Equality queries**: Efficient (`WHERE id = 42`)
- **Ordering**: Efficient (`ORDER BY name`)
- **Prefix queries**: Efficient (`WHERE name LIKE 'Ali%'`)

B-Trees are self-balancing. Height = O(log n). Most lookups take 3-4 disk reads even for billion-row tables (because nodes are wide and cache-friendly).

---

## Hash Index

Data is stored in a hash table.

```
hash(email) → bucket → row pointer
```

- **Equality queries**: O(1) — faster than B-Tree for exact matches
- **Range queries**: NOT supported (can't range query a hash table)
- Only used when you only ever do equality lookups

**Used by:** Redis (always), PostgreSQL (hash index), MySQL Memory engine

---

## LSM-Tree (Log-Structured Merge Tree)

Used by NoSQL databases (Cassandra, LevelDB, RocksDB). Optimized for **write-heavy workloads**.

```
Write path:
  1. Write to in-memory buffer (memtable)
  2. When full, flush to disk as SSTable (sorted, immutable file)
  3. Background compaction merges SSTables

Read path:
  1. Check memtable (latest writes)
  2. Check bloom filter (is key in SSTable?)
  3. Check SSTables from newest to oldest
```

**Why it's fast for writes:** Writes are sequential (append-only). No random disk seeks.
**Why reads are slower:** May need to check multiple SSTables. Mitigated by bloom filters.

**Used by:** Cassandra, LevelDB, RocksDB, HBase, Kafka (log segments)

---

## Types of Indexes

### Primary Index (Clustered Index)
The table data is physically sorted by the primary key. There can only be one clustered index per table.

```sql
CREATE TABLE users (
    id    SERIAL PRIMARY KEY,  ← clustered index in MySQL InnoDB
    email VARCHAR(255),
    name  VARCHAR(255)
);
```

- Rows are stored on disk in primary key order
- Range scans on primary key are very fast (sequential disk reads)
- In PostgreSQL, all indexes are secondary (heap-based)
- In MySQL InnoDB, primary key = clustered index

### Secondary Index (Non-Clustered)
An additional index on non-primary key columns. Stores the indexed column value + pointer to the primary key.

```sql
CREATE INDEX idx_users_email ON users(email);
```

**Two-step lookup in MySQL:**
```
Query: SELECT * FROM users WHERE email = 'alice@example.com'
Step 1: B-Tree lookup on email index → returns primary key (id = 123)
Step 2: B-Tree lookup on clustered index → returns full row
```

This double lookup is called "index diving." For high-selectivity queries, still very fast.

### Covering Index (Index-Only Scan)
An index that contains all columns needed by a query. No need to touch the main table.

```sql
-- Query:
SELECT name, email FROM users WHERE email = 'alice@example.com';

-- Covering index includes all needed columns:
CREATE INDEX idx_email_name ON users(email, name);
-- PostgreSQL can satisfy the query entirely from the index!
```

This is called an "index-only scan" — extremely fast because no heap access is needed.

### Composite Index (Multi-Column)
Index on multiple columns.

```sql
CREATE INDEX idx_user_status_date ON orders(user_id, status, created_at);
```

**The leftmost prefix rule:** The index can be used for queries that filter on the leftmost columns.

```sql
-- Uses the index ✅:
WHERE user_id = 123
WHERE user_id = 123 AND status = 'active'
WHERE user_id = 123 AND status = 'active' AND created_at > '2024-01-01'

-- Does NOT use the index ❌:
WHERE status = 'active'           ← doesn't start with user_id
WHERE created_at > '2024-01-01'   ← doesn't start with user_id
```

**Column order matters:** Put the most selective column first, and columns used in equality conditions before range conditions.

### Partial Index
An index that only covers a subset of rows.

```sql
-- Index only for active users:
CREATE INDEX idx_active_users ON users(email)
WHERE status = 'active';
```

Much smaller than a full index. Useful when you only query a subset of data frequently.

### Expression / Functional Index

```sql
-- Case-insensitive email search:
CREATE INDEX idx_lower_email ON users(LOWER(email));

-- Query must use same expression:
SELECT * FROM users WHERE LOWER(email) = 'alice@example.com';
```

---

## When to Add an Index

**Add an index when:**
- Column is frequently used in `WHERE` clauses
- Column is used in `JOIN` conditions (foreign keys)
- Column is used in `ORDER BY` or `GROUP BY`
- Query is slow and table is large (>100K rows)

**Avoid adding an index when:**
- Table is small (full scan is fast enough)
- Column has low cardinality (e.g., `status` with 3 values — not selective enough)
- Table has very high write rate (index maintenance overhead)
- You already have many indexes on the table

---

## Index Pitfalls

### Too Many Indexes
Every index slows down writes. A table with 10 indexes is slow to INSERT/UPDATE/DELETE.

```
INSERT INTO users (email, name, ...) takes:
  1 write to table
  + 10 writes to update each index
```

**Rule of thumb:** Start with only essential indexes. Add more when query performance requires it.

### Unused Indexes
Indexes that are never used just waste disk space and slow writes.

```sql
-- PostgreSQL: find unused indexes
SELECT schemaname, tablename, indexname, idx_scan
FROM pg_stat_user_indexes
WHERE idx_scan = 0;
```

### Index Selectivity
Low-selectivity indexes provide little benefit.

```
status column with values: 'active', 'inactive'
Index selectivity: ~50% (half the rows per value)

Database may choose full table scan instead of using the index!
```

High selectivity = few rows match = index is useful.
Low selectivity = many rows match = index less useful.

---

## Query Planning and EXPLAIN

Databases use a **query planner** to decide whether to use an index.

```sql
-- PostgreSQL: show query plan
EXPLAIN ANALYZE SELECT * FROM users WHERE email = 'alice@example.com';

Output:
  Index Scan using idx_users_email on users  (cost=0.42..8.44 rows=1)
    Index Cond: ((email)::text = 'alice@example.com'::text)
  Actual time=0.030..0.031 rows=1 loops=1

-- Compare: without index (full table scan)
  Seq Scan on users  (cost=0.00..2084.00 rows=1)
    Filter: ((email)::text = 'alice@example.com'::text)
    Rows Removed by Filter: 99999
  Actual time=15.234..15.235 rows=1 loops=1
```

Always use `EXPLAIN ANALYZE` to verify that your index is being used.

---

## Real-World Indexing Examples

### Twitter: Tweet Lookup
```sql
-- Core indexes on tweets table:
PRIMARY KEY (id)                      -- fetch by tweet ID
INDEX (user_id, created_at DESC)      -- user's tweets timeline (composite)
INDEX (conversation_id)               -- thread/replies
```

### E-Commerce: Product Search
```sql
-- Products table:
INDEX (category_id, price)            -- browse by category + sort by price
INDEX (is_active) WHERE is_active=1   -- partial index for active products only
FULLTEXT INDEX (title, description)   -- text search
INDEX (seller_id, created_at DESC)    -- seller's listings
```

---

## Key Takeaways

1. **Indexes are not free** — they speed up reads but slow writes and consume disk space
2. **Composite index column order matters** — most selective + equality columns first
3. **Covering indexes** (index-only scans) are the fastest read pattern possible
4. **Low-cardinality columns** (like boolean flags) rarely benefit from indexes
5. **Use EXPLAIN ANALYZE** to verify your indexes are actually being used
