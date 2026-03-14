# 19 — Project Architecture Patterns

> **Every application you'll ever build falls into a handful of well-known architecture patterns.** Understanding these patterns — when to use them, how they evolve, and how they fail — is what separates someone who "makes an app" from someone who architects a system. This chapter gives you the reusable blueprints that top companies apply to solve recurring structural problems.

---

## 1️⃣ Concept Explanation

### 1.1 The Architecture Maturity Spectrum

Most systems evolve through these stages. Don't over-architect for Stage 5 when you're at Stage 1:

```
Stage 1: SINGLE PROJECT
  └── Monolith: one repo, one deploy, one database
  └── Suitable for: 0 to ~50K users, 1-5 engineers
  └── Example: A new SaaS startup

Stage 2: MODULAR MONOLITH
  └── Still one deploy, but code organized into well-bounded modules
  └── Suitable for: 50K-500K users, 5-15 engineers
  └── Example: A growing SaaS with distinct product areas

Stage 3: SERVICE-ORIENTED
  └── A few services extracted from the monolith for scaling/team reasons
  └── Suitable for: 500K-5M users, 15-50 engineers
  └── Example: Extract payments service, extract search service

Stage 4: MICROSERVICES
  └── Many independent services with clear contracts
  └── Suitable for: 5M+ users, 50+ engineers, multiple teams
  └── Example: Netflix, Uber, Amazon

Stage 5: DISTRIBUTED SYSTEMS
  └── Multi-region, event-driven, polyglot, multiple data stores
  └── Suitable for: Global scale, 100+ engineers
  └── Example: Google, Meta
```

**Critical Rule:** Start at Stage 1. Move to the next stage only when the pain of the current stage exceeds the cost of migration. Premature microservices have killed more startups than technical debt ever will.

### 1.2 Pattern: Monolith (The Smart Default)

```
┌───────────────────────────────────────────┐
│             Next.js Application           │
│                                            │
│  ┌─────────┐ ┌─────────┐ ┌─────────────┐ │
│  │ Pages/  │ │ API     │ │ Server      │ │
│  │ UI      │ │ Routes  │ │ Actions     │ │
│  │ (React) │ │         │ │             │ │
│  └────┬────┘ └────┬────┘ └──────┬──────┘ │
│       │           │              │         │
│       └───────────┼──────────────┘         │
│                   │                        │
│           ┌───────▼────────┐               │
│           │  Service Layer │               │
│           │  (Business     │               │
│           │   Logic)       │               │
│           └───────┬────────┘               │
│                   │                        │
│           ┌───────▼────────┐               │
│           │  Prisma ORM    │               │
│           │  (Data Layer)  │               │
│           └───────┬────────┘               │
└───────────────────┼────────────────────────┘
                    │
            ┌───────▼────────┐
            │  PostgreSQL    │
            │  (Single DB)   │
            └────────────────┘
```

**When to use:** Always start here. The vast majority of successful products run as monoliths. Shopify, GitHub, Stack Overflow, and Basecamp still run monoliths at enormous scale.

**How to keep it healthy:**
- Organize code by feature/domain, not by technical layer
- Clear service boundaries (modules), even within one deploy
- Avoid circular dependencies between modules
- Maintain a test suite that catches regressions

### 1.3 Pattern: Modular Monolith

```
┌───────────────────────────────────────────────────┐
│                 Application Shell                  │
│                                                    │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────┐│
│  │ AUTH MODULE  │  │ BILLING      │  │ PROJECTS ││
│  │              │  │ MODULE       │  │ MODULE   ││
│  │ - Routes    │  │              │  │          ││
│  │ - Services  │  │ - Routes    │  │ - Routes ││
│  │ - Models    │  │ - Services  │  │ - Services││
│  │ - Types     │  │ - Models    │  │ - Models ││
│  │             │  │ - Webhooks  │  │ - Types  ││
│  └──────┬──────┘  └──────┬──────┘  └─────┬────┘│
│         │                │                │      │
│         └────────────────┼────────────────┘      │
│                          │                       │
│              ┌───────────▼────────────┐          │
│              │    Shared Kernel       │          │
│              │ (auth context, events, │          │
│              │  base types, logging)  │          │
│              └───────────┬────────────┘          │
└──────────────────────────┼───────────────────────┘
                           │
                   ┌───────▼────────┐
                   │  PostgreSQL    │
                   │  (schemas per  │
                   │   module)      │
                   └────────────────┘

Rules:
1. Modules can only communicate through defined interfaces
2. Modules own their database tables (no cross-module joins)
3. The shared kernel is minimal and stable
4. Modules can be extracted as services later (clean boundaries)
```

