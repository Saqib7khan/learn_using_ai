# 08 — Backend Architecture

> **Prerequisite:** Chapters 05–07 (System Design, Auth, Frontend)
> **What you'll learn:** How backend systems are structured — from API frameworks and architecture patterns to background jobs, file handling, and communication services.

---

## 1 — Concept Explanation

The backend is the **engine room** of every application. It processes requests, enforces business rules, manages data, communicates with external services, and runs background operations. In 2026, AI writes your route handlers. Your job is to **design the architecture those handlers live in**.

### 1.1 Backend Frameworks — What AI Writes For You

**Node.js / TypeScript Ecosystem (The 2026 Default for Full-Stack)**

| Framework | Philosophy | Best For |
|-----------|-----------|----------|
| **Express** | Minimal, unopinionated. You wire everything. | Learning, small APIs, maximum flexibility |
| **Fastify** | Performance-focused Express alternative. Schema-first validation. | High-performance APIs |
| **Hono** | Ultra-lightweight, runs everywhere (Node, Deno, Bun, Cloudflare Workers, Vercel Edge) | Edge computing, serverless, universal APIs |
| **Nest.js** | Opinionated, Angular-inspired. Dependency injection, modules, decorators. | Enterprise applications, large teams |

**Python Ecosystem**

| Framework | Philosophy | Best For |
|-----------|-----------|----------|
| **FastAPI** | Modern, async, auto-generates OpenAPI docs from type hints | AI/ML services, modern APIs |
| **Django** | "Batteries included." ORM, admin panel, auth, everything built-in | Full applications, rapid development |
| **Flask** | Minimal, micro-framework | Small services, learning |

**Go Ecosystem**

| Framework | Philosophy | Best For |
|-----------|-----------|----------|
| **Gin / Fiber** | Fast, minimal web framework | High-performance services |
| **Standard library** | No framework needed — Go's `net/http` is production-ready | Simple services, maximum control |

**Choosing a framework:**
- Building a full-stack app with Next.js? → Your backend is probably **Next.js API routes/Server Actions** + maybe a separate service in **Hono** or **Fastify** for heavy processing.
- Building an AI/ML service? → **FastAPI** (Python ecosystem has the best ML libraries).
- Need maximum performance for high-throughput? → **Go** or **Rust** (Actix/Axum).
- Enterprise with large team? → **Nest.js** (structure, conventions, testability).

### 1.2 Architecture Patterns

**MVC (Model-View-Controller) — The Classic**

```
Browser → Controller ────→ Model ────→ Database
              │                            │
              │←──── View ←───── Data ←────┘
              │
         Response (HTML/JSON)
```

- **Model:** Data and business logic.
- **View:** Presentation (HTML template or JSON response).
- **Controller:** Handles request, orchestrates model and view.

Used by: Rails, Laravel, Django, ASP.NET MVC.

**Service Layer Architecture — The Modern Standard**

```
Request
  → Controller (parse request, validate input)
    → Service (business logic, orchestration)
      → Repository (data access)
        → Database
```

Each layer has a single responsibility:

```
┌────────────────┐
│   Controllers   │  Parse HTTP request, validate input, return HTTP response
├────────────────┤
│   Services      │  Business logic. "Can this user place this order?"
├────────────────┤
│   Repositories  │  Data access. SQL queries. ORM calls.
├────────────────┤
│   Database      │  PostgreSQL, Redis, etc.
└────────────────┘
```

**Why this matters:** When AI generates a route handler that does authorization, validation, business logic, database access, and email sending all in one function — you know to split it into layers. Each layer is independently testable.

**Clean Architecture / Hexagonal Architecture — For Complex Systems**

```
                 ┌─────────────────────────────┐
                 │        Domain Layer          │
                 │   Business rules & entities  │
                 │   (no dependencies on        │
                 │    frameworks or databases)   │
                 └──────────┬──────────────────┘
                            │ depends on
                 ┌──────────▼──────────────────┐
                 │     Application Layer        │
                 │   Use cases / services       │
                 │   Orchestrates domain logic  │
                 └──────────┬──────────────────┘
                            │ depends on
                 ┌──────────▼──────────────────┐
                 │   Infrastructure Layer       │
                 │   Database, HTTP, email,     │
                 │   message queues, file       │
                 │   storage — all "adapters"   │
                 └─────────────────────────────┘
```

