# Event-Driven Architecture, Event Sourcing & CQRS

## Event-Driven Architecture (EDA)

In an event-driven architecture, services communicate by producing and consuming **events** — notifications that something happened.

```
Traditional (Synchronous):
  Order Service → HTTP → Inventory Service
                → HTTP → Email Service
                → HTTP → Analytics Service

Event-Driven (Asynchronous):
  Order Service → "order.placed" event → Kafka/SNS
                                           ├── Inventory Service (subscribes)
                                           ├── Email Service (subscribes)
                                           └── Analytics Service (subscribes)
```

---

## Event Sourcing

Instead of storing the current state of an entity, **store the sequence of events** that led to that state. The current state is derived by replaying the events.

### Traditional State Storage
```
users table:
  id=123, balance=750, last_updated=2024-01-15
```

### Event Sourced Storage
```
account_events table:
  id=1, user_id=123, type="AccountOpened",  amount=0,   timestamp=2024-01-01
  id=2, user_id=123, type="MoneyDeposited", amount=1000, timestamp=2024-01-02
  id=3, user_id=123, type="MoneyWithdrawn", amount=250,  timestamp=2024-01-10

Current balance = sum of all events for user 123 = 0 + 1000 - 250 = 750
```

### Benefits of Event Sourcing

**Complete audit trail**: Every change is recorded with who did it, when, and why.

**Time travel**: Rebuild the state at any point in the past.
```python
def get_balance_at(user_id, timestamp):
    events = db.query(
        "SELECT * FROM account_events WHERE user_id = ? AND timestamp <= ? ORDER BY id",
        user_id, timestamp
    )
    return sum(e.amount if e.type == 'Deposited' else -e.amount for e in events)
```

**Event replay**: Replay events to populate new views or fix bugs.
```
Bug fix: discovered calculation error
→ Fix the event handler logic
→ Replay all events from the beginning
→ State is now correct
```

**Debugging**: The event log is a perfect audit of exactly what happened.

### Challenges of Event Sourcing

**Event schema evolution**: As your system evolves, old events may not match new schemas. Need careful versioning.

**Query performance**: Replaying thousands of events to get current state is slow. Use **snapshots**.

```
Snapshot every 100 events:
  events 1-100 → snapshot at event 100 (stores current state)

To get current state:
  Load latest snapshot + apply only events after snapshot
  → Much faster than replaying all events
```

**Eventual consistency**: Read models may lag behind writes.

---

## CQRS (Command Query Responsibility Segregation)

Separate the **write model** (Commands) from the **read model** (Queries). Different models optimized for different purposes.

```
Traditional (same model for reads and writes):
  User → Service → Database (one DB for everything)
  Query same tables you write to

CQRS:
  Write side (Commands):
    User → Command → Write Service → Write DB (normalized, consistent)
                                          ↓ events
  Read side (Queries):
    User → Query → Read Service → Read DB (denormalized, fast)
```

### Why Separate Reads and Writes?

**Write DB**: Optimized for consistency and integrity. Normalized schema (3NF). PostgreSQL.

**Read DB**: Optimized for query performance. Denormalized, pre-aggregated. Elasticsearch, Redis, read replica.

```
Write: INSERT INTO orders (user_id, product_id, quantity, price)
             Values normalized across multiple tables

Read: SELECT * FROM order_summaries WHERE user_id = 123
      Table is pre-joined, denormalized, indexed for this exact query
```

### CQRS + Event Sourcing

A natural combination:

```
1. User places order → Command: PlaceOrder
2. Write Service validates and applies command
3. Write Service generates event: OrderPlaced
4. Event stored in event store
5. Event published to message bus
6. Read Model Projector receives event
7. Projector updates read database (denormalized view)

Query: GET /orders/user/123 → hits read DB directly (fast)
```

---

## Projections (Read Models)

In event sourcing, **projections** listen to events and build read-optimized views.

