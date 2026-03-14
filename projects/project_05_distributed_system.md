# Project 05 — Distributed Event Processing System

> **Design a production-ready distributed event processing platform** that ingests millions of events per day from multiple sources, processes them in real-time and batch, and powers dashboards, alerts, and data products. Think: "Build your own Segment/Amplitude/Datadog backend." This project teaches event-driven architecture, stream processing, distributed systems fundamentals, fault tolerance, and data pipeline design.

---

## System Overview

A platform-grade event processing system that:
- Ingests events from web apps, mobile apps, servers, and IoT devices
- Processes events in real-time (< 1 second latency) for alerts and live dashboards
- Processes events in batch for analytics, ML training, and reporting
- Guarantees at-least-once delivery (no event loss)
- Scales horizontally from 1K to 100M events/day
- Supports multi-tenant data isolation

---

## System Architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│                         Event Sources                                 │
│                                                                       │
│  ┌───────────┐  ┌──────────┐  ┌─────────────┐  ┌──────────────┐    │
│  │ Web App   │  │ Mobile   │  │ Backend     │  │ IoT Devices  │    │
│  │ (Browser) │  │ App      │  │ Services    │  │              │    │
│  │           │  │          │  │             │  │ Sensors      │    │
│  │ Page views│  │ Screen   │  │ API events  │  │ Telemetry    │    │
│  │ Clicks    │  │ views    │  │ Errors      │  │ Health       │    │
│  │ Form subs │  │ Gestures │  │ Transactions│  │ Metrics      │    │
│  │ Errors    │  │ Crashes  │  │ System logs │  │              │    │
│  └─────┬─────┘  └────┬─────┘  └──────┬──────┘  └──────┬───────┘    │
│        │             │               │                │             │
│        └─────────────┴───────┬───────┴────────────────┘             │
└──────────────────────────────┼───────────────────────────────────────┘
                               │  HTTPS / gRPC
                               ▼
┌──────────────────────────────────────────────────────────────────────┐
│                      Ingestion Layer                                  │
│                                                                       │
│  ┌──────────────────────────────────────────────────────────────┐    │
│  │                  API Gateway / Load Balancer                  │    │
│  │                  (NGINX / AWS ALB)                            │    │
│  └──────────────────────────┬───────────────────────────────────┘    │
│                             │                                         │
│  ┌──────────────────────────▼───────────────────────────────────┐    │
│  │              Event Collector Service (Stateless)              │    │
│  │                                                               │    │
│  │  • Validate event schema (JSON Schema)                        │    │
│  │  • Enrich: add server_timestamp, geo (IP → country),         │    │
│  │    device info (user agent parsing)                           │    │
│  │  • Assign event_id (UUID v7 for time-ordering)               │    │
│  │  • Route to appropriate Kafka topic                           │    │
│  │  • Return 202 Accepted immediately (async processing)         │    │
│  │                                                               │    │
│  │  Horizontal scaling: 3-50 instances behind load balancer      │    │
│  └──────────────────────────┬───────────────────────────────────┘    │
└──────────────────────────────┼───────────────────────────────────────┘
                               │
                               ▼
┌──────────────────────────────────────────────────────────────────────┐
│                     Message Broker (Kafka)                             │
│                                                                       │
│  ┌─────────────────┐  ┌─────────────────┐  ┌──────────────────┐     │
│  │ events.raw       │  │ events.enriched  │  │ events.dead_letter│    │
│  │                 │  │                 │  │                  │     │
│  │ Partitions: 12  │  │ Partitions: 12  │  │ Partitions: 3   │     │
│  │ Retention: 7d   │  │ Retention: 30d  │  │ Retention: 90d  │     │
│  │ Replication: 3  │  │ Replication: 3  │  │ Replication: 3  │     │
│  └─────────────────┘  └─────────────────┘  └──────────────────┘     │
│                                                                       │
│  ┌─────────────────┐  ┌─────────────────┐  ┌──────────────────┐     │
│  │ alerts.triggered │  │ metrics.1m       │  │ events.user_*    │    │
│  │                 │  │                 │  │ (per-tenant)     │     │
│  │ Alert events    │  │ Pre-aggregated  │  │ Tenant-isolated  │     │
│  │                 │  │ metrics         │  │ topics           │     │
│  └─────────────────┘  └─────────────────┘  └──────────────────┘     │
└───────────────────────────┬──────────────────────────────────────────┘
                            │
              ┌─────────────┼──────────────┐
              │             │              │
              ▼             ▼              ▼
