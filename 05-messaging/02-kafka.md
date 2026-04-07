# Apache Kafka

## What Is Kafka?

Apache Kafka is a distributed **event streaming platform** designed for high-throughput, fault-tolerant, durable messaging. It was originally built at LinkedIn and open-sourced in 2011.

**Core capabilities:**
- **Publish-subscribe messaging**: Producers write events; consumers read them
- **Event storage**: Events are persisted on disk for a configurable retention period
- **Stream processing**: Process event streams in real time

---

## Why Kafka?

Traditional message queues (RabbitMQ, SQS) delete messages after consumption. Kafka keeps them.

| | Traditional Queue | Kafka |
|--|------------------|-------|
| Message durability | Deleted after consumed | Retained (days/weeks) |
| Multiple consumers | One queue = one consumer group | Multiple independent consumers |
| Throughput | Thousands/sec | Millions/sec |
| Ordering | Per-queue | Per-partition |
| Replay | Not possible | Yes — consumers can rewind |
| Pull vs Push | Push | Pull |

---

## Kafka Architecture

```
Producers          Kafka Cluster              Consumers
                 ┌─────────────────────────┐
[App A] ────────►│  Topic: "user-events"   │──────── [Analytics Service]
[App B] ────────►│  Partition 0: [a,b,c,d] │──────── [Recommendation Service]
[App C] ────────►│  Partition 1: [e,f,g]   │──────── [Notification Service]
                 │  Partition 2: [h,i,j,k] │
                 │  (replicated 3x)        │
                 └─────────────────────────┘
```

### Core Concepts

**Topic**: A named category of events. Like a table in a database or a folder.

**Partition**: Each topic is split into partitions. Events within a partition are ordered. Partitions enable parallelism.

**Offset**: The position of an event within a partition (sequential integer, starts at 0).

**Producer**: Writes events to topics.

**Consumer**: Reads events from topics.

**Consumer Group**: A set of consumers that collectively read a topic. Each partition is assigned to exactly one consumer in the group.

**Broker**: A Kafka server. Holds partitions. Typical cluster: 3-10 brokers.

**ZooKeeper / KRaft**: Manages cluster metadata and leader election (KRaft replaced ZooKeeper in modern Kafka).

---

## Topics and Partitions

```
Topic: "orders" (3 partitions, replication factor 3)

Partition 0: [offset 0: order1, offset 1: order5, offset 2: order9, ...]
Partition 1: [offset 0: order2, offset 1: order6, ...]
Partition 2: [offset 0: order3, offset 1: order7, ...]

Each partition is replicated across 3 brokers:
  Partition 0: Leader on Broker 1, replicas on Broker 2, 3
  Partition 1: Leader on Broker 2, replicas on Broker 1, 3
  Partition 2: Leader on Broker 3, replicas on Broker 1, 2
```

**Number of partitions = maximum parallelism for that topic.**
If you have 10 partitions, max 10 consumers can process in parallel.

### Partition Key
Determines which partition an event goes to:
```
partition = hash(key) % num_partitions

PARTITIONKEY = user_id:
  user 123's orders → Partition 0 (always the same)
  user 456's orders → Partition 1 (always the same)
```

**No key**: Round-robin across partitions (better distribution, no ordering guarantee between events)
**With key**: Same key always goes to same partition (ordered processing per key)

---

## Consumer Groups

Consumer groups allow multiple independent services to read the same events.

```
Topic "orders" (3 partitions):
  P0: [o1, o2, o3]
  P1: [o4, o5, o6]
  P2: [o7, o8, o9]

Consumer Group A (Analytics):
  Consumer A1 reads P0
  Consumer A2 reads P1
  Consumer A3 reads P2

Consumer Group B (Notifications):
  Consumer B1 reads P0 + P1
  Consumer B2 reads P2
```

Each consumer group independently tracks its own offset per partition. Adding a new consumer group doesn't affect existing ones — they all read the same data independently.

---

## Kafka Guarantees

### Message Ordering
Kafka guarantees ordering **within a partition only**.

```
Same key → same partition → ordered processing
Different partitions → no ordering guarantee between them
```

For strict global ordering, use 1 partition (loses parallelism).

### Delivery Semantics

**At-most-once**: Messages may be lost. Producer doesn't retry. Consumer commits offset before processing.
- Low overhead, some message loss acceptable (metrics, logs)

**At-least-once** (default): Messages may be duplicated. Producer retries on failure. Consumer processes before committing offset.
- Idempotent consumers required
- Most common choice

