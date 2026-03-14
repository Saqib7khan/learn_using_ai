# 12 — Observability & Monitoring

> **Prerequisite:** Chapters 08, 10 (Backend Architecture, DevOps)
> **What you'll learn:** The three pillars of observability (logs, metrics, traces), alerting strategies, error tracking, and how to know what's happening in production before your users tell you.

---

## 1 — Concept Explanation

Observability is the ability to understand what's happening inside your system by examining its outputs. In production, you can't attach a debugger or add `console.log`. You need **logs, metrics, and traces** working together to answer: "What broke, where, and why?"

### 1.1 The Three Pillars

**Logs — What Happened**

Logs are timestamped records of discrete events:

```json
{
  "timestamp": "2026-03-12T14:23:45.123Z",
  "level": "error",
  "message": "Failed to process payment",
  "traceId": "abc-123-def-456",
  "userId": "user_789",
  "orderId": "order_456",
  "error": "Card declined: insufficient funds",
  "service": "payment-service",
  "environment": "production"
}
```

**Structured logging (JSON) vs unstructured logging (plain text):**
```
Unstructured: "2026-03-12 ERROR: Payment failed for user 789 on order 456"
  → Hard to search, filter, and aggregate programmatically

Structured: { "level": "error", "userId": "user_789", "orderId": "order_456", ... }
  → Queryable: "Show me all errors for user_789 in the last hour"
  → Aggregatable: "How many payment errors per minute?"
```

**Log Levels:**
| Level | When to Use |
|-------|------------|
| **ERROR** | Something broke. Action needed. Payment failed, database down. |
| **WARN** | Something suspicious. Not broken yet. Cache miss spike, slow query. |
| **INFO** | Normal business events. User logged in, order placed, job completed. |
| **DEBUG** | Detailed technical info. Function inputs/outputs, query details. |

**Production rule:** INFO and above in production. DEBUG only when actively investigating.

**Metrics — How the System is Performing**

Metrics are numerical measurements over time:

```
http_request_duration_seconds{method="GET", path="/api/users", status="200"}
  → Histogram: p50=45ms, p95=120ms, p99=450ms

http_requests_total{method="GET", path="/api/users", status="200"}
  → Counter: 1,247,832 requests

active_database_connections
  → Gauge: 47 (current value)

queue_depth{queue="email-jobs"}
  → Gauge: 1,234 (jobs waiting)
```

**Types of metrics:**
- **Counter:** Only goes up. Total requests, total errors. "How many requests since startup?"
- **Gauge:** Goes up and down. Current connections, memory usage, queue depth. "What is it right now?"
- **Histogram:** Distribution of values. Request latency, response sizes. "What does the distribution look like?"

**The RED Method (for services):**
- **Rate:** Requests per second
- **Errors:** Error rate (percentage of failed requests)
- **Duration:** How long requests take (p50, p95, p99)

**The USE Method (for resources):**
- **Utilization:** How busy (CPU at 80%, memory at 60%)
- **Saturation:** How queued (10 tasks waiting in the queue)
- **Errors:** How many errors (disk write failures)

**Traces — The Request Journey**

A trace follows a single request through your entire system (covered in Chapter 05, Section 9):

```
Trace ID: abc-123-def-456
├── [API Gateway] 0ms-520ms
│   ├── [Auth Service] 5ms-25ms (validate JWT)
│   ├── [Order Service] 30ms-480ms
│   │   ├── [Database Query] 35ms-60ms (SELECT order)
│   │   ├── [Payment Service] 65ms-400ms ← SLOW!
│   │   │   └── [Stripe API] 70ms-395ms ← External dependency
│   │   └── [Cache Write] 405ms-410ms
│   └── [Response] 485ms-520ms
```

At a glance, you can see: this request took 520ms. The bottleneck was Stripe's API (325ms). Everything else was fast. Without traces, you'd just know "it was slow" with no idea where.

### 1.2 Alerting — Knowing Before Users Tell You

**SLIs, SLOs, and SLAs:**

```
SLI (Service Level Indicator) — What you measure
  "99.2% of requests returned 200 in under 500ms last month"

SLO (Service Level Objective) — Your internal target
  "We aim for 99.9% of requests to succeed in under 500ms"

SLA (Service Level Agreement) — Your contractual promise
  "We guarantee 99.5% uptime. Below that, customers get credits."

SLO is stricter than SLA. You want to fix problems before breaching the SLA.
```

