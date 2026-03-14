# Project 02 — Real-Time Chat System

> **Design a production-ready real-time chat application** (similar to Slack, Discord, or Microsoft Teams). This project focuses on WebSocket architecture, message persistence, real-time synchronization, presence detection, and scaling stateful connections.

---

## System Overview

A team communication platform supporting: direct messages, group channels, thread replies, file sharing, emoji reactions, real-time typing indicators, online presence, and message search.

---

## System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                          Clients                                 │
│                                                                  │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐     │
│  │ Web App     │  │ Mobile App  │  │ Desktop App          │     │
│  │ (Next.js)   │  │ (React      │  │ (Electron /          │     │
│  │             │  │  Native)    │  │  Tauri)              │     │
│  └──────┬──────┘  └──────┬──────┘  └──────────┬───────────┘     │
│         │                │                     │                  │
│         └────────────────┼─────────────────────┘                  │
│                          │                                        │
│              WebSocket + REST API                                │
└──────────────────────────┼────────────────────────────────────────┘
                           │
┌──────────────────────────▼────────────────────────────────────────┐
│                      Load Balancer (L7)                           │
│              Sticky sessions for WebSocket connections             │
│              (or use Redis pub/sub for cross-server messaging)    │
└──────────────┬────────────────────────────────┬───────────────────┘
               │                                │
    ┌──────────▼──────────┐          ┌──────────▼──────────┐
    │  App Server 1       │          │  App Server 2       │
    │                     │          │                     │
    │  REST API:          │          │  REST API:          │
    │  - Auth endpoints   │◄────────▶│  - Auth endpoints   │
    │  - Channel CRUD     │  Redis   │  - Channel CRUD     │
    │  - Message history  │  Pub/Sub │  - Message history  │
    │                     │          │                     │
    │  WebSocket Server:  │          │  WebSocket Server:  │
    │  - Message delivery │          │  - Message delivery │
    │  - Typing indicators│          │  - Typing indicators│
    │  - Presence         │          │  - Presence         │
    └──────────┬──────────┘          └──────────┬──────────┘
               │                                │
               └────────────┬───────────────────┘
                            │
         ┌──────────────────┼──────────────────────┐
         │                  │                      │
         ▼                  ▼                      ▼
┌────────────────┐  ┌──────────────┐    ┌──────────────────┐
│  PostgreSQL    │  │  Redis       │    │  S3 / R2         │
│                │  │              │    │                  │
│  - Users       │  │  - Pub/Sub   │    │  - File uploads  │
│  - Channels    │  │    (cross-   │    │  - Images        │
│  - Messages    │  │    server)   │    │  - Documents     │
│  - Memberships │  │  - Presence  │    │                  │
│  - Reactions   │  │    tracking  │    └──────────────────┘
│                │  │  - Typing    │
│                │  │    state     │
│                │  │  - Unread    │
│                │  │    counts    │
│                │  │  - Session   │
│                │  │    store     │
└────────────────┘  └──────────────┘
```

---

## Component Diagram (Detailed)

### WebSocket Connection Lifecycle
```
Client                         Server                    Redis
  │                              │                         │
  │  1. HTTP Upgrade request     │                         │
  │  (with auth token)           │                         │
  │─────────────────────────────▶│                         │
  │                              │  2. Verify JWT          │
  │                              │  3. Check membership    │
  │                              │                         │
  │  4. 101 Switching Protocols  │                         │
  │◀─────────────────────────────│                         │
  │                              │                         │
  │  5. WebSocket established    │  6. Register connection │
  │                              │─────────────────────────▶│
  │                              │                         │
  │  7. Subscribe to channels    │  8. SUBSCRIBE to        │
  │─────────────────────────────▶│     channel topics      │
  │                              │─────────────────────────▶│
  │                              │                         │
  │  Bidirectional messaging     │                         │
  │◀════════════════════════════▶│                         │
  │                              │                         │
  │  9. Disconnect / timeout     │  10. Unregister        │
  │─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─▶│─────────────────────────▶│
  │                              │  11. Update presence    │