**The key principle:** Dependencies point inward. The domain layer doesn't know what database you use or what web framework you use. You can swap PostgreSQL for MongoDB or Express for Fastify without changing business logic.

**When to use:** Complex business domains (fintech, healthcare, insurance). Overkill for simple CRUD apps.

**Serverless Functions — No Server to Manage**

```
Event (HTTP request, cron, queue message)
  → Cloud provider spins up a function instance
  → Function executes (stateless, short-lived)
  → Response returned
  → Instance may be kept warm or destroyed
```

| Platform | Runtime | Best For |
|----------|---------|----------|
| **Vercel Functions** | Node.js, Python, Go, Ruby | Next.js deployments |
| **AWS Lambda** | Node.js, Python, Go, Rust, Java | AWS ecosystem |
| **Cloudflare Workers** | JavaScript, WASM | Edge computing, ultra-low latency |

**Pros:** Zero infrastructure management. Pay per invocation. Automatic scaling.
**Cons:** Cold starts (function spin-up delay). Limited execution time. Stateless — no local storage between invocations. Vendor lock-in. Hard to debug.

**Cold start reality:** A Node.js Lambda cold start is 200-500ms. A Java Lambda cold start can be 5+ seconds. This matters for latency-sensitive APIs.

**Edge Computing — Code Runs Near the User**

Traditional: Your server is in `us-east-1`. A user in Tokyo makes a request that travels 12,000 km round trip.

Edge: Your code runs at 300+ locations worldwide. The Tokyo user's request is handled at a data center in Tokyo.

```
Traditional:
Tokyo User → [12,000 km] → US Server → [12,000 km] → Tokyo User
RTT: ~200ms

Edge:
Tokyo User → [50 km] → Tokyo Edge → [50 km] → Tokyo User
RTT: ~10ms
```

**Platforms:** Cloudflare Workers, Vercel Edge Functions, Deno Deploy.
**Limitations:** Can't run heavy computation. Limited Node.js API support. Database connections from edge are complex (use connection pooling or HTTP-based databases).

### 1.3 Background Jobs & Scheduling

Most backend work isn't handling HTTP requests — it's processing things in the background.

**Why Background Jobs?**

```
Without background jobs:
  POST /api/orders
    → Save order (50ms)
    → Charge payment (2000ms)  ← External API, slow
    → Send email (500ms)       ← External service
    → Generate PDF (1000ms)    ← CPU intensive
    → Update analytics (200ms)
    → Total: 3750ms response time 😱

With background jobs:
  POST /api/orders
    → Save order (50ms)
    → Charge payment (2000ms)  ← Must be synchronous (user needs to know if it failed)
    → Enqueue background jobs for email, PDF, analytics
    → Total: 2100ms response time
    → Background workers handle the rest asynchronously
```

**Job Queue Architecture:**

```
API Server ──→ Queue (Redis/BullMQ) ──→ Worker Process(es)
                     │
                     ├── Email job → Email Worker → SendGrid API
                     ├── PDF job → PDF Worker → S3 upload
                     └── Analytics job → Analytics Worker → Database
```

**BullMQ (Node.js, Redis-backed) — The Standard:**
- Job priorities (urgent emails first)
- Retry with exponential backoff (1s, 2s, 4s, 8s...)
- Scheduled jobs (cron-like: "every day at 9 AM")
- Rate limiting (max 100 emails per second)
- Dashboard (Bull Board) for monitoring
- Dead letter queue for failed jobs

**Cron Jobs — Scheduled Tasks**
```
Cron syntax: minute hour day-of-month month day-of-week

Examples:
"0 9 * * *"       → Every day at 9:00 AM
"0 */6 * * *"     → Every 6 hours
"0 0 1 * *"       → First day of every month at midnight
"*/5 * * * *"     → Every 5 minutes

Common uses:
- Daily report generation
- Database cleanup (delete expired sessions)
- Subscription billing (monthly charges)
- Data synchronization with external services
- Cache warming
```

**Retries & Exponential Backoff**

When an external service fails, don't immediately retry at full speed.

