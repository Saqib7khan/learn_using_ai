# 16 — Data & Analytics

> **Every decision in a modern company is informed by data.** Product managers look at funnels, engineers monitor error rates, executives track revenue. Understanding how data flows from raw events to actionable insights — and how to architect these systems — is essential. You don't need to be a data scientist, but you must understand the data platform your code generates data for.

---

## 1️⃣ Concept Explanation

### 1.1 The Data Stack (How Data Flows)

```
┌──────────────────────────────────────────────────────────────┐
│                    DATA GENERATION                            │
│                                                              │
│  User clicks │ API calls │ Transactions │ Logs │ IoT sensors │
└──────────────────────────┬───────────────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────────────┐
│                    DATA COLLECTION                            │
│                                                              │
│  Event Tracking    │  CDC (Change Data    │  API Ingestion   │
│  (Segment,         │   Capture from DB)   │  (pull from      │
│   Rudderstack,     │  (Debezium,          │   external APIs) │
│   PostHog)         │   Fivetran)          │                  │
└──────────────────────────┬───────────────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────────────┐
│                    DATA STORAGE                               │
│                                                              │
│  Data Lake (S3, GCS)  │  Data Warehouse (Snowflake,         │
│  Raw, unstructured     │  BigQuery, Redshift, ClickHouse)   │
│                        │  Structured, queryable              │
└──────────────────────────────┬───────────────────────────────┘
                               │
                               ▼
┌──────────────────────────────────────────────────────────────┐
│                    DATA TRANSFORMATION                        │
│                                                              │
│  dbt (SQL-based transforms)  │  Spark / Flink (heavy ETL)   │
│  Clean, model, aggregate     │  Real-time stream processing  │
│  Version controlled SQL      │                               │
└──────────────────────────────┬───────────────────────────────┘
                               │
                               ▼
┌──────────────────────────────────────────────────────────────┐
│                    DATA CONSUMPTION                           │
│                                                              │
│  BI Dashboards  │  Product Analytics  │  ML Feature   │ AI  │
│  (Metabase,     │  (Amplitude,        │  Store        │ RAG │
│   Looker,       │   Mixpanel,         │  (Feast,      │     │
│   Tableau)      │   PostHog)          │   Tecton)     │     │
└──────────────────────────────────────────────────────────────┘
```

### 1.2 Key Concepts

**ETL vs ELT:**
- **ETL (Extract, Transform, Load):** Transform data before loading. Traditional approach.
- **ELT (Extract, Load, Transform):** Load raw data, transform in the warehouse. Modern approach. Cheaper storage makes this practical.

**Batch vs Streaming:**
- **Batch:** Process accumulated data on a schedule (hourly, daily). dbt, Spark.
- **Streaming:** Process events in real-time as they arrive. Kafka, Flink, Kinesis.
- **Most companies use both:** Streaming for alerting and real-time dashboards, batch for deep analytics and ML.

**Data Warehouse vs Data Lake vs Data Lakehouse:**

| Concept | What It Is | Examples | Best For |
|---------|-----------|----------|----------|
| **Data Warehouse** | Structured, schema-enforced storage optimized for queries | Snowflake, BigQuery, Redshift | BI, SQL analytics |
| **Data Lake** | Raw storage for any format (JSON, CSV, Parquet, images) | S3, GCS, ADLS | ML, raw data preservation |
| **Data Lakehouse** | Combines both — structured queries over lake storage | Databricks, Delta Lake, Apache Iceberg | Best of both worlds |

### 1.3 Event Tracking Architecture

Modern analytics is **event-based**. Every user action becomes a structured event:

```json
{
  "event": "button_clicked",
  "user_id": "user_abc123",
  "timestamp": "2026-03-12T10:30:00Z",
  "properties": {
    "button_name": "upgrade_to_pro",
    "page": "/pricing",
    "plan_selected": "pro_monthly",
    "source": "banner_cta"
  },
  "context": {
    "device": "desktop",
    "browser": "Chrome 120",
    "country": "US",
    "session_id": "sess_xyz789"
  }
}
```

