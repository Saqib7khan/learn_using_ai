# 05 — System Design: The Core Skill of 2026

> **Prerequisite:** Chapters 01–04 (company workflow, networking, config, git)
> **What you'll learn:** How to think about, design, and reason about software systems at every scale — from a single-server app to a globally distributed platform.

---

## Why This Is the Most Important Chapter

In the AI era, **system design is the primary skill that separates a junior developer from a senior engineer**. AI can write any individual function, route, or component. What AI cannot do is:

- Decide whether you need a message queue or a direct API call
- Choose between PostgreSQL and DynamoDB for your workload
- Determine if your system needs eventual consistency or strong consistency
- Architect a system that handles 10x traffic spikes during Black Friday

**You are the architect. AI is the builder.** This chapter teaches you how to think like an architect.

---

## 1 — Concept Explanation

### 1.1 Client-Server Architecture: The Foundation

Every web application you've ever used follows a fundamental pattern:

```
[Browser/Mobile App]  →  HTTP Request  →  [Server/API]  →  Query  →  [Database]
       Client                                Server                    Storage
```

The client sends a request. The server processes it. The database stores or retrieves data. The response flows back. **Every system design conversation starts here** and then asks: "What happens when this breaks? What happens when 1 million people do this simultaneously?"

### 1.2 Monolith vs Microservices vs Modular Monolith

**The Monolith**
One codebase, one deployment, one database. Everything lives together.

```
┌─────────────────────────────────┐
│           MONOLITH              │
│  ┌─────┐ ┌──────┐ ┌────────┐  │
│  │Users│ │Orders│ │Payments│   │
│  └─────┘ └──────┘ └────────┘  │
│         Single Database         │
└─────────────────────────────────┘
```

- **Pros:** Simple to develop, deploy, debug. One codebase to search. Transactions are easy.
- **Cons:** As it grows, deployments get scary. One bad change can take down everything. Teams step on each other.
- **When to use:** Startups, small teams, MVPs, products with <10 engineers.

**Microservices**
Each business capability is a separate service with its own database, deployed independently.

```
┌──────────┐    ┌──────────┐    ┌──────────┐
│User Svc  │    │Order Svc │    │Payment   │
│  + DB    │◄──►│  + DB    │◄──►│Svc + DB  │
└──────────┘    └──────────┘    └──────────┘
      ▲               ▲              ▲
      └───────── API Gateway ────────┘
```

- **Pros:** Independent deployment, scaling, and technology choices per service. Team autonomy.
- **Cons:** Distributed system complexity. Network calls instead of function calls. Debugging is 10x harder. Data consistency is painful.
- **When to use:** Large organizations (100+ engineers), when teams need autonomy, when different components have vastly different scaling needs.

**The Modular Monolith (The 2026 Sweet Spot)**
One codebase, but strict module boundaries. Each module owns its data. Can be extracted into microservices later.

```
┌─────────────────────────────────┐
│        MODULAR MONOLITH         │
│  ┌─────────┐  ┌─────────────┐  │
│  │ Users   │  │   Orders    │  │
│  │ Module  │  │   Module    │  │
│  │ (own    │  │   (own      │  │
│  │ tables) │  │   tables)   │  │
│  └────┬────┘  └──────┬──────┘  │
│       │    Public API │         │
│       └──────┬───────┘         │
│         Shared DB Server        │
└─────────────────────────────────┘
```

- **Pros:** Simplicity of monolith + modularity for future extraction. Best for most companies.
- **Netflix, Shopify, and many others** started as monoliths or modular monoliths before extracting services.

**The Rule:** Start with a monolith. Extract services only when you have a specific, measurable reason (different scaling needs, team boundary conflicts, deployment bottleneck).

### 1.3 Stateless vs Stateful Services

**Stateless Services:**
Any instance can handle any request. The server doesn't remember anything between requests. All context comes from the request itself (headers, tokens, body).

```
Request A → Server Instance 1 ✓
Request B → Server Instance 3 ✓  (any instance works)
Request C → Server Instance 1 ✓
```

- Most API servers are stateless.
- Scale horizontally by adding more instances.
- Load balancer can route to any instance.

**Stateful Services:**
Instance holds data in memory that matters. If you talk to a different instance, it doesn't have your context.

