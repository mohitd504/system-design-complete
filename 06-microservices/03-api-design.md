# API Design: REST vs GraphQL vs gRPC

## REST (Representational State Transfer)

REST is the most widely used API style. Resources are represented as URLs, and standard HTTP methods (GET, POST, PUT, DELETE) perform operations.

### REST Principles
- **Stateless**: Each request contains all information needed
- **Resource-based**: URLs represent nouns, not actions
- **HTTP verbs**: GET (read), POST (create), PUT/PATCH (update), DELETE (delete)
- **Uniform interface**: Consistent conventions

### Good REST Design
```
Collection:    GET    /users          ← list all users
               POST   /users          ← create a user

Single item:   GET    /users/123      ← get user 123
               PUT    /users/123      ← replace user 123
               PATCH  /users/123      ← partial update
               DELETE /users/123      ← delete user 123

Nested:        GET    /users/123/orders   ← orders of user 123
               POST   /users/123/orders   ← create order for user 123
               GET    /users/123/orders/456  ← specific order

Actions (verbs as last resort):
               POST   /users/123/activate
               POST   /payments/789/refund
```

### REST Versioning
```
URL versioning (most common):
  /v1/users
  /v2/users  ← breaking change: new required field

Header versioning:
  GET /users
  API-Version: 2024-01-15

Query parameter:
  GET /users?version=2
```

### REST Pagination
```
Offset-based (simple, but problems with large offsets):
  GET /products?page=5&limit=20  → skip 80, return 20

Cursor-based (preferred for feeds):
  GET /posts?cursor=abc123&limit=20
  Response: {"items": [...], "next_cursor": "xyz456"}

  # Uses cursor (usually last item's ID), stable even with new inserts
  GET /posts?cursor=xyz456&limit=20
```

---

## GraphQL

GraphQL is a query language for APIs where clients specify exactly what data they need.

### GraphQL vs REST

**REST problem: Over-fetching**
```
GET /users/123
Returns: {id, name, email, phone, address, bio, avatar, created_at, ...}
Client only needs: {name, email}
→ Wasted bandwidth
```

**REST problem: Under-fetching (N+1)**
```
GET /posts → returns 20 posts (no author info)
For each post: GET /users/{author_id} → 20 additional requests!
→ 21 HTTP requests total
```

**GraphQL solution:**
```graphql
query {
  posts(first: 20) {
    id
    title
    author {
      name
      avatar
    }
    likeCount
  }
}
```
→ 1 request, get exactly what you need.

### GraphQL Schema
```graphql
type User {
  id: ID!
  name: String!
  email: String!
  posts: [Post!]!
}

type Post {
  id: ID!
  title: String!
  content: String!
  author: User!
  comments: [Comment!]!
  likeCount: Int!
}

type Query {
  user(id: ID!): User
  posts(first: Int, after: String): PostConnection!
}

type Mutation {
  createPost(title: String!, content: String!): Post!
  likePost(postId: ID!): Post!
}

type Subscription {
  newComment(postId: ID!): Comment!
}
```

### GraphQL Pros
- Clients get exactly what they need (no over/under-fetching)
- One endpoint, flexible queries
- Strong typing and self-documenting (introspection)
- Subscriptions for real-time

### GraphQL Cons
- More complex server implementation
- N+1 query problem (if not using DataLoader)
- Caching harder than REST (all POST requests)
- File uploads are awkward

### GraphQL N+1 Problem and DataLoader
```javascript
// Without DataLoader: N+1 queries
posts.forEach(post => {
  const author = await db.getUser(post.authorId);  // N database calls!
});

// With DataLoader: batch + cache
const dataloader = new DataLoader(async (userIds) => {
  const users = await db.getUsersByIds(userIds);  // 1 database call!
  return userIds.map(id => users.find(u => u.id === id));
});

posts.forEach(post => {
  const author = await dataloader.load(post.authorId);  // batched!
});
```

---

## gRPC (Google Remote Procedure Call)

gRPC is a high-performance RPC framework using Protocol Buffers (protobuf) for serialization and HTTP/2 for transport.

