# Design WhatsApp (Messaging System)

## Problem Statement

Design a real-time messaging system supporting 1:1 chat, group chat, and media sharing. Messages must be reliably delivered even when recipients are offline.

---

## Step 1: Requirements

### Functional Requirements
- Send and receive 1:1 messages
- Group chat (up to 256 members)
- Media sharing (images, videos, voice messages)
- Message delivery receipts (sent ✓, delivered ✓✓, read ✓✓ blue)
- Online presence (last seen, typing indicator)
- Message history and sync across devices

### Non-Functional Requirements
- 99.99% availability — messaging must never go down
- Messages must be delivered exactly once (no loss, no duplicates)
- Low latency: < 500ms for message delivery
- E2E encryption (end-to-end)

### Scale Estimates
```
Users: 2B monthly, 500M DAU
Messages: 100B/day = ~1.16M messages/sec
Average message: 100 bytes (text) to 1 MB (media)
Storage: 100B × 100 bytes = 10 TB/day (text only)
Connections: 500M concurrent WebSocket connections at peak
```

---

## Step 2: Core Architecture

```
Client A                              Client B
  │                                       │
  │ WebSocket                   WebSocket │
  ▼                                       ▼
Chat Server                         Chat Server
(A's session server)                (B's session server)
  │                                       │
  └────────────── Message Queue ──────────┘
                  (Kafka / internal)
                       │
                  ┌────┴────┐
                  │         │
              Message DB   Presence
             (Cassandra)  Service
```

---

## Step 3: Connection Management

WhatsApp uses **persistent WebSocket connections** (or XMPP over TCP) for real-time messaging.

### Connection Flow
```
App opens → TCP connection → WebSocket handshake → Login/auth
→ Connection stored: user_id → server_id mapping

user:alice → chat-server-42
user:bob   → chat-server-17
```

**Connection service** (Redis) maps user_id to their connected chat server:
```
HSET user_connections alice "chat-server-42"
HSET user_connections bob "chat-server-17"
```

### Scale: 500M Concurrent WebSocket Connections
- Modern servers can handle 100K-1M WebSocket connections each
- Need ~500K servers (but realistically, many users are in background/idle)
- WhatsApp uses Erlang (Elixir/BEAM) — known for handling millions of concurrent connections

---

## Step 4: Message Flow

### 1:1 Message Delivery

```
Alice sends message to Bob:
1. Alice → chat-server-42: {from: alice, to: bob, content: "Hello!"}
2. chat-server-42:
   a. Assigns message_id (snowflake) + timestamp
   b. Stores message in DB (Cassandra)
   c. Looks up: "Is bob online?" → connection service
   d. If Bob online: route to chat-server-17 (Bob's server) → push via WebSocket
   e. If Bob offline: store in "pending messages" queue
3. chat-server-17 → Bob: {"from": alice, "content": "Hello!", "id": "msg-123"}
4. Bob receives → Bob → server: {ack: "msg-123"} (delivered receipt)
5. Server → Alice: delivered receipt (✓✓)
6. Bob reads message → Bob → server: {read: "msg-123"}
7. Server → Alice: read receipt (✓✓ blue)
```

### Offline Message Delivery
```
Bob is offline when Alice sends message:

Message stored in DB with status="pending"

Bob reconnects:
1. Bob → server: login + last_message_id=100
2. Server → Bob: all messages with id > 100 (missed messages)
3. Bob: processes and acknowledges each
```

---

## Step 5: Data Model

```sql
-- Messages (Cassandra — optimized for time-range queries per conversation)
-- Partition key: conversation_id, Clustering key: message_id (time-sortable)
CREATE TABLE messages (
    conversation_id  UUID,
    message_id       BIGINT,        -- Snowflake ID (time-sortable)
    sender_id        BIGINT,
    content          TEXT,
    media_url        TEXT,
    message_type     VARCHAR(20),   -- text, image, video, voice
    status           VARCHAR(20),   -- sent, delivered, read
    created_at       TIMESTAMP,
    deleted_at       TIMESTAMP,     -- soft delete
    PRIMARY KEY ((conversation_id), message_id)
) WITH CLUSTERING ORDER BY (message_id DESC);

-- Query recent messages in a conversation:
SELECT * FROM messages
WHERE conversation_id = ?
ORDER BY message_id DESC
LIMIT 50;
```

### Why Cassandra?
- **Write-optimized**: 1.16M messages/sec — Cassandra handles this easily
- **Time-range queries**: Clustering by message_id supports "load last 50 messages"
- **Replication**: Built-in replication for durability
- **No cross-shard joins**: Each query is per-conversation (natural partition key)

---

## Step 6: Group Chat

Group chat is harder because one message goes to N members.

```
Alice sends to group "Team Chat" (50 members):
1. Store message once with group_id
2. Find all group members: member_ids = [bob, carol, dave, ...]
3. For each member:
   - If online: push via WebSocket
   - If offline: mark as undelivered in delivery_status table
4. As members come online: deliver undelivered messages

-- Group delivery tracking:
CREATE TABLE message_delivery (
    message_id    BIGINT,
    recipient_id  BIGINT,
    status        VARCHAR(20),  -- pending, delivered, read
    delivered_at  TIMESTAMP,
    PRIMARY KEY (message_id, recipient_id)
);
```

**Fan-out issue for large groups:**
WhatsApp limits group size to 256 to bound fan-out. For each message, at most 256 delivery status records are created.

---

## Step 7: Presence (Online Status)

```
User connects → Publish "online" event to presence service
User disconnects → Publish "offline" event (or TTL expires)

Last seen: stored when user disconnects

Redis HSET:
  user_presence:alice → {status: "online", last_seen: null}
  user_presence:bob   → {status: "offline", last_seen: "2024-01-15T10:30:00Z"}
```

**Typing indicators:**
```
Alice starts typing → server broadcasts to Bob: {from: alice, typing: true}
Alice stops (or sends message) → {from: alice, typing: false}

Not stored in DB — ephemeral, real-time only
```

---

## Step 8: End-to-End Encryption

WhatsApp uses the **Signal Protocol** for E2E encryption.

```
Key exchange (first message):
1. Alice generates: identity key pair, signed prekey, one-time prekeys
2. Alice publishes public keys to key server
3. Bob wants to message Alice:
   a. Bob fetches Alice's public keys from server
   b. Bob performs X3DH (Extended Triple Diffie-Hellman) key agreement
   c. Both derive same shared secret (without server ever seeing it)
4. All subsequent messages encrypted with ratcheting keys (Forward Secrecy)

Server only sees: encrypted blobs and routing metadata
Server cannot read message content
```

---

## Step 9: Media Sharing

```
Alice sends a photo:
1. Alice → S3: Upload encrypted photo → get URL
2. Alice → server: {type: "image", encrypted_url: S3_URL, key: encrypted_symmetric_key}
3. Server → Bob: message with encrypted URL + key
4. Bob → S3: Download encrypted photo using URL
5. Bob: Decrypt with key extracted from message
```

Media is stored in S3 with a CDN for fast delivery.

---

## Summary

| Aspect | Decision |
|--------|---------|
| Protocol | WebSocket (persistent connection) |
| Connection tracking | Redis (user → server mapping) |
| Message storage | Cassandra (partitioned by conversation_id) |
| Message routing | Server-to-server routing via connection service |
| Offline messages | Cassandra with delivery status |
| Group chat | Fan-out on write (max 256 members) |
| Media | S3 + CDN, client-side encrypted |
| Encryption | Signal Protocol (E2E, forward secrecy) |
| Scale | 1.16M messages/sec, 500M concurrent connections |
