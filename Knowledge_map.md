# The 2026 AI-Era Full-Stack Developer Knowledge Map

> **Purpose:** Everything you need to *know* (not code) to vibe-code industry-level projects and perform real jobs at startups & enterprises using AI.

---

## 0 — HOW TO USE THIS DOCUMENT

This is not a tutorial. It is a **mental model library**. Each section tells you *what* to understand, *why* it matters when you're prompting AI or reviewing its output, and *where* to learn it. You don't write the code — but you **must** understand the system the code lives in.

---

## 1 — HOW SOFTWARE COMPANIES ACTUALLY WORK

### 1.1 Project Lifecycle (What happens from idea to production)
- **Discovery / PRD (Product Requirements Document):** Business defines *what* to build and *why*. You must be able to read and challenge a PRD.
- **Technical Design Document (TDD):** Engineers decide *how*. Architecture choices, database schema, API contracts, trade-offs.
- **Sprint Planning / Kanban:** Work broken into tickets (Jira, Linear, Notion). Each ticket has acceptance criteria.
- **Development → Code Review → QA → Staging → Production** pipeline.
- **Post-mortems & Incident Response:** When things break, how orgs learn.

### 1.2 Roles You'll Interact With
- Product Manager (owns the *what*), Designer (owns the *experience*), Engineering Manager (owns the *how & who*), DevOps/SRE (owns *reliability*), QA (owns *correctness*).
- As a full-stack dev, you sit between all of them.

### 1.3 How Decisions Get Made
- **RFCs (Request for Comments):** Propose technical changes in writing.
- **ADRs (Architecture Decision Records):** Document *why* a choice was made.
- **Tech Debt Registers:** Track shortcuts taken.

**Resources:**
- *"An Elegant Puzzle"* — Will Larson (how engineering orgs work)
- *"The Manager's Path"* — Camille Fournier (understand your chain)
- Lenny's Newsletter (product thinking) — lennysnewsletter.com
- Shape Up (Basecamp) — basecamp.com/shapeup (alternative to Scrum)

---

## 2 — NETWORKING & THE INTERNET (The Foundation)

### 2.1 Core Concepts
- **OSI Model (7 layers):** You need layers 3-7: IP, TCP/UDP, HTTP/HTTPS, Application.
- **DNS:** How `app.yourcompany.com` resolves. A records, CNAME, TTL, DNS propagation.
- **TCP vs UDP:** TCP = reliable, ordered (web apps). UDP = fast, lossy (video, gaming, WebRTC).
- **HTTP/1.1 vs HTTP/2 vs HTTP/3 (QUIC):** Multiplexing, header compression, connection reuse.
- **TLS/SSL:** Handshake process, certificates, Let's Encrypt, certificate pinning.
- **WebSockets:** Persistent bidirectional connection. When to use vs SSE vs polling.
- **Server-Sent Events (SSE):** One-way server → client streaming (used by ChatGPT-style UIs).
- **gRPC:** Binary protocol, protobuf, used in microservice-to-microservice communication.

### 2.2 What You Must Know for AI-Assisted Work
- How to read a `curl` command and understand headers, status codes, payloads.
- What CORS is and why your frontend gets blocked.
- What a CDN does (Cloudflare, CloudFront) and when to put one in front of your app.
- Difference between Layer 4 (TCP) and Layer 7 (HTTP) load balancers.

**Resources:**
- *"Computer Networking: A Top-Down Approach"* — Kurose & Ross
- howdns.works (visual guide)
- High Performance Browser Networking (free) — hpbn.co
- Cloudflare Learning Center — cloudflare.com/learning

---

## 3 — ENVIRONMENT, CONFIGURATION & SECRETS

### 3.1 Environment Variables
- **`.env`** — Default environment variables (often committed for defaults, never secrets).
- **`.env.local`** — Local overrides, **never committed** to git. Your personal API keys, DB URLs.
- **`.env.development`**, **`.env.staging`**, **`.env.production`** — Per-environment configs.
- **Load order:** Framework-specific. Next.js: `.env` → `.env.local` → `.env.[mode]` → `.env.[mode].local`.
- **`NEXT_PUBLIC_` prefix** (Next.js): Exposes variable to the browser. Without it, server-only.
- **`VITE_` prefix** (Vite): Same concept.

### 3.2 Secrets Management (Production)
- **Never** store secrets in code or `.env` files in production.
- Use: AWS Secrets Manager, HashiCorp Vault, GCP Secret Manager, Doppler, Infisical.
- **12-Factor App methodology:** Config stored in environment, not code.
- **Rotation:** Secrets should be rotatable without redeployment.

### 3.3 Feature Flags
- Runtime configuration that toggles features without deployment.
- Tools: LaunchDarkly, Unleash, PostHog, Statsig.
- Used for canary releases, A/B testing, kill switches.

**Resources:**
- 12factor.net (the bible of app configuration)
- Doppler docs (modern secrets management)
- Next.js Environment Variables docs

---

## 4 — VERSION CONTROL & COLLABORATION (Git in the Real World)

