# Books — Curated Reading List

> The best engineering books, organized by topic and priority. Each book is chosen because it teaches mental models, not syntax.

---

## Tier 1: Essential Reading (Start Here)

| Title | Author | Topic | Why It Matters |
|-------|--------|-------|----------------|
| *Designing Data-Intensive Applications* | Martin Kleppmann | Distributed Systems, Databases | THE book for understanding how modern data systems work. Covers replication, partitioning, consistency, and stream processing. Every senior engineer has read this. |
| *System Design Interview (Vol 1 & 2)* | Alex Xu | System Design | Practical walkthroughs of designing 25+ real systems (URL shortener, chat, notification system, etc.). Best system design interview prep. |
| *The Pragmatic Programmer* | David Thomas, Andrew Hunt | Software Engineering | Timeless advice on being an effective developer. Covers everything from debugging to career growth. Updated 20th anniversary edition. |

---

## Tier 2: Architecture & Design

| Title | Author | Topic | Why It Matters |
|-------|--------|-------|----------------|
| *Clean Architecture* | Robert C. Martin | Software Architecture | Principles of organizing code so it remains maintainable as systems grow. Dependency inversion, boundaries, and component design. |
| *Building Microservices* (2nd Ed) | Sam Newman | Microservices | The definitive guide to microservice architecture. When to use them, how to split, data management, testing, and deployment. |
| *Fundamentals of Software Architecture* | Mark Richards, Neal Ford | Architecture | Comprehensive overview of architecture styles, patterns, and the soft skills needed to be an effective architect. |
| *Software Architecture: The Hard Parts* | Neal Ford, Mark Richards, Pramod Sadalage, Zhamak Dehghani | Architecture | Focuses on the difficult trade-offs: service decomposition, data ownership, distributed transactions. |
| *Domain-Driven Design* | Eric Evans | Architecture | How to model complex business domains in code. Bounded contexts, aggregates, ubiquitous language. Dense but foundational. |
| *Monolith to Microservices* | Sam Newman | Migration | Practical strategies for decomposing monoliths. Strangler fig, branch by abstraction, parallel run. |

---

## Tier 3: Infrastructure & Operations

| Title | Author | Topic | Why It Matters |
|-------|--------|-------|----------------|
| *Site Reliability Engineering* | Google (Betsy Beyer et al.) | SRE/DevOps | Google's approach to running production systems. SLOs, error budgets, incident response, automation. Free online: sre.google/books |
| *The Site Reliability Workbook* | Google (Betsy Beyer et al.) | SRE/DevOps | Practical companion to the SRE book with hands-on examples. Free online. |
| *Observability Engineering* | Charity Majors, Liz Fong-Jones, George Miranda | Observability | How to build observable systems. Structured events, traces, SLOs. By the Honeycomb team. |
| *Database Internals* | Alex Petrov | Databases | Deep dive into how databases work internally: storage engines, B-trees, distributed consensus. For when you want to understand *why* databases behave the way they do. |
| *Web Scalability for Startup Engineers* | Artur Ejsmont | Scaling | Practical guide to scaling web applications. Covers caching, queues, data partitioning, and CDNs. |

---

## Tier 4: Security

| Title | Author | Topic | Why It Matters |
|-------|--------|-------|----------------|
| *The Web Application Hacker's Handbook* | Dafydd Stuttard, Marcus Pinto | Web Security | Comprehensive guide to web application security testing. Covers every attack vector in the OWASP Top 10 and more. |
| *Bulletproof TLS and PKI* | Ivan Ristić | TLS/Cryptography | Deep understanding of TLS, certificates, and the PKI ecosystem. By the creator of SSL Labs. |

---

## Tier 5: AI & Data

| Title | Author | Topic | Why It Matters |
|-------|--------|-------|----------------|
| *AI Engineering* | Chip Huyen | AI Systems | Building production AI systems: evaluation, deployment, monitoring, human feedback. Essential for 2026. |
| *Designing Machine Learning Systems* | Chip Huyen | ML Systems | How to design reliable ML systems: data management, feature engineering, deployment patterns. |
| *Fundamentals of Data Engineering* | Joe Reis, Matt Housley | Data Engineering | Complete overview of the modern data stack: ingestion, storage, transformation, serving. |
| *Build a Large Language Model (From Scratch)* | Sebastian Raschka | LLMs | Understand how LLMs work by building one. Not for production use, but for deep understanding. |

---

## Tier 6: Career & Soft Skills

| Title | Author | Topic | Why It Matters |
|-------|--------|-------|----------------|
| *Staff Engineer* | Will Larson | Career Growth | What staff+ engineers do, how they operate, and how to get there. Includes stories from staff engineers at top companies. |
| *An Elegant Puzzle* | Will Larson | Engineering Management | How engineering organizations work. Even as an IC, understanding management helps you navigate organizations. |
| *The Manager's Path* | Camille Fournier | Career | The engineering career ladder explained. From IC to CTO. Understand each role even if you stay IC. |
| *Thinking in Systems* | Donella Meadows | Systems Thinking | Mental models for understanding complex systems. Applies to both software systems and organizations. |

---

## Tier 7: Payments & Business

| Title | Author | Topic | Why It Matters |
|-------|--------|-------|----------------|
| *Monetizing Innovation* | Madhavan Ramanujam | Pricing | How to design pricing that customers will pay for. Essential if you're building SaaS. |
| *The Subscription Economy* | Tien Tzuo | Business Model | Understanding subscription business models from the CEO of Zuora. |

---

## Reading Strategy

```
Weeks 1-8:   Start "Designing Data-Intensive Applications" (read alongside curriculum)
Weeks 4-12:  "System Design Interview Vol 1" (one chapter per system design study session)
Weeks 8-16:  "The Pragmatic Programmer" (one chapter per week)
Weeks 12+:   Pick from Tier 2-3 based on your focus area
Ongoing:     One technical book per quarter
```