```
Attempt 1: fails → wait 1 second
Attempt 2: fails → wait 2 seconds
Attempt 3: fails → wait 4 seconds
Attempt 4: fails → wait 8 seconds
Attempt 5: fails → wait 16 seconds + random jitter
Attempt 6: fails → send to Dead Letter Queue for investigation

The "jitter" (random delay) prevents thundering herd — 1000 workers
all retrying at exactly the same second.
```

### 1.4 File Storage & Uploads

**Object Storage — Where Files Live**

```
┌────────────────────────────────────────────┐
│              Object Storage                 │
│  (AWS S3, Google Cloud Storage, R2)        │
│                                            │
│  Bucket: "my-app-uploads"                  │
│  ├── users/123/avatar.webp                 │
│  ├── users/123/documents/contract.pdf      │
│  ├── products/456/images/main.webp         │
│  └── exports/report-2026-03-01.csv         │
└────────────────────────────────────────────┘
```

**Pre-Signed URLs — The Smart Upload Pattern**

Instead of: User → Upload to Your Server → Your Server uploads to S3 (double bandwidth)

```
1. Client requests upload URL from API
2. API generates a pre-signed S3 URL (valid for 15 minutes, specific file type/size)
3. Client uploads DIRECTLY to S3 using pre-signed URL
4. Client tells API the upload is complete
5. API records the file reference in database

Benefits:
- No file data passes through your server
- No server memory/bandwidth consumption
- S3 handles the upload infrastructure
- Works for files of any size
```

**Image Processing Pipeline:**

```
User uploads image
  → Store original in S3
  → Background job triggers:
      → Generate thumbnail (150x150)
      → Generate medium (800x600)
      → Generate large (1920x1080)
      → Convert to WebP format
      → Store all variants in S3
  → Serve via CDN with cache headers
```

**Tools:** Sharp (Node.js — fast image processing), Cloudinary (managed image optimization), Imgproxy (self-hosted image proxy).

### 1.5 Email & Notifications

**Transactional Email Architecture:**

```
App Event (user signs up, order placed, password reset)
  → Email Service (in your code)
    → Generate HTML from template + data
    → Send via email provider API
  → Track delivery status via webhooks
```

| Provider | Best For |
|----------|----------|
| **Resend** | Modern developer experience, React Email templates |
| **SendGrid** | Enterprise, high volume |
| **Postmark** | Transactional email focus, excellent deliverability |
| **AWS SES** | Cost-effective at scale, AWS ecosystem |

**Key concepts:**
- **Deliverability:** Your emails must actually reach the inbox, not spam
- **SPF, DKIM, DMARC:** DNS records that prove your emails are legitimate
- **Sender reputation:** Send too many bounces/spam complaints → your domain gets blacklisted
- **Templates:** Use a template system (React Email, MJML) — don't build HTML email by hand (email HTML is horrific)

**Push Notifications:** Firebase Cloud Messaging (FCM), OneSignal, Expo Notifications.
**SMS:** Twilio, Vonage.
**In-App Notifications:** Novu, Knock — unified notification infrastructure.

---

## 2 — Why This Matters in Real Companies

### The Backend at Different Company Stages

**Startup (Day 1-6 months):**
- Next.js API routes + Prisma + PostgreSQL
- Background jobs with a simple queue (Inngest, or even just cron)
- Email via Resend
- File uploads to S3 with pre-signed URLs
- **Total backend complexity: Low. Ship fast.**

**Growth (6 months-2 years):**
- Extract heavy processing into separate services (Fastify/Hono)
- BullMQ for job queues, Redis for caching
- Event-driven architecture for cross-service communication
- Proper error tracking (Sentry) and logging
- **Complexity grows. Architecture decisions matter more.**

**Scale (2+ years):**
- Multiple backend services with clear ownership
- API Gateway for routing, rate limiting, auth
- Message queues (Kafka) for high-throughput events
- Background job infrastructure as a platform
- **You're designing systems, not writing routes.**

### Why Backend Architecture Matters for AI-Assisted Development

When you prompt AI: "Build an API for user orders" — the AI generates code. But:
- Does it handle partial failures? (Payment succeeds but email fails)
- Does it use transactions appropriately?
- Are background jobs idempotent?
- Is the error handling meaningful? (Not just `catch(err) { console.log(err) }`)
- Are operations that should be async running synchronously?

