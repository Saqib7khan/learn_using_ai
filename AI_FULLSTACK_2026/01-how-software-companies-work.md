# 01 — How Software Companies Actually Work

> Before you design systems, you must understand the environment those systems live in. Software doesn't exist in a vacuum — it exists inside organizations with people, processes, politics, and priorities.

---

## 1. Concept Explanation

### The Software Project Lifecycle

Every piece of software at a real company goes through a predictable lifecycle. Understanding this lifecycle is what separates someone who can "build an app" from someone who can **ship a product**.

#### Stage 1: Discovery & Product Requirements

Before any code is written, someone decides **what** to build and **why**.

**The PRD (Product Requirements Document)** is where this lives. A PRD typically contains:

- **Problem Statement**: What user pain are we solving?
- **User Stories**: "As a [user type], I want to [action], so that [benefit]"
- **Success Metrics**: How do we know this worked? (DAU increase, conversion rate, churn reduction)
- **Scope**: What's in v1, what's deferred to v2
- **Constraints**: Budget, timeline, regulatory requirements

**Your role as a developer**: You don't write the PRD, but you **must** be able to read one critically. Ask:
- Is this technically feasible in the timeline?
- Are there hidden complexities the PM didn't consider?
- What assumptions are being made about user behavior?

#### Stage 2: Technical Design

Once the "what" is defined, engineers decide **how**.

**The Technical Design Document (TDD)** covers:
- Architecture choices (monolith vs microservices? which database?)
- API contracts (what endpoints, what payloads?)
- Data model (what tables, what relationships?)
- Trade-offs (we chose PostgreSQL over MongoDB because...)
- Risk assessment (what could go wrong?)
- Rollout plan (feature flag? canary deployment? big bang?)

Think of the TDD as the **blueprint** before construction begins. You wouldn't build a skyscraper without blueprints. You shouldn't build a system without a TDD.

#### Stage 3: Sprint Planning & Task Breakdown

Work gets broken into **tickets** — small, actionable units of work.

A good ticket has:
- **Title**: Clear, specific ("Add rate limiting to /api/login endpoint")
- **Description**: Context, approach, relevant links
- **Acceptance Criteria**: Specific conditions that define "done"
- **Story Points / T-shirt Size**: Effort estimate
- **Labels**: Priority, type (bug/feature/chore), sprint

Tools: Jira, Linear, Notion, GitHub Projects, Shortcut

**Two dominant methodologies:**

| Scrum | Kanban |
|-------|--------|
| Fixed-length sprints (2 weeks) | Continuous flow |
| Sprint planning, standups, retrospectives | WIP (Work in Progress) limits |
| Burndown charts | Cumulative flow diagrams |
| Better for teams with predictable work | Better for teams with variable work |

Most companies use a hybrid. Pure Scrum is rare in practice.

#### Stage 4: Development → Production Pipeline

```
Developer writes code
    ↓
Opens Pull Request (PR)
    ↓
Code Review (1-2 reviewers)
    ↓
Automated CI runs (lint, test, build)
    ↓
Merge to main branch
    ↓
Auto-deploy to staging environment
    ↓
QA testing on staging
    ↓
Deploy to production (manual approval or auto)
    ↓
Monitor for errors and performance
```

This pipeline exists at **every serious software company**. The details vary, but the flow is universal.

#### Stage 5: Post-Mortems & Incident Response

Things break. Production goes down. Users lose data. What happens next defines the maturity of an engineering organization.

**Incident Response:**
1. **Detection**: Alert fires (PagerDuty, OpsGenie) or user reports
2. **Triage**: How severe? P0 (total outage) to P4 (cosmetic issue)
3. **Mitigation**: Stop the bleeding. Rollback, feature flag off, scale up
4. **Root Cause Analysis**: Why did this happen?
5. **Post-Mortem Document** (blameless):
   - Timeline of events
   - What went wrong
   - What went right
   - Action items to prevent recurrence

Netflix famously practices **Chaos Engineering** — they deliberately break things in production to build resilience. Their tool, Chaos Monkey, randomly kills production instances.

### How Technical Decisions Get Made

#### RFCs (Request for Comments)
Propose significant technical changes in writing. Anyone on the team can comment. This prevents "loudest voice in the room" decision-making.

Example: "RFC: Migrate from REST to GraphQL for mobile client APIs"
- Problem statement
- Proposed solution
- Alternatives considered
- Migration plan
- Risks

#### ADRs (Architecture Decision Records)
Short documents that record **why** a choice was made.