### 1.4 Pattern: Backend for Frontend (BFF)

When mobile and web need different API responses:

```
┌──────────┐     ┌──────────┐     ┌───────────┐
│ Web App  │     │ Mobile   │     │ Admin     │
│ (React)  │     │ App      │     │ Dashboard │
└────┬─────┘     └────┬─────┘     └─────┬─────┘
     │                │                  │
     ▼                ▼                  ▼
┌────────────┐  ┌────────────┐   ┌──────────────┐
│ Web BFF    │  │ Mobile BFF │   │ Admin BFF    │
│            │  │            │   │              │
│ Optimized  │  │ Optimized  │   │ Full data    │
│ for web    │  │ for mobile │   │ access       │
│ (rich data)│  │ (minimal)  │   │              │
└─────┬──────┘  └─────┬──────┘   └──────┬───────┘
      │               │                  │
      └───────────────┼──────────────────┘
                      │
              ┌───────▼────────┐
              │   Backend      │
              │   Services     │
              └────────────────┘
```

**When to use:** When different clients need significantly different data shapes. Mobile needs less data (bandwidth), web wants richer responses, admin needs full access.

### 1.5 Pattern: Event-Driven Architecture

```
┌──────────┐  ┌──────────┐  ┌──────────┐
│ Order    │  │ Payment  │  │ User     │
│ Service  │  │ Service  │  │ Service  │
└────┬─────┘  └─────┬────┘  └────┬─────┘
     │              │             │
     │  Events      │  Events     │  Events
     ▼              ▼             ▼
┌─────────────────────────────────────────┐
│            Event Bus (Kafka)             │
│                                          │
│  Topics:                                 │
│  ├── order.created                       │
│  ├── order.paid                          │
│  ├── payment.processed                   │
│  ├── payment.failed                      │
│  ├── user.registered                     │
│  └── user.plan_changed                   │
└────────────┬──────────────┬─────────────┘
             │              │
             ▼              ▼
      ┌──────────┐  ┌──────────────┐
      │ Email    │  │ Analytics    │
      │ Service  │  │ Service      │
      │          │  │              │
      │ Listens: │  │ Listens:     │
      │ order.*  │  │ * (all)      │
      └──────────┘  └──────────────┘
```

**When to use:**
- When services need to react to events without tight coupling
- When you need to add new consumers without modifying producers
- When operations can be asynchronous (email, analytics, notifications)

**Key patterns within event-driven:**
- **Event Notification:** Events as triggers ("something happened"). Consumers fetch data when notified.
- **Event-Carried State Transfer:** Events contain the full data. Consumers can build their own views without calling back.
- **Event Sourcing:** Store all state changes as events. Reconstruct current state by replaying events.
- **CQRS:** Separate read and write models. Write events, project into read-optimized views.

### 1.6 Pattern: Multi-Tenant SaaS

```
                    TENANT ISOLATION STRATEGIES
                    ===========================

Strategy 1: SHARED EVERYTHING (Most SaaS)
┌────────────────────────────────────────────┐
│  One Database, One Schema                   │
│                                             │
│  users:  tenant_id │ email │ name          │
│  tasks:  tenant_id │ title │ status        │
│                                             │
│  Every query: WHERE tenant_id = :current   │
│  Risk: One bug leaks data across tenants   │
│  Cost: Cheapest to operate                 │
└────────────────────────────────────────────┘

Strategy 2: SHARED DB, SEPARATE SCHEMAS
┌────────────────────────────────────────────┐
│  One Database, Per-Tenant Schema            │
│                                             │
│  tenant_acme.users │ tenant_acme.tasks     │
│  tenant_beta.users │ tenant_beta.tasks     │
│                                             │
│  Better isolation, moderate cost           │
│  Migration complexity: run on all schemas  │
└────────────────────────────────────────────┘

Strategy 3: SEPARATE DATABASES
┌────────────────────────────────────────────┐
│  Per-Tenant Database                        │
│                                             │
│  [DB: acme_corp]  [DB: beta_inc]           │
│  users, tasks      users, tasks             │
│                                             │
│  Best isolation, highest cost              │
│  Required for: regulated industries,        │
│  data residency requirements               │
└────────────────────────────────────────────┘

Most SaaS: Start with Strategy 1. Add row-level security (RLS).
Enterprise: Offer Strategy 2 or 3 for compliance.
```

