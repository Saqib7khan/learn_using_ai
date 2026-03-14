# 20 — Learning Roadmap

> **This is your execution plan.** The previous 19 chapters contain the knowledge. This chapter tells you how to learn it all efficiently, in what order, and how to practice. Follow this roadmap and you'll go from "I can prompt AI to write code" to "I can architect, build, debug, and ship production systems."

---

## The Roadmap Overview

```
Phase 1: FOUNDATION (Weeks 1-3)
  "Understand the world your code lives in"

Phase 2: CORE ENGINEERING (Weeks 4-8)
  "Learn the building blocks of production systems"

Phase 3: INFRASTRUCTURE & OPERATIONS (Weeks 9-12)
  "Learn how systems run in production"

Phase 4: ADVANCED SYSTEMS (Weeks 13-16)
  "Design complex, scalable architectures"

Phase 5: SPECIALIZATION & PROJECTS (Weeks 17-20)
  "Build capstone projects that demonstrate mastery"
```

---

## Phase 1: FOUNDATION (Weeks 1-3)

### Week 1: How Software Companies Work + Networking

**Study:**
- [01 — How Software Companies Work](01-how-software-companies-work.md)
- [02 — Networking & Internet](02-networking-and-internet.md)

**Daily Practice:**
| Day | Activity |
|-----|----------|
| Mon | Read Chapter 01. Map out the roles at a real company (pick one: Stripe, Vercel, Linear). |
| Tue | Read Chapter 02 sections 1.1-1.3 (OSI, DNS, TCP/UDP). Use `nslookup`, `ping`, `tracert` on real domains. |
| Wed | Read Chapter 02 sections on HTTP, TLS. Use browser DevTools → Network tab on 5 websites. Inspect headers, status codes, timing. |
| Thu | Read about WebSockets, SSE, gRPC. Build a mental model: "When would I use each?" |
| Fri | Exercise: Draw the complete request lifecycle for `https://app.example.com/dashboard` — from DNS to rendered page. |
| Sat | Review. Write a 1-page summary of what you learned this week. |

### Week 2: Environment & Git

**Study:**
- [03 — Environment, Config & Secrets](03-environment-config-secrets.md)
- [04 — Git & Collaboration](04-git-and-collaboration.md)

**Daily Practice:**
| Day | Activity |
|-----|----------|
| Mon | Read Chapter 03. Set up `.env`, `.env.local`, `.env.production` in a sample Next.js project. Understand load order. |
| Tue | Research secrets management: Compare Doppler vs AWS Secrets Manager vs Vault. Write pros/cons. |
| Wed | Read Chapter 04. Practice: create a repo, use conventional commits, create a PR, write a good PR description. |
| Thu | Practice branching strategies: Create feature branches, simulate a merge conflict, resolve it. |
| Fri | Set up a repo with Husky + lint-staged + commitlint. Write a `.gitignore` from scratch. |
| Sat | Review. Teach someone (or write a doc explaining) the difference between merge, rebase, and squash. |

### Week 3: System Design Fundamentals

**Study:**
- [05 — System Design](05-system-design.md) — Sections 5.1-5.3 (Fundamentals, Databases, Caching)

**Daily Practice:**
| Day | Activity |
|-----|----------|
| Mon | Read about client-server, monolith vs microservices. Draw architecture diagrams for 3 apps you use daily. |
| Tue | Read database section. For each database type, find a real company that uses it and write why. |
| Wed | Read caching strategies. Design a caching layer for a social media feed. What's the cache key? When do you invalidate? |
| Thu | Study CAP theorem and ACID vs BASE. Write examples of when you'd choose consistency vs availability. |
| Fri | Exercise: Design the database schema for a Twitter clone. Include users, tweets, follows, likes. What indexes do you need? |
| Sat | Review. Take the system design exercise from Chapter 05 and complete it in writing. |

---

## Phase 2: CORE ENGINEERING (Weeks 4-8)

### Week 4: Authentication & Frontend Architecture

**Study:**
- [06 — Authentication & Authorization](06-authentication-and-authorization.md)
- [07 — Frontend Architecture](07-frontend-architecture.md)

**Key Deliverable:** Design an auth system for a SaaS app. Document: registration flow, login flow, session management, role-based access control, OAuth integration.

### Week 5: Backend Architecture

**Study:**
- [08 — Backend Architecture](08-backend-architecture.md)

**Key Deliverable:** Design a REST API for an e-commerce system. Document: endpoints, request/response schemas, error handling strategy, validation approach, middleware chain.

### Week 6: Databases Deep Dive

**Study:**
- [09 — Databases](09-databases.md)
- Review [05 — System Design](05-system-design.md) — Section 5.2 again with deeper understanding