### 4.1 Beyond `git add/commit/push`
- **Branching strategies:** Git Flow, GitHub Flow, Trunk-Based Development.
- **Conventional Commits:** `feat:`, `fix:`, `chore:`, `breaking:` — enables auto-changelogs.
- **Pull Request etiquette:** Small PRs, clear descriptions, link to ticket, screenshots for UI.
- **Code Review:** What to look for — logic errors, security, performance, readability.
- **Merge vs Rebase vs Squash:** When to use each. Companies have opinions.
- **Monorepos:** Turborepo, Nx. Multiple apps/packages in one repo. How they share code.
- **`.gitignore`:** What to exclude (node_modules, .env.local, build artifacts, OS files).
- **Git hooks:** Pre-commit (lint, format), pre-push (tests). Tools: Husky, lint-staged.

**Resources:**
- Atlassian Git Tutorials — atlassian.com/git/tutorials
- *"Pro Git"* (free) — git-scm.com/book
- Conventional Commits — conventionalcommits.org

---

## 5 — SYSTEM DESIGN (The Core Skill of 2026)

> This is the single most important section. AI writes code; you design systems.

### 5.1 Fundamentals
- **Client-Server Architecture:** Browser → API → Database. The foundation.
- **Monolith vs Microservices vs Modular Monolith:** Trade-offs at each scale.
- **Stateless vs Stateful Services:**
  - Stateless: Any instance can handle any request (API servers). Scale horizontally.
  - Stateful: Instance holds data in memory (WebSocket servers, game servers). Need sticky sessions or shared state.
- **Horizontal vs Vertical Scaling:** Add more machines vs bigger machine.
- **CAP Theorem:** Consistency, Availability, Partition Tolerance — pick two. Understand *why*.
- **ACID vs BASE:** Strong consistency (SQL) vs eventual consistency (NoSQL).

### 5.2 Databases — Choosing the Right One
| Type | Examples | Use When |
|------|----------|----------|
| Relational (SQL) | PostgreSQL, MySQL | Structured data, joins, transactions, ACID |
| Document | MongoDB, Firestore | Flexible schema, nested objects, rapid prototyping |
| Key-Value | Redis, DynamoDB | Caching, sessions, high-speed lookups |
| Wide-Column | Cassandra, ScyllaDB | Time-series, massive write throughput |
| Graph | Neo4j, Amazon Neptune | Social networks, recommendation engines, relationship-heavy data |
| Vector | Pinecone, Weaviate, pgvector | AI embeddings, semantic search, RAG |
| Search | Elasticsearch, Meilisearch | Full-text search, fuzzy matching, faceted filtering |

**What you must know:**
- **Indexing:** B-tree vs hash vs GIN. Why a missing index makes your app slow.
- **N+1 query problem:** ORM fetching related records one-by-one instead of in batch.
- **Connection pooling:** PgBouncer, Prisma connection pool. Why you can't open 10,000 DB connections.
- **Migrations:** Schema changes tracked in code (Prisma Migrate, Flyway, Alembic). Never modify production DB by hand.
- **Read Replicas:** Scale reads separately from writes.
- **Sharding:** Splitting data across multiple databases by key (user_id, region).

### 5.3 Caching Strategies
- **Cache-Aside (Lazy Loading):** App checks cache → miss → query DB → populate cache.
- **Write-Through:** Write to cache and DB simultaneously.
- **Write-Behind:** Write to cache, async write to DB.
- **TTL (Time To Live):** When cached data expires.
- **Cache Invalidation:** The hardest problem. Know the strategies.
- **Layers:** Browser cache → CDN cache → API cache (Redis) → DB query cache.

### 5.4 Message Queues & Event-Driven Architecture
- **Why queues:** Decouple services, handle traffic spikes, retry failed jobs.
- **Tools:** RabbitMQ, Amazon SQS, Apache Kafka, Redis Streams, BullMQ.
- **Pub/Sub:** Publishers send events → Subscribers react. Google Pub/Sub, Kafka topics, Redis Pub/Sub.
- **Event Sourcing:** Store *events* instead of current state. Rebuild state by replaying events.
- **CQRS (Command Query Responsibility Segregation):** Separate read and write models.
- **Dead Letter Queues (DLQ):** Where failed messages go for investigation.
- **Idempotency:** Processing the same message twice should produce the same result.

### 5.5 Real-Time Systems
- **WebSockets:** Persistent connections for chat, live dashboards, collaborative editing.
- **Server-Sent Events (SSE):** Server pushes updates (simpler than WebSockets, one-directional).
- **Long Polling:** Client repeatedly asks "anything new?" (fallback pattern).
- **Real-Time Databases:** Firebase Realtime DB, Supabase Realtime (Postgres CDC).
- **Conflict Resolution (CRDTs):** For collaborative editing (Google Docs-style). Yjs, Automerge.
- **Presence:** Showing who's online. Needs heartbeats + TTL.

### 5.6 Real-Time Distributed Graph
- Processing graph-structured data (social connections, dependency trees) across multiple nodes.
- **Use cases:** Social feed ranking, fraud detection, recommendation engines.
- **Tools:** Apache Giraph, Pregel model, Amazon Neptune, Dgraph.
- **Why it matters:** When your AI builds a social feature, you must know the data model is a graph, not a table.