**Error Budget:**
```
SLO: 99.9% availability = 43.8 minutes of downtime allowed per month

If you've used 30 minutes this month → 13.8 minutes remaining
  → Slow down risky deployments
  → Focus on reliability over features

If you've used 0 minutes → full budget available
  → Safe to deploy more aggressively
  → Ship features faster
```

**Alert Design:**
```
Good alerts:
  ✓ "Error rate exceeded 5% for 5 minutes" → Something is actually broken
  ✓ "P99 latency exceeded 2s for 10 minutes" → Users are experiencing slowness
  ✓ "Database connection pool at 90%" → Running out of connections soon

Bad alerts:
  ✗ "CPU at 65%" → That's normal under load. Not actionable.
  ✗ "One 500 error occurred" → Occasional errors are normal. Not a pattern.
  ✗ "Disk at 50%" → Not urgent. Not actionable right now.
```

**The golden rule:** Alert on **symptoms** (users are affected), not **causes** (CPU is high). High CPU is only a problem if it causes latency or errors.

### 1.3 Error Tracking

Dedicated error tracking tools capture errors with full context:

```
Error tracked by Sentry:
  Error: "Cannot read property 'email' of null"
  
  Context:
  - Stack trace (exact file and line number)
  - User who experienced it (anonymized)
  - Browser/device/OS
  - Request URL and parameters
  - Breadcrumbs (events leading up to the error)
  - How many users affected
  - First seen / last seen / frequency
  - Release version where it was introduced
```

**Tools:** Sentry (most popular), Bugsnag, LogRocket (also records session replays), Datadog Error Tracking.

---

## 2 — Why This Matters in Real Companies

### Without Observability

```
Monday 9:00 AM: Users start complaining on Twitter
Monday 9:15 AM: Support tickets pile up
Monday 9:30 AM: Engineering hears about it
Monday 9:45 AM: "Which service is broken?" → Check each service manually
Monday 10:30 AM: Found the issue — a database query taking 30 seconds
Monday 11:00 AM: Fix deployed
Monday 11:30 AM: Verified fix works

Total incident time: 2.5 hours. Users angry. Revenue lost.
```

### With Observability

```
Monday 9:00 AM: Latency alert fires (p99 > 2s for 5 minutes)
Monday 9:01 AM: On-call engineer gets PagerDuty notification
Monday 9:05 AM: Opens dashboard → sees latency spike on Order Service
Monday 9:07 AM: Clicks into a slow trace → sees DB query taking 30 seconds
Monday 9:10 AM: Identifies missing index on orders.created_at
Monday 9:15 AM: Adds index (10-second migration)
Monday 9:20 AM: Latency returns to normal

Total incident time: 20 minutes. Most users didn't even notice.
```

### The Observability Stack at Different Stages

**Startup (free/cheap):**
- Sentry (error tracking — free tier)
- Vercel/Railway built-in logs
- Uptime monitoring (Better Uptime, free tier)

**Growth:**
- Sentry + structured logging (Axiom, Logtail)
- Basic dashboards (Grafana Cloud free tier)
- Alerting (PagerDuty/OpsGenie)

**Scale:**
- OpenTelemetry for unified observability
- Datadog or Grafana Cloud (full stack: logs + metrics + traces)
- Custom dashboards per team
- On-call rotations with escalation policies

---

## 3 — Architecture Mental Model

### The Observability Pipeline

```
Your Application
  │
  ├── Logs ──→ Log Collector ──→ Log Storage ──→ Log Search
  │            (Fluentd,         (Elasticsearch,   (Kibana,
  │             Vector)           Loki)             Grafana)
  │
  ├── Metrics ──→ Metrics Scraper ──→ Metrics DB ──→ Dashboards
  │               (Prometheus)        (Prometheus,     (Grafana)
  │                                    Mimir)
  │
  ├── Traces ──→ Trace Collector ──→ Trace Backend ──→ Trace UI
  │              (OTel Collector)     (Jaeger,          (Jaeger UI,
  │                                    Tempo)            Grafana)
  │
  └── Errors ──→ Error Service ──→ Error Dashboard + Alerts
                 (Sentry SDK)       (Sentry)

All connected by: Trace ID (correlation identifier)
```

### What to Monitor — The Dashboard Hierarchy

