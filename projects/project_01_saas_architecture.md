# Project 01 — SaaS Platform Architecture

> **Design a production-ready SaaS project management tool** (similar to Linear, Notion, or Asana). This project integrates nearly every concept from the curriculum: authentication, multi-tenancy, billing, real-time updates, API design, and infrastructure.

---

## System Overview

A B2B project management SaaS where teams can create workspaces, organize projects, track tasks, collaborate in real-time, and manage billing through self-service subscriptions.

---

## System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        CDN (Cloudflare)                          │
│              Static assets, edge caching, DDoS protection       │
└───────────────────────────┬─────────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────────┐
│                     Next.js Application                          │
│                     (Vercel / Self-hosted)                       │
│                                                                  │
│  ┌──────────────────┐  ┌────────────────┐  ┌────────────────┐  │
│  │   React Frontend │  │  API Routes    │  │ Server Actions │  │
│  │                  │  │  (/api/*)      │  │                │  │
│  │  - Dashboard     │  │  - REST/tRPC   │  │  - Mutations   │  │
│  │  - Project board │  │  - Webhooks    │  │  - Form actions│  │
│  │  - Settings      │  │  - Integrations│  │                │  │
│  │  - Billing       │  │               │  │                │  │
│  └──────────────────┘  └────────┬───────┘  └───────┬────────┘  │
│                                 │                   │           │
│                    ┌────────────▼───────────────────▼──┐        │
│                    │        Service Layer               │        │
│                    │                                    │        │
│                    │  ┌────────────┐ ┌──────────────┐  │        │
│                    │  │ Auth       │ │ Projects     │  │        │
│                    │  │ Module     │ │ Module       │  │        │
│                    │  ├────────────┤ ├──────────────┤  │        │
│                    │  │ Billing    │ │ Notifications│  │        │
│                    │  │ Module     │ │ Module       │  │        │
│                    │  ├────────────┤ ├──────────────┤  │        │
│                    │  │ Teams      │ │ Integrations │  │        │
│                    │  │ Module     │ │ Module       │  │        │
│                    │  └────────────┘ └──────────────┘  │        │
│                    └──────────────┬─────────────────────┘        │
└───────────────────────────────────┼──────────────────────────────┘
                                    │
            ┌───────────────────────┼─────────────────────────┐
            │                       │                         │
            ▼                       ▼                         ▼
   ┌────────────────┐    ┌─────────────────┐     ┌──────────────────┐
   │  PostgreSQL    │    │  Redis          │     │  S3-Compatible   │
   │  (Neon/        │    │  (Upstash)      │     │  Storage         │
   │   Supabase)    │    │                 │     │  (AWS S3 /       │
   │                │    │  - Cache        │     │   Cloudflare R2) │
   │  - Users       │    │  - Sessions     │     │                  │
   │  - Workspaces  │    │  - Real-time    │     │  - File uploads  │
   │  - Projects    │    │    pub/sub      │     │  - Avatars       │
   │  - Tasks       │    │  - Rate limiting│     │  - Attachments   │
   │  - Comments    │    │  - Job queues   │     │                  │
   │  - Billing     │    │                 │     │                  │
   └────────────────┘    └─────────────────┘     └──────────────────┘
```

---

## Component Diagram (Detailed)

### Authentication Flow
```
User → Login Page → Auth Provider (Clerk/NextAuth)
                          │
                    ┌─────▼──────┐
                    │ OAuth      │
                    │ (Google,   │
                    │  GitHub)   │
                    │     OR     │
                    │ Email +   │
                    │ Password  │
                    └─────┬──────┘
                          │
                          ▼
                    JWT Session Cookie
                          │
                          ▼
                    Middleware: Verify session → 
                    Extract workspace_id from URL →
                    Check workspace membership →
                    Attach user + role to request
```

### Multi-Tenancy Design
```
Strategy: Shared database with Row-Level Security (RLS)

Every table has: workspace_id (NOT NULL, INDEXED)

PostgreSQL RLS Policy:
  CREATE POLICY workspace_isolation ON tasks
    USING (workspace_id = current_setting('app.workspace_id')::uuid);

Request flow:
  1. Middleware extracts workspace_id from URL (/app/{workspace_id}/...)
  2. Verifies user is member of workspace
  3. Sets PostgreSQL session variable: SET app.workspace_id = '...'
  4. All queries automatically filtered by RLS
  5. NO query can accidentally access another workspace's data
```

---

## Data Flow

### Task Creation Flow
```
1. User clicks "Create Task" → React form
2. Client validates with Zod schema
3. tRPC mutation → Server Action
4. Server: verify auth + workspace membership + role permissions
5. Prisma: INSERT into tasks with workspace_id
6. Emit event: "task.created" → Redis pub/sub
7. Real-time: Other clients in workspace receive update via WebSocket/SSE
8. Background job: Send notification to assigned user (email + push)
9. Response: Return created task to client
10. Client: Optimistic update already rendered, confirm with server response
```

### Billing Flow
```
1. User visits /settings/billing → Pricing page
2. Clicks "Upgrade to Pro" → Stripe Checkout Session created
3. Redirect to Stripe Checkout (hosted by Stripe)
4. User pays → Redirect back to /settings/billing?success=true
5. Stripe sends webhook: checkout.session.completed
6. Webhook handler:
   a. Verify Stripe signature
   b. Look up workspace by Stripe customer ID
   c. Update workspace plan in database
   d. Update entitlements cache in Redis
   e. Emit event: "workspace.upgraded"
7. User now has access to Pro features (checked via entitlement service)
```

---

## Tech Stack

| Layer | Technology | Why |
|-------|-----------|-----|
| **Frontend** | Next.js 15 + React 19 + TypeScript | Full-stack React framework, server components, streaming |
| **Styling** | Tailwind CSS + shadcn/ui | Rapid UI development with consistent design |
| **State** | TanStack Query + Zustand | Server state caching + client state management |
| **API** | tRPC | End-to-end type safety between frontend and backend |
| **Database** | PostgreSQL (Neon) | Relational data, ACID transactions, RLS |
| **ORM** | Prisma | Type-safe database queries, migrations |
| **Cache** | Redis (Upstash) | Session storage, caching, pub/sub, rate limiting |
| **Auth** | Clerk | Managed auth with organization/workspace support |
| **Payments** | Stripe Billing | Subscriptions, invoices, customer portal |
| **Storage** | Cloudflare R2 | S3-compatible file storage |
| **Email** | Resend | Transactional email delivery |
| **Real-Time** | Server-Sent Events (SSE) or Supabase Realtime | Live updates for collaborative features |
| **Jobs** | BullMQ (Redis) | Background job processing |
| **Hosting** | Vercel (app) + Railway (workers) | Serverless frontend + persistent backend workers |
| **CI/CD** | GitHub Actions | Build, test, deploy pipeline |
| **Monitoring** | Sentry + PostHog + Better Stack | Errors, analytics, uptime |

---

## Database Schema (Core Entities)

```sql
-- Workspaces (tenants)
workspaces:
  id            UUID PRIMARY KEY
  name          VARCHAR(255)
  slug          VARCHAR(100) UNIQUE
  plan          ENUM('free', 'pro', 'enterprise')
  stripe_customer_id  VARCHAR(255)
  stripe_subscription_id VARCHAR(255)
  created_at    TIMESTAMP

-- Users
users:
  id            UUID PRIMARY KEY
  email         VARCHAR(255) UNIQUE
  name          VARCHAR(255)
  avatar_url    VARCHAR(500)
  created_at    TIMESTAMP

-- Workspace memberships (users ↔ workspaces, many-to-many)
workspace_members:
  workspace_id  UUID REFERENCES workspaces
  user_id       UUID REFERENCES users
  role          ENUM('owner', 'admin', 'member', 'viewer')
  joined_at     TIMESTAMP
  PRIMARY KEY (workspace_id, user_id)

-- Projects
projects:
  id            UUID PRIMARY KEY
  workspace_id  UUID REFERENCES workspaces (indexed)
  name          VARCHAR(255)
  description   TEXT
  status        ENUM('active', 'archived')
  created_by    UUID REFERENCES users
  created_at    TIMESTAMP

-- Tasks
tasks:
  id            UUID PRIMARY KEY
  workspace_id  UUID REFERENCES workspaces (indexed)
  project_id    UUID REFERENCES projects (indexed)
  title         VARCHAR(500)
  description   TEXT
  status        ENUM('backlog', 'todo', 'in_progress', 'done', 'cancelled')
  priority      ENUM('urgent', 'high', 'medium', 'low', 'none')
  assignee_id   UUID REFERENCES users
  due_date      DATE
  sort_order    FLOAT
  created_by    UUID REFERENCES users
  created_at    TIMESTAMP
  updated_at    TIMESTAMP

-- Comments
comments:
  id            UUID PRIMARY KEY
  workspace_id  UUID REFERENCES workspaces
  task_id       UUID REFERENCES tasks
  author_id     UUID REFERENCES users
  content       TEXT
  created_at    TIMESTAMP

-- Key indexes:
  tasks(workspace_id, project_id, status)
  tasks(workspace_id, assignee_id)
  tasks(workspace_id, due_date)
```

---

## Scaling Strategy

### Phase 1: 0 - 10K Users
- Single Neon database (with connection pooling)
- Vercel serverless functions
- Redis for caching and sessions
- Total infrastructure cost: ~$50-100/month

### Phase 2: 10K - 100K Users
- Add read replica for PostgreSQL
- Introduce Redis caching for hot data (workspace lists, project boards)
- Background job workers on Railway for email, notifications
- CDN for all static assets
- Total infrastructure cost: ~$500-1,000/month

### Phase 3: 100K - 1M Users
- Database connection pooling with PgBouncer
- Full-text search with Elasticsearch/Meilisearch
- Dedicated background worker fleet
- Multi-region CDN
- Consider extracting notification service
- Total infrastructure cost: ~$5,000-15,000/month

---

## Failure Scenarios

| Scenario | Impact | Mitigation |
|----------|--------|-----------|
| **Database down** | All features unavailable | Read replica failover, connection retry logic, status page update |
| **Stripe webhook fails** | Billing out of sync | Webhook retry (Stripe retries for 72h), reconciliation job, manual override tool |
| **Redis down** | Cache miss, slower responses | Graceful degradation to direct DB queries, sessions fail (users re-login) |
| **File upload fails** | Attachments broken | Client-side retry, resumable uploads, fallback storage provider |
| **Deployment regression** | New bugs in production | Feature flags, canary deployment (10% traffic), rollback within 5 min |

---

## Monitoring Strategy

### Business Metrics Dashboard
- Daily Active Workspaces (DAW)
- Tasks created per day
- Free → Pro conversion rate
- Churn rate (monthly)
- MRR (Monthly Recurring Revenue)

### Technical Metrics Dashboard
- P50/P95/P99 API latency by endpoint
- Error rate (4xx, 5xx)
- Database query latency
- Redis hit ratio
- Background job queue depth and failure rate

### Alerts
| Metric | Threshold | Severity |
|--------|-----------|----------|
| Error rate > 1% | 5 minutes | Warning |
| Error rate > 5% | 2 minutes | Critical |
| P95 latency > 2s | 5 minutes | Warning |
| P99 latency > 5s | 2 minutes | Critical |
| DB connection pool > 80% | Immediate | Warning |
| Stripe webhook failures > 5 | 10 minutes | Critical |
| Background job queue > 1000 | 5 minutes | Warning |

---

## Security Considerations

1. **Multi-tenant isolation:** RLS policies on every table. Integration tests verify isolation.
2. **Authentication:** All API routes require valid session. Middleware enforces.
3. **Authorization:** Role-based access control (RBAC) checked at service layer.
4. **Input validation:** Zod schemas on every endpoint. Both client and server validate.
5. **CSRF:** Next.js built-in protections + SameSite cookies.
6. **Rate limiting:** Redis-based rate limiter on auth endpoints and API.
7. **File uploads:** Validated MIME types, size limits, virus scanning.
8. **Secrets:** Environment variables in Vercel, never in code.
9. **Dependency audit:** `npm audit` in CI/CD pipeline.
10. **PCI compliance:** Stripe Elements for payment forms. No card data on our servers.
