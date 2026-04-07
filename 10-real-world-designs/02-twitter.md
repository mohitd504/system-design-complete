# Design Twitter (Social Media Feed)

## Problem Statement

Design a Twitter-like platform where users can post short messages (tweets), follow other users, and see a timeline of tweets from people they follow.

---

## Step 1: Clarify Requirements

### Functional Requirements
- Post tweets (up to 280 characters, with images/videos)
- Follow/unfollow users
- View home timeline (tweets from followed users)
- View user profile/timeline
- Like, retweet, reply
- Search tweets and users

### Non-Functional Requirements
- 99.99% availability
- Read-heavy (1000:1 read-write ratio — most users consume, few create)
- Timeline load time < 500ms
- Support 100M+ active users

### Scale Estimates
```
Users: 300M active users
Tweets: 350M tweets/day = ~4,000 tweets/sec
Timeline reads: 300M users × 5 timeline loads/day = 1.5B reads/day = ~17,000 reads/sec
Follows: Average user follows 200 people
Storage: 350M tweets/day × 280 bytes × 365 days × 5 years = ~226 TB for text
         + media: much more
```

---

## Step 2: The Hard Problem — Fan-Out

**Fan-out** is the core challenge of Twitter. When @BarackObama tweets (100M followers), 100M timelines potentially need to be updated.

### Fan-out on Write (Push Model)
When a tweet is created, push it to every follower's timeline cache immediately.

```
Obama tweets:
  → Look up 100M followers
  → Write tweet reference to each follower's timeline cache
  → Each follower's next timeline load is instant (pre-computed)

100M write operations for one tweet!
```

**Pros:** Fast reads (pre-computed timelines)
**Cons:** Massive write amplification for celebrity users; high latency for tweet creation

### Fan-out on Read (Pull Model)
When a user requests their timeline, fetch tweets from all followed users.

```
Alice requests timeline:
  → Look up Alice's 200 followed accounts
  → Fetch latest tweets from each of 200 accounts
  → Merge and sort by time
  → Return top 100

200 DB reads per timeline request!
```

**Pros:** Simple writes; celebrities don't cause massive writes
**Cons:** Slow reads for users who follow many people

### Twitter's Hybrid Approach ✅

**Fan-out on write for normal users, pull for celebrities:**

```
Tweet by @alice (500 followers):
  → Fan-out: write to 500 timelines immediately (fast, low cost)

Tweet by @BarackObama (100M followers):
  → NOT fanned out immediately
  → When followers request timeline: merge pre-computed timeline + recent celebrity tweets

Threshold: Users with > 1M followers use pull model
```

```python
def create_tweet(user_id, content):
    tweet_id = db.insert_tweet(user_id, content)

    # Fan-out for normal users
    if get_follower_count(user_id) < 1_000_000:
        followers = get_followers(user_id)  # e.g., 500 followers
        for follower_id in followers:
            redis.lpush(f"timeline:{follower_id}", tweet_id)
            redis.ltrim(f"timeline:{follower_id}", 0, 999)  # keep latest 1000
    # else: celebrity tweet — handled on read
```

---

## Step 3: Timeline Service Design

```python
def get_home_timeline(user_id, count=20, max_id=None):
    # Step 1: Get pre-computed timeline from Redis
    timeline_key = f"timeline:{user_id}"
    tweet_ids = redis.lrange(timeline_key, 0, count * 2)  # extra for filtering

    # Step 2: Add celebrity tweets (pull model for users following celebrities)
    celebrity_follows = get_celebrity_follows(user_id)
    for celebrity_id in celebrity_follows:
        celebrity_tweets = db.get_recent_tweets(celebrity_id, limit=10)
        tweet_ids.extend([t.id for t in celebrity_tweets])

    # Step 3: Fetch full tweet objects (with user data, media, etc.)
    tweets = fetch_tweets(tweet_ids)

    # Step 4: Sort by time, deduplicate, paginate
    tweets = sorted(set(tweets), key=lambda t: t.created_at, reverse=True)
    return tweets[:count]
```

---

## Step 4: Data Model