```
ADR-0042: Use PostgreSQL for primary database

Status: Accepted
Date: 2026-01-15

Context: We need a primary database for our SaaS platform.
We considered PostgreSQL, MySQL, and MongoDB.

Decision: PostgreSQL
- Strong JSONB support for flexible fields
- pgvector for future AI features
- Superior indexing capabilities
- Team has PostgreSQL experience

Consequences:
- Must manage connection pooling (PgBouncer)
- Migrations via Prisma
- Hosting on Supabase or Neon for serverless compat
```

#### Tech Debt Registers
Track shortcuts taken. Every team accumulates tech debt — the question is whether you track it and pay it down intentionally.

---

## 2. Why This Matters in Real Companies

**At a startup (5-20 engineers):**
- You'll be expected to understand the full lifecycle
- You might be the one writing the TDD
- There's no QA team — you test your own code
- PRDs are informal (Slack messages, Notion docs)
- Tech debt accumulates fast; you must advocate for paying it down

**At a scale-up (50-200 engineers):**
- Formal PRDs and TDDs become mandatory
- Code review culture is strict
- You'll interact with PMs, designers, and other teams daily
- RFC process for cross-team changes
- On-call rotations become real

**At Big Tech (1000+ engineers):**
- Multi-quarter planning cycles
- Design docs reviewed by senior staff engineers
- Complex dependency management between teams
- Internal tools for everything (Google has Borg, Blaze, Critique)
- Post-mortems are highly formalized

Understanding this is not optional — it's the context that determines **how you design systems**.

---

## 3. Architecture Mental Model

Think of a software company as a system itself:

```
BUSINESS LAYER
├── Product Manager → Defines WHAT to build (PRD)
├── Designer → Defines WHAT it looks like (Figma)
└── Stakeholders → Define WHY (business goals)
    │
    ▼
TRANSLATION LAYER
├── Technical Design Document → HOW to build it
├── Architecture Decisions → WHICH technologies
└── Sprint Planning → WHEN and WHO
    │
    ▼
EXECUTION LAYER
├── Development → Code is written (AI assists here)
├── Code Review → Quality gate
├── CI/CD → Automated validation
└── Deployment → Code reaches users
    │
    ▼
FEEDBACK LAYER
├── Monitoring → Is it working?
├── Analytics → Are users using it?
├── Bug Reports → What's broken?
└── Post-Mortems → What did we learn?
    │
    ▼ (feeds back to BUSINESS LAYER)
```

**Key insight**: Software engineering is a feedback loop. Every layer feeds information to every other layer. Your job as a developer is to participate effectively in ALL four layers, not just "Execution."

---

## 4. How AI Is Used Here

In 2026, AI is deeply embedded in the software development lifecycle:

### PRD Analysis
- **Prompt**: "Here's our PRD for a real-time collaboration feature. Identify technical risks, missing requirements, and suggest system architecture considerations."
- AI can spot gaps PMs miss — scalability concerns, edge cases, security implications.

### Technical Design
- **Prompt**: "Design a system that handles 10,000 concurrent WebSocket connections for collaborative editing. Consider conflict resolution, scaling, and failure modes."
- AI generates initial architecture that you refine based on your specific constraints.

### Code Review
- **Tools**: GitHub Copilot code review, Cursor AI review
- AI catches common issues: security vulnerabilities, performance problems, missing error handling
- **You** catch architectural issues, business logic errors, and design smell

### Sprint Planning
- AI can break down feature requests into technical tickets
- **Prompt**: "Break this feature into engineering tickets with acceptance criteria: [feature description]"
- You validate the breakdown against your system knowledge

### Incident Response
- AI analyzes error logs, stack traces, and metrics to suggest root causes
- **Prompt**: "Here are the last 100 error logs. Identify patterns and likely root cause."
- You verify the analysis and make the final call on mitigation

**Critical mindset**: AI is your staff-level pair programmer. It has broad knowledge but no context about your specific system, team, or business. You provide the context; AI provides the analysis.

---

## 5. Common Engineering Mistakes

### Mistake 1: Skipping the Design Phase
"Let's just start coding and figure it out." This works for a weekend project. It fails catastrophically for production systems. You end up rewriting 60% of the code when you discover a fundamental architecture flaw in week 4.

### Mistake 2: Vague Acceptance Criteria
"Make the dashboard faster" is not a ticket. "Reduce dashboard load time from 4.2s to under 1.5s at P95" is a ticket. Without measurable criteria, you can never be "done."

### Mistake 3: Not Writing ADRs
Six months later, someone asks "why are we using Redis instead of Memcached?" Nobody remembers. The engineer who made the decision left. Now you're stuck reverse-engineering a decision without context.

### Mistake 4: Ignoring Tech Debt
Every shortcut has interest. A quick hack to ship faster today becomes a week of debugging next quarter. Track it. Schedule time to pay it down. Communicate the business impact: "This tech debt is causing 2 hours of developer time per week in workarounds."