**Event Tracking Plan:**
Every company needs a tracking plan — a document listing every event, its properties, and when it fires. Without this, analytics data is garbage.

| Event Name | When It Fires | Key Properties |
|-----------|---------------|----------------|
| `page_viewed` | Every page load | `page_path`, `referrer` |
| `signup_started` | Click "Sign Up" | `source`, `plan` |
| `signup_completed` | Account created | `method` (email/Google/GitHub) |
| `feature_used` | Core feature interaction | `feature_name`, `duration` |
| `upgrade_initiated` | Click upgrade button | `from_plan`, `to_plan` |
| `payment_completed` | Successful payment | `amount`, `plan`, `period` |
| `error_encountered` | User hits an error | `error_type`, `page`, `stack` |

### 1.4 Product Analytics Concepts

**Funnel Analysis:**
```
Visit Homepage: 10,000 users
  │
  ▼  (15% conversion)
Sign Up Page:    1,500 users
  │
  ▼  (60% conversion)
Account Created:   900 users
  │
  ▼  (30% conversion)
First Feature Use: 270 users
  │
  ▼  (20% conversion)
Paid Conversion:    54 users

Overall: 10,000 → 54 = 0.54% homepage-to-paid conversion
```

**Cohort Analysis:**
Group users by when they signed up (weekly/monthly), then track retention:

```
         Week 1    Week 2    Week 3    Week 4
Jan cohort  100%     45%       30%       25%
Feb cohort  100%     50%       35%       28%
Mar cohort  100%     55%       40%       —
```
If retention improves cohort-over-cohort, your product is getting better.

**Key Metrics Every Developer Should Know:**
- **DAU/MAU:** Daily/Monthly Active Users. DAU/MAU ratio measures stickiness.
- **Retention Rate:** % of users who come back after N days/weeks.
- **Churn Rate:** % of paying users who cancel per period.
- **LTV (Lifetime Value):** Average revenue per customer over their lifetime.
- **CAC (Customer Acquisition Cost):** Cost to acquire one customer.
- **LTV:CAC Ratio:** Should be > 3:1 for a healthy SaaS business.
- **NPS (Net Promoter Score):** Would you recommend this? -100 to +100.
- **ARPU (Average Revenue Per User):** Total revenue / Total users.
- **MRR/ARR (Monthly/Annual Recurring Revenue):** The north star for SaaS.

### 1.5 dbt (Data Build Tool)

dbt is the most important transformation tool in the modern data stack. It lets you write SQL transformations that are version-controlled, tested, and documented.

```
dbt Project Structure:
├── models/
│   ├── staging/           # Clean raw data
│   │   ├── stg_users.sql
│   │   ├── stg_events.sql
│   │   └── stg_payments.sql
│   ├── intermediate/      # Business logic joins
│   │   ├── int_user_sessions.sql
│   │   └── int_payment_enriched.sql
│   └── marts/             # Final tables for BI/products
│       ├── fct_revenue.sql
│       ├── fct_user_activity.sql
│       └── dim_users.sql
├── tests/                 # Data quality checks
├── macros/                # Reusable SQL functions
└── dbt_project.yml
```

**Key dbt concepts:**
- **Models:** SQL SELECT statements that dbt materializes as tables or views.
- **Materializations:** Table, view, incremental (append new data), ephemeral (CTE).
- **Tests:** `not_null`, `unique`, `accepted_values`, `relationships` — catch data quality issues.
- **Sources:** Define and test raw data inputs.
- **Lineage:** dbt auto-generates a DAG showing how data flows from raw → final.

---

## 2️⃣ Why This Matters in Real Companies

### Product Decisions
- "Should we build feature X?" → Look at usage data for similar features.
- "Is the new onboarding flow better?" → A/B test, measure funnel conversion.
- "Why did churn increase last month?" → Cohort analysis, feature usage correlation.

### Engineering Decisions
- "Is the new deployment causing errors?" → Real-time error rate dashboards.
- "Which API endpoint is slowest?" → P95 latency by endpoint.
- "Are we hitting DB connection limits?" → Connection pool utilization metrics.