### 1.7 Pattern: API Gateway + Microservices

```
┌─────────────────────────────────────────────────────────┐
│                     Clients                              │
│  Web App │ Mobile App │ Third-Party │ Webhooks          │
└───────────────────────┬─────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────────┐
│                   API Gateway                            │
│              (Kong / AWS API Gateway)                    │
│                                                          │
│  ┌────────────┐ ┌──────────┐ ┌────────────┐            │
│  │ Auth       │ │ Rate     │ │ Request    │            │
│  │ (JWT       │ │ Limiting │ │ Routing    │            │
│  │  verify)   │ │          │ │            │            │
│  └────────────┘ └──────────┘ └──────┬─────┘            │
└─────────────────────────────────────┼────────────────────┘
                                      │
              ┌───────────────────────┼───────────────┐
              │                       │               │
              ▼                       ▼               ▼
       ┌──────────┐           ┌──────────┐    ┌──────────┐
       │ User     │           │ Order    │    │ Payment  │
       │ Service  │           │ Service  │    │ Service  │
       │          │           │          │    │          │
       │ Own DB   │           │ Own DB   │    │ Own DB   │
       └──────────┘           └──────────┘    └──────────┘
```

### 1.8 Pattern: Strangler Fig (Migration)

When you need to migrate from an old system to a new one without a big-bang rewrite:

```
Phase 1: Proxy all traffic through new system
┌──────────┐     ┌──────────┐     ┌──────────┐
│ Clients  │────▶│ New      │────▶│ Old      │
│          │     │ Proxy    │     │ System   │
└──────────┘     └──────────┘     └──────────┘
                  (passes everything through)

Phase 2: Migrate feature by feature
┌──────────┐     ┌──────────────────────┐     ┌──────────┐
│ Clients  │────▶│ New System           │     │ Old      │
│          │     │                      │────▶│ System   │
└──────────┘     │ /users → new handler │     │          │
                  │ /orders → old system│     │ /orders  │
                  │ /products → old sys │     │ /products│
                  └──────────────────────┘     └──────────┘

Phase 3: Complete migration
┌──────────┐     ┌──────────────────────┐
│ Clients  │────▶│ New System           │     Old system
│          │     │                      │     decommissioned
└──────────┘     │ /users → new         │
                  │ /orders → new        │
                  │ /products → new      │
                  └──────────────────────┘
```

**Named after:** The strangler fig tree that grows around a host tree and eventually replaces it.

### 1.9 Pattern: CQRS + Event Sourcing

For complex domains where you need audit trails and different read/write optimization:

```
                   WRITE SIDE                       READ SIDE
            ┌────────────────────┐          ┌────────────────────┐
            │                    │          │                    │
 Command ──▶│  Command Handler   │          │  Read Model        │
            │                    │          │  (Denormalized,    │
            │  Validate          │          │   optimized for    │
            │  Apply business    │          │   queries)         │
            │  rules             │          │                    │
            │                    │          │  "Give me order    │
            └────────┬───────────┘          │   #123 with all   │
                     │                      │   line items and   │
                     ▼                      │   customer name"   │
            ┌────────────────────┐          │                    │
            │  Event Store       │──event──▶│  Projector updates │◀── Query
            │                    │  stream  │  read model when   │
            │  OrderCreated      │          │  events arrive     │
            │  ItemAdded         │          │                    │
            │  OrderPaid         │          └────────────────────┘
            │  OrderShipped      │
            │                    │
            │  (Append-only log  │
            │   of all changes)  │
            └────────────────────┘
```

**When to use:** Financial systems (need audit trail), collaborative editing, systems where you need to "time travel" through state.

---

## 2️⃣ Why This Matters in Real Companies

### Architecture as a Business Decision
- **Wrong pattern for scale:** Deploying microservices for a 3-person startup → 80% of time spent on infrastructure, 20% on product.
- **Wrong pattern for growth:** Monolith with no module boundaries → 50-person engineering team stepping on each other, 3-week deploy cycles.
- **Right pattern, right time:** Start simple, evolve when pain exceeds migration cost.

### Common Evolution Paths
```
Most successful SaaS companies:
  Monolith → Modular Monolith → Extract 2-3 services → (80% stay here)

Most successful consumer apps:
  Monolith → BFF + Backend → Event-driven services → (evolve as needed)

Over-engineering path (avoid):
  Day 1: "We need microservices, Kubernetes, event sourcing, and CQRS"
  Day 90: Still setting up infrastructure, no product shipped
```