**You must review what AI generates against these architectural principles.**

---

## 3 — Architecture Mental Model

### The Complete Backend Request Flow

```
Internet
  │
  ▼
┌──────────────────────────────────────────────────────────┐
│  Load Balancer / API Gateway                             │
│  - TLS termination                                       │
│  - Rate limiting                                         │
│  - Request routing                                       │
└──────────────┬───────────────────────────────────────────┘
               │
               ▼
┌──────────────────────────────────────────────────────────┐
│  Application Server                                       │
│  ┌────────────────────────────────────────────────────┐  │
│  │ Middleware Pipeline                                 │  │
│  │  1. Request logging (trace ID)                     │  │
│  │  2. CORS headers                                   │  │
│  │  3. Body parsing (JSON, multipart)                 │  │
│  │  4. Authentication (verify token)                  │  │
│  │  5. Rate limiting (per-user)                       │  │
│  └────────────┬───────────────────────────────────────┘  │
│               │                                          │
│  ┌────────────▼───────────────────────────────────────┐  │
│  │ Route Handler / Controller                          │  │
│  │  1. Parse and validate request (Zod schema)        │  │
│  │  2. Call service layer                              │  │
│  │  3. Format response                                 │  │
│  └────────────┬───────────────────────────────────────┘  │
│               │                                          │
│  ┌────────────▼───────────────────────────────────────┐  │
│  │ Service Layer                                       │  │
│  │  1. Authorization check                             │  │
│  │  2. Business logic                                  │  │
│  │  3. Database operations (via repository)            │  │
│  │  4. External API calls                              │  │
│  │  5. Enqueue background jobs                         │  │
│  └────────────┬───────────────────────────────────────┘  │
│               │                                          │
│  ┌────────────▼───────────────────────────────────────┐  │
│  │ Repository / Data Access Layer                      │  │
│  │  1. Prisma/Drizzle ORM calls                       │  │
│  │  2. Redis cache reads/writes                        │  │
│  │  3. S3 operations                                   │  │
│  └────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────┘
               │                    │                    │
               ▼                    ▼                    ▼
          PostgreSQL             Redis              Message Queue
                                                        │
                                                        ▼
                                                 Background Workers
                                                   │    │    │
                                                Email  PDF  Analytics
```

---

## 4 — How AI Will Be Used Here

### Backend Tasks AI Excels At

**API endpoint generation:**
"Create a REST API for a blog with posts, comments, and tags. Include pagination, filtering by tag, and full-text search. Use Fastify with Prisma and PostgreSQL."

**Background job setup:**
"Set up a BullMQ job queue for sending welcome emails after user registration. Include retry logic with exponential backoff. Maximum 3 retries."

**Middleware chains:**
"Create authentication and authorization middleware for Express that validates JWTs, extracts user info, and checks role-based permissions."

**File upload flows:**
"Implement a pre-signed URL upload flow for user avatars. Accept only JPEG/PNG/WebP under 5MB. After upload, trigger image resizing to create thumbnail and medium variants."

### Your Architectural Review Checklist

When AI generates backend code, verify:

- [ ] **Input validation at the boundary** — Request body/params validated with Zod/Joi before processing
- [ ] **Authorization enforced** — Not just authentication. "Can THIS user do THIS action on THIS resource?"
- [ ] **Proper error handling** — Not swallowing errors. Returning appropriate HTTP status codes. Logging with context.
- [ ] **Database transactions** — Multi-step DB operations wrapped in transactions where needed
- [ ] **Async operations are async** — Email, notifications, analytics happening in background jobs, not blocking the request
- [ ] **Idempotency for writes** — Especially for payment operations and webhook handlers
- [ ] **Rate limiting** — On auth endpoints and any write operations
- [ ] **No secrets in code** — API keys from environment variables, not hardcoded

---

## 5 — Common Engineering Mistakes

### Mistake 1: Fat Controllers
**What happens:** Route handler does everything — validation, auth, business logic, DB queries, email sending, error handling — all in one 200-line function.
**Result:** Untestable. Unreusable. Unreadable.
**Fix:** Controllers should be thin. Parse request, call service, return response. Business logic in services.