### 5.7 API Design
- **REST:** Resources, HTTP verbs, status codes, pagination, filtering, HATEOAS.
- **GraphQL:** Single endpoint, client asks for exactly what it needs. Resolvers, schemas, N+1 in GraphQL.
- **tRPC:** Type-safe APIs without schema definition (TypeScript end-to-end).
- **API Versioning:** URL (`/v1/`), header, or query param. Breaking vs non-breaking changes.
- **Rate Limiting:** Protect your API. Token bucket, sliding window. Return `429 Too Many Requests`.
- **API Gateway:** Single entry point. Authentication, rate limiting, routing. Kong, AWS API Gateway.
- **OpenAPI/Swagger:** Machine-readable API documentation. AI can generate clients from this.
- **Webhooks:** "Don't call us, we'll call you." Your app receives HTTP callbacks when events happen in external services.

### 5.8 Distributed Tracing Infrastructure
- **Problem:** In microservices, one request touches 10+ services. How do you debug?
- **Trace ID:** Unique identifier propagated across all services for a single request.
- **Spans:** Each service creates a span (start time, duration, metadata).
- **Tools:** OpenTelemetry (standard), Jaeger, Zipkin, Datadog APM, Honeycomb.
- **Correlation:** Connecting logs, metrics, and traces with a shared trace ID.
- **Why you care:** When AI writes microservice code, you must ensure trace propagation isn't broken.

### 5.9 Stateless vs Stateful Data Processing
- **Stateless Processing:** Each event processed independently. Easy to scale. (e.g., transform and forward a log line)
- **Stateful Processing:** Need context across events. Windowed aggregations, sessionization. (e.g., "count clicks per user in last 5 minutes")
- **Stream Processing:** Apache Kafka Streams, Apache Flink, AWS Kinesis. Real-time stateful computation.
- **Batch Processing:** Process accumulated data periodically. Hadoop, Spark, dbt.
- **Lambda Architecture:** Batch + stream layers combined.
- **Checkpointing:** Saving state periodically so processing can resume after failure.

**Resources:**
- *"Designing Data-Intensive Applications"* — Martin Kleppmann (**THE** system design book)
- *"System Design Interview Vol 1 & 2"* — Alex Xu
- ByteByteGo Newsletter — blog.bytebytego.com
- system-design-primer (GitHub) — github.com/donnemartin/system-design-primer
- OpenTelemetry docs — opentelemetry.io
- Martin Fowler's Architecture Blog — martinfowler.com

---

## 6 — AUTHENTICATION & AUTHORIZATION

### 6.1 Authentication (Who are you?)
- **Session-based:** Server stores session, client sends cookie. Simple, stateful.
- **JWT (JSON Web Tokens):** Stateless tokens. Access token (short-lived) + Refresh token (long-lived).
- **OAuth 2.0:** Delegated authorization framework. Authorization Code flow, PKCE.
- **OpenID Connect (OIDC):** Identity layer on top of OAuth 2.0. ID tokens.
- **SSO (Single Sign-On):** One login for multiple apps. SAML (enterprise), OIDC (modern).
- **Passkeys / WebAuthn:** Passwordless future. Biometric or hardware key authentication.
- **MFA (Multi-Factor Authentication):** TOTP (authenticator apps), SMS (weak), hardware keys (strongest).
- **Magic Links:** Email-based passwordless login.

### 6.2 Authorization (What can you do?)
- **RBAC (Role-Based Access Control):** User → Role → Permissions. (Admin, Editor, Viewer)
- **ABAC (Attribute-Based Access Control):** Rules based on attributes (department, time, location).
- **ReBAC (Relationship-Based Access Control):** "Can user X access document Y because they're in org Z?" Google Zanzibar model.
- **Row-Level Security (RLS):** Database enforces who can see which rows. Supabase uses this heavily.
- **API Scopes:** OAuth scopes limit what a token can do.

### 6.3 Auth Providers (Don't Build Auth Yourself)
- Clerk, Auth0, Supabase Auth, Firebase Auth, NextAuth.js / Auth.js, Lucia, Kinde.

**Resources:**
- OAuth 2.0 Simplified — oauth.com
- JWT.io (jwt debugger and docs)
- *"API Security in Action"* — Neil Madden
- Zanzibar paper (Google) — research.google/pubs/pub48190

---

## 7 — FRONTEND KNOWLEDGE

> You're not writing CSS — but you must understand what you're telling AI to build.

### 7.1 Core Concepts
- **DOM (Document Object Model):** Tree structure of a webpage. Virtual DOM (React) vs direct DOM.
- **Rendering Patterns:**
  - **CSR (Client-Side Rendering):** Browser downloads JS, renders everything client-side. SPA. Slower initial load.
  - **SSR (Server-Side Rendering):** Server renders HTML, sends to browser. Fast initial load, SEO-friendly.
  - **SSG (Static Site Generation):** HTML generated at build time. Fastest. For content that doesn't change per-request.
  - **ISR (Incremental Static Regeneration):** SSG + revalidation. Next.js specialty.
  - **RSC (React Server Components):** Components run on the server, stream HTML. The 2024+ default in Next.js.
  - **Streaming SSR:** Server sends HTML in chunks as components resolve.
- **Hydration:** Making server-rendered HTML interactive by attaching JS event handlers.
- **Bundle Size:** Why it matters (performance). Code splitting, tree shaking, lazy loading.

### 7.2 State Management
- **Local State:** `useState`, component-level.
- **Global State:** Zustand, Jotai, Redux Toolkit, Context API.
- **Server State:** TanStack Query (React Query), SWR. Caching server data on the client.
- **URL State:** Query params as state. Shareable, bookmarkable.
- **Form State:** React Hook Form, Zod for validation.