---

## 3️⃣ Architecture Mental Model

### Decision Matrix: Which Pattern When?

```
Team Size:  1-5 engineers?  → Monolith (Next.js fullstack)
            5-15 engineers? → Modular Monolith
            15-50 engineers? → Monolith + 2-3 extracted services
            50+ engineers?  → Service-oriented / Microservices

Scale:      < 100K users?   → Single server + managed DB
            < 1M users?     → Horizontally scaled monolith
            < 10M users?    → Modular monolith + caching + CDN
            > 10M users?    → Service-oriented architecture

Data Model: Highly relational?       → SQL + Monolith
            Event-driven workflows?  → Event sourcing
            Mix of structured + search? → SQL + Elasticsearch
            AI features?             → SQL + Vector DB

Compliance: Healthcare (HIPAA)?      → Separate data stores, audit logging
            Finance (SOC2)?          → Event sourcing, immutable audit trail
            Multi-region (GDPR)?     → Regional data stores, data residency
```

---

## 4️⃣ How AI Will Be Used Here

### AI for Architecture Design
```
Prompt: "I'm building a project management tool (like Linear). 
We have 2 engineers, expect 10K users in year 1, and need:
- Real-time collaboration on tasks
- File attachments
- Email notifications
- Stripe billing

Recommend an architecture. We're a Next.js + PostgreSQL team."

AI generates architecture, but you evaluate:
- Is this over-engineered for our team size?
- Do the data models support the features?
- Are the integration points (Stripe, email, real-time) correctly placed?
- What's the migration path when we grow?
```

### AI for Pattern Implementation
- "Generate a modular monolith folder structure for a Next.js SaaS with auth, billing, projects, and notifications modules"
- "Implement the event-driven pattern for order processing using BullMQ"
- "Set up multi-tenant row-level security in PostgreSQL with Prisma"
- "Create a strangler fig proxy in Next.js middleware to gradually migrate from old API endpoints"

---

## 5️⃣ Common Engineering Mistakes

### Mistake 1: Premature Microservices
```
WRONG: Day 1: "We need 12 microservices, Kubernetes, and a service mesh"
WHY IT FAILS: 
  - Network complexity (every service call can fail)
  - Data consistency across services
  - Deployment complexity (12 CI/CD pipelines)
  - Debugging is 10x harder (distributed tracing needed)
  - Team can't ship features while building infrastructure
  
RIGHT: Start monolith. Extract services only when you have clear reasons:
  - Team scaling (separate teams need separate deploy schedules)
  - Performance (one component needs unique scaling)
  - Technology (one component needs a different language/runtime)
```

### Mistake 2: No Module Boundaries in Monolith
```
WRONG: Everything imports everything. Circular dependencies everywhere.
  services/users.ts imports from services/billing.ts
  services/billing.ts imports from services/users.ts
  
RIGHT: Define module boundaries. Modules communicate through interfaces.
  modules/users/index.ts exports: getUserById, createUser
  modules/billing/index.ts exports: createSubscription, getInvoices
  
  Billing calls Users through the exported interface, not internal functions.
```

### Mistake 3: Distributed Monolith
```
WRONG: Microservices that are all deployed together, share a database,
       and can't function without each other.
       
This is the worst of both worlds: monolith complexity + network complexity.

RIGHT: If your services share a database or must be deployed together, 
       they should be a monolith. True microservices have:
  - Own database
  - Independent deployment
  - Can function (degraded) when dependencies are down
```

### Mistake 4: Wrong Multi-Tenancy Strategy
```
WRONG: Shared database with no row-level security → data leak between tenants
WRONG: Separate databases when you have 10,000 small tenants → operational nightmare
  
RIGHT: Evaluate based on:
  - Number of tenants × size of tenants
  - Compliance requirements
  - Cost tolerance
  
  10,000 small tenants → Shared with RLS
  50 large enterprise tenants → Schema per tenant
  5 regulated enterprise tenants → Database per tenant
```

---

## 6️⃣ Practical Exercises

### Exercise 1: Design a SaaS Application Architecture
You're building a SaaS project management tool for a 3-person startup. Design the architecture considering:
- Real-time task updates
- File attachments (up to 100MB)
- Integration with Slack, GitHub, email
- Billing with Stripe
- 10K target users in year 1, 100K in year 3

Specify: Deployment model, database schema strategy, real-time approach, file storage, and your evolution plan for year 3.