**Key Deliverable:** Design a database schema for a multi-tenant project management tool. Include: migration strategy, indexing plan, query optimization for the 5 most common operations, connection pooling configuration.

### Week 7: System Design Advanced

**Study:**
- [05 — System Design](05-system-design.md) — Sections 5.4-5.9 (Queues, Real-Time, APIs, Distributed Systems)

**Key Deliverable:** Design a notification system that handles email, push, SMS, and in-app notifications. Include: message queue architecture, delivery guarantees, rate limiting, user preference management.

### Week 8: Architecture Patterns

**Study:**
- [19 — Project Architecture Patterns](19-project-architecture-patterns.md)

**Key Deliverable:** For your SaaS project idea, document: current architecture (monolith), module boundaries, evolution plan for 10x user growth, and when/what you'd extract as services.

---

## Phase 3: INFRASTRUCTURE & OPERATIONS (Weeks 9-12)

### Week 9: DevOps & Infrastructure

**Study:**
- [10 — DevOps & Infrastructure](10-devops-and-infrastructure.md)

**Key Deliverable:** Design a CI/CD pipeline for a Next.js + PostgreSQL app. Include: build, test, lint, deploy stages, environment promotion (dev → staging → prod), rollback strategy.

### Week 10: Security

**Study:**
- [11 — Security](11-security.md)

**Key Deliverable:** Conduct a security review of a sample application. Create a threat model: identify assets, threat actors, attack surfaces, and mitigation strategies. Cover OWASP Top 10.

### Week 11: Observability

**Study:**
- [12 — Observability](12-observability.md)

**Key Deliverable:** Design an observability stack for a production SaaS. Include: metrics to track (business + technical), log aggregation strategy, alerting rules (with thresholds and escalation), dashboard layout.

### Week 12: Testing

**Study:**
- [13 — Testing](13-testing.md)

**Key Deliverable:** Design a testing strategy for a payment-processing feature. Include: unit tests (what to test), integration tests (API + DB), E2E tests (critical user flows), test data management, CI integration.

---

## Phase 4: ADVANCED SYSTEMS (Weeks 13-16)

### Week 13: AI & LLM Architecture

**Study:**
- [14 — AI & LLM Architecture](14-ai-llm-architecture.md)

**Key Deliverable:** Design a RAG-based AI assistant for a documentation site. Include: ingestion pipeline, chunking strategy, embedding model choice, vector database, retrieval + reranking, prompt engineering, cost estimation, evaluation framework.

### Week 14: Payments & Data

**Study:**
- [15 — Payments & Billing](15-payments-and-billing.md)
- [16 — Data & Analytics](16-data-and-analytics.md)

**Key Deliverable:** Design the billing system AND analytics system for a SaaS app. Include: Stripe integration design (webhook handling, entitlements), event tracking plan, key metrics dashboard.

### Week 15: Mobile & Soft Skills

**Study:**
- [17 — Mobile Development](17-mobile-development.md)
- [18 — Soft Skills](18-soft-skills.md)

**Key Deliverable:** Write an RFC for adding a mobile app to an existing web SaaS. Include: technology choice (justified), architecture (monorepo, code sharing), feature prioritization, and timeline estimate.

### Week 16: Integration & Review

**Activities:**
- Review all chapters. Identify weak areas and revisit them.
- Take 3 system design interview questions (see resources below) and practice designing systems end-to-end.
- Write an Architecture Decision Record (ADR) for a major technical decision.

---

## Phase 5: SPECIALIZATION & PROJECTS (Weeks 17-20)

### Week 17-18: Capstone Project 1 — SaaS Platform

**Reference:** [Project 01 — SaaS Architecture](../projects/project_01_saas_architecture.md)

Design a complete SaaS platform from scratch:
- Authentication (OAuth + email/password)
- Multi-tenant architecture
- Subscription billing (Stripe)
- Dashboard with analytics
- Email notification system
- CI/CD pipeline
- Monitoring & alerting

**Deliverable:** Complete architecture document with diagrams, database schema, API design, infrastructure plan, and security review.

### Week 19: Capstone Project 2 — Real-Time Chat System

**Reference:** [Project 02 — Real-Time Chat](../projects/project_02_real_time_chat.md)

Design a real-time chat application:
- WebSocket architecture
- Message persistence and history
- Presence (online/offline indicators)
- File sharing
- Search across messages
- Multi-device sync

**Deliverable:** Architecture document with data flow diagrams, scaling strategy, and failure mode analysis.

### Week 20: Capstone Project 3 — AI RAG System

**Reference:** [Project 03 — AI RAG System](../projects/project_03_ai_rag_system.md)

Design an AI-powered knowledge platform:
- Document ingestion pipeline
- Chunking and embedding strategy
- Vector search with reranking
- Conversational AI with citations
- Evaluation and quality monitoring
- Cost optimization