```
WebSocket Connection → MUST stay on Server Instance 2
     (because that instance holds the connection state)
```

- WebSocket servers, game servers, in-memory caches.
- Need sticky sessions or external shared state (Redis).
- Harder to scale — requires coordination.

**The Design Principle:** Make as much of your system stateless as possible. Push state to purpose-built stores (databases, Redis, message queues).

### 1.4 Horizontal vs Vertical Scaling

**Vertical Scaling (Scale Up):** Make your server bigger. More CPU, more RAM.
- Simple—no code changes. But there's a ceiling. One server can only get so big.

**Horizontal Scaling (Scale Out):** Add more servers.
- Requires stateless design or shared state management.
- Theoretically unlimited. This is how cloud-native systems work.

```
Vertical:
┌──────────────────┐
│   MEGA SERVER    │  ← Bigger and bigger
│   128 CPU        │
│   512 GB RAM     │
└──────────────────┘

Horizontal:
┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐
│Server 1│ │Server 2│ │Server 3│ │Server 4│  ← More and more
└────────┘ └────────┘ └────────┘ └────────┘
         ▲
    Load Balancer
```

**In practice:** You do both. Vertically scale until it's cost-ineffective, then design for horizontal scaling.

### 1.5 CAP Theorem

In a distributed system, you can only guarantee two of three:
- **Consistency:** Every read returns the most recent write.
- **Availability:** Every request gets a response (no errors).
- **Partition Tolerance:** System continues working even when network between nodes fails.

Since network partitions **will happen** in distributed systems, the real choice is:
- **CP (Consistency + Partition Tolerance):** System may reject requests during a partition to stay consistent. Example: Banking systems, inventory counts.
- **AP (Availability + Partition Tolerance):** System stays available but may return stale data. Example: Social media feeds, product reviews.

**Why you need to know this:** When AI suggests using a distributed database, you must understand the consistency trade-offs. "Should likes on a post be strongly consistent?" No—eventual consistency is fine. "Should account balances be strongly consistent?" Absolutely yes.

### 1.6 ACID vs BASE

**ACID (Traditional SQL databases):**
- **Atomicity:** Transaction either fully completes or fully rolls back.
- **Consistency:** Database moves from one valid state to another.
- **Isolation:** Concurrent transactions don't interfere.
- **Durability:** Once committed, data survives crashes.

**BASE (Many NoSQL databases):**
- **Basically Available:** System guarantees availability.
- **Soft state:** State may change over time without input (due to eventual consistency).
- **Eventually consistent:** Given enough time, all nodes converge to the same state.

**The real-world impact:** If you transfer $100 between bank accounts, you need ACID—both the debit and credit must happen atomically. If you're updating a user's follower count, BASE is fine—it doesn't matter if it shows 999 for a few seconds instead of 1000.

---

## 2 — Why This Matters in Real Companies

### Startup Phase (1-10 engineers)
- **You need:** A monolith. PostgreSQL. One server. Simple deployment.
- **System design mistake:** Over-engineering with microservices. You'll spend all your time on infrastructure instead of building features.
- **Example:** Shopify ran on a Rails monolith well past $1B revenue.

### Growth Phase (10-50 engineers)
- **You need:** Modular monolith, read replicas, caching layer (Redis), background job queue, CDN.
- **System design mistake:** Not adding caching. Not separating read-heavy and write-heavy workloads.
- **Example:** Instagram was serving 30 million users with just 3 engineers using PostgreSQL + Redis + memcached.

### Scale Phase (50-500 engineers)
- **You need:** Service extraction for bottleneck components (often: auth, payments, notifications, search). Event-driven architecture. Proper observability.
- **System design mistake:** Extracting too many services too quickly. "Distributed monolith" — microservices that are all tightly coupled and must deploy together.
- **Example:** Uber's microservice explosion led to massive operational complexity—they later consolidated many services.

### Enterprise Phase (500+ engineers)
- **You need:** Platform teams, service mesh, standardized observability, internal developer platforms.
- **System design mistake:** Not having shared tooling. Each team reinvents deployment, monitoring, and logging.
- **Example:** Netflix's entire engineering culture is built around platform tools that enable autonomous teams.

---

## 3 — Architecture Mental Models

### Mental Model 1: "Follow the Request"

For any system, trace a single user request from browser to database and back:

```
User clicks "Buy Now"
  → Browser sends POST /api/orders
  → DNS resolves api.myapp.com → 203.0.113.50
  → TLS handshake → encrypted connection
  → Load balancer receives request
  → Routes to Server Instance 3
  → Server validates JWT token (is user authenticated?)
  → Server checks authorization (can this user buy?)
  → Server validates request body (is the order valid?)
  → Server begins database transaction
      → INSERT into orders table
      → UPDATE inventory (decrement stock)
      → INSERT into order_items table
  → Transaction commits
  → Server publishes "order.created" event to message queue
  → Background worker picks up event:
      → Sends confirmation email
      → Notifies warehouse system
      → Updates analytics
  → Server returns 201 Created with order details
  → Browser updates UI
```

If you can trace this flow for any feature, you understand the system.

### Mental Model 2: "What Fails?"

For every component, ask these five questions:

1. **What happens if this component is down for 5 minutes?**
2. **What happens if it's 10x slower than normal?**
3. **What happens if it returns wrong data?**
4. **What happens if traffic is 100x normal?**
5. **What happens if the data store is full?**

This is how senior engineers think. Not "will it work?" but "how will it fail?"

### Mental Model 3: "Data Flow Diagram"

For every system, draw where data lives and how it moves:

```
Browser ──→ CDN (static assets)
       ──→ API Server ──→ PostgreSQL (source of truth)
                      ──→ Redis (cache, sessions)
                      ──→ S3 (file storage)
                      ──→ Kafka (event bus)
                              ──→ Elasticsearch (search index)
                              ──→ Analytics DB (reporting)
                              ──→ Notification Worker (email/push)
```

---

## 4 — Databases: Choosing the Right One

### Relational (SQL) — PostgreSQL, MySQL

**Use when:** Data is structured, relationships matter, you need transactions, you need joins.

**Examples:** User accounts, orders, products, financial records, most business data.

**PostgreSQL** is the default choice for 2026. It handles:
- Relational data (obviously)
- JSON data (JSONB columns — flexible schema within a relational DB)
- Vector embeddings (pgvector — for AI/RAG)
- Full-text search (for simple search needs)
- Geospatial data (PostGIS)

**Why PostgreSQL wins:** One database that does 80% of what you need. Reduce operational complexity.

### Document (NoSQL) — MongoDB, Firestore

**Use when:** Schema is highly variable, data is naturally nested, rapid prototyping.

**Examples:** Content management, user profiles with variable fields, IoT sensor data.

**Warning:** Many teams choose MongoDB because "it's easy" and regret it when they need joins and transactions. Start with PostgreSQL unless you have a specific reason not to.

### Key-Value — Redis, DynamoDB

**Redis use cases:**
- Caching (most common): Store frequently accessed data in memory
- Sessions: User session storage
- Rate limiting: Track request counts per user
- Job queues: BullMQ uses Redis as the backing store
- Pub/Sub: Simple real-time message broadcasting
- Leaderboards: Sorted sets for ranking

**DynamoDB use cases:**
- Need single-digit millisecond reads at any scale
- Simple access patterns (key-value or key-range)
- Serverless architectures (AWS Lambda + DynamoDB)

### Wide-Column — Cassandra, ScyllaDB

**Use when:** Massive write throughput, time-series data, multi-region replication.

**Examples:** IoT data logging, chat message history, activity feeds at massive scale.

**Trade-off:** Limited query flexibility. You must design your tables around your query patterns.

### Graph — Neo4j, Amazon Neptune

**Use when:** Data is fundamentally about relationships.

**Examples:** Social networks ("friends of friends"), recommendation engines ("people who bought X also bought Y"), fraud detection (tracing transaction chains), knowledge graphs.

### Vector — Pinecone, Weaviate, pgvector

**Use when:** AI/ML features — semantic search, RAG, similarity matching.

**How it works:** Text/images are converted to numerical vectors (embeddings). You search for the nearest vectors to find semantically similar content.

**2026 recommendation:** Start with pgvector (PostgreSQL extension) to keep your stack simple. Move to Pinecone/Weaviate when you need scale or advanced features.

### Search — Elasticsearch, Meilisearch

**Use when:** Full-text search with relevance ranking, fuzzy matching, faceted filtering, autocomplete.