### 7.3 Performance
- **Core Web Vitals:** LCP (Largest Contentful Paint), FID/INP (Interaction to Next Paint), CLS (Cumulative Layout Shift).
- **Image Optimization:** WebP/AVIF formats, responsive images, lazy loading, blur placeholders.
- **Font Loading:** `font-display: swap`, preloading, variable fonts.
- **Lighthouse:** Google's audit tool. Understand its metrics.

### 7.4 Accessibility (a11y)
- Semantic HTML, ARIA attributes, keyboard navigation, screen reader support.
- WCAG 2.1 AA is the standard target.
- Why it matters: legal requirements (ADA), morality, and better UX for everyone.

### 7.5 UI Component Systems
- Tailwind CSS, shadcn/ui, Radix UI, Headless UI, Material UI, Chakra UI.
- **Design Tokens:** Systematic color, spacing, typography values. Design ↔ code bridge.
- **Design Systems:** Company-wide component libraries. Storybook for documentation.

**Resources:**
- web.dev (Google's web development resource)
- patterns.dev (rendering and design patterns)
- Next.js Documentation — nextjs.org/docs
- *"Refactoring UI"* — Adam Wathan & Steve Schoger

---

## 8 — BACKEND KNOWLEDGE

### 8.1 Frameworks (what AI is writing for you)
- **Node.js:** Express, Fastify, Hono, Nest.js.
- **Python:** FastAPI, Django, Flask.
- **Go:** Gin, Fiber, standard library.
- **Rust:** Actix, Axum.
- You pick the framework; AI writes the handlers.

### 8.2 Architecture Patterns
- **MVC (Model-View-Controller):** Classic. Rails, Laravel, Django.
- **Service Layer:**  Controllers → Services → Repositories → Database.
- **Clean Architecture / Hexagonal:** Domain logic isolated from infrastructure. Ports and adapters.
- **Serverless Functions:** AWS Lambda, Vercel Functions, Cloudflare Workers. Stateless, event-driven, pay-per-invocation.
- **Edge Computing:** Code runs near the user. Cloudflare Workers, Vercel Edge Functions, Deno Deploy.

### 8.3 Background Jobs & Scheduling
- **Job Queues:** BullMQ (Redis-based), Celery (Python), Sidekiq (Ruby).
- **Cron Jobs:** Scheduled tasks. `0 */6 * * *` = every 6 hours. Cron syntax.
- **Use Cases:** Email sending, image processing, report generation, data syncing.
- **Retries & Backoff:** Exponential backoff with jitter. Don't hammer a failing service.

### 8.4 File Storage & Uploads
- **Object Storage:** AWS S3, Google Cloud Storage, Cloudflare R2.
- **Pre-signed URLs:** Client uploads directly to S3, bypassing your server.
- **CDN for Assets:** Serve images/videos from edge locations.
- **Image Processing:** Sharp (Node.js), Imgproxy, Cloudinary, Uploadthing.

### 8.5 Email & Notifications
- **Transactional Email:** Resend, SendGrid, Postmark, AWS SES.
- **Push Notifications:** Firebase Cloud Messaging, OneSignal.
- **SMS:** Twilio, Vonage.
- **In-App Notifications:** Novu, Knock.

**Resources:**
- Roadmap.sh (backend roadmap) — roadmap.sh/backend
- *"Clean Architecture"* — Robert C. Martin
- AWS Well-Architected Framework — docs.aws.amazon.com

---

## 9 — DATABASES IN DEPTH

### 9.1 ORM & Query Builders
- **Prisma** (Node.js): Schema-first, type-safe, migrations. The most common in modern JS/TS stacks.
- **Drizzle** (Node.js): Lighter, SQL-closer, type-safe.
- **SQLAlchemy** (Python), **GORM** (Go).
- **When ORMs hurt:** Complex queries, bulk operations, performance-critical paths. Know when to write raw SQL.

### 9.2 Data Modeling
- **Normalization (1NF, 2NF, 3NF):** Reduce redundancy. Understand when to denormalize for performance.
- **Junction Tables:** Many-to-many relationships.
- **Soft Deletes:** `deleted_at` timestamp instead of actually deleting rows.
- **Audit Trails:** `created_at`, `updated_at`, `created_by`. Who changed what, when.
- **UUIDs vs Auto-Increment IDs:** UUIDs are harder to guess (security), auto-inc is simpler. ULID/CUID2 for sortable unique IDs.
- **JSON columns:** PostgreSQL JSONB. When to use vs proper relations.

### 9.3 Database Operations
- **Backups:** Automated daily backups. Point-in-time recovery.
- **Migrations:** Forward and rollback. Never hand-edit production schemas.
- **Connection Strings:** `postgresql://user:password@host:5432/dbname`. Know the format.
- **Seeds:** Prepopulating databases with test or default data.

**Resources:**
- Prisma docs — prisma.io/docs
- *"SQL Performance Explained"* — Markus Winand
- Use The Index, Luke — use-the-index-luke.com

---

## 10 — DEVOPS, CI/CD & INFRASTRUCTURE

### 10.1 Containers
- **Docker:** Package your app + dependencies into an image. `Dockerfile` → image → container.
- **Docker Compose:** Run multiple containers locally (app + database + redis).
- **Key Concepts:** Layers, multi-stage builds, volumes, networking between containers, `.dockerignore`.
- **Why it matters:** "Works on my machine" → "Works everywhere."

### 10.2 Container Orchestration
- **Kubernetes (K8s):** For large-scale. Pods, Services, Deployments, Ingress, ConfigMaps, Secrets.
- You don't need to be a K8s expert, but understand: what a pod is, how services discover each other, how scaling works, what a Helm chart is.
- **Simpler Alternatives:** Docker Swarm, AWS ECS, Fly.io, Railway.

### 10.3 CI/CD Pipelines
- **Continuous Integration:** Every push triggers: lint → test → build. Catch errors early.
- **Continuous Deployment:** Auto-deploy to staging/production after CI passes.
- **Tools:** GitHub Actions, GitLab CI, CircleCI, Jenkins.
- **Pipeline steps:** Checkout → Install deps → Lint → Type check → Unit tests → Integration tests → Build → Deploy.
- **Artifacts:** Build outputs stored for deployment.

### 10.4 Infrastructure as Code (IaC)
- **Terraform:** Define cloud infrastructure in code. Reproducible, version-controlled.
- **Pulumi:** IaC using real programming languages.
- **AWS CDK:** IaC for AWS in TypeScript/Python.
- **Why it matters:** Never click through cloud consoles to set up production. Everything in code.

### 10.5 Hosting & Deployment
| Platform | Best For |
|----------|----------|
| Vercel | Next.js, frontend, serverless |
| Netlify | Static sites, Jamstack |
| Railway | Full-stack, databases included |
| Fly.io | Containers globally distributed |
| AWS (EC2, ECS, Lambda) | Enterprise, full control |
| GCP / Azure | Enterprise alternatives |
| Cloudflare Workers | Edge computing, ultra-low latency |
| Supabase | Backend-as-a-service (Postgres + Auth + Storage + Realtime) |
| PlanetScale / Neon | Serverless databases |

### 10.6 Domains & DNS (Production)
- Buy domain → Point nameservers → Configure A/CNAME records → SSL certificate.
- Subdomains: `api.app.com`, `admin.app.com`, `staging.app.com`.
- `www` vs non-`www`: Pick one, redirect the other.

**Resources:**
- *"Docker Deep Dive"* — Nigel Poulton
- GitHub Actions documentation
- Terraform tutorials — learn.hashicorp.com
- DevOps Roadmap — roadmap.sh/devops

---

## 11 — SECURITY (Non-Negotiable)

### 11.1 OWASP Top 10 (Know Every One)
1. **Broken Access Control:** Users accessing things they shouldn't. Always check permissions server-side.
2. **Cryptographic Failures:** Storing passwords in plain text, using HTTP, weak encryption.
3. **Injection:** SQL injection, XSS, command injection. Parameterized queries, input sanitization.
4. **Insecure Design:** Security flaws in architecture, not just implementation.
5. **Security Misconfiguration:** Default credentials, exposed debug endpoints, overly permissive CORS.
6. **Vulnerable Components:** Outdated npm packages with known CVEs. `npm audit`.
7. **Authentication Failures:** Weak passwords, no rate limiting on login, broken session management.
8. **Data Integrity Failures:** Unsigned updates, insecure CI/CD pipelines, supply chain attacks.
9. **Logging Failures:** Not logging security events. Not alerting on anomalies.
10. **SSRF (Server-Side Request Forgery):** Attacker tricks your server into making requests to internal services.

### 11.2 Practical Security
- **HTTPS everywhere.** No exceptions.
- **Content Security Policy (CSP):** Prevent XSS by controlling what scripts can run.
- **CSRF tokens:** Prevent cross-site request forgery.
- **Rate Limiting:** On login, signup, password reset, API endpoints.
- **Input Validation:** Server-side. Never trust the client. Zod, Joi, Pydantic.
- **Password Hashing:** bcrypt, scrypt, argon2. Never MD5/SHA for passwords.
- **Dependency Scanning:** Snyk, GitHub Dependabot, npm audit.
- **Principle of Least Privilege:** Every user, service, and API key gets minimum necessary permissions.
- **Supply Chain Security:** Lock files (`package-lock.json`), audit dependencies, use `--ignore-scripts` cautiously.

### 11.3 Data Privacy
- **GDPR** (EU), **CCPA** (California): User data rights. Right to delete, right to export.
- **PII (Personally Identifiable Information):** Encrypt at rest and in transit.
- **Data Retention Policies:** Don't keep data longer than needed.

**Resources:**
- OWASP.org — owasp.org/www-project-top-ten
- *"Web Application Security"* — Andrew Hoffman
- PortSwigger Web Security Academy (free) — portswigger.net/web-security
- OWASP Cheat Sheet Series — cheatsheetseries.owasp.org

---

## 12 — OBSERVABILITY & MONITORING

### 12.1 The Three Pillars
- **Logs:** Structured logging (JSON). What happened. Tools: Datadog, Logtail, Axiom, ELK Stack.
- **Metrics:** Numerical measurements over time. CPU, memory, request latency, error rate. Tools: Prometheus, Grafana, Datadog.
- **Traces:** Request journey across services (see Section 5.8). Tools: OpenTelemetry, Jaeger, Honeycomb.

### 12.2 Alerting
- **SLIs (Service Level Indicators):** Measured metrics (latency, availability).
- **SLOs (Service Level Objectives):** Targets (99.9% availability).
- **SLAs (Service Level Agreements):** Contractual promises with penalties.
- **PagerDuty, OpsGenie:** On-call rotation and incident management.
- **Alert Fatigue:** Too many alerts = ignored alerts. Alert on symptoms, not causes.

### 12.3 Error Tracking
- Sentry, Bugsnag, LogRocket. Capture frontend and backend errors with context.
- **Source Maps:** Map minified production JS errors back to original code.

### 12.4 Application Performance Monitoring (APM)
- Slow query detection, endpoint latency, dependency maps.
- Datadog APM, New Relic, Elastic APM.

**Resources:**
- *"Observability Engineering"* — Charity Majors, Liz Fong-Jones
- OpenTelemetry documentation — opentelemetry.io/docs
- SRE Book (free from Google) — sre.google/sre-book/table-of-contents

---

## 13 — TESTING STRATEGY

> AI writes the tests; you decide *what* to test.

### 13.1 Test Pyramid
- **Unit Tests:** Test one function/module in isolation. Fast. Lots of them.
- **Integration Tests:** Test components working together (API + DB).
- **End-to-End (E2E) Tests:** Test full user flows (click button → see result). Playwright, Cypress.
- **Fewer E2E, more unit.** E2E is slow and brittle.

### 13.2 Testing Concepts
- **Mocking:** Replace real dependencies with fake ones. `jest.mock()`, MSW (Mock Service Worker).
- **Fixtures:** Predefined test data.
- **Snapshot Testing:** Capture output, compare to last known good state.
- **Contract Testing:** Verify API producer and consumer agree on schema. Pact.
- **Load Testing:** How does your system handle 10,000 concurrent users? k6, Artillery, Locust.
- **Chaos Engineering:** Deliberately break things to test resilience. Netflix Chaos Monkey.

### 13.3 What to Test (Decision Framework)
- **Always test:** Business logic, payment flows, authentication, authorization, data transformations.
- **Maybe test:** UI layout, third-party integrations (mock them).
- **Don't test:** Framework internals, trivial getters/setters.

**Resources:**
- *"Testing JavaScript"* — Kent C. Dodds (testingjavascript.com)
- Playwright docs — playwright.dev
- Martin Fowler's Test Pyramid — martinfowler.com/articles/practical-test-pyramid.html

---

## 14 — AI INTEGRATION & LLM-ERA ARCHITECTURE

### 14.1 How LLMs Work (Conceptual)
- **Tokens:** Text broken into chunks. Models have context windows (8K, 128K, 1M+).
- **Temperature:** Randomness in output. 0 = deterministic, 1 = creative.
- **System Prompts:** Instructions that shape behavior.
- **Few-Shot Prompting:** Give examples of desired input → output.
- **Chain of Thought:** Ask the model to reason step-by-step.
- **Function Calling / Tool Use:** LLM outputs structured data that triggers code execution.
- **Streaming:** Token-by-token output for real-time UX.

### 14.2 RAG (Retrieval-Augmented Generation)
- **Why:** LLMs don't know your data. RAG injects relevant context from your database.
- **Pipeline:** User query → Embed query → Vector search → Retrieve chunks → Inject into prompt → LLM generates answer.
- **Embedding Models:** OpenAI Ada, Cohere Embed, open-source (Nomic, BGE).
- **Vector Databases:** Pinecone, Weaviate, Qdrant, pgvector, ChromaDB.
- **Chunking Strategies:** Fixed size, semantic, recursive. How you split documents matters enormously.
- **Reranking:** After retrieval, reorder results by relevance. Cohere Rerank, cross-encoders.

### 14.3 AI Agent Architectures
- **Tool-Using Agents:** LLM decides which tool to call (search, calculate, query DB, call API).
- **Multi-Agent Systems:** Multiple specialized agents collaborating. CrewAI, AutoGen, LangGraph.
- **Planning:** LLM breaks a task into steps, executes sequentially or in parallel.
- **Memory:** Short-term (conversation), long-term (vector store), episodic (past interactions).
- **Guardrails:** Input/output validation to prevent hallucination, toxicity, prompt injection.

### 14.4 Prompt Engineering for Development
- **System prompts for code generation:** Specify framework, style, patterns, constraints.
- **Context window management:** What to include, what to summarize, what to omit.
- **Iterative refinement:** Start broad, narrow down. "Generate a NextJS API route" → "Add rate limiting" → "Add error handling with Sentry."

### 14.5 AI APIs & SDKs
- OpenAI API, Anthropic API, Google Gemini API, Groq, Together.ai, Replicate.
- **Vercel AI SDK:** Unified interface for multiple AI providers. Streaming, tool calling.
- **LangChain / LlamaIndex:** Orchestration frameworks for complex AI workflows.
- **Prompt caching, batching, retries:** Production concerns for AI features.

### 14.6 Cost & Performance
- **Token counting:** Know how to estimate costs. Tiktoken.
- **Caching responses:** Same query = cached answer. Saves money.
- **Model selection:** GPT-4 for reasoning, GPT-3.5/Claude Haiku for simple tasks. Route intelligently.
- **Fine-tuning vs RAG vs Prompt Engineering:** When each is appropriate.

**Resources:**
- *"Building LLM Apps"* — Learn by doing on Vercel AI SDK docs
- Anthropic Prompt Engineering Guide — docs.anthropic.com
- LangChain docs — docs.langchain.com
- Pinecone Learning Center — pinecone.io/learn
- Latent Space Podcast — latent.space

---

## 15 — PAYMENT & BILLING SYSTEMS

### 15.1 Payment Processors
- **Stripe:** The default. Checkout, subscriptions, invoicing, Connect (marketplace payments).
- **LemonSqueezy:** Merchant of record (handles tax for you).
- **Paddle:** Similar merchant of record.

### 15.2 Concepts
- **Idempotency Keys:** Prevent double charges. Send a unique key with each payment request.
- **Webhooks:** Stripe sends events to your server (payment succeeded, subscription cancelled). **You must handle these reliably.**
- **Subscription Lifecycle:** Trial → Active → Past Due → Cancelled → Expired. Handle every state.
- **PCI Compliance:** Never handle card numbers directly. Use Stripe Elements / Checkout.
- **Proration:** Charging proportionally when changing plans mid-cycle.
- **Tax Calculation:** Stripe Tax, TaxJar. VAT, sales tax per jurisdiction.

**Resources:**
- Stripe Documentation (gold standard) — stripe.com/docs
- *"Subscription Billing Best Practices"* on Stripe blog

---

## 16 — DATA & ANALYTICS

### 16.1 Event Tracking
- **Product Analytics:** PostHog, Mixpanel, Amplitude. Track user actions (page view, button click, signup).
- **Event Schema:** Consistent naming. `user.signed_up`, `purchase.completed`. Past tense, dot-separated.
- **UTM Parameters:** Track marketing campaign effectiveness. `utm_source`, `utm_medium`, `utm_campaign`.

### 16.2 Data Pipeline
- **ETL (Extract, Transform, Load):** Pull data → clean it → store in warehouse.
- **ELT:** Load raw data first, transform in warehouse. Modern approach.
- **Data Warehouses:** BigQuery, Snowflake, Redshift. Optimized for analytics queries.
- **dbt (data build tool):** Transform data in warehouse using SQL. Version-controlled analytics.
- **Tools:** Airbyte (data connectors), Fivetran, Apache Airflow (orchestration).

### 16.3 Privacy-First Analytics
- Cookie-free analytics: Plausible, Fathom, Umami.
- Server-side tracking: More reliable, privacy-compliant.
- Consent management: Cookie banners, CMP (Consent Management Platform).

**Resources:**
- PostHog docs — posthog.com/docs
- dbt docs — docs.getdbt.com
- *"Fundamentals of Data Engineering"* — Joe Reis & Matt Housley

---

## 17 — MOBILE DEVELOPMENT KNOWLEDGE

### 17.1 Cross-Platform
- **React Native:** JavaScript/TypeScript. Expo for easiest setup.
- **Flutter:** Dart language. Google's toolkit. Beautiful UIs.
- **Capacitor:** Wrap web apps in native shell. Ionic.

### 17.2 Mobile-Specific Concepts
- **App Store / Play Store:** Review processes, guidelines, rejection reasons.
- **Push Notifications:** Requires platform-specific setup (APNs for iOS, FCM for Android).
- **Deep Links / Universal Links:** URLs that open specific screens in your app.
- **Offline-First:** Apps should work without internet. Local SQLite, sync when online.
- **App Signing & Certificates:** Code signing for iOS, keystores for Android.
- **OTA (Over-The-Air) Updates:** Update JS bundle without app store review. Expo Updates, CodePush.

**Resources:**
- Expo Documentation — docs.expo.dev
- React Native docs — reactnative.dev
- Flutter docs — flutter.dev

---

## 18 — SOFT SKILLS & COMMUNICATION

### 18.1 Technical Communication
- **Writing Design Docs:** Problem → Proposal → Alternatives Considered → Trade-offs → Decision.
- **Bug Reports:** Steps to reproduce, expected behavior, actual behavior, environment.
- **Status Updates:** What I did, what I'm doing, what's blocking me.
- **Demos:** Show, don't tell. Screen recordings. Loom, Screen Studio.

### 18.2 Estimation & Planning
- **Break down work:** Big task → smaller tasks → estimate each.
- **T-shirt sizing:** XS, S, M, L, XL for rough estimates.
- **Scope creep:** Say "that's a separate ticket" diplomatically.
- **Technical debt communication:** Explain *business impact* of tech debt, not just technical details.

### 18.3 Working with AI (Meta-Skill)
- **Prompt decomposition:** Break complex asks into sequential prompts.
- **Context management:** What to tell AI, what to keep in files, when to start fresh.
- **Verification:** Always review AI output for correctness, security, and edge cases.
- **AI is your pair programmer, not your replacement.** You own the architecture; it writes the implementation.

**Resources:**
- *"Staff Engineer"* — Will Larson (staffeng.com)
- *"The Pragmatic Programmer"* — David Thomas & Andrew Hunt
- Write useful docs — diataxis.fr (documentation framework)

---

## 19 — PROJECT ARCHITECTURE PATTERNS (Copy-Paste Mental Models)

### 19.1 SaaS Starter Kit
```
├── app/                    # Next.js App Router
│   ├── (auth)/             # Auth routes (login, signup)
│   ├── (dashboard)/        # Protected routes
│   ├── api/                # API routes
│   │   ├── webhooks/       # Stripe, Clerk webhooks
│   │   └── trpc/           # tRPC router
│   └── layout.tsx          # Root layout
├── components/             # Shared UI components
├── lib/                    # Utilities, configs
│   ├── db.ts               # Database client (Prisma)
│   ├── auth.ts             # Auth config
│   ├── stripe.ts           # Stripe client
│   └── email.ts            # Email client
├── prisma/
│   └── schema.prisma       # Database schema
├── .env                    # Default env vars
├── .env.local              # Local secrets (git-ignored)
└── docker-compose.yml      # Local dev services
```

### 19.2 Microservices Architecture
```
├── gateway/                # API Gateway (Kong/custom)
├── services/
│   ├── user-service/       # User management
│   ├── order-service/      # Order processing
│   ├── payment-service/    # Payment handling
│   ├── notification-svc/   # Email, SMS, push
│   └── search-service/     # Elasticsearch
├── shared/
│   ├── proto/              # Protobuf definitions (gRPC)
│   └── events/             # Event schemas
├── infrastructure/
│   ├── terraform/          # IaC
│   ├── k8s/                # Kubernetes manifests
│   └── docker/             # Dockerfiles
└── .github/workflows/      # CI/CD
```

---

## 20 — THE LEARNING PATH (Ordered)

### Phase 1: Foundation (Week 1-2)
1. Read **12factor.net** cover to cover
2. Understand **DNS, HTTP, HTTPS, REST APIs**
3. Learn **Git** workflow (branching, PRs, conventional commits)
4. Understand **.env files** and secrets management
5. Learn **Docker basics** (Dockerfile, docker-compose)

### Phase 2: System Thinking (Week 3-5)
6. Read **"Designing Data-Intensive Applications"** (at least chapters 1-9)
7. Study **system design** patterns (ByteByteGo, Alex Xu books)
8. Understand **SQL databases** deeply (PostgreSQL, indexing, migrations)
9. Learn **caching** (Redis) and **message queues** (BullMQ/Kafka basics)
10. Study **authentication** flows (OAuth, JWT, sessions)

### Phase 3: Production Readiness (Week 6-8)
11. Understand **CI/CD pipelines** (GitHub Actions)
12. Learn **monitoring and observability** (logs, metrics, traces)
13. Study **OWASP Top 10** thoroughly
14. Understand **API design** (REST, GraphQL, tRPC, webhooks)
15. Learn **testing strategy** (what to test, test pyramid)

### Phase 4: AI-Era Skills (Week 9-12)
16. Understand **LLM fundamentals** (tokens, prompting, function calling)
17. Learn **RAG architecture** and vector databases
18. Study **AI agent patterns** and tool calling
19. Learn **payment integration** patterns (Stripe)
20. Study **real-time systems** (WebSockets, SSE, CRDTs)

### Phase 5: Ongoing
21. Read **architecture blogs** weekly (Martin Fowler, ByteByteGo, InfoQ)
22. Practice **system design** by designing systems verbally/on paper
23. Build projects using **AI as your coder** — you architect, AI implements
24. Contribute to **open-source** for exposure to real codebases

---

## MASTER RESOURCE LIST

| Category | Resource | Type |
|----------|----------|------|
| System Design | *Designing Data-Intensive Applications* — Kleppmann | Book |
| System Design | ByteByteGo — blog.bytebytego.com | Newsletter |
| System Design | system-design-primer (GitHub) | Free Guide |
| System Design | *System Design Interview* — Alex Xu (Vol 1 & 2) | Book |
| Engineering Orgs | *An Elegant Puzzle* — Will Larson | Book |
| Engineering Orgs | *The Staff Engineer's Path* — Tanya Reilly | Book |
| Security | OWASP Top 10 — owasp.org | Reference |
| Security | PortSwigger Academy | Free Course |
| Networking | High Performance Browser Networking — hpbn.co | Free Book |
| DevOps | Roadmap.sh — roadmap.sh | Visual Guide |
| Frontend | web.dev | Google Docs |
| Frontend | patterns.dev | Free Guide |
| Backend | *Clean Architecture* — Robert C. Martin | Book |
| Databases | Use The Index, Luke — use-the-index-luke.com | Free Guide |
| AI/LLM | Anthropic Prompt Engineering Guide | Official Docs |
| AI/LLM | Vercel AI SDK Docs | Official Docs |
| AI/LLM | Latent Space Podcast — latent.space | Podcast |
| SRE/Observability | Google SRE Book — sre.google | Free Book |
| Communication | diataxis.fr | Documentation Framework |
| General | *The Pragmatic Programmer* — Thomas & Hunt | Book |
| Product | Shape Up — basecamp.com/shapeup | Free Book |
| Configuration | 12factor.net | Manifesto |
| Testing | *Testing JavaScript* — Kent C. Dodds | Course |

---

**The bottom line:** In 2026, your job is not to write `if` statements. Your job is to understand the *system* — how data flows, how users authenticate, how services communicate, how failures propagate, how money moves, and how to tell AI exactly what to build within that system. This document is your map. The code is AI's job. The architecture is yours.