### Business Decisions
- "Which marketing channel brings the best customers?" → Attribution + LTV analysis.
- "Can we afford to lower prices?" → Revenue modeling with elastic demand.
- "Which market should we expand to?" → Usage by geography.

### Data Engineering at Scale
- Netflix processes **500 billion events per day**.
- Uber's real-time analytics platform processes **trillions of Kafka messages daily**.
- Spotify's data platform powers personalized playlists for 600M+ users.

---

## 3️⃣ Architecture Mental Model

### Modern Data Platform Architecture

```
┌─────────────────────────────────────────────────────────┐
│                 Application Layer                        │
│                                                          │
│  Next.js App    │  Mobile App    │  Admin Dashboard      │
│       │                │                │                │
│       └────────────────┴────────────────┘                │
│                        │                                 │
│              Event Tracking SDK                          │
│           (Segment / PostHog / Custom)                   │
└───────────────────────┬─────────────────────────────────┘
                        │
            ┌───────────┴───────────┐
            │                       │
            ▼                       ▼
┌───────────────────┐   ┌───────────────────┐
│   Event Stream    │   │   Application DB  │
│   (Kafka)         │   │   (PostgreSQL)    │
│                   │   │                   │
│ Real-time events  │   │ Transactional     │
│ Clickstream       │   │ data              │
│ User actions      │   │                   │
└─────────┬─────────┘   └─────────┬─────────┘
          │                       │
          │              CDC (Debezium/Fivetran)
          │                       │
          ▼                       ▼
┌─────────────────────────────────────────────┐
│              Data Warehouse                  │
│           (Snowflake / BigQuery)             │
│                                              │
│   Raw Layer    →   dbt Transforms   →  Marts │
│   (raw events,     (clean, join,      (final │
│    CDC data)        aggregate)        tables) │
└──────────┬──────────────────────┬────────────┘
           │                      │
           ▼                      ▼
┌──────────────────┐   ┌──────────────────┐
│  BI Dashboard    │   │  Reverse ETL     │
│  (Metabase/      │   │  (Census/        │
│   Looker)        │   │   Hightouch)     │
│                  │   │                  │
│  Business users  │   │  Push data back  │
│  self-serve      │   │  to app (user    │
│  analytics       │   │  segments →      │
│                  │   │  email tool)     │
└──────────────────┘   └──────────────────┘
```

### Real-Time Analytics Architecture

```
┌──────────┐    ┌──────────┐    ┌───────────────┐    ┌──────────┐
│ Events   │───▶│ Kafka    │───▶│ Stream        │───▶│ Real-    │
│ (user    │    │ Topics   │    │ Processor     │    │ Time DB  │
│  actions)│    │          │    │ (Flink/       │    │ (Click-  │
└──────────┘    └──────────┘    │  Kafka        │    │  House/  │
                                │  Streams)     │    │  Druid)  │
                                │               │    └────┬─────┘
                                │ Aggregate:    │         │
                                │ - Count by    │         ▼
                                │   5-min window│    ┌──────────┐
                                │ - Sessionize  │    │ Live     │
                                │ - Detect      │    │ Dashboard│
                                │   anomalies   │    │          │
                                └───────────────┘    └──────────┘
```

---

## 4️⃣ How AI Will Be Used Here

### AI-Powered Analytics (2026 Reality)
- **Natural Language → SQL:** "Show me revenue by plan for the last 6 months" → AI generates SQL query.
- **Anomaly Detection:** AI monitors metrics and alerts on unusual patterns before humans notice.
- **Automated Insights:** "Revenue dropped 15% this week. Contributing factors: 1) Higher churn in EU markets, 2) Payment failure spike on March 8th."
- **Predictive Analytics:** ML models predict churn, LTV, demand — powered by the data platform.

