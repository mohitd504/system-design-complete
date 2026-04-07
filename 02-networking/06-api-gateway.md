# API Gateway

## What Is an API Gateway?

An API Gateway is a server that acts as the **single entry point** for all client requests in a microservices architecture. It sits between clients and backend services, handling cross-cutting concerns.

```
                    ┌──────────────────────────────┐
                    │         API Gateway          │
Mobile App ─────────►   • Authentication           │──► User Service
Web App    ─────────►   • Rate Limiting            │──► Order Service
3rd Party  ─────────►   • Request Routing          │──► Product Service
                    │   • Load Balancing           │──► Payment Service
                    │   • SSL Termination          │
                    │   • Caching                  │
                    │   • Logging & Monitoring     │
                    └──────────────────────────────┘
```

---

## API Gateway vs Reverse Proxy vs Load Balancer

| Feature | Load Balancer | Reverse Proxy | API Gateway |
|---------|--------------|---------------|-------------|
| Traffic distribution | ✅ | ✅ | ✅ |
| SSL termination | ✅ | ✅ | ✅ |
| Authentication | ❌ | ❌ | ✅ |
| Rate limiting | ❌ | Limited | ✅ |
| Request transformation | ❌ | Limited | ✅ |
| API versioning | ❌ | ❌ | ✅ |
| Analytics | ❌ | Basic | ✅ |

An API Gateway is essentially a **smart reverse proxy** with API-specific features.

---

## Core API Gateway Functions

### 1. Request Routing
Routes incoming requests to the appropriate backend service based on path, method, headers, or query parameters.

```
GET  /users/123         → User Service
GET  /products/456      → Product Service
POST /orders            → Order Service
GET  /orders/789        → Order Service
POST /payments          → Payment Service
```

**Routing rules example (AWS API Gateway / Kong):**
```yaml
routes:
  - path: /users
    service: user-service
    methods: [GET, POST]
  - path: /users/{id}
    service: user-service
    methods: [GET, PUT, DELETE]
  - path: /products
    service: product-service
    methods: [GET]
```

### 2. Authentication & Authorization
Centralize auth so each microservice doesn't need to implement it.

**JWT validation at gateway:**
```
Client → Gateway: GET /orders/123
                  Authorization: Bearer eyJhbGci...

Gateway:
  1. Validates JWT signature
  2. Checks token expiry
  3. Extracts user claims
  4. Adds X-User-ID header to forwarded request

Gateway → Order Service: GET /orders/123
                         X-User-ID: 456
                         X-User-Role: admin
```

Order Service trusts the gateway — it doesn't need to validate tokens.

### 3. Rate Limiting
Protect backends from being overwhelmed.

```
Rules:
  - 1000 requests/hour per API key
  - 100 requests/minute per IP
  - 10 requests/second for POST /orders

Response when exceeded:
  HTTP 429 Too Many Requests
  Retry-After: 60
  X-RateLimit-Limit: 1000
  X-RateLimit-Remaining: 0
  X-RateLimit-Reset: 1704067200
```

### 4. SSL/TLS Termination
Handle HTTPS at the gateway. Internal services communicate over HTTP (within the secure network).

```
Client ──── HTTPS ────► Gateway ──── HTTP ────► Services
                         (terminate TLS here)
```

Benefits:
- Services don't need SSL certificates
- Offloads CPU-intensive TLS processing from services
- Centralized certificate management

### 5. Request/Response Transformation
Modify requests and responses in transit.

**Request transformation:**
```
Client sends:  {"userId": 123, "item": "laptop"}
Gateway adds:  X-Correlation-ID: abc-123
Gateway rewrite: /v1/orders → /internal/orders  (version mapping)
```

**Response transformation:**
```
Backend returns:
  {"id": 789, "internal_sku": "LP-001", "db_timestamp": 1704067200}

Gateway transforms:
  {"orderId": 789, "product": "LP-001", "timestamp": "2024-01-01T00:00:00Z"}
```

### 6. Caching
Cache responses at the gateway layer to reduce backend load.

```
First request:  GET /products/456 → gateway → backend → cache → client
Next requests:  GET /products/456 → gateway → cache HIT → client (no backend call)
```

Useful for: product catalogs, public APIs, read-heavy endpoints.

### 7. Circuit Breaking
Detect failing backends and stop routing to them.

```
Payment Service returning 50% errors:
  Gateway opens circuit → all /payment requests get immediate 503
  After 30 seconds: half-open state → probe with one request
  If probe succeeds: close circuit → resume routing
```

---

## API Versioning at the Gateway

```
/v1/users → UserService v1 (legacy)
/v2/users → UserService v2 (current)
/v3/users → UserService v3 (beta)
```

Allows gradual migration without breaking existing clients.

---

## Popular API Gateway Solutions

### AWS API Gateway
- Fully managed, serverless
- Integrates with Lambda, ECS, EC2
- Supports REST and WebSocket APIs
- Pay-per-request pricing

### Kong Gateway
- Open source (also enterprise tier)
- Highly extensible with plugins
- Can run on-premise or cloud
- Supports gRPC, REST, GraphQL

```yaml
# Kong plugin configuration example
plugins:
  - name: jwt          # Authentication
  - name: rate-limiting
    config:
      minute: 100
  - name: response-transformer
    config:
      add:
        headers: ["X-Response-Time:$(request_time)"]
```

### Nginx / Nginx Plus
- Industry standard reverse proxy
- Can act as API gateway with Lua scripting
- High performance, widely deployed

### Envoy Proxy
- High-performance proxy written in C++
- Foundation of service meshes (Istio, Consul Connect)
- Advanced load balancing, observability built in

### Traefik
- Cloud-native, designed for Kubernetes
- Auto-discovers services via labels
- Built-in Let's Encrypt integration

---

## API Gateway in Microservices Architecture

### Backend for Frontend (BFF) Pattern
Instead of one generic API Gateway, create separate gateways tailored to each client type:

```
Mobile App    → Mobile BFF (returns lightweight payloads)
Web App       → Web BFF (returns full data with server-side rendering)
3rd Party API → Public API Gateway (stricter rate limits, API keys)
```

Benefits: Each frontend gets exactly the data it needs without over-fetching.

### Service Mesh vs API Gateway

| | API Gateway | Service Mesh |
|--|-------------|-------------|
| Position | North-South traffic (external → internal) | East-West traffic (service → service) |
| Concerns | Auth, rate limiting, routing | mTLS, retries, observability |
| Examples | Kong, AWS API Gateway | Istio, Linkerd |
| Protocol | HTTP/HTTPS/gRPC | Any protocol |

Many architectures use both: API Gateway for external traffic, Service Mesh for internal.

---

## Key Takeaways

1. **API Gateway centralizes cross-cutting concerns** — auth, rate limiting, routing, SSL
2. **Authentication at the gateway** means microservices don't duplicate auth logic
3. **BFF pattern** creates tailored gateways per client type for better performance
4. **Rate limiting at the gateway** protects backends from overload and abuse
5. **API Gateway is not a silver bullet** — it can become a bottleneck or SPOF; design for HA
