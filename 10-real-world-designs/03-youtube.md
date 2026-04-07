# Design YouTube (Video Platform)

## Problem Statement

Design a video sharing platform where users can upload videos, stream them, search, comment, and see recommendations.

---

## Step 1: Requirements

### Functional Requirements
- Upload videos (any length, up to 256GB)
- Stream videos (adaptive bitrate)
- Search videos
- View recommendations / home feed
- Like, comment, subscribe

### Scale Estimates
```
Users: 2B monthly, 500M DAU
Videos uploaded: 500 hours of video per minute
  = 500 × 60 = 30,000 minutes/min = 500 hours × 60 = 30,000 sec of video per min
Video views: 1B views/day = ~11,600 views/sec
Storage: 500 hours/min × 1GB per hour avg × 20 encodings = ~10 TB/min (!)
CDN bandwidth: 11,600 views × 1 Mbps avg = ~11.6 Gbps
```

---

## Step 2: Video Upload and Processing Pipeline

```
Creator uploads video
      │
      ▼ (chunked upload to avoid large payload)
Upload Service → S3 (raw video stored)
      │
      ▼ (event triggered)
Video Processing Job Queue (Kafka/SQS)
      │
      ├── Video Transcoder
      │     ├── 144p H.264
      │     ├── 360p H.264
      │     ├── 720p H.264/AV1
      │     ├── 1080p H.265
      │     └── 4K AV1 (for premium)
      │
      ├── Audio Extractor (multiple audio tracks, dubs)
      ├── Thumbnail Generator (auto + allow custom)
      ├── Caption Generator (speech-to-text)
      └── Content Moderation (AI scan for policy violations)

All outputs → S3
Metadata → Database
```

### Chunked Upload (Resumable Upload)
Videos can be 10+ GB. A single HTTP POST would timeout or fail.

```python
# Resumable upload protocol (YouTube Data API v3):

# Step 1: Initialize upload
POST https://youtube.googleapis.com/upload/youtube/v3/videos
{
  "snippet": {"title": "My Video"},
  "status": {"privacyStatus": "public"}
}
→ Returns upload_url with session token

# Step 2: Upload in chunks
PUT {upload_url}
Content-Range: bytes 0-5242879/15728640  # bytes 0-5MB of 15MB total
[binary data of first 5MB]
→ 308 Resume Incomplete (continue)

PUT {upload_url}
Content-Range: bytes 5242880-10485759/15728640
[binary data of bytes 5-10MB]
→ 308 Resume Incomplete

PUT {upload_url}
Content-Range: bytes 10485760-15728639/15728640
[binary data of remaining bytes]
→ 200 OK (upload complete)

# Step 3: If upload interrupted, check progress:
PUT {upload_url}
Content-Range: bytes */15728640
→ 308 Range: 0-5242879 (server has first 5MB, resume from 5242880)
```

---

## Step 3: Video Serving (CDN)

YouTube serves video segments through a massive CDN.

```
Client plays video → MPEG-DASH or HLS
      │
      ▼
CDN Edge Node (country/city level)
      │ (cache miss)
      ▼
CDN Regional Node
      │ (cache miss)
      ▼
YouTube Origin Servers (GCP)
```

**Adaptive Bitrate:**
```
Player monitors: download speed, buffer health, device capability

At 720p (2.5 Mbps network available):
  → Download 720p segments

Connection drops to 500 Kbps:
  → Switch to 360p mid-stream (seamless quality drop)

Connection improves:
  → Gradually upgrade back to 720p
```

---

## Step 4: Database Design

```sql
-- Videos metadata
videos (
    id              VARCHAR(11) PRIMARY KEY,  -- YouTube's short ID (e.g., "dQw4w9WgXcQ")
    channel_id      BIGINT,
    title           VARCHAR(255),
    description     TEXT,
    duration_secs   INT,
    view_count      BIGINT,
    like_count      BIGINT,
    comment_count   BIGINT,
    status          VARCHAR(20),   -- processing, live, private, deleted
    category_id     INT,
    tags            TEXT[],
    uploaded_at     TIMESTAMP
)

-- Channels
channels (
    id              BIGINT PRIMARY KEY,
    user_id         BIGINT,
    name            VARCHAR(100),
    subscriber_count BIGINT,
    description     TEXT
)

-- View events (streamed to BigQuery/analytics, not relational DB)
-- Subscriptions
subscriptions (
    subscriber_id   BIGINT,
    channel_id      BIGINT,
    subscribed_at   TIMESTAMP,
    PRIMARY KEY (subscriber_id, channel_id)
)
```

