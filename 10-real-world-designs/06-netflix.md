# Design Netflix (Video Streaming Platform)

## Problem Statement

Design a video streaming service like Netflix. Users can browse a catalog, search for content, and stream high-quality video. The system must support millions of concurrent viewers globally.

---

## Step 1: Clarify Requirements

### Functional Requirements
- Upload, encode, and store video content (by Netflix internally)
- Stream videos to end users at adaptive quality
- Browse catalog (home page, genres, recommendations)
- Search content by title, genre, actor
- User profiles and watch history
- Download for offline viewing (optional)

### Non-Functional Requirements
- 99.99% availability — streaming should never go down
- Low-latency video start (<2 seconds from click to first frame)
- Smooth playback without buffering for 99% of users
- Support millions of concurrent streams
- Video must be protected (DRM)

### Scale Estimates
```
Users: 250M subscribers globally
Concurrent streams: ~15M at peak
Video storage: Average movie = 5-20GB (multiple resolutions)
Total catalog: ~15,000 titles × 20 encodings × 5GB avg = ~1.5 PB
Daily new uploads: Hundreds of hours
CDN bandwidth: 15M streams × 5 Mbps avg = 75 Tbps!
```

---

## Step 2: High-Level Architecture

```
Content Team            Users
    │                      │
    ▼                      ▼
Upload Service       Client Apps
    │              (iOS, Android, TV, Web)
    ▼                      │
Encoding Pipeline          ▼
    │                   CDN (edge)
    ▼                      │
Object Storage ──────►  Origin Servers
(S3 / Netflix OCA)
    │
    ▼
Metadata DB + Search
    │
    ▼
Recommendation Engine
```

---

## Step 3: Video Upload and Encoding Pipeline

This is Netflix's most complex infrastructure component.

### Upload
Content is uploaded once, but Netflix transcodes it into many formats:
- Multiple resolutions: 240p, 360p, 480p, 720p, 1080p, 4K
- Multiple bitrates: 200 Kbps to 25 Mbps
- Multiple codecs: H.264, H.265 (HEVC), AV1 (50% smaller than H.264)
- Multiple audio tracks: English, Spanish, French + different audio bitrates
- Subtitle tracks in 20+ languages

**Result:** ~1,200 encoding variants per title.

### Encoding Pipeline

```
Original video (4K RAW, 100GB)
        │
        ▼
┌───────────────────────────────────┐
│     Distributed Encoding Farm     │
│  (Thousands of EC2 spot instances)│
│                                   │
│  Worker 1: Encode 240p H.264      │
│  Worker 2: Encode 720p H.264      │
│  Worker 3: Encode 1080p H.265     │
│  Worker 4: Encode 4K AV1         │
│  ...                              │
└───────────────────────────────────┘
        │
        ▼
1200 encoded files stored in S3 / Netflix OCA
```

**Netflix uses AWS EMR + custom Archer platform** for encoding jobs.

### Chunking for Streaming
Video is split into small segments (2-10 seconds each) for adaptive bitrate streaming (ABR).

```
Movie.mp4 (2 hours)
  → 360p/segment_000.ts, 360p/segment_001.ts, ...
  → 720p/segment_000.ts, 720p/segment_001.ts, ...
  → 1080p/segment_000.ts, 1080p/segment_001.ts, ...
  → manifest.mpd (DASH) or master.m3u8 (HLS)
```

---

## Step 4: Adaptive Bitrate Streaming (ABR)

Netflix uses MPEG-DASH or HLS for adaptive streaming.

```
Player downloads manifest:
  → Lists all available quality levels and segment URLs

Player starts downloading segments:
  → Measures current download speed and buffer health
  → If download speed fast: switch to higher quality
  → If download speed slow: switch to lower quality
  → Seamless switching between qualities mid-stream
```

```
User has 10 Mbps connection:
  → Buffer is full → download 1080p segments

Connection degrades to 2 Mbps:
  → Buffer running low → switch to 720p
  → No rebuffering, just quality drops

Connection improves:
  → Buffer refills → gradually switch back to 1080p
```

Netflix uses **BOLA (Buffer Occupancy based Lyapunov Algorithm)** for bitrate selection — optimizes both quality and rebuffering probability.

---

## Step 5: Content Delivery (CDN)

