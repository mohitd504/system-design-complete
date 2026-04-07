# HTTP, HTTPS, and Web Protocols

## HTTP Fundamentals

HTTP (HyperText Transfer Protocol) is the foundation of data communication on the web. It's a **request-response protocol** where clients send requests and servers send back responses.

### HTTP Request Structure
```
GET /api/users/123 HTTP/1.1
Host: api.example.com
Accept: application/json
Authorization: Bearer eyJhbGci...
Content-Type: application/json

{"key": "value"}  ← body (optional for GET)
```

### HTTP Response Structure
```
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: max-age=300
X-Request-ID: abc123

{"id": 123, "name": "Alice"}
```

### HTTP Methods
| Method | Purpose | Idempotent | Safe |
|--------|---------|------------|------|
| GET | Retrieve resource | ✅ | ✅ |
| POST | Create resource | ❌ | ❌ |
| PUT | Replace resource | ✅ | ❌ |
| PATCH | Partial update | ❌ | ❌ |
| DELETE | Delete resource | ✅ | ❌ |
| HEAD | Get headers only | ✅ | ✅ |
| OPTIONS | Get allowed methods | ✅ | ✅ |

### HTTP Status Codes
| Range | Category | Examples |
|-------|----------|---------|
| 2xx | Success | 200 OK, 201 Created, 204 No Content |
| 3xx | Redirect | 301 Moved Permanently, 302 Found, 304 Not Modified |
| 4xx | Client Error | 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 429 Too Many Requests |
| 5xx | Server Error | 500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable, 504 Gateway Timeout |

---

## HTTP/1.1 vs HTTP/2 vs HTTP/3

### HTTP/1.1 (1997)
```
Client                  Server
  │─── Request 1 ──────►│
  │◄─── Response 1 ──────│
  │─── Request 2 ──────►│   ← must wait for response 1 first (HOL blocking)
  │◄─── Response 2 ──────│
```

**Problems:**
- **Head-of-line (HOL) blocking**: Requests must be processed in order
- **Connection overhead**: Each request/response cycle can only handle one request
- **Workaround**: Browsers open 6 parallel TCP connections per domain (hacky)

### HTTP/2 (2015)
Key improvements:
- **Multiplexing**: Multiple requests over a single TCP connection simultaneously
- **Header compression (HPACK)**: Headers are compressed, reducing overhead
- **Server Push**: Server can push resources to client before they're requested
- **Binary framing**: Binary protocol instead of text (more efficient)

```
Single TCP connection:
  Stream 1: Request 1 frames ──────────────────►
  Stream 2: Request 2 frames ──────────────────►  ← concurrent!
  Stream 3: Request 3 frames ──────────────────►
            ◄────────────────── Response 1 frames
            ◄────────────────── Response 2 frames
```

**Still has TCP HOL blocking**: A single dropped TCP packet blocks all HTTP/2 streams.

### HTTP/3 (2022)
Built on **QUIC** (UDP-based transport) instead of TCP.

