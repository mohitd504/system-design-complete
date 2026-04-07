# Message Queues

## What Is a Message Queue?

A message queue is a form of asynchronous service-to-service communication. Messages are sent by producers, stored in a queue, and consumed by one or more consumers. The sender and receiver don't need to interact at the same time.

```
Without queue (synchronous):
User Request → API Server → Email Service (waits 2 seconds) → Response to User

With queue (asynchronous):
User Request → API Server → Queue → Response to User immediately ✅
                                  ↓ (async)
                            Email Worker processes later
```

---

## Why Use Message Queues?

### Decoupling
Producer and consumer don't need to know about each other.

```
Order Service → "order-placed" queue → {Email, SMS, Analytics, Inventory} services
```

Add a new downstream service without changing Order Service.

### Load Leveling (Traffic Smoothing)
Absorb traffic spikes without overwhelming backend services.

```
Peak: 10,000 requests/sec arrive
Consumer can process: 1,000/sec
Queue absorbs the spike and workers drain it gradually
No dropped requests, no overloaded backend
```

### Resilience
If a consumer crashes, messages stay in the queue. When it restarts, it picks up where it left off.

### Asynchronous Processing
Offload time-consuming tasks (sending emails, resizing images, generating reports) to background workers.

---

## Queue Patterns

### Point-to-Point (Competing Consumers)
One message is consumed by exactly one consumer. Consumers compete for messages.

```
Producer → [Queue] → Consumer 1 (gets message A)
                   → Consumer 2 (gets message B)
                   → Consumer 3 (gets message C)
```

Used for: Task queues, job processing, work distribution

### Publish-Subscribe (Pub/Sub)
One message is delivered to all interested subscribers.

```
Publisher → [Topic] → Subscriber A (gets copy)
                    → Subscriber B (gets copy)
                    → Subscriber C (gets copy)
```

Used for: Event notifications, broadcasting, fan-out

---

## Message Queue Concepts

### Message Visibility Timeout
After a consumer receives a message, it becomes invisible to others for a period. If the consumer doesn't acknowledge it within the timeout, the message becomes visible again (automatic retry).

```
Consumer picks up message → message hidden for 30 seconds
Consumer processes successfully → consumer sends ACK → message deleted ✅
Consumer crashes → 30 seconds elapse → message becomes visible again → another consumer picks it up
```

### Dead Letter Queue (DLQ)
Messages that fail processing multiple times (exceed retry limit) are moved to a DLQ for manual inspection.

```
Processing flow:
Attempt 1 → Fails
Attempt 2 → Fails
Attempt 3 → Fails
→ Move to Dead Letter Queue (DLQ)

Engineers inspect DLQ → Fix bug → Replay messages
```

### Message Priority
Some queues support prioritized messages. Higher-priority messages are processed first.

```
Priority 1 (High):  Fraud alerts, payment events
Priority 2 (Medium): User notifications
Priority 3 (Low):  Analytics events, batch jobs
```

### FIFO vs Standard Queues
**Standard queue**: Best-effort ordering, at-least-once delivery (may duplicate)
**FIFO queue**: Strict ordering, exactly-once delivery (slower)

---

## Popular Message Queue Systems

### Amazon SQS (Simple Queue Service)
- Fully managed, serverless
- Standard (at-least-once) and FIFO options
- Up to 14-day retention
- Visibility timeout: 30s default, up to 12 hours

```python
import boto3

sqs = boto3.client('sqs')

# Send message
sqs.send_message(
    QueueUrl='https://sqs.us-east-1.amazonaws.com/123/my-queue',
    MessageBody=json.dumps({'order_id': 123, 'user_id': 456}),
    MessageAttributes={
        'type': {'DataType': 'String', 'StringValue': 'order_placed'}
    }
)

# Receive message
response = sqs.receive_message(
    QueueUrl=queue_url,
    MaxNumberOfMessages=10,    # up to 10 messages
    VisibilityTimeout=60,      # 60 seconds to process
    WaitTimeSeconds=20         # long polling (up to 20s)
)

for message in response.get('Messages', []):
    process(json.loads(message['Body']))
    sqs.delete_message(QueueUrl=queue_url, ReceiptHandle=message['ReceiptHandle'])
```