┌──────────────────┐ ┌────────────┐ ┌──────────────────┐
│  Real-Time       │ │ Batch      │ │ Routing          │
│  Stream          │ │ Processing │ │ Service          │
│  Processing      │ │            │ │                  │
│                  │ │ (Spark /   │ │ Webhook delivery │
│  (Kafka Streams  │ │ dbt + DWH) │ │ S3 export        │
│  or Flink)       │ │            │ │ BigQuery sync    │
│                  │ │ Hourly     │ │ Custom dest.     │
│  < 1s latency    │ │ Daily      │ │                  │
│                  │ │ aggregation│ │                  │
└────────┬─────────┘ └──────┬─────┘ └────────┬─────────┘
         │                  │                 │
         ▼                  ▼                 ▼
┌──────────────────────────────────────────────────────────────────────┐
│                         Storage Layer                                 │
│                                                                       │
│  ┌──────────────────┐  ┌──────────────┐  ┌────────────────────┐     │
│  │ TimescaleDB /    │  │ ClickHouse / │  │ S3 / Data Lake     │     │
│  │ InfluxDB         │  │ BigQuery     │  │                    │     │
│  │                  │  │              │  │ Raw events (Parquet)│     │
│  │ Real-time        │  │ Analytics    │  │ Partitioned by     │     │
│  │ dashboards       │  │ warehouse    │  │ date + tenant      │     │
│  │ Alerts engine    │  │ Historical   │  │ ML training data   │     │
│  │ Last 30 days     │  │ queries      │  │ Compliance archive │     │
│  └──────────────────┘  └──────────────┘  └────────────────────┘     │
│                                                                       │
│  ┌──────────────────┐  ┌──────────────┐                              │
│  │ Redis            │  │ PostgreSQL   │                              │
│  │                  │  │              │                              │
│  │ Real-time        │  │ Metadata:    │                              │
│  │ counters         │  │ Event schemas│                              │
│  │ Rate limiting    │  │ Tenants      │                              │
│  │ Deduplication    │  │ Alert rules  │                              │
│  │ window           │  │ Destinations │                              │
│  └──────────────────┘  └──────────────┘                              │
└──────────────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌──────────────────────────────────────────────────────────────────────┐
│                     Presentation Layer                                 │
│                                                                       │
│  ┌──────────────────┐  ┌──────────────┐  ┌────────────────────┐     │
│  │ Real-Time        │  │ Analytics    │  │ Alert Manager       │     │
│  │ Dashboard        │  │ Explorer     │  │                    │     │
│  │                  │  │              │  │ Rule engine         │     │
│  │ Live event feed  │  │ Custom       │  │ Notification        │     │
│  │ Counters         │  │ queries      │  │ channels:           │     │
│  │ Sparklines       │  │ Funnels      │  │ - Slack             │     │
│  │ Maps             │  │ Cohorts      │  │ - PagerDuty         │     │
│  │                  │  │ Retention    │  │ - Email             │     │
│  │ WebSocket push   │  │ Segments     │  │ - Webhook           │     │
│  └──────────────────┘  └──────────────┘  └────────────────────┘     │
└──────────────────────────────────────────────────────────────────────┘
```

---

## Event Schema

### Standard Event Format

```json
{
  "event_id": "01904d3e-7c4a-7f8a-bc12-3456789abcde",
  "event_type": "page_viewed",
  "timestamp": "2026-01-15T14:30:00.123Z",
  "received_at": "2026-01-15T14:30:00.456Z",
  
  "context": {
    "tenant_id": "org_abc123",
    "user_id": "user_xyz789",
    "anonymous_id": "anon_456def",
    "session_id": "sess_789ghi",
    "ip": "203.0.113.42",
    "user_agent": "Mozilla/5.0 ...",
    "locale": "en-US",
    "timezone": "America/New_York",
    "page": {
      "url": "https://app.example.com/dashboard",
      "path": "/dashboard",
      "referrer": "https://google.com",
      "title": "Dashboard - Example App"
    },
    "device": {
      "type": "desktop",
      "os": "macOS 14.2",
      "browser": "Chrome 120"
    },
    "geo": {
      "country": "US",
      "region": "CA",
      "city": "San Francisco"
    }
  },
  
  "properties": {
    "dashboard_type": "analytics",
    "widgets_loaded": 5,
    "load_time_ms": 1234
  },
  
  "metadata": {
    "sdk_version": "2.1.0",
    "sdk_name": "web",
    "batch_id": "batch_abc",
    "retry_count": 0
  }
}
```

### Schema Registry

```
Event types are registered in a schema registry.
Each event type has a versioned JSON Schema.

