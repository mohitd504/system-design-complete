# Load Balancing

## What Is a Load Balancer?

A load balancer distributes incoming network traffic across multiple backend servers to ensure no single server is overwhelmed. It improves:
- **Availability**: Routes around failed servers
- **Scalability**: Easily add/remove servers
- **Performance**: Prevents any one server from becoming a bottleneck

```
                 ┌─────────────┐
Clients ────────►│ Load        │──────► Server 1
(1000 req/s)     │ Balancer    │──────► Server 2
                 └─────────────┘──────► Server 3
```

---

## Layer 4 vs Layer 7 Load Balancing

### L4 Load Balancer (Transport Layer)
Operates at the TCP/UDP level. Doesn't inspect packet contents — just routes based on IP address and port.

```
Client TCP connection → L4 LB → Backend server (TCP tunnel forwarded)
```

**Pros:**
- Very fast (no packet inspection)
- Works with any protocol (HTTP, MySQL, SMTP)
- Lower latency overhead

**Cons:**
- Can't make routing decisions based on content (URL path, cookies, headers)
- Sticky sessions harder to implement

**Examples:** AWS NLB (Network Load Balancer), HAProxy (TCP mode)

### L7 Load Balancer (Application Layer)
Terminates the HTTP connection, inspects the request, then makes routing decisions based on content.

```
Client → L7 LB → reads HTTP headers/URL/cookies → routes to appropriate backend
```

**Pros:**
- Content-based routing (route `/api/*` to API servers, `/static/*` to CDN)
- SSL termination (decrypt once at LB, forward as HTTP internally)
- Request/response manipulation (add headers, rewrite URLs)
- Better observability (can log request details)
- Advanced health checks (check `/health` endpoint, not just TCP)

**Cons:**
- Higher latency (must parse HTTP)
- More CPU intensive

**Examples:** AWS ALB (Application Load Balancer), Nginx, HAProxy (HTTP mode), Envoy

---

## Load Balancing Algorithms

### Round Robin
Requests are distributed to servers in sequential order.

```
Request 1 → Server A
Request 2 → Server B
Request 3 → Server C
Request 4 → Server A (cycle repeats)
```

**Best for:** Servers with equal capacity and roughly equal request complexity.
**Problem:** Doesn't account for server load or request weight.

### Weighted Round Robin
Like Round Robin but heavier servers get more requests.

```
Server A: weight 3 → gets 3 out of every 5 requests
Server B: weight 2 → gets 2 out of every 5 requests
```

**Best for:** Heterogeneous server pools.

### Least Connections
Route to the server with the fewest active connections.

```
Server A: 100 active connections
Server B: 50 active connections  ← new request goes here
Server C: 75 active connections
```

**Best for:** Long-lived connections (WebSockets, streaming), where requests have variable duration.

### Weighted Least Connections
Combines least connections with server weights.

### IP Hash (Sticky Sessions)
Same client IP always routes to the same server.

```
Hash(client_ip) % num_servers = server_index
```

**Best for:** Stateful applications where session data is stored on the server.
**Problem:** Uneven distribution if some IPs generate more traffic; breaks when servers are added/removed.

### Least Response Time
Routes to the server with the lowest combination of active connections and response time.

### Random
Randomly select a server. Surprisingly works well at scale due to the power of randomness.

### Power of Two Choices
Randomly select two servers, route to the one with fewer connections. Better than pure random.

---

## Health Checks

Load balancers continuously verify backend health and remove unhealthy servers from the pool.

### Passive Health Checks
Monitor responses from real traffic. If a server returns errors or times out, mark it unhealthy.

### Active Health Checks
Periodically send probe requests to each server.

```
Every 10 seconds:
GET http://server-1:8080/health
Expected: 200 OK

If 3 consecutive failures → mark as unhealthy → remove from pool
If 2 consecutive successes → mark as healthy → add back to pool
```

**Health check configurations:**
```yaml
healthCheck:
  path: /health
  interval: 10s
  timeout: 5s
  healthyThreshold: 2
  unhealthyThreshold: 3
```

---

## Session Persistence (Sticky Sessions)

Some applications require that a user always reaches the same backend (e.g., server-side session storage).

**Implementation options:**

1. **Cookie-based**: LB inserts a cookie identifying the backend server
2. **IP-based**: Hash client IP to select server
3. **Session database**: Store sessions externally in Redis — eliminates need for sticky sessions (preferred)

**Best practice:** Use external session storage (Redis) and make servers stateless. Sticky sessions are a band-aid, not a solution.

---

## Load Balancer Architectures

### Single Load Balancer (SPOF)
```
Client → Load Balancer → Servers

Problem: Load balancer itself is a single point of failure
```

### Active-Passive Load Balancer Pair
```
Client → VIP → Active LB → Servers
               Passive LB (standby, takes over if active fails)
```

Uses Virtual IP (VIP) and heartbeat between LBs. If active fails, passive takes the VIP.

### DNS Load Balancing
Multiple IP addresses for the same DNS name. Simple but DNS TTL caching limits responsiveness.

```
api.example.com → [1.2.3.4, 1.2.3.5, 1.2.3.6]
                   Round-robin between IPs
```

### Anycast
Same IP address is advertised from multiple locations. BGP routing directs clients to the nearest server.
Used by: Cloudflare, Google DNS (8.8.8.8)

---

## Global Server Load Balancing (GSLB)

Distributes traffic across geographically distributed datacenters.

```
User in Tokyo   → Tokyo datacenter   (low latency)
User in London  → London datacenter  (low latency)
User in New York → NYC datacenter    (low latency)
```

**How it works:** DNS-based routing with geo-awareness. GSLB detects user location (from DNS resolver IP) and returns the nearest datacenter's IP.

---

## Load Balancing in Modern Architectures

### Kubernetes Ingress
Kubernetes uses Ingress controllers (typically Nginx or Traefik) to load balance traffic to pods.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: example-ingress
spec:
  rules:
  - host: api.example.com
    http:
      paths:
      - path: /v1
        pathType: Prefix
        backend:
          service:
            name: api-v1-service
            port:
              number: 80
```

### Service Mesh (Istio, Linkerd)
Sidecar proxies (Envoy) injected alongside each pod handle load balancing, retries, circuit breaking, and observability at the service level.

---

## Real-World Load Balancer Configuration (Nginx)

```nginx
upstream backend {
    least_conn;                    # algorithm: least connections
    server backend1.example.com weight=3;
    server backend2.example.com weight=2;
    server backend3.example.com;

    keepalive 32;                  # connection pooling
}

server {
    listen 80;

    location /api/ {
        proxy_pass http://backend;
        proxy_connect_timeout 5s;
        proxy_read_timeout 30s;

        # Health check
        health_check interval=10 fails=3 passes=2;
    }
}
```

---

## Key Takeaways

1. **L4 is faster, L7 is smarter** — use L7 for HTTP workloads to get content-based routing
2. **Least connections** is usually better than round robin for variable-duration requests
3. **Sticky sessions are a code smell** — externalize state to Redis instead
4. **Health checks are critical** — unhealthy servers must be removed immediately
5. **Load balancers can themselves be SPOFs** — use active-passive or DNS load balancing for HA