```
Level 1: Business Metrics Dashboard (Executive)
  - Revenue per hour
  - Active users
  - Conversion rate
  - Error rate visible to users

Level 2: Service Health Dashboard (Engineering)
  - Request rate per service
  - Error rate per service
  - Latency percentiles (p50, p95, p99) per service
  - Database connection pool usage
  - Queue depth and processing rate

Level 3: Infrastructure Dashboard (DevOps)
  - CPU, memory, disk per server/container
  - Network throughput
  - Database replication lag
  - Certificate expiration dates
```

---

## 4 — How AI Will Be Used Here

### Observability Tasks AI Helps With

**Dashboard creation:**
"Create a Grafana dashboard for a Node.js API that shows: request rate, error rate, p95 latency, active database connections, and Redis cache hit ratio."

**Alert rule configuration:**
"Create Prometheus alert rules for: error rate exceeding 5% for 5 minutes, p99 latency exceeding 2 seconds, database connection pool above 80%, and disk usage above 90%."

**Log query writing:**
"Write a Kibana/Loki query to find all requests from user_123 in the last 24 hours that resulted in a 500 error, grouped by service."

**Incident investigation:**
"Our API latency spiked at 3:00 PM. Here are the metrics and logs (paste). Help me identify the root cause."

### AI as an Investigation Partner

In 2026, AI is increasingly used for incident investigation:
1. Feed error logs, metrics, and traces into AI
2. AI identifies patterns: "Error rate increased 10x after deployment v2.3.1. The errors are all from the payment service. Stack traces show a null reference in the new billing calculation."
3. You verify the analysis and implement the fix

This doesn't replace understanding — it accelerates investigation.

---

## 5 — Common Engineering Mistakes

### Mistake 1: No Observability Until Something Breaks
**What happens:** Team builds features for months. Zero logging or monitoring.
**Result:** First production issue → blind debugging. Hours of guesswork.
**Fix:** Set up Sentry + structured logging + basic health checks before you deploy.

### Mistake 2: Alert Fatigue
**What happens:** 200 alerts per day. Too sensitive, too many non-actionable notifications.
**Result:** Team starts ignoring alerts. A real incident gets missed.
**Fix:** Every alert must be actionable. If no one needs to do anything, it shouldn't be an alert — make it a dashboard metric instead. Review alerts monthly: if one never requires action, remove it.

### Mistake 3: Unstructured Logging
**What happens:** `console.log("Error occurred")` with no context, no request ID, no user ID.
**Result:** Thousands of "Error occurred" entries. Impossible to correlate with anything.
**Fix:** Structured JSON logging with consistent fields: timestamp, level, trace ID, service, user ID, and relevant business context.

### Mistake 4: No Trace Correlation
**What happens:** Logs exist in each service but have no shared trace ID.
**Result:** Can't follow a request across services. Debugging microservices is impossible.
**Fix:** OpenTelemetry auto-instrumentation. Propagate trace IDs through HTTP headers. Include trace ID in every log entry.

### Mistake 5: Monitoring Only the Happy Path
**What happens:** Dashboards show request rate and response time. No error tracking.
**Result:** API returns 200 OK but with wrong data. No one notices for weeks.
**Fix:** Monitor business logic correctness too. Track order completion rate, payment success rate, notification delivery rate — not just HTTP status codes.

---

## 6 — Practical Exercises

### Exercise 1: Design a Monitoring Strategy
For an e-commerce application with: web frontend, API server, PostgreSQL, Redis, background workers, and payment processing.

Design:
- What metrics do you collect for each component?
- What are your SLOs?
- What alerts do you set up? (Must be actionable)
- What dashboards do you create? (Business, service, infrastructure)
- What's the on-call escalation path?

### Exercise 2: Incident Investigation
Given these symptoms:
- P99 latency spiked from 200ms to 5s at 3:00 PM
- Error rate increased from 0.1% to 8%
- Errors are all 503 (Service Unavailable)
- No deployments in the last 24 hours
- CPU and memory are normal

What do you investigate first? Write out your investigation plan step by step. What observability data would help you identify the root cause?

### Exercise 3: Structured Logging Design
Design the structured logging schema for your application. What fields does every log entry include? What additional fields are included for:
- HTTP request/response logs
- Database query logs
- Background job logs
- Authentication events
- Error events

### Exercise 4: Evaluate an Alerting Setup
Current alert rules:
1. CPU > 50% → Page on-call
2. Any 5xx error → Page on-call
3. Memory > 60% → Page on-call
4. Response time > 100ms → Page on-call
5. Queue depth > 10 → Page on-call