```

### Message Delivery Flow
```
Sender                    Server                    Redis               Recipients
  │                         │                         │                      │
  │  1. Send message        │                         │                      │
  │  {channel_id, content}  │                         │                      │
  │────────────────────────▶│                         │                      │
  │                         │  2. Validate & persist   │                      │
  │                         │     to PostgreSQL        │                      │
  │                         │                         │                      │
  │                         │  3. PUBLISH to           │                      │
  │                         │     channel:{id}         │                      │
  │                         │────────────────────────▶│                      │
  │                         │                         │  4. Fan out to all   │
  │                         │                         │     subscribed       │
  │                         │                         │     servers          │
  │                         │                         │─────────────────────▶│
  │  5. Acknowledgment      │                         │     5. Deliver       │
  │◀────────────────────────│                         │     to clients       │
  │                         │                         │                      │
  │                         │  6. Update unread count  │                      │
  │                         │────────────────────────▶│                      │
  │                         │                         │                      │
  │                         │  7. Queue push notif    │                      │
  │                         │     for offline users   │                      │
```

### Presence System
```
Client                     Server                    Redis
  │                          │                         │
  │  Heartbeat (every 30s)   │                         │
  │─────────────────────────▶│                         │
  │                          │  SET user:{id}:presence │
  │                          │  EXPIRE 60 seconds      │
  │                          │────────────────────────▶│
  │                          │                         │
  │                          │  If key expires:         │
  │                          │  User is offline         │
  │                          │                         │
  │                          │  On manual disconnect:   │
  │                          │  DEL user:{id}:presence  │
  │                          │  PUBLISH presence_change │
  │                          │────────────────────────▶│
  │                          │                         │
  │                          │  Fan out to all channel  │
  │                          │  members who care        │

Presence states:
  🟢 Online:   Key exists and recent heartbeat
  🟡 Away:     Key exists but no activity for 5 minutes  
  🔴 DND:      Key exists with DND flag
  ⚫ Offline:  Key expired or deleted
```

---

## Data Flow

### Message Search Architecture
```
                  PostgreSQL                    Elasticsearch
                  (source of truth)             (search index)
                       │                              │
  New message ────────▶│                              │
                       │  CDC / Background job ──────▶│
                       │                              │
  Search query ────────────────────────────────────▶│
                                                      │  Full-text search
                                                      │  with highlighting
                                                      │  and relevance
                       │◀─────── Message IDs ─────────│
                       │
  Fetch full messages  │
  by IDs               │
```

### Unread Count System
```
Redis Sorted Sets for efficient unread tracking:

Key: unread:{user_id}:{channel_id}
Value: Sorted set of message timestamps

When message arrives in channel:
  ZADD unread:{user_id}:{channel_id} {timestamp} {message_id}
  (for each member of channel)

When user reads channel:
  DEL unread:{user_id}:{channel_id}
  (clear all unreads for this channel)

Get unread count:
  ZCARD unread:{user_id}:{channel_id}

Get total unreads across all channels:
  Loop through user's channels, sum ZCARDs
  (cached with short TTL for efficiency)
```

---

## Tech Stack

| Layer | Technology | Why |
|-------|-----------|-----|
| **Frontend (Web)** | Next.js + React | SSR for initial load, client-side for real-time |
| **WebSocket Client** | socket.io-client or native WebSocket | Reliable connection management, auto-reconnect |
| **Frontend (Mobile)** | React Native + Expo | Share types and business logic with web |
| **WebSocket Server** | socket.io or ws (Node.js) | Scalable WebSocket handling |
| **REST API** | Express / Hono | Standard HTTP endpoints for CRUD |
| **Database** | PostgreSQL | Messages, channels, users — relational data |
| **Pub/Sub** | Redis Pub/Sub | Cross-server message fanout |
| **Cache** | Redis | Presence, typing, unread counts, sessions |
| **Search** | Elasticsearch or Meilisearch | Full-text message search |
| **Storage** | Cloudflare R2 | File uploads, images |
| **Push Notifications** | FCM + APNs (via Expo) | Notify offline users |
| **Hosting** | Fly.io or Railway | WebSockets need persistent servers (not serverless) |

---

## Database Schema (Core)

```sql
-- Channels
channels:
  id            UUID PRIMARY KEY
  workspace_id  UUID REFERENCES workspaces
  name          VARCHAR(255)
  type          ENUM('public', 'private', 'direct')
  topic         TEXT
  created_by    UUID REFERENCES users
  created_at    TIMESTAMP

-- Channel memberships
channel_members:
  channel_id    UUID REFERENCES channels
  user_id       UUID REFERENCES users
  role          ENUM('owner', 'admin', 'member')
  last_read_at  TIMESTAMP
  muted         BOOLEAN DEFAULT false
  joined_at     TIMESTAMP
  PRIMARY KEY (channel_id, user_id)