```python
# Event handler that builds the read model:
class OrderSummaryProjection:
    def handle_order_placed(self, event):
        self.read_db.upsert('order_summaries', {
            'order_id': event.order_id,
            'user_id': event.user_id,
            'total': event.total,
            'status': 'placed',
            'placed_at': event.timestamp,
            # Denormalized: include product names, user name
            'user_name': self.user_service.get_name(event.user_id),
            'product_names': [p.name for p in event.products]
        })

    def handle_order_shipped(self, event):
        self.read_db.update('order_summaries',
            where={'order_id': event.order_id},
            set={'status': 'shipped', 'shipped_at': event.timestamp}
        )
```

You can have **multiple projections** from the same event stream:
- `order_summaries` for displaying orders
- `order_analytics` for business intelligence
- `user_activity_feed` for activity tracking

---

## Saga Pattern (Distributed Transactions)

When a business transaction spans multiple services, use the Saga pattern instead of distributed ACID transactions.

### Choreography-Based Saga
Each service listens for events and publishes its own events.

```
1. Order Service:    Publishes "OrderCreated"
2. Payment Service:  Receives "OrderCreated" → charges card → publishes "PaymentProcessed"
3. Inventory Service: Receives "PaymentProcessed" → reserves item → publishes "ItemReserved"
4. Shipping Service: Receives "ItemReserved" → creates shipment → publishes "ShipmentCreated"

On failure:
5. If Inventory fails → publishes "InventoryFailed"
6. Payment Service:  Receives "InventoryFailed" → refunds payment → publishes "PaymentRefunded"
7. Order Service:    Receives "PaymentRefunded" → cancels order
```

**Pros:** Loosely coupled, no central coordinator
**Cons:** Hard to track state across services, complex debugging

### Orchestration-Based Saga
A central saga orchestrator tells each service what to do.

```
Saga Orchestrator:
  1. → Payment Service: ProcessPayment
  2. ← PaymentProcessed
  3. → Inventory Service: ReserveItem
  4. ← InventoryFailed (!)
  5. → Payment Service: RefundPayment (compensating transaction)
  6. ← PaymentRefunded
  7. → Order Service: CancelOrder
```

**Pros:** Centralized state, easier to track and debug
**Cons:** Orchestrator can become a bottleneck

---

## Domain Events

Events that have business significance in your domain. They're named in past tense:

```
OrderPlaced
PaymentProcessed
ItemShipped
UserRegistered
PasswordChanged
AccountSuspended
```

Event structure:
```json
{
  "eventType": "OrderPlaced",
  "eventId": "evt-123456",
  "aggregateId": "order-789",
  "aggregateType": "Order",
  "timestamp": "2024-01-15T10:30:00Z",
  "version": 1,
  "data": {
    "userId": "user-123",
    "items": [{"productId": "prod-456", "quantity": 2}],
    "total": 99.99
  },
  "metadata": {
    "correlationId": "req-abc",
    "causationId": "cmd-xyz",
    "userId": "user-123"
  }
}
```

---

## EDA in Practice: Real-World Examples

### Netflix
- Every user action (play, pause, rate) is an event on Kafka
- Hundreds of downstream services consume these events
- Events drive recommendations, analytics, A/B testing

### Uber
- Every trip lifecycle event (request, match, pickup, dropoff) is an event
- Events feed pricing models, ETA predictions, driver analytics

### LinkedIn
- Feed updates, notifications, analytics all event-driven
- Kafka originated at LinkedIn for this use case

---

## Key Takeaways

1. **Event-driven architecture decouples services** — producers don't know who's listening
2. **Event sourcing provides a complete audit log** and enables time travel and replay
3. **CQRS separates read and write models** — each can be optimized independently
4. **Saga pattern** handles distributed transactions without distributed ACID
5. **The combination of CQRS + Event Sourcing** is powerful but complex — use when the benefits justify the complexity