### RabbitMQ
- Open source, AMQP protocol
- Rich routing: direct, topic, fanout, headers exchanges
- Message acknowledgments and dead-lettering
- Push-based (Kafka is pull-based)

```
Exchange types:
  Direct:  Route by exact routing key
  Topic:   Route by pattern matching (user.* matches user.created, user.deleted)
  Fanout:  Broadcast to all bound queues
  Headers: Route by message headers
```

```python
import pika

connection = pika.BlockingConnection(pika.ConnectionParameters('localhost'))
channel = connection.channel()

# Declare exchange and queue
channel.exchange_declare('orders', 'topic')
channel.queue_declare('order-notifications', durable=True)
channel.queue_bind('order-notifications', 'orders', routing_key='order.*')

# Publish
channel.basic_publish(
    exchange='orders',
    routing_key='order.created',
    body=json.dumps({'order_id': 123}),
    properties=pika.BasicProperties(delivery_mode=2)  # persistent
)

# Consume
def callback(ch, method, properties, body):
    process(json.loads(body))
    ch.basic_ack(delivery_tag=method.delivery_tag)

channel.basic_qos(prefetch_count=10)  # process 10 messages at a time
channel.basic_consume('order-notifications', callback)
channel.start_consuming()
```

### Celery (Python Task Queue)
High-level task queue framework for Python applications. Uses Redis or RabbitMQ as broker.

```python
from celery import Celery

app = Celery('tasks', broker='redis://localhost:6379/0')

@app.task(bind=True, max_retries=3)
def send_email(self, user_id, template):
    try:
        user = get_user(user_id)
        email_service.send(user.email, template)
    except Exception as exc:
        raise self.retry(exc=exc, countdown=60)  # retry in 60 seconds

# Call task asynchronously:
send_email.delay(user_id=123, template='welcome')

# Schedule task:
send_email.apply_async(args=[123, 'weekly-digest'], eta=tomorrow_9am)
```

---

## Queue Sizing and Scaling

### Worker Scaling
Scale consumers based on queue depth:

```
Queue depth < 100:   2 workers
Queue depth 100-500: 5 workers
Queue depth > 500:  10 workers
```

Kubernetes HPA can autoscale based on custom metrics from queue depth.

### Message Batching
Process multiple messages in one call to reduce overhead:

```
Instead of: 1000 DB inserts × 1 per message = 1000 roundtrips
Use:        100 batches × 10 messages each = 100 DB bulk inserts
```

---

## Queue Anti-Patterns

### Long-Running Tasks in Queues
Tasks that take 30+ minutes can cause problems with visibility timeouts.

**Solution:** Break into smaller tasks. Heartbeat by extending visibility timeout.

### Storing Large Payloads in Messages
Queue messages should be small (typically <256KB). Don't put images or large JSON blobs in messages.

**Solution:** Store large data in S3/storage, put only the reference (key/URL) in the message.

```json
// Bad:
{"image_data": "base64encodedlargeimagedatahere..."}

// Good:
{"image_s3_key": "uploads/user-123/photo.jpg"}
```

### Missing Dead Letter Queues
Without DLQ, failed messages are either lost or loop forever.

**Always configure a DLQ** with alert on depth > 0.

---

## Key Takeaways

1. **Message queues decouple services** — producers and consumers evolve independently
2. **Visibility timeout + DLQ** form the basis of reliable message processing
3. **FIFO queues** provide ordering but at lower throughput than standard queues
4. **Scale workers based on queue depth** — use autoscaling for elastic capacity
5. **Never put large payloads in messages** — store data in object storage, reference by ID
