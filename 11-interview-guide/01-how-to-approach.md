# How to Approach a System Design Interview

## The Framework

System design interviews evaluate your ability to reason through ambiguous, open-ended problems. There is no single "correct" answer — the interviewer wants to see your **thought process**, not just the final architecture.

Use this 45-minute framework:

```
0-5 min:   Clarify requirements
5-10 min:  Define scale and constraints
10-15 min: Propose high-level design
15-30 min: Deep dive into critical components
30-40 min: Address bottlenecks and trade-offs
40-45 min: Wrap up, edge cases, follow-ups
```

---

## Step 1: Clarify Requirements (5 min)

Before drawing a single box, ask clarifying questions. This shows you think before you act and prevents wasted effort.

### Questions to Ask

**Functional:**
- What are the core user actions? (create, read, update, delete what?)
- Who are the users? (consumers, internal, developers via API?)
- Are there multiple user types? (riders and drivers, buyers and sellers?)
- What are the read/write ratios?
- Are there any features I should explicitly NOT include?

**Non-functional:**
- How many users? Daily active? Concurrent?
- What latency is acceptable? (P99 response time)
- What availability is required? (3 nines, 5 nines?)
- Is strong consistency required, or is eventual consistency OK?
- What geographies? Single region or global?
- Are there regulatory constraints? (GDPR, data residency)

**Example for "Design Instagram":**
> "Let me clarify a few things. Should I focus on the photo feed and uploading, or also stories and reels? What scale are we targeting — is this Instagram's current scale of 1 billion users, or a startup with initial millions? Do we need to support global users from day one, or start US-only?"

---

## Step 2: Estimate Scale (5 min)

Back-of-envelope calculations that drive your architectural decisions.

### Key Numbers to Estimate
- **Read QPS** (queries per second)
- **Write QPS**
- **Data storage** (per day, per year, 5 years)
- **Bandwidth** (inbound + outbound)
- **Cache** requirements

### Estimation Template
```
Users:
  Total registered users: ?
  Daily active users (DAU): ?
  Peak concurrent: ?

Writes:
  ? events per user per day
  × DAU = ? events/day
  ÷ 86,400 = ? writes/sec
  × 2-3x peak factor = ? writes/sec peak

Reads:
  ? reads per user per day
  × DAU = ? reads/day
  ÷ 86,400 = ? reads/sec

Storage:
  Average object size: ? bytes
  Objects per day: ?
  5 years: ? GB/TB

Bandwidth:
  Reads: QPS × avg response size
```

**Example for Twitter:**
```
350M tweets/day = 4,000 tweets/sec
100x more reads: 400,000 timeline fetches/sec
Tweet: ~280 bytes text = 100 KB with media
Storage: 350M × 100KB = 35 TB/day
```

---

## Step 3: High-Level Design (5 min)

Draw the major components and their relationships. Don't go deep yet.

### Standard Components Checklist
```
Client (Web, Mobile, API Consumer)
    ↓
DNS / CDN
    ↓
Load Balancer
    ↓
Application Servers / API Layer
    ↓
Cache Layer (Redis)
    ↓
Database(s)
    ↓
Message Queue (Kafka/SQS) [if async needed]
    ↓
Background Workers
    ↓
Object Storage (S3) [if files/media]
    ↓
Search (Elasticsearch) [if search needed]
```

### Drawing Tips
- Use boxes and arrows
- Label every component
- Indicate data flow direction
- Group related components

---

## Step 4: Deep Dive on Critical Components (15 min)

The interviewer will guide you to the most interesting parts. Go deep on 2-3 components.

### Common Deep Dive Areas

**Database design:**
- Schema and data model
- Indexing strategy
- Sharding approach (by what key?)
- Read replicas

**API design:**
- Key endpoints
- Request/response format
- Pagination approach

**Caching strategy:**
- What to cache?
- Cache-aside vs write-through
- Eviction policy
- Cache invalidation

**Feed/Timeline algorithm:**
- Fan-out on write vs read vs hybrid?
- Push model vs pull model?

**ID generation:**
- How are IDs generated? (UUID, Snowflake, auto-increment)
- Why does that matter for your architecture?

---

## Step 5: Identify and Address Bottlenecks (10 min)

Show you understand the failure modes and performance limits.

### Common Bottlenecks to Address
- **Single database server**: "To handle this write volume, I'd shard by user_id"
- **Single point of failure**: "The message queue would be deployed as a cluster"
- **No caching**: "The home timeline fetch would be too slow without Redis cache"
- **Thundering herd**: "Cache expiry + cache stampede solution"

### Trade-off Vocabulary
```
"I chose X over Y because..."
"The trade-off here is..."
"If we needed more [X], we could..."
"This approach works at current scale, but if we grew 10x, we'd need to..."
```

---

## Step 6: Wrap Up (5 min)

Summarize your design and mention what you'd add with more time.

```
"Let me summarize:
 - Users write tweets which are fanned out to follower timelines in Redis
 - Celebrities (>1M followers) use pull-on-read instead
 - We use MySQL sharded by user_id for durable storage
 - Kafka handles async processing for search indexing and analytics

 If I had more time, I'd cover:
 - Notification system design
 - How we'd handle DM/direct messages
 - More details on the search indexing pipeline"
```

---

## Common Mistakes to Avoid

### Starting Without Clarifying
```
❌ "OK, I'll design a URL shortener. First I'll use a MySQL database..."
✅ "Before I start, can I ask a few questions? How many URLs per day? Do we need analytics?"
```

### Going Too Deep Too Early
```
❌ Spending 10 minutes discussing B-tree index internals before the high-level design is drawn
✅ Outline the whole system first, then the interviewer directs where to go deep
```

### Not Communicating Trade-offs
```
❌ "I'll use Cassandra."
✅ "I'd use Cassandra here because we need high write throughput and the data is naturally partition-able by user_id. The trade-off is we won't have strong ACID guarantees, but for a social media feed that's acceptable."
```

### Forgetting Non-Functional Requirements
```
❌ Designing only for the happy path with no failures, no scale
✅ "What happens when the cache goes down? We fall back to the database. The latency increases but the system remains available."
```

### Over-Engineering
```
❌ Starting with Kafka, Kubernetes, 20 microservices for a small use case
✅ "For the initial version, a simple monolith with a database would work. We'd migrate to microservices as specific bottlenecks emerge."
```

---

## Evaluation Criteria

Interviewers typically assess:

| Criteria | What They Look For |
|---------|-------------------|
| **Problem clarification** | Asks questions before jumping in |
| **Scale estimation** | Roughly correct numbers, right order of magnitude |
| **API design** | Clean, RESTful or well-reasoned alternative |
| **Data modeling** | Right schema, right database choice |
| **System design** | Appropriate components, correct data flows |
| **Deep technical knowledge** | Can go deep on any component |
| **Trade-off awareness** | Knows pros/cons of every decision |
| **Bottleneck identification** | Proactively identifies scale limits |
| **Communication** | Clear, structured, thinks out loud |

---

## Key Phrases That Signal Strong Candidates

- "Let me make sure I understand the requirements before I start..."
- "The trade-off here is consistency vs availability..."
- "This works at current scale, but if we had 10x traffic, we'd need to..."
- "An alternative approach would be X, but I'm choosing Y because..."
- "The bottleneck I see here is..."
- "To address single points of failure, I'd..."
- "For the caching layer, I need to think about invalidation..."