### Video ID Generation
YouTube uses **11-character base64 IDs** (not sequential integers — prevents enumeration).
```
Characters: [A-Z, a-z, 0-9, -, _] = 64 chars
11 chars: 64^11 = 73 trillion combinations
```

---

## Step 5: Search

```
Video uploaded → metadata + transcript → Elasticsearch index

Search: "python tutorial django"
  → Elasticsearch full-text search
  → Scored by: relevance + quality (views, likes, watch time, freshness)
  → Filtered by: language, duration, upload date
  → Personalized: adjust ranking based on viewer history
```

**YouTube's search ranking factors:**
- Keyword relevance (title, description, tags, transcript)
- Watch time (longer watch = more relevant)
- Click-through rate (good thumbnail/title = high CTR)
- User history (personalized)
- Freshness (recent videos boosted)

---

## Step 6: Recommendations

YouTube's recommendation system accounts for 70% of all watch time.

```
Home feed recommendation pipeline:
  1. Candidate generation (10,000 candidates from:)
     - User's watch history
     - Subscriptions
     - Trending
     - Collaborative filtering ("users like you watched X")
  2. Ranking (neural network reduces to top 100)
     - Predicted watch time
     - Predicted satisfaction (like probability)
     - Novelty (avoid showing same video twice)
  3. UI layout (top 20 shown on home screen)
```

**YouTube uses a two-stage neural network:**
- Stage 1: Wide and fast (Approximate Nearest Neighbor on video embeddings)
- Stage 2: Deep and slow (ranking network with many features)

---

## Step 7: View Counting

1 billion views/day = ~11,600 views/sec. Direct DB increment would be too slow.

```python
# Approximate view counting with periodic flush:

# In-memory aggregation (per API server):
view_counts = {}  # {video_id: count}

def increment_view(video_id):
    view_counts[video_id] = view_counts.get(video_id, 0) + 1

# Flush to Redis every 30 seconds:
def flush_to_redis():
    pipeline = redis.pipeline()
    for video_id, count in view_counts.items():
        pipeline.incrby(f"views:{video_id}", count)
    pipeline.execute()
    view_counts.clear()

# Flush from Redis to DB every 5 minutes:
def flush_to_db():
    for key in redis.scan_iter("views:*"):
        video_id = key.split(":")[1]
        count = redis.getdel(key)
        db.execute("UPDATE videos SET view_count = view_count + ? WHERE id = ?",
                  count, video_id)
```

Note: YouTube's displayed view count is approximate and typically has a few minutes of lag.

---

## Step 8: Complete Architecture

```
Creator                          Viewer
  │ Upload                         │ Watch
  ▼                                ▼
Upload                          API Gateway
Service                              │
  │                     ┌───────────┼─────────────┐
  ▼                     ▼           ▼             ▼
S3 (raw)          Video Service  Search       Recommend
  │               ├── Metadata   Service      Service
  ▼               ├── Comments   (Elastic)    (ML)
Processing        └── Likes          │           │
Pipeline              │              ▼           ▼
  │               MySQL/Spanner  Elasticsearch  TF/ML
  ▼               (video meta)   Index         Models
S3 (encoded)          │
  │               Kafka (events: views, likes, uploads)
  ▼                   │
CDN              Analytics    ←─── BigQuery + Dataflow
(video delivery) Dashboard
```

---

## Summary

| Aspect | Decision |
|--------|---------|
| Video upload | Chunked resumable upload → S3 |
| Encoding | Distributed transcoding to 10+ formats/resolutions |
| Video serving | MPEG-DASH + HLS, CDN (GCP CDN / Akamai) |
| Video storage | S3 / GCS |
| Metadata DB | MySQL/Spanner |
| Search | Elasticsearch (full-text + ranking) |
| Recommendations | Two-stage neural network |
| View counting | In-memory aggregation → Redis → DB flush |
| Scale | 500 hrs video/min uploaded, 11.6K views/sec |