Schema validation happens at ingestion:
  - Unknown event types → accepted but flagged
  - Schema violations → logged + sent to dead letter queue
  - Schema evolution: additive changes (new fields) are auto-compatible
  - Breaking changes require new version (v2) with migration logic
```

---

## Real-Time Stream Processing

### Processing Topology

```
events.raw (Kafka topic)
     │
     ▼
┌──────────────────────────────────────────────────────────┐
│ PROCESSOR 1: Enrichment                                   │
│                                                           │
│ • IP → Geo lookup (MaxMind)                              │
│ • User agent → Device info                               │
│ • Session stitching (link anonymous → identified user)    │
│ • Attach tenant metadata                                  │
│                                                           │
│ Output → events.enriched topic                            │
└──────────────────────────┬───────────────────────────────┘
                           │
              ┌────────────┼────────────────┐
              │            │                │
              ▼            ▼                ▼
┌──────────────────┐ ┌──────────┐ ┌───────────────────┐
│ PROCESSOR 2:     │ │ PROC 3:  │ │ PROCESSOR 4:      │
│ Real-Time Agg.   │ │ Alerting │ │ Deduplication      │
│                  │ │          │ │                    │
│ Tumbling window  │ │ Rules:   │ │ Exact-once within  │
│ (1 min):         │ │          │ │ 5-minute window    │
│ - Events/min     │ │ If error │ │ using event_id +   │
│   per tenant     │ │ rate >5% │ │ Redis SET          │
│ - Unique users   │ │ in 5min  │ │                    │
│   per minute     │ │ window → │ │ Deduped events →   │
│ - Error count    │ │ alert    │ │ events.unique      │
│                  │ │          │ │                    │
│ Output →         │ │ Output → │ │                    │
│ metrics.1m topic │ │ alerts   │ │                    │
└──────────────────┘ └──────────┘ └───────────────────┘
```

### Windowing Strategies

```
TUMBLING WINDOW (non-overlapping):
  [00:00 - 01:00) [01:00 - 02:00) [02:00 - 03:00)
  ──────────────── ──────────────── ────────────────
  Count events     Count events     Count events
  
  Use for: Metrics aggregation, rate calculations

SLIDING WINDOW (overlapping):
  [00:00 ──────── 05:00)
      [01:00 ──────── 06:00)
          [02:00 ──────── 07:00)
  
  Use for: Alerting ("error rate > 5% in any 5-min window")

SESSION WINDOW (gap-based):
  Events: ●  ● ●    ●  ●       ●  ● ●  ●
  Sessions: [────────────]      [────────────]
            (gap < 30 min)      (new session)
  
  Use for: User session analysis, engagement metrics
```

---

## Data Flow Patterns

### At-Least-Once Delivery Guarantee

```
Why not exactly-once?
Exactly-once delivery is extremely expensive in distributed systems.
In practice, at-least-once + idempotent processing = effectively once.