```sql
-- Tweets
tweets (
    id          BIGINT PRIMARY KEY,  -- Snowflake ID (see below)
    user_id     BIGINT NOT NULL,
    content     VARCHAR(280),
    media_urls  TEXT[],
    in_reply_to BIGINT,              -- parent tweet for replies
    retweet_of  BIGINT,              -- original tweet if retweet
    created_at  TIMESTAMP,
    like_count  INT,
    retweet_count INT,
    reply_count INT
)

-- Users
users (
    id          BIGINT PRIMARY KEY,
    username    VARCHAR(50) UNIQUE,
    bio         TEXT,
    follower_count  INT,
    following_count INT
)

-- Social graph (follows)
follows (
    follower_id BIGINT,
    followee_id BIGINT,
    created_at  TIMESTAMP,
    PRIMARY KEY (follower_id, followee_id)
)

-- Timeline (stored in Redis, not DB)
-- Redis sorted set: ZADD timeline:{user_id} {timestamp} {tweet_id}
```

---

## Step 5: Snowflake ID Generation

Twitter invented **Snowflake IDs** — 64-bit IDs that are:
- Globally unique (no coordination needed across servers)
- Roughly time-sortable (newest IDs are highest)

```
64-bit Snowflake ID:
[ 41 bits: timestamp in ms ] [ 10 bits: machine ID ] [ 12 bits: sequence ]

41 bits of milliseconds: supports 69 years (from 2010-11-04)
10 bits of machine ID: 1024 machines
12 bits of sequence: 4096 IDs per millisecond per machine = 4M tweets/sec per machine
```

```python
class SnowflakeGenerator:
    EPOCH = 1288834974657  # Nov 04 2010 (Twitter epoch)
    WORKER_BITS = 5
    DATACENTER_BITS = 5
    SEQUENCE_BITS = 12

    def __init__(self, worker_id, datacenter_id):
        self.worker_id = worker_id
        self.datacenter_id = datacenter_id
        self.sequence = 0
        self.last_timestamp = -1

    def generate(self):
        timestamp = int(time.time() * 1000) - self.EPOCH
        if timestamp == self.last_timestamp:
            self.sequence = (self.sequence + 1) & 0xFFF
            if self.sequence == 0:
                # Sequence exhausted, wait for next millisecond
                while timestamp <= self.last_timestamp:
                    timestamp = int(time.time() * 1000) - self.EPOCH
        else:
            self.sequence = 0
        self.last_timestamp = timestamp

        return (timestamp << 22) | (self.datacenter_id << 17) | \
               (self.worker_id << 12) | self.sequence
```

---

## Step 6: Search

Twitter search must index tweets in near real-time (within seconds of posting).

```
Tweet posted → Kafka → Search Indexer → Elasticsearch
                                           │
User searches "python tutorial"            │
  → Elasticsearch query               ◄───┘
  → Ranked by recency + relevance + engagement
  → Top 20 results
```

**Twitter's Early Search:**
- Tweets are indexed within seconds
- Elasticsearch cluster with 200M+ tweets

---

## Step 7: Complete Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                        Clients                               │
└─────────────────────────┬────────────────────────────────────┘
                          │
                    Load Balancer
                          │
         ┌────────────────┼────────────────┐
         ▼                ▼                ▼
    ┌─────────┐     ┌──────────┐     ┌──────────┐
    │  Tweet  │     │ Timeline │     │  Search  │
    │ Service │     │ Service  │     │ Service  │
    └────┬────┘     └────┬─────┘     └────┬─────┘
         │               │                │
         │          ┌────▼─────┐          │
         │          │  Redis   │          │
         │          │ Timeline │          │
         │          │ Cache    │          │
         │          └──────────┘          │
         │                                │
    ┌────▼────────────────────┐           │
    │       Kafka             │           │
    │  Topics: tweet-created  │           │
    │          follow-created │           │
    └────┬──────────────┬─────┘           │
         │              │                 │
         ▼              ▼                 ▼
    Fan-out         Search           Analytics
    Worker          Indexer          Service
    Service           │
         │         Elasticsearch
         ▼
    Redis Timeline
    Cache (update
    for all followers)
         │
    ┌────▼──────────────────────┐
    │   Database (MySQL sharded │
    │   by user_id / tweet_id)  │
    └───────────────────────────┘
         │
    ┌────▼────┐
    │  Media  │
    │ Storage │
    │ (S3 +   │
    │  CDN)   │
    └─────────┘
```

---

## Summary

| Aspect | Decision |
|--------|---------|
| Tweet IDs | Snowflake (time-sortable, distributed) |
| Fan-out | Hybrid: push for normal users, pull for celebrities (>1M followers) |
| Timeline storage | Redis sorted set (pre-computed) |
| Database | MySQL sharded by user_id |
| Social graph | Separate graph storage (FlockDB / Redis) |
| Search | Elasticsearch (near-real-time indexing) |
| Media | S3 + CDN |
| Peak scale | 4,000 writes/sec, 17,000 timeline reads/sec |