**Example:** Product search on an e-commerce site. "red running sheos" should still find "red running shoes."

### Decision Framework

Ask these questions:
1. **How structured is the data?** → Structured = SQL, Variable = Document
2. **Do I need joins?** → Yes = SQL
3. **Do I need transactions?** → Yes = SQL (or DynamoDB with transactions)
4. **What's the read/write ratio?** → Read-heavy = add cache. Write-heavy = consider wide-column.
5. **Do I need full-text search?** → Simple = PostgreSQL FTS. Advanced = Elasticsearch.
6. **Do I need AI/semantic search?** → pgvector for starters, dedicated vector DB for scale.
7. **Is data about relationships?** → Graph database.

---

## 5 — Caching Strategies

Caching is how you make systems fast. Every production system uses multiple layers of caching.

### The Caching Layers

```
User Request
  ↓
Browser Cache (HTTP cache headers, Service Workers)
  ↓ (cache miss)
CDN Cache (Cloudflare, CloudFront — geographically distributed)
  ↓ (cache miss)
Application Cache (Redis — in your infrastructure)
  ↓ (cache miss)
Database Query Cache (PostgreSQL internal cache)
  ↓ (cache miss)
Disk Read (actual data retrieval)
```

### Cache-Aside (Lazy Loading) — The Most Common Pattern

```
1. App receives request
2. Check Redis: "Do I have user:123 cached?"
3a. Cache HIT → Return cached data (fast!)
3b. Cache MISS → Query database → Store result in Redis → Return data
```

**When to use:** Read-heavy workloads where you can tolerate slightly stale data.

### Write-Through

```
1. App receives write request
2. Write to Redis AND database simultaneously
3. All reads come from Redis
```

**When to use:** When you need the cache to always be consistent with the DB.

### Write-Behind (Write-Back)

```
1. App receives write request
2. Write to Redis immediately (fast response to user)
3. Asynchronously write to database in the background
```

**When to use:** High write throughput where slight data loss risk is acceptable (e.g., view counts, "likes").

### Cache Invalidation — The Hardest Problem in Computer Science

**The problem:** When does cached data become stale? How do you update or remove it?

**Strategies:**
- **TTL (Time To Live):** Data expires after N seconds. Simple but imprecise.
- **Event-based invalidation:** When data changes, explicitly delete/update the cache entry. More complex but more accurate.
- **Cache stampede prevention:** When a popular cache entry expires, thousands of requests hit the database simultaneously. Solution: lock mechanism — one request rebuilds the cache, others wait.

**Production reality from Netflix:** Netflix caches almost everything — user profiles, movie metadata, personalized recommendations. Their EVCache system handles trillions of requests per day. Without caching, their database costs would be astronomical.

---

## 6 — Message Queues & Event-Driven Architecture

### Why Queues Exist

Imagine your e-commerce API processes an order:
1. Save order to database
2. Charge the credit card
3. Send confirmation email
4. Update inventory
5. Notify the warehouse
6. Update the analytics dashboard

Without queues, if step 3 fails, the whole request fails. The user might get charged but never see a confirmation. Each step takes time, making the API response slow.

**With a message queue:**

```
API Request → Save order + Charge card → Return "Order Confirmed" to user
                    ↓
              Publish "order.created" event to queue
                    ↓
         ┌──────────┼──────────┬──────────┐
         ↓          ↓          ↓          ↓
    Email Worker  Inventory  Warehouse  Analytics
                  Worker      Worker    Worker
```

Now the user gets an instant response, and all secondary tasks happen in the background. If the email service is down, the message stays in the queue and is retried later.

### Key Messaging Concepts

**Message Queue (Point-to-Point):**
One producer, one consumer. Message is deleted after processing.
- SQS, RabbitMQ
- Use for: job processing, task delegation

**Pub/Sub (Publish/Subscribe):**
One event, many subscribers. Each subscriber gets a copy.
- Kafka, Google Pub/Sub, Redis Pub/Sub
- Use for: event-driven architecture, data synchronization across services

**Event Sourcing:**
Instead of storing current state, store every event that happened.

```
Traditional: user.balance = 500
Event Sourced:
  - AccountCreated(initial: 1000)
  - Withdrawal(amount: 300)
  - Deposit(amount: 200)
  - Withdrawal(amount: 400)
  Current state: replay all events → balance = 500
```