How would you fix this alerting setup? Which alerts should be adjusted, removed, or replaced?

---

## 7 — Real Production Examples

### Netflix: Observability at Massive Scale
- **Atlas:** Custom metrics system handling 1.3 billion metrics
- **Edgar:** Distributed tracing system for debugging across 1000+ microservices
- **Automated remediation:** Some incidents are detected AND resolved automatically without human intervention
- **Lesson:** At Netflix's scale, observability isn't optional — it's how they keep the service running for 230M subscribers.

### Honeycomb: Modern Observability Pioneer
- **High-cardinality queries:** Can query by any combination of hundreds of fields (user ID, request ID, endpoint, version, etc.)
- **BubbleUp:** Automatically finds what's different about slow/error requests vs normal ones
- **SLO-based alerting:** Alerts fire when the error budget is being consumed too quickly
- **Lesson:** Modern observability is about asking arbitrary questions of your data, not predefined dashboards.

### Uber: Real-Time Monitoring for Millions of Rides
- **M3:** Custom time-series database handling billions of metrics per second
- **Jaeger:** Open-sourced distributed tracing system (now a CNCF project)
- **Real-time dashboards:** Every city, every service, every metric — visible in real time
- **Lesson:** Uber built Jaeger because no existing tool could handle their scale. They open-sourced it for everyone.

### Datadog: The All-in-One Platform
- Combines logs, metrics, traces, error tracking, synthetic monitoring, and security monitoring
- **Service Map:** Automatic visualization of how services communicate
- **Watchdog:** AI-driven anomaly detection — automatically alerts on unusual patterns
- **Lesson:** The trend is toward unified observability platforms where logs, metrics, and traces are correlated automatically.

---

## 8 — Resources

### Books
| Title | Author | Type | Why Read It |
|-------|--------|------|-------------|
| *Observability Engineering* | Charity Majors et al. | Book | Modern observability from the Honeycomb founders |
| *Site Reliability Engineering* | Google SRE Team | Book (free online) | How Google runs production systems |
| *The Art of Monitoring* | James Turnbull | Book | Practical monitoring from infrastructure to application |

### Documentation
| Title | Type | Link |
|-------|------|------|
| OpenTelemetry Documentation | Documentation | https://opentelemetry.io/docs |
| Sentry Documentation | Documentation | https://docs.sentry.io |
| Grafana Documentation | Documentation | https://grafana.com/docs |
| Prometheus Documentation | Documentation | https://prometheus.io/docs |
| Datadog Documentation | Documentation | https://docs.datadoghq.com |

### Engineering Blogs
| Title | Company | Type | Link |
|-------|---------|------|------|
| Observability at Netflix | Netflix | Blog | https://netflixtechblog.com |
| How We Monitor Uber | Uber | Blog | https://eng.uber.com |
| Charity Majors on Observability | Honeycomb | Blog | https://charity.wtf |
| Grafana Labs Blog | Grafana | Blog | https://grafana.com/blog |

### YouTube
| Title | Creator | Type | Link |
|-------|---------|------|------|
| Observability Explained | ByteByteGo | Video | https://www.youtube.com/@ByteByteGo |
| OpenTelemetry Getting Started | CNCF | Video | https://www.youtube.com/@caborsen |
| Monitoring vs Observability | Honeycomb | Video | https://www.youtube.com/@honeycombio |

### Online Resources
| Title | Type | Link |
|-------|------|------|
| Google SRE Book (free) | Book | https://sre.google/sre-book/table-of-contents |
| SLO Workshop | Interactive | https://sre.google/workbook/implementing-slos |
| Awesome Observability | GitHub Repo | https://github.com/adriannovegil/awesome-observability |

---

## Summary

Observability is how you keep systems running in production:

1. **Three pillars:** Logs (what happened), Metrics (how it's performing), Traces (the request journey)
2. **Structured logging** — JSON logs with trace IDs, user IDs, and context. Not `console.log`.
3. **Alert on symptoms, not causes** — Error rate and latency, not CPU and memory.
4. **Error budgets** — Quantify reliability and make data-driven trade-offs between features and stability.
5. **Correlation** — Connect logs, metrics, and traces via trace IDs. See the full picture.
6. **Set up early** — Sentry + structured logging before your first production deployment.

> **Next:** [13 — Testing](13-testing.md) — Testing strategies, test architecture, and ensuring your systems work correctly.