### Exercise 2: Design a Migration Strategy
Your company has a PHP/MySQL monolith serving 500K users. Management wants to move to Next.js/PostgreSQL. Design a strangler fig migration strategy:
- Which features to migrate first?
- How to run old and new in parallel?
- Data migration approach?
- Rollback strategy if migration fails?

### Exercise 3: Choose an Architecture Pattern
For each scenario, choose and justify a pattern:

1. A B2B SaaS analytics dashboard (5 engineers, 100 customers)
2. An e-commerce marketplace (20 engineers, 2M users)
3. A real-time multiplayer game (8 engineers, 500K concurrent players)
4. A healthcare records system (10 engineers, 50 hospital clients)
5. A social media platform (100 engineers, 50M users)

---

## 7️⃣ Real Production Examples

### Shopify — Modular Monolith at Scale
- Shopify runs a massive Ruby on Rails monolith serving millions of merchants.
- Organized into "components" (modules) with clear boundaries.
- **Key Decision:** Chose to invest in the modular monolith rather than break into microservices.
- **Lesson:** A well-structured monolith can scale further than most people think.

### Amazon — From Monolith to Microservices (But Only When Needed)
- Amazon's initial monolith was called "the big ball of mud."
- Broke into services only when team scaling demanded it (~2002).
- Famous "two-pizza team" rule: Each team small enough to be fed by two pizzas.
- **Lesson:** They migrated because of organizational scaling problems, not technical ones.

### Stripe — Modular Ruby Monolith → Service Extraction
- Stripe's core payments logic runs in a large Ruby service.
- Gradually extracted services for specific needs: fraud detection, issuing, etc.
- **Key Decision:** Services are extracted when there's a clear ownership/scaling benefit.
- **Lesson:** Extract services deliberately, not as a default architecture.

### Netflix — Full Microservices (But They're Netflix)
- Netflix operates 1,000+ microservices.
- **Why it works for them:** 2,000+ engineers, massive scale, each service has a dedicated team.
- **Why it wouldn't work for you (probably):** The operational overhead is enormous. They built entire platforms (Eureka, Zuul, Hystrix) just to manage their microservices.
- **Lesson:** Don't copy Netflix's architecture unless you have Netflix's team and scale.

---

## 8️⃣ Resources

### Books
| Title | Author | Type | Link |
|-------|--------|------|------|
| *Building Microservices* | Sam Newman | Book | oreilly.com |
| *Clean Architecture* | Robert C. Martin | Book | Available on Amazon |
| *Domain-Driven Design* | Eric Evans | Book | Available on Amazon |
| *Fundamentals of Software Architecture* | Mark Richards, Neal Ford | Book | oreilly.com |
| *Software Architecture: The Hard Parts* | Neal Ford et al. | Book | oreilly.com |
| *Monolith to Microservices* | Sam Newman | Book | oreilly.com |

### Engineering Blogs
| Title | Author/Company | Type | Link |
|-------|---------------|------|------|
| Shopify's Modular Monolith | Shopify Engineering | Blog | shopify.engineering |
| How Stripe Builds Software | Stripe | Blog | stripe.com/blog |
| Scaling Slack's Architecture | Slack Engineering | Blog | slack.engineering |
| Amazon's Builder's Library | Amazon | Blog | aws.amazon.com/builders-library |

### YouTube
| Title | Channel | Type | Link |
|-------|---------|------|------|
| Monolith vs Microservices | ByteByteGo | Video | youtube.com/@ByteByteGo |
| System Design Patterns | Gaurav Sen | Video Series | youtube.com/@gaborsen |
| Architecture Patterns | Hussein Nasser | Video Series | youtube.com/@haborsen |
| Event-Driven Architecture | Martin Fowler (talks) | Video | youtube.com (search "Martin Fowler Event-Driven") |

---

## Summary

```
Architecture Pattern Decision Tree:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Start: Monolith (always)
  │
  ├─ Growing team (15+)? → Modular Monolith
  │   │
  │   ├─ Need independent scaling? → Extract specific services
  │   │
  │   └─ Multiple teams need autonomy? → Service-Oriented Architecture
  │
  ├─ Multiple client types? → Add BFF pattern
  │
  ├─ Async workflows? → Add Event-Driven pattern
  │
  ├─ Multi-tenant? → Choose isolation strategy
  │
  └─ Migrating legacy? → Strangler Fig pattern
```

**The key insight:** Architecture patterns are tools, not identities. You don't "be" a microservices company — you use microservices where they solve a specific problem. The best architecture is the simplest one that meets your current needs with a clear path to evolve when requirements change.