How we achieve at-least-once:

1. Client sends event to Collector
   - Client retries on timeout (with same event_id)
   
2. Collector writes to Kafka
   - Kafka acks only after writing to all in-sync replicas
   - Collector returns 202 only after Kafka ack
   
3. Stream processors consume from Kafka
   - Consumer commits offset only AFTER processing
   - If processor crashes before commit → reprocesses event
   - Idempotent processing: use event_id to deduplicate

The event_id makes everything idempotent:
  INSERT INTO events (...) ON CONFLICT (event_id) DO NOTHING;
  (or: Check Redis SET before processing)
```

### Backpressure Handling

```
What if events arrive faster than we can process?

Layer 1: Collector → Kafka
  Kafka handles bursts by buffering to disk.
  Days of events can be buffered.
  This is the primary backpressure relief.

Layer 2: Kafka → Processors
  Consumer lag increases (events wait in Kafka longer).
  Monitor consumer lag metric.
  Alert if lag > 5 minutes.
  Auto-scale stream processors based on lag.

Layer 3: Processors → Storage
  Batch writes (bulk insert every 1000 events or 1 second).
  If storage is slow, processor pauses consuming.
  Kafka retains events safely during pause.

Key insight: Kafka decouples ingestion from processing.
Even if processors are down for hours, no events are lost.
```

---

## Tech Stack

| Layer | Technology | Why |
|-------|-----------|-----|
| **Event Collection** | Node.js + Fastify | Lightweight, high-throughput HTTP ingestion |
| **Message Broker** | Apache Kafka (MSK or Confluent) | Durable, ordered, partitioned event streaming |
| **Stream Processing** | Kafka Streams or Apache Flink | Real-time event transformation and aggregation |
| **Batch Processing** | Apache Spark or dbt + DWH | Historical analytics, ML feature engineering |
| **Time-Series DB** | TimescaleDB | Real-time metrics, dashboards |
| **Analytics DWH** | ClickHouse or BigQuery | Historical queries, funnel analysis |
| **Data Lake** | S3 + Parquet + Hive Metastore | Long-term storage, ML training data |
| **Cache / Dedup** | Redis (Cluster) | Deduplication window, real-time counters |
| **Metadata DB** | PostgreSQL | Schemas, tenants, alert rules, destinations |
| **Dashboard** | Grafana + custom React app | Real-time visualization + custom analytics UI |
| **Orchestration** | Kubernetes (EKS) | Scaling all services |
| **Schema Registry** | Confluent Schema Registry | Event schema versioning and validation |
| **Monitoring** | Prometheus + Grafana | System metrics and alerting |

---

## Database Schemas

### Metadata (PostgreSQL)

```sql
-- Tenants
tenants:
  id              UUID PRIMARY KEY
  name            VARCHAR(255)
  api_key_hash    VARCHAR(64)      -- SHA-256 of API key
  plan            ENUM('free', 'pro', 'enterprise')
  daily_event_limit INTEGER
  retention_days  INTEGER
  created_at      TIMESTAMP

-- Event schemas
event_schemas:
  id              UUID PRIMARY KEY
  tenant_id       UUID REFERENCES tenants
  event_type      VARCHAR(255)
  version         INTEGER
  json_schema     JSONB            -- JSON Schema definition
  status          ENUM('active', 'deprecated')
  created_at      TIMESTAMP
  UNIQUE(tenant_id, event_type, version)

-- Alert rules
alert_rules:
  id              UUID PRIMARY KEY
  tenant_id       UUID REFERENCES tenants
  name            VARCHAR(255)
  condition       JSONB
  -- Example: { "metric": "error_rate", "operator": ">", 
  --            "threshold": 0.05, "window_minutes": 5 }
  notification_channels JSONB      -- [{type: "slack", webhook: "..."}]
  cooldown_minutes INTEGER DEFAULT 15
  enabled         BOOLEAN DEFAULT true
  last_triggered  TIMESTAMP
  created_at      TIMESTAMP