**Exactly-once**: No loss, no duplicates. Requires transactions on producer AND consumer.
- Most complex, slight performance overhead
- Required for financial systems

```python
# Producer: exactly-once semantics
producer = KafkaProducer(
    bootstrap_servers=['localhost:9092'],
    enable_idempotence=True,       # deduplicate retries
    acks='all',                    # all in-sync replicas confirm
    transactional_id='my-producer' # for transactions
)
```

---

## Retention Policies

Kafka retains events on disk. You can configure:

**Time-based:**
```
log.retention.hours=168    # Keep events for 7 days
```

**Size-based:**
```
log.retention.bytes=1073741824   # Keep up to 1GB per partition
```

**Log compaction:** Keep only the latest event per key. Useful for "current state" topics.
```
cleanup.policy=compact
# E.g., topic "user-profile": keeps only latest profile per user_id
```

---

## Kafka Performance

Kafka achieves extreme throughput through several design decisions:

1. **Sequential disk writes**: Events are appended to a log file (sequential I/O is ~100x faster than random I/O)
2. **Zero-copy**: Data transferred from disk to network without copying to user space (sendfile syscall)
3. **Batching**: Producer and consumer batch multiple messages
4. **Compression**: Producer compresses batches (gzip, snappy, lz4, zstd)
5. **Page cache**: OS page cache used effectively because of sequential access patterns

**Typical throughput:** Millions of events per second on a single broker.

---

## Producer Configuration

```python
from kafka import KafkaProducer
import json

producer = KafkaProducer(
    bootstrap_servers=['broker1:9092', 'broker2:9092'],
    key_serializer=str.encode,
    value_serializer=lambda v: json.dumps(v).encode('utf-8'),
    acks='all',              # wait for all in-sync replicas
    retries=3,               # retry on failure
    linger_ms=10,            # wait 10ms to batch messages
    batch_size=16384,        # 16KB batch size
    compression_type='lz4'  # compress batches
)

# Send async:
producer.send('orders', key='user-123', value={'order_id': 456, 'amount': 99.99})

# Send with callback:
def on_send_success(record_metadata):
    print(f"Sent to {record_metadata.topic}:{record_metadata.partition}@{record_metadata.offset}")

producer.send('orders', value={'order_id': 456}).add_callback(on_send_success)
```

---

## Consumer Configuration

```python
from kafka import KafkaConsumer
import json

consumer = KafkaConsumer(
    'orders',
    bootstrap_servers=['broker1:9092'],
    group_id='notification-service',          # consumer group
    auto_offset_reset='earliest',             # start from beginning if no offset
    enable_auto_commit=False,                 # manual commit for at-least-once
    value_deserializer=lambda x: json.loads(x.decode('utf-8'))
)

for message in consumer:
    # Process message
    process_order(message.value)

    # Manually commit offset after successful processing
    consumer.commit()
```

---

## Kafka Use Cases

### Event Streaming / Real-Time Processing
```
Clickstream events → Kafka → Flink/Spark Streaming → Real-time dashboards
```

### Log Aggregation
```
100 App Servers → Kafka → Elasticsearch / S3 → Kibana / Analytics
```

### CDC (Change Data Capture)
```
Database changes → Kafka (via Debezium) → Downstream services
```
Debezium reads the database's replication log and publishes every change as a Kafka event.

### Event Sourcing
```
User actions → Kafka (immutable log) → State rebuilt from events
```

### Microservice Communication (Async)
```
Order Service → "order-created" Kafka topic → {Inventory, Payment, Notification} services
```

---

## Kafka vs Other Systems

| Feature | Kafka | RabbitMQ | AWS SQS |
|---------|-------|----------|---------|
| Throughput | Very high (millions/s) | High (100K+/s) | High |
| Durability | Persistent (disk) | Optional | Always |
| Message replay | ✅ Yes | ❌ No | ❌ No |
| Multiple consumers | ✅ Independent | ❌ Competing | ❌ Competing |
| Ordering | Per-partition | Per-queue | FIFO queue only |
| Complexity | High | Medium | Low |
| Managed cloud | Confluent Cloud, MSK | Amazon MQ | SQS (native) |

---

## Key Takeaways

1. **Partitions enable parallelism** — more partitions = more consumers = more throughput
2. **Consumer groups** allow independent services to consume the same topic without coordination
3. **Kafka retains events** — consumers can replay history; great for event sourcing and CDC
4. **Partition key determines ordering** — use the same key for events that must be ordered
5. **Exactly-once delivery** is achievable but complex; at-least-once with idempotent consumers is the practical default