### Why gRPC?
- **Performance**: Protobuf is ~3-10x smaller than JSON, ~6x faster to encode/decode
- **Streaming**: Bidirectional streaming over HTTP/2
- **Type safety**: Schema-first with generated clients in any language
- **Perfect for microservice communication**

### Protobuf Schema (`.proto` file)
```protobuf
syntax = "proto3";

package users;

service UserService {
  rpc GetUser (GetUserRequest) returns (User);
  rpc ListUsers (ListUsersRequest) returns (stream User);  // server streaming
  rpc CreateUser (CreateUserRequest) returns (User);
  rpc WatchUsers (stream WatchRequest) returns (stream UserEvent);  // bidirectional
}

message User {
  int64 id = 1;
  string name = 2;
  string email = 3;
  repeated string roles = 4;
}

message GetUserRequest {
  int64 id = 1;
}
```

Generated code:
```python
# Python gRPC client (auto-generated):
import grpc
import user_pb2, user_pb2_grpc

channel = grpc.insecure_channel('user-service:50051')
stub = user_pb2_grpc.UserServiceStub(channel)

user = stub.GetUser(user_pb2.GetUserRequest(id=123))
print(user.name)
```

### gRPC Streaming Types
```protobuf
// Unary: 1 request, 1 response
rpc GetUser (GetUserRequest) returns (User);

// Server streaming: 1 request, many responses
rpc ListUsers (ListUsersRequest) returns (stream User);

// Client streaming: many requests, 1 response
rpc UploadLogs (stream LogEntry) returns (UploadResponse);

// Bidirectional streaming: many requests, many responses
rpc Chat (stream ChatMessage) returns (stream ChatMessage);
```

### gRPC Pros
- High performance (binary protocol, HTTP/2 multiplexing)
- Streaming support built-in
- Auto-generated clients (Go, Python, Java, etc.)
- Strong typing

### gRPC Cons
- Not browser-native (needs gRPC-Web proxy for browser clients)
- Less human-readable than JSON (debugging is harder)
- Requires protobuf schema management
- Not REST-friendly (no standard HTTP status codes, no URL design)

---

## Comparison

| Feature | REST | GraphQL | gRPC |
|---------|------|---------|------|
| Protocol | HTTP/1.1-2 | HTTP/1.1-2 | HTTP/2 |
| Format | JSON | JSON | Binary (protobuf) |
| Type safety | Optional | Strong | Strong |
| Streaming | No | Subscriptions | Full streaming |
| Browser support | ✅ | ✅ | Limited |
| Caching | ✅ Easy (HTTP cache) | ❌ Hard | ❌ Hard |
| Learning curve | Low | Medium | Medium |
| Best for | Public APIs | Complex UIs, Mobile | Microservices |

---

## When to Use What

```
Public-facing API (third-party developers):
  → REST (familiar, well-documented, easy to explore)

Mobile app with complex data requirements:
  → GraphQL (reduces over-fetching, fewer requests on slow mobile)

Internal microservice communication:
  → gRPC (performance, type safety, streaming)

Real-time features (chat, notifications):
  → GraphQL subscriptions OR WebSockets + REST/gRPC

High-performance, high-throughput internal API:
  → gRPC
```

---

## API Best Practices

### Error Handling (REST)
```json
// Bad:
HTTP 200 OK
{"success": false, "error": "User not found"}

// Good:
HTTP 404 Not Found
{
  "error": {
    "code": "USER_NOT_FOUND",
    "message": "User with id 123 does not exist",
    "request_id": "req-abc-123"
  }
}
```

### Idempotency Keys
```
POST /payments
Idempotency-Key: key-abc-123

First request:  charges card, returns 200
Second request: returns same 200 (no second charge!)
```

### API Documentation
- REST: OpenAPI / Swagger
- GraphQL: GraphQL Playground + introspection
- gRPC: Protocol Buffer files + grpc-gateway

---

## Key Takeaways

1. **REST is the standard for public APIs** — widely understood, simple, cacheable
2. **GraphQL excels for complex UIs** — eliminates over/under-fetching
3. **gRPC dominates internal microservice communication** — performance and type safety
4. **Most large companies use all three** — REST for public, gRPC for internal, GraphQL for mobile apps
5. **API versioning is inevitable** — plan for it upfront with URL versioning or headers