**Why this matters:** You can rebuild state at any point in time. Full audit trail. Used by financial systems, collaborative editing tools.

### Dead Letter Queues (DLQ)

When a message fails processing after several retries, it goes to a DLQ for investigation rather than being lost.

```
Main Queue → Worker tries to process → Fails 3 times → Dead Letter Queue
                                                              ↓
                                                    Engineer investigates
                                                    Fixes bug → Replays messages
```

### Idempotency — Critical for Queues

**Problem:** What if a message is delivered twice? (This happens more than you'd think in distributed systems.)

**Solution:** Processing the same message twice must produce the same result.

```
Bad:  AddToBalance(user: 123, amount: 50)   ← If processed twice, user gets $100
Good: SetBalance(user: 123, newBalance: 550, txn_id: "abc-123")  ← Same result if processed twice
```

Use **idempotency keys** — unique identifiers per operation that let you detect and skip duplicates.

---

## 7 — Real-Time Systems

### WebSockets

**What:** A persistent, bidirectional connection between client and server. Unlike HTTP (request → response → done), a WebSocket stays open.

```
HTTP:    Client → Request → Server → Response → Connection Closed
         Client → Request → Server → Response → Connection Closed

WebSocket: Client ←→ Server (persistent connection)
           Server can push data anytime
           Client can send data anytime
```

**Use cases:** Chat applications, live dashboards, collaborative editing, multiplayer games, live notifications.

**Challenge:** Stateful. Each connection is tied to a specific server instance. Scaling requires:
- Sticky sessions (route user to same server)
- OR shared state via Redis Pub/Sub (fan out messages across servers)

### Server-Sent Events (SSE)

**What:** Server pushes updates to the client over a single HTTP connection. One-directional (server → client only).

**Use cases:** Live feeds, stock tickers, AI chat streaming (this is how ChatGPT streams responses), notification feeds.

**Why SSE over WebSocket?** Simpler. Works through HTTP infrastructure (proxies, load balancers). Automatic reconnection. Use SSE when you only need server → client. Use WebSocket when you need bidirectional.

### Long Polling (Fallback)

```
Client: "Anything new?" → Server: waits... waits... "Yes! Here's an update"
Client: "Anything new?" → Server: waits... waits... "Nope, timeout"
Client: "Anything new?" → ...
```

Simulates real-time by holding connections open until data is available. Less efficient than WebSocket/SSE but works everywhere.

### Conflict Resolution — CRDTs

When multiple users edit the same document simultaneously (Google Docs), how do you merge changes?

**CRDTs (Conflict-free Replicated Data Types):** Data structures that can be independently modified on different nodes and automatically merge without conflicts.

**Libraries:** Yjs, Automerge. Used for collaborative editing, offline-first applications.

### Presence

Showing who's online: "3 people are viewing this document."

**Implementation:**
- Client sends heartbeat every 30 seconds
- Server stores last heartbeat timestamp in Redis with TTL
- If no heartbeat for 60 seconds → user is offline
- Broadcast presence changes to connected clients

---

## 8 — API Design

### REST — The Foundation

REST APIs map HTTP methods to operations on resources:

| Method | URL | Action |
|--------|-----|--------|
| GET | /api/users | List users |
| GET | /api/users/123 | Get user 123 |
| POST | /api/users | Create user |
| PUT | /api/users/123 | Replace user 123 |
| PATCH | /api/users/123 | Update fields on user 123 |
| DELETE | /api/users/123 | Delete user 123 |

**Status codes you must know:**
- 200 OK, 201 Created, 204 No Content
- 301/302 Redirect
- 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 409 Conflict, 422 Unprocessable Entity, 429 Too Many Requests
- 500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable

**Pagination:** Never return unbounded lists.
- Offset: `?page=2&limit=20` (simple but slow for large offsets)
- Cursor: `?cursor=abc123&limit=20` (better for large datasets)

### GraphQL

**What:** Single endpoint. Client specifies exactly what data it needs.

```graphql
query {
  user(id: "123") {
    name
    email
    posts(first: 5) {
      title
      commentCount
    }
  }
}
```

**Pros:** No over-fetching (get exactly what you need). One request for complex nested data.
**Cons:** Caching is harder. N+1 query problem is common. Learning curve.

**When to use:** Mobile apps (bandwidth-sensitive), complex frontend data requirements, when you have many different clients consuming the same API.

### tRPC

**What:** End-to-end type-safe APIs in TypeScript. No schema definition, no code generation. The server's types are directly available on the client.

**When to use:** Full-stack TypeScript applications (Next.js). Fastest developer experience for same-team frontend + backend.

### Rate Limiting

Protect your API from abuse: too many requests from one client.

**Algorithms:**
- **Token Bucket:** Client gets N tokens per time window. Each request costs a token.
- **Sliding Window:** Count requests in a rolling time window.

**Return `429 Too Many Requests`** with a `Retry-After` header.

**Where to implement:** API Gateway (edge), application middleware, or both.

### Webhooks

"Don't call us, we'll call you."

Instead of polling an external service for updates, that service sends an HTTP POST to your endpoint when something happens.

```
Stripe: "Payment succeeded!" → POST https://yourapi.com/webhooks/stripe
                                 Body: { event: "payment_intent.succeeded", data: {...} }
```

**Critical considerations:**
- **Verify signatures:** Confirm the webhook is really from Stripe (not an attacker).
- **Return 200 quickly:** Process in background. If you time out, the service will retry.
- **Idempotency:** Webhooks can be sent multiple times. Handle duplicates.

---

## 9 — Distributed Tracing

### The Problem

In a monolith, debugging is straightforward — you grep the logs for an error. In microservices, a single user request might touch 10+ services. When something fails, which service caused it? Where did the request slow down?

### The Solution: Distributed Tracing

```
[API Gateway] ──→ [Auth Service] ──→ [User Service] ──→ [Order Service] ──→ [Payment Service]
     │                   │                  │                  │                    │
  span_1              span_2            span_3             span_4              span_5
     └──────────────────┴──────────────────┴──────────────────┴───────────────────┘
                              All share Trace ID: "abc-123"
```

**Trace:** The complete journey of a request through the system.
**Span:** One step of the journey (one service, one operation).
**Trace ID:** A unique identifier propagated through all services via HTTP headers.

### OpenTelemetry — The Standard

OpenTelemetry (OTel) is the industry-standard framework for traces, metrics, and logs. It provides:
- Auto-instrumentation: Drop-in libraries that automatically instrument HTTP calls, database queries, etc.
- Vendor-neutral: Export to Jaeger, Datadog, Honeycomb, or any backend.
- Language SDKs: JavaScript, Python, Go, Java, etc.

**Why you must care:** When AI writes microservice code, you must verify that trace context is properly propagated. Missing a trace header breaks your ability to debug production.

---

## 10 — How AI Will Be Used Here

### System Design with AI

You can use AI tools to accelerate system design work:

**Architecture Review:**
"Here's my system design for a real-time notification system. Review it for scalability bottlenecks and single points of failure."

**Trade-off Analysis:**
"Compare using Kafka vs SQS for our event processing pipeline. We expect 10,000 events/second with 5 consumer services."

**Database Schema Design:**
"Design a PostgreSQL schema for a multi-tenant SaaS application with organizations, users, roles, and billing."

**Capacity Planning:**
"We have 100,000 daily active users. Each user makes ~50 API calls/day. Calculate the infrastructure requirements."

### How Senior Engineers Use AI for System Design

1. **Sketch the architecture** yourself on paper/whiteboard
2. **Ask AI to critique it:** "What failure modes am I missing?"
3. **Ask AI to generate implementation:** "Implement this caching layer using Redis with a cache-aside pattern"
4. **Ask AI to write infrastructure code:** "Generate a Docker Compose file for this architecture"
5. **Ask AI to create monitoring:** "What metrics and alerts should I set up for this message queue?"

**What AI cannot reliably do:**
- Make business trade-off decisions (cost vs performance vs time-to-market)
- Understand your specific organizational constraints
- Know your actual traffic patterns and growth trajectory
- Decide what consistency model your business requires

---

## 11 — Common Engineering Mistakes

### Mistake 1: Premature Microservices
**What happens:** A 3-person startup builds 12 microservices for a product with 100 users.
**Result:** 80% of engineering time goes to infrastructure. Product never ships.
**Fix:** Start with a monolith. Extract services when you have specific, measured pain.

### Mistake 2: No Caching Strategy
**What happens:** Every page load hits the database directly.
**Result:** Database becomes the bottleneck. Latency spikes. Users leave.
**Fix:** Cache at multiple layers. Start with CDN for static assets and Redis for frequently read data.

### Mistake 3: Synchronous Everything
**What happens:** API endpoint sends email, processes payment, updates inventory, notifies warehouse — all in one request.
**Result:** 8-second API response times. Timeout errors. Cascading failures.
**Fix:** Return quickly to the user. Process secondary operations asynchronously via message queues.

### Mistake 4: Choosing the Wrong Database
**What happens:** Team uses MongoDB because "it's flexible" for highly relational data.
**Result:** Application logic reimplements SQL joins. Bugs everywhere. Performance is terrible.
**Fix:** Use PostgreSQL as the default. Only use specialized databases when you have a specific need.

### Mistake 5: Ignoring Failure Modes
**What happens:** Team assumes the happy path always works.
**Result:** First downtime of a dependency (payment provider, email service, cache) takes down the entire system.
**Fix:** Design for failure. Circuit breakers, retries with backoff, fallback behaviors, graceful degradation.

### Mistake 6: No Idempotency
**What happens:** Payment service processes a charge, network hiccup causes a retry.
**Result:** Customer charged twice. Support tickets. Refunds. Trust lost.
**Fix:** Idempotency keys on every side-effect operation. Deduplication logic in consumers.

---

## 12 — Practical Exercises

### Exercise 1: Design a URL Shortener
Design a system like bit.ly. Consider:
- How do you generate short codes? (Sequential? Random? Hash?)
- How do you handle billions of URLs? (Database choice, sharding strategy)
- How do you handle massive read traffic? (Caching, CDN)
- How do you track click analytics? (Write-heavy analytics workload)
- What happens if the database is down? (Availability vs consistency)

Draw the architecture. Identify components. Trace a request from "user pastes URL" to "shortened URL redirects."

### Exercise 2: Design a Notification System
Design a system that sends push notifications, emails, and SMS. Consider:
- How do you handle user preferences? (Email but not SMS)
- How do you handle millions of notifications for a broadcast message?
- How do you ensure at-least-once delivery?
- How do you prevent notification storms?
- What's the retry strategy for failed deliveries?

### Exercise 3: Design a Rate Limiter
Design a distributed rate limiter that enforces "100 requests per minute per user" across multiple server instances. Consider:
- Where does the counter live? (Redis? In-memory?)
- What algorithm? (Token bucket, sliding window, fixed window)
- What happens when Redis is down? (Fail open? Fail closed?)
- How do you handle distributed clock skew?

### Exercise 4: Evaluate a System Design
Read this design and identify problems:
> "We'll use microservices with a service for users, products, orders, payments, notifications, analytics, recommendations, and search. Each has its own PostgreSQL database. Services communicate via synchronous REST calls. We expect 1000 users at launch."
>
How many problems can you spot?

### Exercise 5: Migration Planning
Your monolith's order processing module is bottlenecking deployments. Design a plan to extract it into a separate service:
- What data does it need from other modules?
- How do you migrate the data?
- How do you handle the transition period?
- What's your rollback plan?
- How do you ensure zero downtime?

---

## 13 — Real Production Examples

### Netflix: The Evolution from Monolith to Microservices
Netflix started as a monolithic Java application. As they grew, they extracted services over several years. Key decisions:
- **Service mesh** for service-to-service communication
- **Chaos engineering** (Chaos Monkey) to test resilience — randomly kill production instances
- **EVCache** for distributed caching (trillions of cache hits/day)
- **Zuul** API gateway for routing, load balancing, authentication
- **Lesson:** The migration took 7+ years. They didn't do it overnight.

### Uber: Event-Driven Architecture
Uber processes millions of ride events in real-time:
- **Apache Kafka** as the central event bus
- **Location updates** published as events (not stored in a traditional DB during the ride)
- **Surge pricing** calculated from real-time event streams
- **Lesson:** Event-driven architecture enabled Uber to build multiple products (Eats, Freight) on the same platform.

### Stripe: API Design Excellence
Stripe's API is considered the gold standard:
- **Idempotency keys** on every write operation
- **Versioned API** — you specify the API version per request
- **Webhook reliability** — retries with exponential backoff for 72 hours
- **Consistent resource patterns** — every resource has `id`, `created`, `metadata`
- **Lesson:** Great API design reduces support costs and increases developer adoption.

### Amazon: The Two-Pizza Team Rule
Every service at Amazon is owned by a team small enough to be fed by two pizzas (~6-8 people). Each team:
- Owns their service end-to-end (development, deployment, on-call)
- Has their own database (no shared databases between teams)
- Communicates via well-defined APIs only (no backdoor data access)
- **Lesson:** Organizational structure drives system architecture (Conway's Law).

### Cloudflare: Edge Computing at Scale
Cloudflare runs code at 300+ data centers worldwide:
- **Workers** execute JavaScript/WASM at the edge (close to users)
- **KV store** for globally distributed key-value data
- **Durable Objects** for strongly consistent state at the edge
- **R2** for object storage without egress fees
- **Lesson:** Moving computation to the edge reduces latency dramatically but requires rethinking state management.

---

## 14 — Resources

### Books
| Title | Author | Type | Why Read It |
|-------|--------|------|-------------|
| *Designing Data-Intensive Applications* | Martin Kleppmann | Book | **THE** system design book. Covers databases, distributed systems, stream processing. Non-negotiable. |
| *System Design Interview Vol 1 & 2* | Alex Xu | Book | Practical system design examples with clear diagrams. |
| *Building Microservices* | Sam Newman | Book | When and how to actually do microservices right. |
| *Database Internals* | Alex Petrov | Book | How databases actually work under the hood. |

### Engineering Blogs
| Title | Company | Type | Link |
|-------|---------|------|------|
| How Netflix Scales Its API | Netflix | Blog | https://netflixtechblog.com |
| Scaling Uber's Real-Time Platform | Uber | Blog | https://eng.uber.com |
| Stripe's API Design Philosophy | Stripe | Blog | https://stripe.com/blog/engineering |
| How Cloudflare Workers Work | Cloudflare | Blog | https://blog.cloudflare.com |
| Scaling to Millions at Instagram | Instagram | Blog | https://instagram-engineering.com |

### YouTube
| Title | Creator | Type | Link |
|-------|---------|------|------|
| System Design Interview Series | ByteByteGo (Alex Xu) | Video | https://www.youtube.com/@ByteByteGo |
| System Design Fundamentals | Gaurav Sen | Video | https://www.youtube.com/@gaborsen |
| Distributed Systems Course | Martin Kleppmann | Video | https://www.youtube.com/playlist?list=PLeKd45zvjcDFUEv_ohr_HdUFe97RItdiB |
| System Design for Beginners | Hussein Nasser | Video | https://www.youtube.com/@haborsen |

### Documentation & Online Resources
| Title | Type | Link |
|-------|------|------|
| system-design-primer | GitHub Repo | https://github.com/donnemartin/system-design-primer |
| ByteByteGo Newsletter | Newsletter | https://blog.bytebytego.com |
| High Scalability Blog | Blog | http://highscalability.com |
| Martin Fowler's Architecture Blog | Blog | https://martinfowler.com |
| AWS Well-Architected Framework | Documentation | https://docs.aws.amazon.com/wellarchitected |
| OpenTelemetry Documentation | Documentation | https://opentelemetry.io/docs |

### Research Papers
| Title | Type | Link |
|-------|------|------|
| Amazon Dynamo Paper | Paper | https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf |
| Google MapReduce Paper | Paper | https://research.google/pubs/pub62 |
| Google Spanner Paper | Paper | https://research.google/pubs/pub39966 |
| Kafka: A Distributed Messaging System | Paper | https://kafka.apache.org/documentation/#design |

---

## Summary

System design is the language of senior engineering. In the AI era, you don't need to implement every component yourself — but you need to know:

1. **What components exist** and what each one does
2. **When to use each** and the trade-offs involved
3. **How they fail** and how to design for resilience
4. **How data flows** through the entire system
5. **How to evaluate** whether a design is good or bad

Master these principles, and you'll be able to design systems that AI can then implement for you.

> **Next:** [06 — Authentication & Authorization](06-authentication-and-authorization.md) — How to ensure the right people have access to the right things.