### AI-Assisted Data Engineering
```
Prompt: "Create a dbt model that calculates monthly recurring revenue 
(MRR) by joining the subscriptions and payments tables. 
Handle upgrades, downgrades, and churn."

AI generates the SQL transformation, but you must verify:
- Join conditions are correct
- Date handling accounts for timezone
- MRR calculation matches your accounting definition
- Edge cases: mid-month changes, refunds, annual-to-monthly conversion
```

### AI for Event Tracking Implementation
- "Generate a tracking plan for a SaaS onboarding flow"
- "Implement Segment analytics event tracking in my Next.js app for these events: [list]"
- "Create a dbt model to transform raw Segment events into a clean user_sessions table"

---

## 5️⃣ Common Engineering Mistakes

### Mistake 1: No Tracking Plan
```
WRONG: Developers add random events with inconsistent naming
  track("Click Button")
  track("btn_click") 
  track("user-clicked-thing")
  
RIGHT: Documented tracking plan with consistent naming convention
  track("button_clicked", { button_name: "upgrade_cta", page: "/pricing" })
  
Use a naming convention: object_action (button_clicked, form_submitted, page_viewed)
```

### Mistake 2: Tracking Everything
```
WRONG: Track every mouse move, scroll, and keystroke (500 events/page)
RIGHT: Track meaningful user actions that inform product decisions
  - Did they complete the funnel?
  - Did they use the core feature?
  - Where did they drop off?
  
More events = more cost, more noise, harder to analyze
```

### Mistake 3: Not Testing Data Pipelines
```
WRONG: dbt model runs → assume data is correct
RIGHT: 
  - dbt tests: not_null, unique, accepted_values
  - Row count checks: did the transformation lose data?
  - Freshness checks: is the data stale?
  - Schema tests: did upstream schema change?
  - Sample comparison: manual spot-check against source
```

### Mistake 4: Ignoring Data Privacy
```
WRONG: Track user email, IP, and PII in analytics events
RIGHT:
  - Anonymize or pseudonymize PII
  - Respect consent (GDPR: explicit opt-in for analytics in EU)
  - Support data deletion requests (right to be forgotten)
  - Separate PII from analytics data
  - Use PostHog (self-hosted) or privacy-focused tools
```

### Mistake 5: No Data Freshness Monitoring
```
WRONG: Dashboard shows data from last week and nobody notices
RIGHT:
  - dbt source freshness tests
  - Alerting when data pipeline fails or data is stale
  - SLA on data freshness (e.g., "dashboards reflect data < 1 hour old")
  - Data quality monitoring (Monte Carlo, Elementary, Great Expectations)
```

---

## 6️⃣ Practical Exercises

### Exercise 1: Design a Product Analytics System
You're building a project management SaaS (like Notion). Design the analytics system:
- What events do you track?
- How does data flow from app → warehouse → dashboard?
- What metrics does the product team need?
- How do you handle A/B testing?

### Exercise 2: Design a Real-Time Dashboard Architecture
Your e-commerce platform needs a live dashboard showing:
- Orders per minute
- Revenue (last 24 hours, updating every minute)
- Inventory levels
- Error rates by API endpoint

Design the architecture from event emission to visualization.

### Exercise 3: Design a Data Privacy Compliance System
Your SaaS operates in the EU and US. Design a system that:
- Respects GDPR consent for analytics tracking
- Supports "Right to be Forgotten" (delete all user data)
- Separates PII from analytics data
- Allows marketing attribution without tracking individual users

### Exercise 4: Design a dbt Transformation Layer
Given raw tables: `raw_events`, `raw_users`, `raw_subscriptions`, `raw_payments`, design a dbt project that produces:
- `dim_users` (user dimension with plan, signup date, country)
- `fct_daily_active_users` (DAU by day)
- `fct_monthly_revenue` (MRR, broken down by plan)
- `fct_conversion_funnel` (signup → activation → payment)

---

## 7️⃣ Real Production Examples

### Spotify — Data-Driven Personalization
- **Architecture:** Event-driven (Kafka) → Data Lake (GCS) → BigQuery + internal ML platform.
- **Scale:** Billions of events daily from 600M+ users.
- **Key Feature:** "Discover Weekly" — ML model trained on listening data, refreshed weekly.
- **Lesson:** The data platform IS the product. Better data → better recommendations → more engagement.