Netflix built its own CDN called **Open Connect**.

### Netflix Open Connect
- **1,000+ Open Connect Appliances (OCA)** installed directly in ISP networks globally
- Appliances hold the most popular content for that ISP/region
- When Netflix traffic stays within the ISP's network, bandwidth costs near zero

```
User in New York on Comcast:
  → Request for Stranger Things S4 E1
  → DNS resolves to nearest Open Connect Appliance
  → Appliance serves directly from Comcast's own network
  → No transcontinental traffic!

vs. CDN:
  → Still CDN, but Netflix controls the hardware
  → Better cost: Netflix pays for appliance hardware, not CDN egress
```

**Content pre-positioning**: Netflix predicts what content will be popular (based on release schedule and viewer behavior) and pushes content to OCAs during off-peak hours.

---

## Step 6: Video Playback Architecture

```
Netflix Client App
        │
        │ 1. Request playback for movie_id=123
        ▼
Playback Service (API)
        │
        │ 2. Check license/entitlement
        │ 3. Select best OCA for user's location
        │ 4. Generate manifest URL + DRM license
        ▼
Client App
        │
        │ 5. Fetch manifest from OCA
        │ 6. Begin downloading video segments from OCA
        │ 7. DRM decryption locally using license
        ▼
Video Player renders stream
```

### DRM (Digital Rights Management)
Netflix uses Widevine (Android, Chrome), FairPlay (Apple), and PlayReady (Microsoft).

```
Encrypted content stored on CDN (safe to cache/distribute)
DRM license (decryption key) granted only to authorized users
License tied to device + user + rental period
```

---

## Step 7: Catalog and Metadata

```sql
-- Core catalog tables (conceptual)
videos (
    id, title, description, type (movie/series),
    runtime_minutes, release_year, content_rating,
    genres[], languages[], cast[]
)

video_assets (
    id, video_id, resolution, bitrate, codec,
    duration_seconds, segment_count, manifest_url
)

episodes (
    id, series_id, season_number, episode_number,
    title, duration_seconds
)
```

**Storage**: Cassandra for metadata (high availability, global replication), MySQL for transactional data (user subscriptions, billing).

---

## Step 8: Recommendation System

Netflix spends heavily on recommendations. 80% of content watched comes from recommendations.

### How Netflix Recommendations Work

1. **Collaborative filtering**: "Users similar to you watched X"
2. **Content-based filtering**: "Because you watched crime dramas..."
3. **Matrix factorization** (SVD): Decompose user-item interaction matrix
4. **Deep learning**: Neural networks trained on viewing behavior

```
Personalization pipeline:
  User watch history → Feature engineering
  + Context (time, device, location)
  + Item features (genre, cast, pace)
  → Candidate generation (10,000 candidates)
  → Ranking model (reduces to top 100)
  → UI layout optimization
  → Top 40 shown on homepage
```

Netflix runs A/B tests on everything: thumbnail images, row order, recommendation algorithms.

---

## Step 9: Search

```
User: "Breaking Bad"
  → Search Service
  → Elasticsearch index (titles, descriptions, cast, genres)
  → Ranked results (personalized by user history)
  → Return top 20 results with thumbnails
```

Elasticsearch index is updated in near-real-time as new content is added.

---

## Step 10: Key Netflix Engineering Decisions

### Open Connect CDN
Avoid third-party CDN costs. Own the last mile.

### Chaos Engineering (Chaos Monkey)
Intentionally kill services in production to ensure resiliency.

### Microservices (Hundreds of services)
Each team owns their service. Deployed independently.

### Spring Boot + Java (backend), React (web)

### AWS for Compute, but Own Storage
Netflix runs on AWS but owns its OCA storage nodes for cost and performance.

---

## Summary

| Aspect | Decision |
|--------|---------|
| Video encoding | ~1200 variants per title, distributed encoding farm |
| Streaming protocol | MPEG-DASH + HLS with adaptive bitrate |
| CDN | Netflix Open Connect (own CDN in ISPs) |
| Metadata storage | Cassandra (global, HA) |
| Search | Elasticsearch |
| Recommendations | Collaborative filtering + deep learning |
| DRM | Widevine + FairPlay + PlayReady |
| Scale | 15M concurrent streams, 75 Tbps bandwidth |
