# Content Delivery Networks (CDN)

## What Is a CDN?

A Content Delivery Network is a geographically distributed network of servers (called **edge nodes** or **Points of Presence / PoPs**) that cache content close to end users to reduce latency and improve availability.

```
Without CDN:                         With CDN:
User (Tokyo)                         User (Tokyo)
     │                                    │
     │ 150ms round trip                   │ 5ms round trip
     ▼                                    ▼
Origin Server (US)              Edge Node (Tokyo) ──►Origin (US, on cache miss)
```

---

## Why CDNs Exist

The speed of light is a hard limit. Data traveling from New York to Tokyo takes ~150ms one-way. For global applications, this is unacceptable for static content.

CDNs solve this by pre-positioning content at hundreds of locations globally.

**CDN providers:**
- **Cloudflare**: 300+ PoPs globally
- **AWS CloudFront**: 450+ edge locations
- **Akamai**: 4000+ PoPs (largest)
- **Fastly**: Developer-focused, real-time purging
- **Google Cloud CDN**: Integrated with GCP

---

## What CDNs Cache

### Static Assets (High cache hit ratio)
- HTML pages (for static sites)
- CSS and JavaScript files
- Images, fonts, icons
- Video files

### Dynamic Content (Lower cache hit ratio, but still useful)
- API responses (with short TTLs)
- Personalized content (using edge computing)
- Streaming video segments (HLS/DASH chunks)

### What Should NOT Be Cached
- User-specific sensitive data (account pages, payment info)
- Real-time data (live stock prices, live sports scores)
- Session-dependent responses

---

## How CDNs Work

### Cache Hit
```
User → Edge Node: GET /image.jpg
Edge Node: Found in cache ✅ → returns cached copy immediately
```

### Cache Miss
```
User → Edge Node: GET /image.jpg
Edge Node: Not in cache ❌
Edge Node → Origin Server: GET /image.jpg
Origin Server → Edge Node: 200 OK + image data + Cache-Control: max-age=86400
Edge Node: stores in local cache for 86400 seconds
Edge Node → User: returns image data
```

### Cache Freshness (TTL)
The `Cache-Control` header controls how long content stays in cache:

```http
Cache-Control: max-age=31536000  # 1 year (for versioned assets)
Cache-Control: max-age=300       # 5 minutes (for semi-dynamic content)
Cache-Control: no-cache          # Must revalidate before serving
Cache-Control: no-store          # Never cache
```

**Strategy:** Use long TTLs for versioned assets (e.g., `main.a8f3c91.js`) and short TTLs for content that changes.

---

## Push vs Pull CDNs

### Pull CDN (Most Common)
Content is fetched from origin on first request (cache miss), then cached at the edge.

```
First user request: MISS → fetches from origin → caches → serves
Subsequent requests: HIT → serves from cache
```

**Best for:** Large amounts of content where not everything will be requested.
**Examples:** CloudFront, Cloudflare, Akamai (pull mode)

### Push CDN
You proactively push content to CDN nodes before any user requests it.

```
Deploy new video → push to all edge nodes → users get instant cache hits
```

**Best for:** Pre-known content (new product launch, scheduled video release)
**Examples:** Akamai (push mode), some video CDNs

---

## CDN Architecture

### Anycast Routing
CDNs use anycast: the same IP address is announced from multiple locations. BGP routing automatically directs users to the nearest PoP.

```
8.8.8.8 is announced from 100+ Google locations globally.
Your DNS query goes to the nearest Google DNS server.
```

### Tiered Caching
```
User → Edge Node (L1 cache, e.g., city-level)
              ↓ cache miss
       Regional Cache (L2 cache, e.g., continent-level)
              ↓ cache miss
       Origin Server
```

This reduces the load on the origin server dramatically.

### Edge Computing (CDN + Compute)
Modern CDNs run code at the edge:
- **Cloudflare Workers**: JavaScript/WASM at the edge
- **AWS Lambda@Edge**: Run Lambda at CloudFront
- **Fastly Compute@Edge**: WASM at the edge

Use cases:
- A/B testing without round-tripping to origin
- Authentication/authorization at the edge
- Request transformation (compress images, format conversion)
- Personalization based on geo/device

---

## Cache Invalidation

One of the hardest problems in computing. How do you remove stale content from the CDN?

### URL Versioning (Preferred)
Include a hash in the filename. When content changes, the URL changes.

```
Old: /static/app.js       (cached everywhere)
New: /static/app.a8f3c.js (new URL, not cached yet)
```

Zero invalidation needed — old URL still serves old content, new URL serves new content.

### Cache Purging / Invalidation
Explicitly tell CDN to remove cached content.

```bash
# Cloudflare: purge a specific URL
curl -X POST "https://api.cloudflare.com/client/v4/zones/ZONE_ID/purge_cache" \
     -H "Content-Type: application/json" \
     --data '{"files":["https://example.com/image.jpg"]}'

# CloudFront: create invalidation
aws cloudfront create-invalidation \
    --distribution-id DISTRIBUTION_ID \
    --paths "/*"
```

**Warning:** Mass invalidations (/*) are slow and expensive. Prefer URL versioning.

### Surrogate Keys (Cache Tags)
Tag cached objects with logical keys. Purge all objects with a given tag.

```
Cache tag: product-123
→ product page HTML, product images, product API response

When product-123 is updated: purge tag "product-123"
→ All cached objects with that tag are invalidated at once
```

Used by: Fastly (Surrogate-Key header), Cloudflare (Cache-Tag header)

---

## CDN for Video Streaming

Video CDNs have special requirements:
- Large file sizes (GB per video)
- **Adaptive Bitrate Streaming (ABR)**: HLS/DASH breaks video into small segments (2-10 seconds)
- **Range requests**: Client downloads specific byte ranges

```
manifest.m3u8 (playlist file — cached with short TTL)
├── segment_000.ts (cached with long TTL — content doesn't change)
├── segment_001.ts
├── segment_002.ts
└── ...
```

YouTube, Netflix, and Twitch all use CDNs heavily for video delivery.

---

## CDN Security

### DDoS Protection
CDN edge nodes absorb attack traffic before it reaches the origin.

```
1Tbps DDoS attack → CDN edge nodes (distributed across 300 PoPs)
                  → Each PoP absorbs ~3Gbps (manageable)
                  → Origin server sees normal traffic
```

### WAF (Web Application Firewall) at CDN
Filter malicious requests at the edge before they reach origin:
- Block SQL injection patterns
- Block XSS patterns
- Block known bad IPs
- Rate limit by IP

### TLS Termination at Edge
CDN handles SSL/TLS termination. Benefits:
- TLS handshake is fast (edge is close to user)
- Origin connection can use HTTP internally (simpler, faster)
- Certificate management centralized at CDN

---

## CDN Cost Model

CDNs charge based on:
- **Data transferred** (egress fees): $/GB
- **HTTP requests**: $/million requests
- **Compute** (for edge functions): $/million invocations

**Cost optimization:**
- Maximize cache hit ratio (longer TTLs for static assets)
- Compress assets (gzip/Brotli) before caching
- Use image optimization at the edge

---

## Key Takeaways

1. **CDNs reduce latency** by serving content from servers geographically close to users
2. **Pull CDNs** are the default — content is fetched from origin on first miss, then cached
3. **URL versioning** is the best cache invalidation strategy for static assets
4. **Modern CDNs run code at the edge** — useful for auth, personalization, A/B testing
5. **CDNs provide DDoS protection** by absorbing attack traffic across many distributed nodes
