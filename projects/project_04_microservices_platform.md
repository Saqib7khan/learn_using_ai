# Project 04 — Microservices E-Commerce Platform

> **Design a production-ready microservices-based e-commerce platform** that handles product catalog, orders, payments, inventory, notifications, and user accounts as independent services. This project teaches service decomposition, inter-service communication, distributed transactions, API gateway patterns, and operational complexity of microservices.

---

## System Overview

A full e-commerce platform decomposed into microservices where each service:
- Owns its own data (no shared databases)
- Communicates via async events + sync API calls
- Can be deployed, scaled, and updated independently
- Has its own CI/CD pipeline
- Can fail without bringing down the entire system

---

## System Architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│                      Client Applications                              │
│                                                                       │
│  ┌──────────────┐  ┌──────────────┐  ┌───────────────────────┐      │
│  │ Web App      │  │ Mobile App   │  │ Admin Dashboard       │      │
│  │ (Next.js)    │  │ (React       │  │ (Next.js)             │      │
│  │              │  │  Native)     │  │                       │      │
│  │ Product      │  │ Browse       │  │ Order management      │      │
│  │ browsing     │  │ Cart         │  │ Inventory tracking    │      │
│  │ Cart/checkout│  │ Checkout     │  │ Analytics             │      │
│  │ Order        │  │ Push notif   │  │ Product management    │      │
│  │ tracking     │  │              │  │                       │      │
│  └──────────────┘  └──────────────┘  └───────────────────────┘      │
└────────────────────────────┬─────────────────────────────────────────┘
                             │  HTTPS
                             ▼
