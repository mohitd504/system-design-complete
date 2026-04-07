# Microservices vs Monolith

## Monolithic Architecture

All functionality is deployed as a single unit. Code is in one codebase, deployed as one artifact, runs as one process.

```
┌───────────────────────────────────────────┐
│              Monolith                      │
│                                           │
│  ┌──────────┐  ┌──────────┐  ┌─────────┐ │
│  │  Users   │  │  Orders  │  │Products │ │
│  │  Module  │  │  Module  │  │ Module  │ │
│  └──────────┘  └──────────┘  └─────────┘ │
│                                           │
│  ┌───────────────────────────────────┐    │
│  │         Single Database           │    │
│  └───────────────────────────────────┘    │
└───────────────────────────────────────────┘
                    │
             Single Deployment
```

### Monolith Pros
- **Simple development**: Easy to run locally, no distributed systems complexity
- **Simple testing**: Integration tests in one place
- **Simple deployment**: One artifact to build and deploy
- **No network calls**: In-process function calls are fast and reliable
- **Easy refactoring**: IDE can find all usages across the codebase

### Monolith Cons
- **Scaling is all-or-nothing**: Can't scale just the payments module; must scale everything
- **Technology lock-in**: Entire app must use same language, framework, database
- **Long build/deploy cycles**: Small change requires building and testing everything
- **Team coupling**: Changes by one team can break another team's code
- **Reliability**: A bug in one module can crash the entire application

---

## Microservices Architecture

Application is split into small, independently deployable services. Each service owns its data and communicates via APIs or events.

```
┌──────────┐    ┌──────────┐    ┌───────────┐
│  Users   │    │  Orders  │    │ Products  │
│ Service  │    │ Service  │    │  Service  │
│  ┌────┐  │    │  ┌────┐  │    │  ┌─────┐ │
│  │ DB │  │    │  │ DB │  │    │  │ DB  │ │
│  └────┘  │    │  └────┘  │    │  └─────┘ │
└────┬─────┘    └────┬─────┘    └────┬──────┘
     │               │               │
     └───────────────┴───────────────┘
              API / Message Bus
```

### Microservices Pros
- **Independent scaling**: Scale only the bottleneck service
- **Independent deployment**: Deploy one service without touching others
- **Technology diversity**: Use the best tool for each service
- **Fault isolation**: Failure in one service doesn't bring down others
- **Team autonomy**: Teams own their services end-to-end

### Microservices Cons
- **Distributed systems complexity**: Network failures, latency, partial failures
- **Data consistency challenges**: No ACID transactions across services
- **Operational overhead**: Many services to monitor, debug, deploy
- **Network latency**: What was an in-process call is now an HTTP/gRPC call
- **Testing complexity**: Integration tests across services are harder

---

## When to Choose Each

### Start with a Monolith When:
- Early-stage startup (speed matters most)
- Small team (< 10 engineers)
- Domain not well understood yet (boundaries will change)
- Not sure what will scale

> "Don't start with microservices. They're the destination, not the starting point." — Martin Fowler

### Move to Microservices When:
- Multiple teams working on the same codebase causing deployment conflicts
- Specific modules need independent scaling
- Different modules have different uptime/reliability requirements
- Technology diversity is genuinely needed
- Codebase is too large to understand/test efficiently

---

## Service Boundaries (Domain-Driven Design)

The hardest part of microservices: **where to draw the boundaries**. Wrong boundaries = chatty services with high coupling (worse than a monolith).

### Bounded Contexts
Each service corresponds to a **bounded context** in domain-driven design — a part of the business domain that has its own language, data model, and rules.

```
E-commerce bounded contexts:
  ┌─────────────────┐   ┌─────────────────┐   ┌─────────────────┐
  │    Catalog       │   │   Ordering      │   │   Shipping      │
  │  (Products,     │   │  (Cart, Order,  │   │  (Shipment,     │
  │   Categories,   │   │   Payment)      │   │   Tracking)     │
  │   Reviews)      │   │                 │   │                 │
  └─────────────────┘   └─────────────────┘   └─────────────────┘
```

Each context has its own definition of a "Product":
- **Catalog**: name, description, images, attributes
- **Ordering**: product_id, price (at time of order), quantity
- **Shipping**: product_id, weight, dimensions

**Don't share a common Product entity across all services!** Each owns its relevant view.

---

## Service Communication

### Synchronous (REST/gRPC)
Use when the caller needs an immediate response.

```
Order Service → Product Service: "Is product X in stock?"
Product Service → Order Service: "Yes, 5 units available"
```

### Asynchronous (Events/Queues)
Use when you don't need an immediate response, or for fan-out to multiple consumers.

```
Order Service → "order.placed" event → {Inventory, Email, Analytics} services
```

### The Rule of Thumb
If service A is **unavailable**, can service B still operate?
- Yes: Use async events
- No: Use synchronous calls (but add circuit breakers)

---

## Strangler Fig Pattern: Monolith to Microservices

The recommended way to migrate from a monolith to microservices: extract one service at a time, rather than a big-bang rewrite.

```
Phase 1: Route new "users" feature through API layer to new Users Service
         Legacy monolith still handles everything else

Phase 2: Gradually move user-related endpoints to Users Service
         Monolith stops handling /users/* endpoints

Phase 3: Repeat for Orders, Products, etc.
         Monolith "dies" as features are extracted
```

Like a strangler fig vine that grows around a tree until the original tree is gone.

---

## Key Takeaways

1. **Monoliths are not bad** — they're appropriate for many stages of a company's growth
2. **Start with a monolith, migrate to microservices** when team/scale forces it
3. **Service boundaries** are the most critical and hardest decision — use DDD bounded contexts
4. **Distributed systems add complexity** — only adopt microservices when the pain of the monolith exceeds this complexity
5. **The Strangler Fig Pattern** is the safe path for migration — incremental, reversible