### Netflix — Experimentation Platform
- **Architecture:** Custom A/B testing platform processes all user interactions.
- **Scale:** Every UI change, recommendation algorithm, and encoding setting is A/B tested.
- **Key Insight:** Netflix estimated that their A/B testing platform is worth $1B/year in retained subscribers.
- **Lesson:** You can't improve what you don't measure. Invest in experimentation infrastructure early.

### Uber — Real-Time Analytics
- **Architecture:** Apache Kafka → Apache Flink → Apache Pinot for real-time, Hive/Spark for batch.
- **Scale:** Trillions of messages, petabytes of data.
- **Key Feature:** Real-time surge pricing based on supply/demand analytics.
- **Lesson:** Real-time analytics enables real-time business decisions.

### Airbnb — Democratized Data
- **Architecture:** Airflow (they created it!) for orchestration, Hive → Presto → Superset for BI.
- **Key Innovation:** Made data accessible to non-engineers through internal tools and self-serve dashboards.
- **Lesson:** The best data platform is one that non-engineers can use independently.

---

## 8️⃣ Resources

### Books
| Title | Author | Type | Link |
|-------|--------|------|------|
| *Fundamentals of Data Engineering* | Joe Reis, Matt Housley | Book | oreilly.com/library/view/fundamentals-of-data/9781098108298 |
| *Designing Data-Intensive Applications* | Martin Kleppmann | Book | dataintensive.net |
| *The Data Warehouse Toolkit* | Ralph Kimball | Book | kimballgroup.com |

### Engineering Blogs
| Title | Author/Company | Type | Link |
|-------|---------------|------|------|
| How Spotify Uses Data | Spotify Engineering | Blog | engineering.atspotify.com |
| Uber's Real-Time Analytics | Uber Engineering | Blog | eng.uber.com |
| Netflix Data Engineering | Netflix Tech Blog | Blog | netflixtechblog.com |
| Airbnb's Data Platform | Airbnb Engineering | Blog | medium.com/airbnb-engineering |
| dbt Best Practices | dbt Labs | Blog | docs.getdbt.com/best-practices |

### YouTube
| Title | Channel | Type | Link |
|-------|---------|------|------|
| Modern Data Stack Explained | Seattle Data Guy | Video | youtube.com/@SeattleDataGuy |
| dbt Fundamentals | dbt Labs | Course | courses.getdbt.com |
| Data Engineering Zoomcamp | DataTalksClub | Course | youtube.com/@DataTalksClub |
| Analytics Engineering | ByteByteGo | Video | youtube.com/@ByteByteGo |

### Documentation
| Title | Author/Company | Type | Link |
|-------|---------------|------|------|
| dbt Documentation | dbt Labs | Docs | docs.getdbt.com |
| Snowflake Documentation | Snowflake | Docs | docs.snowflake.com |
| BigQuery Documentation | Google | Docs | cloud.google.com/bigquery/docs |
| Apache Kafka Documentation | Apache | Docs | kafka.apache.org/documentation |
| PostHog Documentation | PostHog | Docs | posthog.com/docs |

---

## Summary

```
Data & Analytics Knowledge Hierarchy:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Level 1: Event Tracking
  └── Track meaningful user actions with consistent naming

Level 2: Product Analytics
  └── Funnels, cohorts, retention, A/B testing

Level 3: Data Pipeline (ELT)
  └── Collection → Storage → Transformation → Consumption

Level 4: Data Modeling (dbt)
  └── Staging → Intermediate → Marts, testing, documentation

Level 5: Real-Time Analytics
  └── Streaming, windowed aggregation, live dashboards

Level 6: Data Platform at Scale
  └── Data mesh, data contracts, data quality, governance
```

**The key insight:** Data is not an afterthought — it's infrastructure. Every feature you build generates data. Design your event tracking as carefully as you design your API. The companies that win are the ones that make better decisions faster, and that requires a solid data foundation.