┌──────────────────────────────────────────────────────────────────────┐
│                        API Gateway                                    │
│                        (Kong / AWS API Gateway)                       │
│                                                                       │
│  ┌────────────────────────────────────────────────────────────┐      │
│  │ • Rate limiting          • Request routing                 │      │
│  │ • Authentication (JWT)   • Request/Response transformation │      │
│  │ • Load balancing         • Circuit breaking                │      │
│  │ • SSL termination        • Request logging                 │      │
│  │ • API versioning         • CORS handling                   │      │
│  └────────────────────────────────────────────────────────────┘      │
│                                                                       │
│  Route Table:                                                         │
│  /api/products/*    → Product Service                                 │
│  /api/cart/*        → Cart Service                                    │
│  /api/orders/*      → Order Service                                   │
│  /api/users/*       → User Service                                    │
│  /api/payments/*    → Payment Service                                 │
│  /api/inventory/*   → Inventory Service                               │
│  /api/search/*      → Search Service                                  │
└───────────────────────────┬──────────────────────────────────────────┘
                            │
          ┌─────────┬───────┼──────┬──────────┬───────────┐
          │         │       │      │          │           │
          ▼         ▼       ▼      ▼          ▼           ▼
┌──────────┐ ┌─────────┐ ┌──────┐ ┌────────┐ ┌─────────┐ ┌────────┐
│ Product  │ │  Cart   │ │Order │ │Payment │ │Inventory│ │ User   │
│ Service  │ │ Service │ │Svc   │ │Service │ │Service  │ │Service │
│          │ │         │ │      │ │        │ │         │ │        │
│ Catalog  │ │ Session │ │Place │ │Stripe  │ │Stock    │ │Auth    │
│ Pricing  │ │ carts   │ │Track │ │webhook │ │Reserve  │ │Profile │
│ Reviews  │ │ Guest   │ │Fulfill│ │Refund │ │Restock  │ │Addr    │
│ Images   │ │ merge   │ │Cancel│ │        │ │Alerts   │ │Prefs   │
│          │ │         │ │      │ │        │ │         │ │        │
│ PG       │ │ Redis   │ │ PG   │ │ PG     │ │ PG      │ │ PG     │
└──────────┘ └─────────┘ └──────┘ └────────┘ └─────────┘ └────────┘
     │            │          │         │          │           │
     └────────────┴──────────┴─────────┴──────────┴───────────┘
                              │
                              ▼
              ┌───────────────────────────────┐
              │      Message Broker            │
              │      (RabbitMQ / Kafka)        │
              │                               │
              │  Topics:                      │
              │  • order.placed               │
              │  • order.paid                 │
              │  • order.shipped              │
              │  • order.cancelled            │
              │  • inventory.reserved         │
              │  • inventory.released         │
              │  • payment.completed          │
              │  • payment.failed             │
              │  • user.registered            │
              │  • product.updated            │
              └───────────────────────────────┘
                              │
              ┌───────────────┤
              ▼               ▼
     ┌─────────────┐  ┌──────────────┐
     │ Notification │  │ Search       │
     │ Service      │  │ Service      │
     │              │  │              │
     │ Email        │  │ Elasticsearch│
     │ SMS          │  │ Product index│
     │ Push         │  │ Full-text    │
     │ In-app       │  │ Faceted      │
     └─────────────┘  └──────────────┘
```

---

## Service Detail Breakdown

### Service Boundaries (Domain-Driven Design)

```
┌─────────────────────────────────────────────────────────────────┐
│                    Bounded Contexts                               │
│                                                                   │
│  ┌─────────────────────┐     ┌─────────────────────┐            │
│  │  CATALOG Context     │     │  ORDERING Context    │            │
│  │                     │     │                     │            │
│  │  Product            │     │  Order               │            │
│  │  Category           │     │  OrderItem           │            │
│  │  Review             │     │  OrderStatus         │            │
│  │  Price              │     │  ShippingInfo        │            │
│  │                     │     │                     │            │
│  │  "Product" here =   │     │  "Product" here =    │            │
│  │  full details,      │     │  just product_id,    │            │
│  │  images, reviews    │     │  name, price at time │            │
│  │                     │     │  of purchase         │            │
│  └─────────────────────┘     └─────────────────────┘            │
│                                                                   │
│  ┌─────────────────────┐     ┌─────────────────────┐            │
│  │  INVENTORY Context   │     │  PAYMENT Context     │            │
│  │                     │     │                     │            │
│  │  StockItem          │     │  Payment             │            │
│  │  Reservation        │     │  Refund              │            │
│  │  Warehouse          │     │  PaymentMethod       │            │
│  │  RestockEvent       │     │  Transaction         │            │
│  │                     │     │                     │            │
│  │  "Product" here =   │     │  "Order" here =      │            │
│  │  SKU, quantity,     │     │  just order_id and   │            │
│  │  warehouse location │     │  amount to charge    │            │
│  └─────────────────────┘     └─────────────────────┘            │
│                                                                   │
│  Key insight: Each context has its own definition of             │
│  shared concepts. This is deliberate, not duplication.           │
└─────────────────────────────────────────────────────────────────┘
```

---

## Inter-Service Communication

### Synchronous (Request/Response)
```
When: Need immediate response, simple operations

Client → API Gateway → Product Service: GET /products/123
  ← Response: { id: 123, name: "Widget", price: 29.99 }

Pattern: REST over HTTPS
Resilience: Circuit breaker, timeout, retry with backoff
```

### Asynchronous (Event-Driven)
```
When: Side effects, cross-service workflows, eventual consistency

Order Service publishes: order.placed { orderId, items, userId }
  ├→ Inventory Service: Reserve stock for items
  ├→ Payment Service: Charge customer
  ├→ Notification Service: Send confirmation email
  └→ Search Service: Update "trending" index

Pattern: Publish/Subscribe via message broker
Guarantee: At-least-once delivery + idempotent consumers
```

---

## Distributed Transaction: Order Placement (Saga Pattern)

```
The Saga Pattern: A sequence of local transactions,
each publishing events that trigger the next step.
If any step fails, compensating transactions undo previous steps.

HAPPY PATH:
─────────────────────────────────────────────────────────────

Step 1: Order Service
  - Create order (status: PENDING)
  - Publish: order.created { orderId, items, userId, total }

Step 2: Inventory Service (listens: order.created)
  - Reserve stock for each item
  - If all items available:
    - Publish: inventory.reserved { orderId, reservationId }
  - If any item out of stock:
    - Publish: inventory.reservation_failed { orderId, reason }

Step 3: Payment Service (listens: inventory.reserved)
  - Create Stripe PaymentIntent
  - Charge the customer
  - If payment succeeds:
    - Publish: payment.completed { orderId, paymentId }
  - If payment fails:
    - Publish: payment.failed { orderId, reason }

Step 4: Order Service (listens: payment.completed)
  - Update order status: CONFIRMED
  - Publish: order.confirmed { orderId, userId }

Step 5: Notification Service (listens: order.confirmed)
  - Send order confirmation email
  - Send push notification

COMPENSATION (FAILURE) PATH:
─────────────────────────────────────────────────────────────

If payment.failed:
  → Inventory Service: Release reserved stock
  → Order Service: Update order → PAYMENT_FAILED
  → Notification Service: Send "payment failed" email

If inventory.reservation_failed:
  → Order Service: Update order → OUT_OF_STOCK
  → Notification Service: Send "out of stock" email

TIMEOUT:
  If inventory.reserved not received within 5 minutes:
  → Order Service: Mark order as TIMED_OUT
  → Inventory Service: Release any partial reservations
```

---

## Data Flow

### Product Search
```
User types "red shoes size 10"
  │
  ▼
API Gateway → Search Service
  │
  ▼
Elasticsearch query:
  - Full-text match: "red shoes"
  - Filter: size = 10
  - Filter: in_stock = true
  - Sort: relevance + popularity
  │
  ▼
Search results: [product_id: 45, 67, 23, ...]
  │
  ▼
Product Service: Hydrate with full details
  (prices, images, reviews, availability)
  │
  ▼
Return enriched results to client
```

### How Search Index Stays Updated
```
Product Service publishes: product.updated { id, name, price, ... }
  │
  ▼
Search Service (consumer):
  - Upsert document in Elasticsearch
  - Index is eventually consistent (< 2s delay)

Inventory Service publishes: inventory.low_stock { productId, quantity }
  │
  ▼
Search Service (consumer):
  - Update in_stock flag in Elasticsearch
```

---

## Tech Stack

| Layer | Technology | Why |
|-------|-----------|-----|
| **API Gateway** | Kong or AWS API Gateway | Routing, rate limiting, auth |
| **Services** | Node.js (TypeScript) + Fastify | Fast, typed, lightweight |
| **Message Broker** | RabbitMQ (start) → Kafka (scale) | Event-driven communication |
| **Databases** | PostgreSQL per service | Each service owns its data |
| **Cache** | Redis | Cart storage, session, caching |
| **Search** | Elasticsearch / OpenSearch | Full-text product search |
| **Container Runtime** | Docker + Kubernetes (EKS) | Service orchestration |
| **Service Mesh** | Istio or Linkerd (Phase 3) | mTLS, observability, traffic management |
| **CI/CD** | GitHub Actions (per-service) | Independent deployment pipelines |
| **Monitoring** | Prometheus + Grafana | Metrics and dashboards |
| **Tracing** | OpenTelemetry + Jaeger | Distributed request tracing |
| **Logging** | ELK Stack | Centralized log aggregation |

---

## Database Schemas (Per Service)

### Product Service Database
```sql
products:
  id              UUID PRIMARY KEY
  name            VARCHAR(500)
  slug            VARCHAR(500) UNIQUE
  description     TEXT
  category_id     UUID REFERENCES categories
  brand           VARCHAR(255)
  base_price      DECIMAL(10, 2)
  currency        VARCHAR(3)
  images          JSONB          -- [{url, alt, position}]
  attributes      JSONB          -- {color: "red", size: ["S","M","L"]}
  status          ENUM('draft', 'active', 'archived')
  created_at      TIMESTAMP

categories:
  id              UUID PRIMARY KEY
  name            VARCHAR(255)
  slug            VARCHAR(255)
  parent_id       UUID REFERENCES categories
  position        INTEGER

reviews:
  id              UUID PRIMARY KEY
  product_id      UUID REFERENCES products
  user_id         UUID            -- Not FK (different service DB)
  rating          SMALLINT CHECK (rating BETWEEN 1 AND 5)
  title           VARCHAR(255)
  body            TEXT
  verified        BOOLEAN
  created_at      TIMESTAMP
```

### Order Service Database
```sql
orders:
  id              UUID PRIMARY KEY
  user_id         UUID            -- Not FK (different service)
  status          ENUM('pending', 'confirmed', 'processing',
                       'shipped', 'delivered', 'cancelled',
                       'refunded', 'payment_failed')
  subtotal        DECIMAL(10, 2)
  tax             DECIMAL(10, 2)
  shipping_cost   DECIMAL(10, 2)
  total           DECIMAL(10, 2)
  currency        VARCHAR(3)
  shipping_address JSONB
  billing_address  JSONB
  notes           TEXT
  created_at      TIMESTAMP
  updated_at      TIMESTAMP

order_items:
  id              UUID PRIMARY KEY
  order_id        UUID REFERENCES orders
  product_id      UUID            -- Snapshot, not FK
  product_name    VARCHAR(500)    -- Snapshot at time of order
  unit_price      DECIMAL(10, 2)  -- Snapshot at time of order
  quantity        INTEGER
  subtotal        DECIMAL(10, 2)

order_events:
  id              UUID PRIMARY KEY
  order_id        UUID REFERENCES orders
  event_type      VARCHAR(100)
  payload         JSONB
  created_at      TIMESTAMP
```

### Inventory Service Database
```sql
stock_items:
  id              UUID PRIMARY KEY
  product_id      UUID UNIQUE     -- One stock record per product
  total_quantity  INTEGER
  reserved        INTEGER         -- Currently reserved for orders
  available       INTEGER GENERATED ALWAYS AS (total_quantity - reserved)
  low_stock_threshold INTEGER DEFAULT 10
  warehouse_id    UUID REFERENCES warehouses
  updated_at      TIMESTAMP

reservations:
  id              UUID PRIMARY KEY
  order_id        UUID
  product_id      UUID REFERENCES stock_items(product_id)
  quantity        INTEGER
  status          ENUM('active', 'confirmed', 'released', 'expired')
  expires_at      TIMESTAMP       -- Auto-release after timeout
  created_at      TIMESTAMP

warehouses:
  id              UUID PRIMARY KEY
  name            VARCHAR(255)
  location        JSONB
  capacity        INTEGER
```

### Payment Service Database
```sql
payments:
  id              UUID PRIMARY KEY
  order_id        UUID
  user_id         UUID
  stripe_payment_intent_id  VARCHAR(255)
  amount          DECIMAL(10, 2)
  currency        VARCHAR(3)
  status          ENUM('pending', 'processing', 'completed', 
                       'failed', 'refunded', 'partially_refunded')
  failure_reason  TEXT
  created_at      TIMESTAMP

refunds:
  id              UUID PRIMARY KEY
  payment_id      UUID REFERENCES payments
  stripe_refund_id VARCHAR(255)
  amount          DECIMAL(10, 2)
  reason          TEXT
  status          ENUM('pending', 'completed', 'failed')
  created_at      TIMESTAMP
```

---

## Scaling Strategy

### Phase 1: Modular Monolith (Start Here!)
```
Don't start with microservices. Start with a modular monolith.
Each "service" is a module within a single application.

project/
  src/
    modules/
      products/     # Product module
        routes.ts
        service.ts
        repository.ts
        schema.ts
      orders/       # Order module
        routes.ts
        service.ts
        repository.ts
        schema.ts
      inventory/
      payments/
      users/
    shared/
      database.ts   # Shared DB (for now)
      auth.ts

All modules share a database but speak to each other
only through defined interfaces (not direct DB queries).

This lets you extract to microservices later.
```

### Phase 2: Extract Hot Services (When needed)
- Extract Search Service first (different technology: Elasticsearch)
- Extract Notification Service (different scaling needs)
- Extract Payment Service (security isolation)
- Keep Product + Order + Inventory together if they don't need independent scaling

### Phase 3: Full Microservices (At Scale)
- Each service has own DB, deployment, CI/CD
- Message broker for async communication
- API gateway for routing
- Service mesh for observability
- Kubernetes for orchestration

---

## Failure Scenarios

| Scenario | Impact | Mitigation |
|----------|--------|-----------|
| **Inventory service down** | Can't check stock, orders might oversell | Cache latest stock levels. Accept orders optimistically, reconcile async. |
| **Payment service timeout** | Order stuck in "processing" | Idempotent payment operations. Retry with exponential backoff. Dead letter queue for failed payments. |
| **Message broker failure** | Events not delivered, services desync | Outbox pattern: write events to DB first, publish from DB later. |
| **Database per service fails** | Single service degraded | Replicas per service. Circuit breaker at API gateway routes traffic away. |
| **Network partition between services** | Partial functionality | Bulkhead pattern: isolate failures. Degraded mode: show cached data. |
| **Cascading failure** | One slow service causes all to timeout | Circuit breakers, timeouts, bulkheads. Service mesh handles this automatically. |

---

## Monitoring Strategy

### The Four Golden Signals (Per Service)
| Signal | Metric | Alert Threshold |
|--------|--------|----------------|
| **Latency** | P99 response time | > 500ms |
| **Traffic** | Requests per second | Baseline ± 50% |
| **Errors** | Error rate (5xx) | > 1% |
| **Saturation** | CPU, memory, connections | > 80% |

### Distributed Tracing
```
A single order placement touches 5+ services.
Without tracing, debugging is impossible.

Request: POST /api/orders
  │
  └─ trace_id: abc123
     │
     ├─ Order Service (50ms)
     │   └─ Create order in DB
     │
     ├─ Inventory Service (120ms)
     │   ├─ Check stock
     │   └─ Reserve inventory
     │
     ├─ Payment Service (800ms)  ← Bottleneck!
     │   └─ Stripe API call
     │
     └─ Notification Service (200ms)
         ├─ Send email
         └─ Send push notification

Total: 1,170ms

With OpenTelemetry + Jaeger, you can see this
entire trace in a single waterfall view.
```

### Health Checks
```
Every service exposes:
  GET /health      → 200 if service is running
  GET /health/ready → 200 if service can handle traffic
                      (DB connected, dependencies available)
  GET /health/live  → 200 if process is alive
                      (used by Kubernetes liveness probe)
```

---

## Security Considerations

1. **Service-to-service auth:** mTLS between services (service mesh) or JWT bearer tokens with service identity.
2. **No shared databases:** Each service's DB is only accessible by that service. No backdoor queries.
3. **Secrets management:** Each service gets its own secrets from Vault/AWS Secrets Manager.
4. **Input validation at gateway:** Validate and sanitize all input at the API gateway before routing.
5. **Payment isolation:** Payment service in its own network segment. PCI DSS scope minimized.
6. **Event authentication:** Messages in the broker are signed/verified to prevent spoofing.
7. **Rate limiting per service:** Each service has its own rate limits in addition to gateway limits.
8. **Least privilege:** Each service's IAM role / DB user has only the permissions it needs.