-- Destinations (where to route events)
destinations:
  id              UUID PRIMARY KEY
  tenant_id       UUID REFERENCES tenants
  type            ENUM('webhook', 's3', 'bigquery', 'snowflake')
  config          JSONB            -- Connection details (encrypted)
  filter          JSONB            -- Which events to route
  enabled         BOOLEAN DEFAULT true
  created_at      TIMESTAMP
```

### Time-Series (TimescaleDB)

```sql
-- Real-time metrics (hypertable, auto-partitioned by time)
event_metrics:
  time            TIMESTAMPTZ NOT NULL
  tenant_id       UUID
  event_type      VARCHAR(255)
  count           BIGINT
  unique_users    INTEGER
  error_count     INTEGER
  p50_latency_ms  DOUBLE PRECISION
  p99_latency_ms  DOUBLE PRECISION

-- Create hypertable for automatic time-partitioning
SELECT create_hypertable('event_metrics', 'time', 
  chunk_time_interval => INTERVAL '1 hour');

-- Continuous aggregate for hourly rollups
CREATE MATERIALIZED VIEW event_metrics_hourly
WITH (timescaledb.continuous) AS
SELECT
  time_bucket('1 hour', time) AS hour,
  tenant_id,
  event_type,
  SUM(count) AS total_events,
  SUM(error_count) AS total_errors,
  MAX(unique_users) AS peak_unique_users
FROM event_metrics
GROUP BY hour, tenant_id, event_type;
```

### Data Lake (Parquet in S3)

```
s3://events-lake/
  └── tenant={tenant_id}/
      └── event_type={type}/
          └── date={YYYY-MM-DD}/
              └── hour={HH}/
                  ├── events_001.parquet
                  ├── events_002.parquet
                  └── ...

Partitioning by tenant + event_type + date + hour:
- Enables efficient queries by any combination
- Reduces scan cost in query engines (Athena, Spark)
- Automatic lifecycle: archive to Glacier after 90 days

Parquet format:
- Columnar: efficiently query subset of fields
- Compressed: ~10x smaller than JSON
- Schema-embedded: self-describing files
```

---

## Scaling Strategy

### Phase 1: Small (< 100K events/day)
```
┌──────────────┐     ┌──────────┐     ┌──────────────┐
│ Collector    │────▶│ Redis    │────▶│ PostgreSQL   │
│ (1 instance) │     │ (Pub/Sub)│     │ (events tbl) │
└──────────────┘     └──────────┘     └──────────────┘

Skip Kafka. Use Redis Streams or PostgreSQL LISTEN/NOTIFY.
Single database with time-partitioned events table.
Simple but functional. Cost: ~$50/month.
```

### Phase 2: Medium (100K - 10M events/day)
```
┌──────────────┐     ┌──────────┐     ┌──────────────┐
│ Collector    │────▶│ Kafka    │────▶│ Stream       │
│ (3 instances)│     │ (3 nodes)│     │ Processor    │
└──────────────┘     └──────────┘     │ (3 instances)│
                                       └──────┬───────┘
                                              │
                              ┌────────────────┤
                              ▼                ▼
                     ┌──────────────┐  ┌──────────┐
                     │ TimescaleDB  │  │ S3       │
                     │ (real-time)  │  │ (archive)│
                     └──────────────┘  └──────────┘