### Mistake 2: No Input Validation
**What happens:** API trusts request body directly. `req.body.email` used without validation.
**Result:** SQL injection, type errors, data corruption, security vulnerabilities.
**Fix:** Validate ALL input at the API boundary with a schema validation library (Zod, Joi, Pydantic). `const data = createOrderSchema.parse(req.body);`

### Mistake 3: Synchronous External Calls
**What happens:** API handler calls 5 external services (email, analytics, webhook, etc.) sequentially and waits for all.
**Result:** 10+ second response times. User retries. Duplicate operations. Timeout errors.
**Fix:** Only the critical path should be synchronous. Everything else goes to a background queue.

### Mistake 4: No Error Context
**What happens:** `catch (error) { throw new Error("Something went wrong"); }`
**Result:** When it fails in production, the error log tells you nothing. You can't debug.
**Fix:** Include context: `throw new Error(\`Failed to create order for user ${userId}: ${error.message}\`);` Use structured logging with request context.

### Mistake 5: Ignoring Database Connection Management
**What happens:** Every request opens a new database connection.
**Result:** Database connection limit hit (PostgreSQL default: 100). New requests fail.
**Fix:** Connection pooling (PgBouncer, Prisma's built-in pool). Monitor active connections. Set appropriate pool sizes.

### Mistake 6: No Graceful Shutdown
**What happens:** Application receives SIGTERM (deployment update), immediately dies.
**Result:** In-flight requests fail. Background jobs are interrupted mid-processing.
**Fix:** Handle SIGTERM: stop accepting new requests, finish in-flight requests, drain job queue, close database connections, then exit.

---

## 6 — Practical Exercises

### Exercise 1: Design an Order Processing System
Design the backend architecture for an e-commerce order flow:
- User places order (cart → order)
- Payment is charged
- Inventory is updated
- Confirmation email is sent
- Warehouse is notified
- Analytics are updated

Questions:
- What's synchronous vs asynchronous?
- What happens if payment succeeds but inventory update fails?
- What's the database transaction boundary?
- How do you handle duplicate orders (user double-clicks "buy")?

### Exercise 2: API Design Review
Review this API design and identify problems:
```
POST /api/doStuff        → Creates a user
GET  /api/getAllUsers     → Lists all users (no pagination)
POST /api/deleteUser     → Deletes user (uses POST instead of DELETE)
GET  /api/user?id=123    → Gets user (instead of /api/users/123)
```
Redesign this API following REST best practices.

### Exercise 3: Background Job Architecture
Design a background job system for:
- Sending daily digest emails (cron, 50,000 users)
- Generating PDF invoices on-demand
- Processing uploaded CSV files (can be 1M+ rows)
- Sending webhook notifications to customer endpoints

For each job type: What queue configuration? Priority? Timeout? Retry strategy? Concurrency?

### Exercise 4: Choose Your Backend Stack
For each scenario, choose and justify a backend stack:
1. A real-time collaborative whiteboard
2. A financial transaction processing system
3. An AI-powered document analysis tool
4. A high-traffic public API serving 100M requests/day
5. An internal tool for 50 employees

---

## 7 — Real Production Examples

### Stripe: The Backend Architecture Gold Standard
Stripe's backend is legendary for reliability:
- **Ruby (Sorbet for types)** for most services, **Go** for high-performance services
- **Idempotency keys** on every API mutation — built into the framework
- **Request lifecycle:** Every request gets a unique ID. Every log, metric, and trace includes it.
- **Two-phase writes:** Critical operations write to both primary and journal. Reconciliation catches discrepancies.
- **API versioning:** Each merchant can pin to a specific API version. Stripe maintains backwards compatibility across hundreds of versions.
- **Lesson:** Financial-grade backend architecture means idempotency, auditability, and reliability at every layer.

### Netflix: Backend for 230M Subscribers
- **Java/Spring** for most backend services (shifting to Kotlin)
- **GraphQL Federation:** Different teams own different parts of the schema. Frontend gets a unified API.
- **Zuul API Gateway:** Routes, filters, and load balances all traffic
- **Eureka:** Service discovery — services register and find each other dynamically
- **Hystrix (now Resilience4j):** Circuit breaker pattern — if a service is failing, stop calling it temporarily
- **Lesson:** At Netflix scale, every service must be designed to handle the failure of services it depends on.

### Shopify: Handling Flash Sales
Shopify's backend handles massive traffic spikes during flash sales:
- **Job queues** absorb traffic spikes — orders are queued and processed
- **Rate limiting per store** — one store's flash sale doesn't affect others
- **Read replicas** — product pages are served from read-only database copies
- **Lease-based inventory:** When a user adds to cart, inventory is "leased" for 10 minutes to prevent overselling
- **Lesson:** E-commerce backends must handle 100x normal traffic for short periods without losing data.

### Uber: Multi-Service Backend Architecture
- **Microservices built on their internal platform (uService)**
- **Multi-tenancy:** Same backend serves Uber Rides, Eats, Freight
- **Location services:** Custom geospatial indexing (not standard PostGIS)
- **Ringpop:** Consistent hashing for distributing work across service instances
- **Lesson:** At Uber's scale, generic solutions don't work. They build custom infrastructure — but you shouldn't until you're at that scale.

---

## 8 — Resources

### Books
| Title | Author | Type | Why Read It |
|-------|--------|------|-------------|
| *Clean Architecture* | Robert C. Martin | Book | Architecture patterns that keep systems maintainable |
| *The Pragmatic Programmer* | David Thomas & Andrew Hunt | Book | Foundational software engineering wisdom |
| *Building Microservices (2nd ed)* | Sam Newman | Book | When and how to extract services |
| *Release It! (2nd ed)* | Michael Nygard | Book | Designing backend systems that survive production |

### Documentation
| Title | Type | Link |
|-------|------|------|
| Next.js API Routes & Server Actions | Documentation | https://nextjs.org/docs/app/building-your-application/routing/route-handlers |
| Fastify Documentation | Documentation | https://fastify.dev/docs |
| Hono Documentation | Documentation | https://hono.dev |
| BullMQ Documentation | Documentation | https://docs.bullmq.io |
| FastAPI Documentation | Documentation | https://fastapi.tiangolo.com |
| Nest.js Documentation | Documentation | https://docs.nestjs.com |

### Engineering Blogs
| Title | Company | Type | Link |
|-------|---------|------|------|
| Stripe Engineering Blog | Stripe | Blog | https://stripe.com/blog/engineering |
| Building Netflix's Backend | Netflix | Blog | https://netflixtechblog.com |
| Shopify Engineering | Shopify | Blog | https://shopify.engineering |
| Uber Engineering | Uber | Blog | https://eng.uber.com |
| How Figma Scaled to Multiple Databases | Figma | Blog | https://www.figma.com/blog/how-figma-scaled-to-multiple-databases/ |

### YouTube
| Title | Creator | Type | Link |
|-------|---------|------|------|
| Backend Architecture Explained | ByteByteGo | Video | https://www.youtube.com/@ByteByteGo |
| Microservices vs Monolith | Hussein Nasser | Video | https://www.youtube.com/@haborsen |
| Clean Architecture in Practice | CodeOpinion | Video | https://www.youtube.com/@CodeOpinion |

### Online Resources
| Title | Type | Link |
|-------|------|------|
| Backend Roadmap | Learning Path | https://roadmap.sh/backend |
| AWS Well-Architected Framework | Documentation | https://docs.aws.amazon.com/wellarchitected |
| 12-Factor App | Methodology | https://12factor.net |

---

## Summary

Backend architecture is about organizing complexity:

1. **Layer your code** — Controllers → Services → Repositories. Each layer has one job.
2. **Make things async** — Only the critical path should be synchronous. Background jobs for everything else.
3. **Design for failure** — External services will fail. Handle retries, circuit breakers, and graceful degradation.
4. **Validate at the boundary** — Trust nothing from outside. Validate every request.
5. **Start simple** — Monolith with clear module boundaries. Extract services only when necessary.
6. **Let AI write the code** — But you review the architecture, error handling, and failure modes.

> **Next:** [09 — Databases](09-databases.md) — Deep dive into data modeling, ORMs, queries, migrations, and choosing the right database for each workload.