### Mistake 5: Over-Engineering the First Version
Building a microservices architecture for an app with 10 users. Using Kubernetes when a $5/month Railway deployment would work. Start simple. Evolve the architecture as the system demands.

### Mistake 6: Not Understanding the Business Context
You optimize database queries from 50ms to 5ms, but the feature is used by 3 people once a month. Meanwhile, the checkout flow crashing costs $50k/day. Prioritization matters more than technical perfection.

---

## 6. Practical Exercises

### Exercise 1: Read a PRD Critically
Find a public PRD template (many exist on Notion's template gallery). Write a review as if you were the lead engineer. Identify:
- What's missing technically?
- What assumptions are made?
- What are the biggest technical risks?

### Exercise 2: Write an ADR
Pick a technology decision you've made recently (even for a personal project). Write a formal ADR following the template above. Include alternatives you considered and why you rejected them.

### Exercise 3: Incident Simulation
Imagine your e-commerce site is returning 500 errors on the checkout page. Write:
- A timeline of how you'd investigate
- What metrics and logs you'd check
- Three likely root causes
- Mitigation steps for each

### Exercise 4: Ticket Breakdown
Take this feature: "Users should be able to invite team members to their organization via email." Break it into 5-8 engineering tickets with acceptance criteria.

### Exercise 5: Map Your Current (or Hypothetical) Team
Draw the interaction model: Who talks to whom? Where are the bottlenecks? Where does information get lost?

---

## 7. Real Production Examples

### Spotify's Squad Model
Spotify organized engineers into autonomous "squads" (small cross-functional teams), grouped into "tribes." Each squad owns a feature area (search, playlists, payments) and operates like a mini-startup. This structure helped them scale from 30 to 3,000+ engineers while maintaining velocity.

**Lesson**: Organizational structure directly affects software architecture (Conway's Law — "Organizations design systems that mirror their communication structure").

### Amazon's "Two-Pizza Teams"
Jeff Bezos mandated that every team should be small enough to be fed by two pizzas (6-10 people). Each team owns a service end-to-end (build, deploy, operate). This is how Amazon evolved into a microservices architecture.

**Lesson**: Team size and ownership model drive architecture decisions.

### Google's Post-Mortem Culture
After every significant incident, Google writes a blameless post-mortem. These are shared widely internally. The focus is on systemic failures, not individual mistakes. This culture of learning is why Google's systems are among the most reliable in the world.

**Lesson**: How you handle failure determines your long-term reliability.

### GitLab's Handbook-First Approach
GitLab runs one of the world's largest all-remote companies. Every process, decision, and policy is documented in a public handbook (2,000+ pages). This is the ultimate example of "documentation as culture."

**Lesson**: Documentation isn't a chore — it's a competitive advantage, especially for remote teams.

---

## 8. Resources

### Books
| Title | Author | Type | Link |
|-------|--------|------|------|
| An Elegant Puzzle: Systems of Engineering Management | Will Larson | Book | https://press.stripe.com/an-elegant-puzzle |
| The Manager's Path | Camille Fournier | Book | https://www.oreilly.com/library/view/the-managers-path/9781491973882/ |
| The Staff Engineer's Path | Tanya Reilly | Book | https://www.oreilly.com/library/view/the-staff-engineers/9781098118730/ |
| Team Topologies | Matthew Skelton & Manuel Pais | Book | https://teamtopologies.com/book |

### Articles & Blogs
| Title | Author/Company | Type | Link |
|-------|---------------|------|------|
| Shape Up | Basecamp | Free Book | https://basecamp.com/shapeup |
| How Big Tech Runs Tech Projects | Gergely Orosz | Blog | https://blog.pragmaticengineer.com/ |
| Spotify Engineering Culture | Spotify | Video | https://engineering.atspotify.com/ |
| The Pragmatic Engineer Newsletter | Gergely Orosz | Newsletter | https://newsletter.pragmaticengineer.com/ |

### YouTube
| Title | Channel | Type | Link |
|-------|---------|------|------|
| How Software Engineering Actually Works | Fireship | Video | https://youtube.com/@fireship |
| Engineering Management | LeadDev | Video/Conference | https://youtube.com/@LeadDev |

### Documentation
| Title | Author/Company | Type | Link |
|-------|---------------|------|------|
| Lenny's Newsletter | Lenny Rachitsky | Newsletter | https://lennysnewsletter.com |
| GitLab Handbook | GitLab | Public Handbook | https://handbook.gitlab.com |
| Atlassian Agile Guide | Atlassian | Guide | https://www.atlassian.com/agile |

---

*Next: [02 — Networking & the Internet](02-networking-and-internet.md) — The physical and logical foundation everything runs on.*