**Key improvements:**
- **No TCP HOL blocking**: Each QUIC stream is independent; lost packets only block that stream
- **Faster connection establishment**: 0-RTT or 1-RTT (vs TCP's 3-way handshake + TLS)
- **Connection migration**: QUIC connections survive IP address changes (e.g., switching Wi-Fi to mobile)

```
HTTP/1.1:  TCP handshake (1.5 RTT) + TLS 1.2 (2 RTT) = 3.5 RTT before first request
HTTP/2:    TCP handshake (1.5 RTT) + TLS 1.3 (1 RTT)  = 2.5 RTT before first request
HTTP/3:    QUIC (1 RTT or 0 RTT for returning visitors)
```

**Real-world impact:** HTTP/3 shows ~30% improvement in high-latency or lossy network conditions (mobile, satellite).

---

## HTTPS and TLS

HTTPS = HTTP + TLS (Transport Layer Security). Provides:
- **Confidentiality**: Data is encrypted in transit
- **Integrity**: Data cannot be tampered with (HMAC)
- **Authentication**: Server identity verified via certificate

### TLS Handshake (TLS 1.3)
```
Client                          Server
  │── ClientHello ─────────────►│  (supported ciphers, random, SNI)
  │◄── ServerHello + Certificate│  (chosen cipher, server cert, key share)
  │── Finished ────────────────►│  (client verifies cert, sends key material)
  │◄── Finished ────────────────│
  │
  Encrypted communication begins
```

TLS 1.3: 1 RTT for new connections, 0 RTT for session resumption.

### Certificate Chain
```
Root CA (built into browser/OS)
    └── Intermediate CA
            └── Server Certificate (example.com)
```

### SNI (Server Name Indication)
Allows multiple HTTPS sites on the same IP address. Client includes the hostname in the ClientHello message so the server knows which certificate to use.

---

## WebSockets

HTTP is request-response. **WebSockets** provide full-duplex communication over a single persistent connection.

### WebSocket Handshake (HTTP Upgrade)
```
Client → Server:
GET /ws HTTP/1.1
Host: example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: x3JJHMbDL1EzLkh9GBhXDw==

Server → Client:
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: HSmrc0sMlYUkAGmm5OPpG2HaGWk=
```

After the handshake, both sides can send frames at any time.

### Use Cases
- Real-time chat (WhatsApp Web, Slack)
- Live sports scores
- Collaborative editing (Google Docs)
- Live trading dashboards
- Multiplayer games

### WebSocket vs Server-Sent Events (SSE)

| Feature | WebSocket | SSE |
|---------|-----------|-----|
| Direction | Bidirectional | Server → Client only |
| Protocol | WS / WSS | HTTP |
| Reconnection | Manual | Automatic |
| Binary data | ✅ | ❌ (text only) |
| Browser support | Universal | Universal |
| Use case | Chat, games | Notifications, feeds |

---

## Long Polling and Short Polling

Before WebSockets, these techniques simulated real-time:

### Short Polling
```
Client: GET /updates?since=1234  (every 5 seconds)
Server: 200 OK {"updates": []}   (even if no updates)

Problem: Wasteful — many requests return no data
```

### Long Polling
```
Client: GET /updates?since=1234  (request held open)
Server: Holds response until new data is available
Server: 200 OK {"updates": [...]} (sends response when data arrives)
Client: Immediately sends next request

Better: Fewer empty responses, but still lots of connections
```

---

## HTTP Caching

### Cache-Control Headers
```http
Cache-Control: max-age=3600               # Cache for 1 hour
Cache-Control: no-cache                   # Must revalidate (but can cache)
Cache-Control: no-store                   # Never cache
Cache-Control: private                    # Only browser can cache (not CDN)
Cache-Control: public                     # CDN and browser can cache
Cache-Control: must-revalidate            # Must check with server after expiry
Cache-Control: stale-while-revalidate=60  # Serve stale while fetching fresh
```

### ETag and Conditional Requests
```
First request:
GET /resource → 200 OK
                ETag: "abc123"
                Content: [data]

Second request (with ETag):
GET /resource
If-None-Match: "abc123"

Server response (if unchanged):
304 Not Modified  ← No body, saves bandwidth!

Server response (if changed):
200 OK
ETag: "xyz789"
Content: [new data]
```

---

## Key Takeaways

1. **HTTP/2 multiplexing** eliminates the need for multiple TCP connections per domain
2. **HTTP/3/QUIC** eliminates TCP HOL blocking and speeds up connection establishment
3. **HTTPS/TLS** is mandatory — plaintext HTTP is a security risk and flagged by browsers
4. **WebSockets** enable real-time bidirectional communication — prefer over polling
5. **Caching headers** (Cache-Control, ETag) dramatically reduce bandwidth and latency