**Deliverable:** Architecture document with RAG pipeline design, prompt engineering strategy, evaluation framework, and cost analysis.

---

## How to Use AI Throughout This Roadmap

### For Learning
```
"Explain the CAP theorem using a real-world analogy. 
Then give me 3 scenarios and ask me which property I'd sacrifice and why."
```

### For Design Review
```
"Here's my architecture design for [system]. 
Review it as a senior engineer. 
Point out: scalability issues, single points of failure, 
security concerns, and missing components."
```

### For Practice
```
"Give me a system design interview question for a [topic] system. 
After I answer, critique my design and suggest improvements."
```

### For Deep Understanding
```
"I understand that Kafka is a message queue, but I don't understand 
why companies use it instead of a simple database table as a queue. 
Explain with a concrete production scenario."
```

---

## Tracking Your Progress

### Weekly Self-Assessment

After each week, rate yourself (1-5) on:

| Area | Question | Score |
|------|----------|-------|
| **Understanding** | Can I explain this concept to a junior developer? | /5 |
| **Application** | Can I design a system using this concept? | /5 |
| **Trade-offs** | Can I articulate when to use this vs alternatives? | /5 |
| **Production** | Do I understand how this behaves under real load/failures? | /5 |
| **AI-Assisted** | Can I effectively guide AI to implement this? | /5 |

**Target:** 4+ on all dimensions before moving to the next phase.

### Milestone Checkpoints

| Milestone | When | Validation |
|-----------|------|-----------|
| **Foundation Complete** | End Week 3 | Can draw the full request lifecycle. Can explain DNS, HTTP, TLS, caching. |
| **Core Engineering Complete** | End Week 8 | Can design a CRUD API with auth, database, and proper error handling. |
| **Infrastructure Complete** | End Week 12 | Can design CI/CD, monitoring, and security for a production app. |
| **Advanced Complete** | End Week 16 | Can design AI-powered, event-driven, multi-tenant systems. |
| **Portfolio Complete** | End Week 20 | Three capstone projects demonstrate end-to-end architecture ability. |

---

## Ongoing Learning (After Week 20)

### Daily Habits (15-30 minutes)
- Read one engineering blog post (Netflix, Uber, Stripe, Cloudflare engineering blogs)
- Review one system design question on ByteByteGo or similar
- Follow release notes for your core tools (Next.js, PostgreSQL, AWS)

### Weekly Habits (2-3 hours)
- Watch one system design or architecture video
- Work on a side project applying lessons learned
- Participate in technical discussions (GitHub issues, Discord communities, tech Twitter)

### Monthly Habits (half a day)
- Read one chapter of a technical book
- Revisit and update your architecture documents based on new learning
- Try a new tool or technology and evaluate it against what you know

### Quarterly Habits
- Complete a new capstone project with a different architecture pattern
- Write a technical blog post teaching others what you've learned
- Review your weak areas and create a focused study plan

---

## Recommended Reading Order for Books

### Tier 1: Essential (Read First)
1. *Designing Data-Intensive Applications* — Martin Kleppmann
2. *System Design Interview* — Alex Xu
3. *The Pragmatic Programmer* — David Thomas, Andrew Hunt

### Tier 2: Deep Dives (Read During or After Roadmap)
4. *Clean Architecture* — Robert C. Martin
5. *Building Microservices* — Sam Newman
6. *Staff Engineer* — Will Larson

### Tier 3: Specialization (Read When Relevant)
7. *Google SRE Book* (free online)
8. *AI Engineering* — Chip Huyen
9. *Fundamentals of Data Engineering* — Joe Reis, Matt Housley

---

## Final Principles

```
1. ARCHITECT FIRST, CODE SECOND
   AI writes code. You design the system the code lives in.

2. SIMPLE UNTIL PROVEN OTHERWISE
   Don't add complexity until the pain of simplicity exceeds 
   the cost of complexity.

3. FAILURES TEACH MORE THAN SUCCESSES
   Study production incidents. Read post-mortems. 
   Understand how systems actually break.

4. DEPTH OVER BREADTH
   It's better to deeply understand PostgreSQL than to 
   superficially know 7 databases.

5. WRITE IT DOWN
   Design docs, ADRs, post-mortems, runbooks. 
   Writing clarifies thinking.

6. LEARN FROM PRODUCTION
   Theory is the map. Production is the territory. 
   They don't always match.

7. TEACH TO LEARN
   The best way to solidify knowledge is to explain it 
   to someone else. Write blog posts, mentor, and document.
```

---

**You now have the complete curriculum. Start with Week 1, Day 1. Don't skip ahead. Each layer builds on the previous one. And remember: the goal is not to memorize — it's to build mental models that let you design systems and guide AI effectively. Good luck.**