-- Messages
messages:
  id            UUID PRIMARY KEY
  channel_id    UUID REFERENCES channels (indexed)
  author_id     UUID REFERENCES users
  content       TEXT
  type          ENUM('text', 'file', 'system')
  thread_id     UUID REFERENCES messages (NULL for non-thread)
  edited_at     TIMESTAMP
  deleted_at    TIMESTAMP (soft delete)
  created_at    TIMESTAMP

-- Reactions
reactions:
  message_id    UUID REFERENCES messages
  user_id       UUID REFERENCES users
  emoji         VARCHAR(50)
  created_at    TIMESTAMP
  PRIMARY KEY (message_id, user_id, emoji)

-- File attachments
attachments:
  id            UUID PRIMARY KEY
  message_id    UUID REFERENCES messages
  filename      VARCHAR(255)
  file_url      VARCHAR(500)
  file_size     INTEGER
  mime_type     VARCHAR(100)
  created_at    TIMESTAMP

-- Key indexes:
  messages(channel_id, created_at DESC)  -- Message history pagination
  messages(thread_id, created_at)        -- Thread replies
  messages(channel_id, author_id)        -- User's messages in channel
```

---

## Scaling Strategy

### Phase 1: Single Server (0 - 5K concurrent connections)
- One Node.js server handles REST + WebSocket
- PostgreSQL for persistence
- Redis for pub/sub (even with one server, for future scaling)
- Cost: ~$50/month

### Phase 2: Multi-Server (5K - 50K concurrent connections)
- Multiple Node.js instances behind load balancer
- Redis pub/sub for cross-server message delivery
- Read replicas for PostgreSQL
- Introduce connection tracking
- Cost: ~$500/month

### Phase 3: Scale-Out (50K - 500K concurrent connections)
- Dedicated WebSocket servers separated from REST API
- Redis Cluster for pub/sub throughput
- Message archival: Move old messages to cold storage
- Introduce Elasticsearch for search (no longer feasible to search PostgreSQL directly)
- Consider Apache Kafka for message ingestion (decouple message persistence from delivery)
- Cost: ~$5,000-15,000/month

### Phase 4: Massive Scale (500K+ concurrent connections)
- Regional deployment (US, EU, Asia)
- Custom WebSocket protocol (binary, not JSON)
- Message partitioning by channel across DB shards
- Dedicated presence service
- Cost: Engineering team-dependent

---

## Failure Scenarios

| Scenario | Impact | Mitigation |
|----------|--------|-----------|
| **WebSocket server crashes** | Connected users disconnected | Client auto-reconnect with exponential backoff. Server loads missed messages from DB on reconnect. |
| **Redis Pub/Sub down** | Cross-server messaging fails | Fallback: polling PostgreSQL for new messages (higher latency, lower throughput) |
| **Message write fails** | Message not persisted | Client retry with deduplication (idempotency key). Show "failed to send" in UI. |
| **High latency spike** | Slow message delivery | Circuit breaker on non-critical features (typing indicators, presence). Prioritize message delivery. |
| **Full database** | Cannot persist messages | Archival job for messages > 90 days. Alerting on DB storage usage. |

---

## Monitoring Strategy

### Real-Time Metrics
- Active WebSocket connections (per server)
- Messages per second (sent/delivered)
- Message delivery latency (P50, P95, P99)
- Redis pub/sub lag
- Undelivered message queue depth

### Alerts
| Metric | Threshold | Severity |
|--------|-----------|----------|
| WebSocket connections drop > 20% in 5 min | Immediate | Critical |
| Message delivery latency P95 > 500ms | 5 minutes | Warning |
| Message delivery latency P99 > 2s | 2 minutes | Critical |
| Redis memory > 80% | Immediate | Warning |
| DB replication lag > 5s | 5 minutes | Critical |
| Failed message deliveries > 1% | 5 minutes | Warning |

---

## Security Considerations

1. **Authentication on WebSocket:** Verify JWT on connection upgrade. Reject unauthenticated connections.
2. **Channel authorization:** Verify user is a member of the channel before delivering messages.
3. **Message sanitization:** Strip HTML, prevent XSS. Use a content security policy.
4. **Rate limiting:** Max messages per user per minute (prevent spam/abuse).
5. **File upload validation:** Check MIME types, enforce size limits, scan for malware.
6. **E2E encryption option:** For direct messages, consider client-side encryption (Signal Protocol).
7. **Message retention:** Comply with data retention policies. Support deletion requests.
8. **Audit logging:** Log admin actions (channel deletion, user kicks) for compliance.