Kafka as event bus. Separate real-time and batch paths.
Cost: ~$500-2,000/month.
```

### Phase 3: Large (10M - 1B events/day)
```
Full architecture as shown above.
Multi-AZ Kafka cluster (12+ partitions per topic).
Auto-scaling processor fleet.
ClickHouse for analytics.
Data lake for long-term storage.
Multi-region ingestion endpoints.
Cost: ~$10,000-100,000/month.
```

---

## Failure Scenarios

| Scenario | Impact | Mitigation |
|----------|--------|-----------|
| **Kafka broker failure** | Partition temporarily unavailable | Replication factor 3. ISR (In-Sync Replicas) handles failover in seconds. |
| **Stream processor crash** | Events queue up in Kafka | Auto-restart via Kubernetes. Kafka retains events during downtime. Consumer resumes from last committed offset. |
| **Collector overload** | Events rejected (503) | Horizontal auto-scaling. Client-side SDK buffers and retries with backoff. |
| **ClickHouse slow query** | Dashboard timeout | Query timeout. Materialized views for common queries. Read replicas. |
| **S3 write failure** | Events not archived | Retry with exponential backoff. Events remain in Kafka until successfully written. Dead letter topic for permanent failures. |
| **Schema change breaks consumer** | Processing errors | Schema registry enforces compatibility. Forward/backward compatibility rules. |
| **Consumer lag spike** | Real-time dashboards delayed | Alert on lag > threshold. Auto-scale consumers. Priority processing for alerting path. |
| **Network partition** | Producers can't reach Kafka | Client SDK buffers to local disk. Retries when connectivity restored. At-most 1MB local buffer. |

---

## Monitoring Strategy

### System Health Dashboard

```
┌─────────────────────────────────────────────────────────┐
│ EVENT PROCESSING HEALTH                                  │
│                                                          │
│ Ingestion Rate         Processing Rate                   │
│ ████████████░░ 45K/min ████████████░░ 44K/min           │
│                                                          │
│ Consumer Lag           Error Rate                        │
│ ████░░░░░░░░░░ 12s    █░░░░░░░░░░░░░ 0.02%             │
│                                                          │
│ Kafka Disk Usage       Active Partitions                 │
│ ██████░░░░░░░░ 48%    12/12 healthy                     │
│                                                          │
│ ┌─────────────────────────────────────────────────┐     │
│ │ Events/min (last 24h)                           │     │
│ │                                                  │     │
│ │ 50K ┤         ╭─╮                               │     │
│ │ 40K ┤     ╭───╯  ╰──╮                          │     │
│ │ 30K ┤─────╯          ╰───╮    ╭──              │     │
│ │ 20K ┤                     ╰───╯                 │     │
│ │ 10K ┤                                           │     │
│ │   0 ┼──────────────────────────────────────     │     │
│ │     00:00  04:00  08:00  12:00  16:00  20:00   │     │
│ └─────────────────────────────────────────────────┘     │
└─────────────────────────────────────────────────────────┘
```

### Key Metrics

| Category | Metric | Alert Threshold |
|----------|--------|----------------|
| **Ingestion** | Events received/min | > 2x or < 0.5x baseline |
| **Ingestion** | Validation failure rate | > 5% |
| **Kafka** | Consumer lag (seconds) | > 60s |
| **Kafka** | Under-replicated partitions | > 0 |
| **Processing** | Processing latency P99 | > 5s |
| **Processing** | Dead letter queue rate | > 0.1% |
| **Storage** | Kafka disk usage | > 75% |
| **Storage** | ClickHouse query latency P95 | > 10s |
| **Delivery** | Webhook delivery success rate | < 99% |
| **System** | Collector CPU usage | > 80% |

---

## Security Considerations

1. **API key authentication:** Every event must include a valid API key. Keys are hashed and stored in PostgreSQL. Rate limited per key.
2. **Tenant isolation:** Events are tagged with tenant_id at ingestion. Storage is partitioned by tenant. Query engines enforce tenant-scoped access.
3. **PII handling:** 
   - Mark fields as PII in schema registry
   - Hash PII fields before storage (or encrypt with per-tenant keys)
   - Support GDPR deletion: delete events by user_id across all stores
4. **Network security:** Kafka cluster in private VPC. TLS for all inter-service communication. No public access to Kafka.
5. **Data encryption:** Events encrypted at rest (S3 SSE, Kafka TLS). Encryption in transit everywhere.
6. **Access control:** RBAC for dashboard and API access. Tenant admins can only see their own data.
7. **Audit trail:** All configuration changes (alert rules, destinations, schema changes) are logged with who/when/what.
8. **Input validation:** Strict schema validation at ingestion. Max event size: 64KB. Max batch size: 500 events. Reject malformed payloads.
