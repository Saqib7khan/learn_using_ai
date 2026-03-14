# 09 — Databases In Depth

> **Prerequisite:** Chapters 05, 08 (System Design, Backend Architecture)
> **What you'll learn:** Data modeling, ORMs and query builders, indexing, migrations, connection management, and operational database knowledge for production systems.

---

## 1 — Concept Explanation

Databases are the **single most important infrastructure decision** in any application. Get the data model right, and everything flows naturally. Get it wrong, and you'll fight your database for the rest of the project's life.

In Chapter 05 we covered *choosing* a database. This chapter goes deep on *using* databases effectively.

### 1.1 ORMs & Query Builders

An **ORM (Object-Relational Mapper)** translates between your application's objects and database tables.

**Prisma — The 2026 Default (Node.js/TypeScript)**

Prisma uses a **schema-first** approach. You define your data model, and Prisma generates:
- Type-safe client for queries
- Database migrations
- TypeScript types for every model

```prisma
// schema.prisma — This is the source of truth for your data model.

model User {
  id        String   @id @default(cuid())
  email     String   @unique
  name      String?
  role      Role     @default(USER)
  posts     Post[]
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}

model Post {
  id        String   @id @default(cuid())
  title     String
  content   String?
  published Boolean  @default(false)
  author    User     @relation(fields: [authorId], references: [id])
  authorId  String
  tags      Tag[]
  createdAt DateTime @default(now())
}

model Tag {
  id    String @id @default(cuid())
  name  String @unique
  posts Post[]
}

enum Role {
  USER
  ADMIN
  EDITOR
}
```

**Drizzle ORM — The SQL-Closer Alternative**

Drizzle defines schemas in TypeScript and generates queries closer to raw SQL:
- Lighter than Prisma. No binary engine.
- More control over queries. Better for complex SQL.
- Growing rapidly in 2026 — many teams prefer it for performance-critical apps.

**When ORMs Hurt:**
- Complex queries (multiple joins, subqueries, window functions) — ORM syntax becomes more complex than raw SQL
- Bulk operations (insert 100,000 rows) — ORMs generate inefficient per-row queries
- Performance-critical paths — ORM adds overhead; raw SQL can be optimized more precisely
- Complex aggregations — GROUP BY, HAVING, CTEs are awkward in most ORMs

**The recommendation:** Use Prisma/Drizzle for 90% of queries. Write raw SQL for the complex 10%.

### 1.2 Data Modeling — Getting the Schema Right

**Normalization — Reducing Redundancy**

**First Normal Form (1NF):** Each column holds a single value, no repeating groups.
```
Bad:
| user_id | phone_numbers          |
|---------|------------------------|
| 1       | "555-0101, 555-0102"   |

Good (separate table):
| user_id | phone_number |
|---------|-------------|
| 1       | 555-0101    |
| 1       | 555-0102    |
```

**Second Normal Form (2NF):** All non-key columns depend on the entire primary key.

**Third Normal Form (3NF):** No column depends on another non-key column. Every fact is stored once.

```
Bad (denormalized):
| order_id | customer_name | customer_email      | product_name | price |
|----------|--------------|---------------------|-------------|-------|
| 1        | Alice        | alice@example.com   | Widget      | 29.99 |
| 2        | Alice        | alice@example.com   | Gadget      | 49.99 |

Problem: Alice's email is stored twice. If she changes it, you must update every row.

Good (normalized):
customers: | id | name  | email             |
orders:    | id | customer_id | product_id |
products:  | id | name   | price |
```

**When to Denormalize:**
Normalization optimizes for writes and data integrity. But reads require JOINs, which can be slow.

Denormalize when:
- Read performance is critical and writes are infrequent
- You need to avoid complex JOINs for hot code paths
- Analytics/reporting queries need pre-aggregated data
- You're using a read replica or data warehouse

**Junction Tables (Many-to-Many)**

A post can have many tags. A tag can be on many posts. You need a junction table:

```
posts:
| id | title       |

tags:
| id | name        |

post_tags (junction):
| post_id | tag_id |
| 1       | 1      |   ← Post 1 has Tag 1
| 1       | 3      |   ← Post 1 has Tag 3
| 2       | 1      |   ← Post 2 has Tag 1
```

**Soft Deletes**

Instead of actually deleting data (which is scary and irreversible), add a `deleted_at` timestamp:

```sql
-- "Delete" a user
UPDATE users SET deleted_at = NOW() WHERE id = 123;

-- All queries filter out deleted records
SELECT * FROM users WHERE deleted_at IS NULL;
```

**Why:** Accidental deletions are recoverable. Regulatory compliance (keep data for audit). Foreign key references don't break.

**Audit Trails**

Production systems must track who changed what and when:

```
Every table should have:
  created_at  TIMESTAMPTZ  DEFAULT NOW()
  updated_at  TIMESTAMPTZ  (auto-updated on change)
  created_by  UUID         (reference to user who created)
  updated_by  UUID         (reference to user who last modified)
```

For sensitive data (financial, healthcare), maintain a full audit log:

```
audit_log:
| id | table_name | record_id | action | old_values      | new_values      | user_id | timestamp |
| 1  | orders     | 456       | UPDATE | {status: "new"} | {status: "paid"}| user_123| 2026-03-01 |
```

**ID Strategies**

| Strategy | Example | Pros | Cons |
|----------|---------|------|------|
| Auto-increment | 1, 2, 3, 4... | Simple, small, sorted | Predictable (security), doesn't work across DB shards |
| UUID v4 | `f47ac10b-58cc...` | Globally unique, unpredictable | Large (128 bits), not sortable, poor index performance |
| CUID2 | `clh1r0x4g0000...` | Sortable, collision-resistant, shorter | Newer, less tooling |
| ULID | `01ARZ3NDEKTSV...` | Sortable by time, globally unique | Less adopted than UUID |

**2026 recommendation:** Use CUID2 (Prisma supports `@default(cuid())`) or ULID. Sortable IDs give you chronological ordering for free and have better index performance than random UUIDs.

**JSON Columns (PostgreSQL JSONB)**

PostgreSQL's JSONB column type stores flexible JSON data with indexing support:

```sql
CREATE TABLE products (
  id    CUID2 PRIMARY KEY,
  name  TEXT NOT NULL,
  metadata JSONB DEFAULT '{}'
);

-- Store flexible attributes
INSERT INTO products (name, metadata) VALUES (
  'Widget',
  '{"color": "red", "weight_kg": 0.5, "dimensions": {"h": 10, "w": 5, "d": 3}}'
);

-- Query JSON fields
SELECT * FROM products WHERE metadata->>'color' = 'red';
SELECT * FROM products WHERE (metadata->'weight_kg')::float > 0.3;
```

**When to use JSONB vs proper relations:**
- **JSONB:** Variable attributes (product metadata, user preferences, integration config)
- **Relations:** Core business data (users, orders, payments) — always use proper tables

### 1.3 Indexing — Why Your App is Slow

An index is like a book's table of contents. Without it, the database reads every row to find what you need.

**Without index:** "Find user with email 'alice@example.com'"
→ Database scans 1 million rows one by one (full table scan) → Slow

**With index on email column:**
→ Database jumps directly to the matching row(s) via the index → Fast

**Types of Indexes:**

| Type | Use Case | Example |
|------|----------|---------|
| **B-tree** (default) | Equality and range queries | `WHERE email = '...'` , `WHERE created_at > '...'` |
| **Hash** | Exact equality only | `WHERE id = '...'` |
| **GIN** | Full-text search, JSONB, arrays | `WHERE metadata @> '{"color": "red"}'` |
| **GiST** | Geospatial, range types | `WHERE location <@ circle(...)` |

**Index Rules of Thumb:**
1. **Always index foreign keys.** `authorId` in the posts table should be indexed.
2. **Index columns you filter/sort by.** `WHERE status = 'active' ORDER BY created_at`.
3. **Composite indexes for multi-column queries.** Index on `(user_id, created_at)` for "get user's recent posts."
4. **Don't over-index.** Each index slows down writes. Only index what you actually query.
5. **Use `EXPLAIN ANALYZE`** to verify your queries use indexes.

```sql
-- See how PostgreSQL executes a query
EXPLAIN ANALYZE SELECT * FROM users WHERE email = 'alice@example.com';

-- Good output: "Index Scan using users_email_key"
-- Bad output: "Seq Scan on users" (full table scan)
```

### 1.4 The N+1 Query Problem

The most common ORM performance trap:

```
// BAD: N+1 queries
const posts = await prisma.post.findMany();  // 1 query: SELECT * FROM posts

for (const post of posts) {
  // N queries: SELECT * FROM users WHERE id = post.authorId (one per post!)
  const author = await prisma.user.findUnique({ where: { id: post.authorId } });
}
// If you have 100 posts, this executes 101 queries!

// GOOD: Eager loading (1 query + 1 query)
const posts = await prisma.post.findMany({
  include: { author: true }  // Prisma generates a JOIN or IN query
});
// 2 queries total, regardless of post count
```

**How to detect N+1:** Query logging. If you see the same query repeated with different IDs, you have an N+1.

### 1.5 Connection Pooling

PostgreSQL has a **connection limit** (default: 100). Each connection uses ~10MB of memory. Serverless/edge environments create a new connection per function invocation — quickly exhausting the limit.

```
Without pooling:
  Lambda invocation 1 → New connection
  Lambda invocation 2 → New connection
  Lambda invocation 3 → New connection
  ... 100 invocations → DB connection limit hit → Error!

With pooling (PgBouncer or Prisma Data Proxy):
  Lambda invocation 1 ┐
  Lambda invocation 2 ├── Pool of 20 connections, shared
  Lambda invocation 3 ┘
  ... 1000 invocations → Still 20 DB connections
```

**Solutions:**
- **PgBouncer:** External connection pooler. Sits between your app and PostgreSQL.
- **Prisma Accelerate:** Managed connection pooling + caching by Prisma.
- **Supabase Pooler:** Built-in connection pooling for Supabase projects.
- **Neon Serverless Driver:** Designed for serverless — HTTP-based connection.

### 1.6 Migrations — Schema Changes in Production

**Never manually modify a production database.** All schema changes must be:
1. Written as migration files (code)
2. Version controlled (git)
3. Applied automatically (CI/CD pipeline)
4. Reversible (rollback plan)

```
migrations/
  20260101_create_users_table.sql
  20260115_add_email_index.sql
  20260201_create_posts_table.sql
  20260215_add_published_to_posts.sql
```

**Prisma Migrate workflow:**
```
1. Edit schema.prisma
2. Run: prisma migrate dev --name add_posts_table
3. Prisma generates SQL migration file
4. Migration applied to dev database
5. Commit migration file to git
6. CI/CD applies migration to staging/production
```

**Dangerous Migrations (Require Extra Care):**

| Operation | Risk | Safe Approach |
|-----------|------|---------------|
| Drop column | Data loss | Migrate data first, deploy code that doesn't use column, then drop |
| Rename column | Breaks existing code | Add new column, migrate data, update code, drop old column |
| Add NOT NULL column | Fails if existing rows have no value | Add column as nullable, backfill data, then add NOT NULL constraint |
| Change column type | Data corruption | Create new column, migrate data, swap in code |
| Add index on large table | Locks table | Use `CREATE INDEX CONCURRENTLY` in PostgreSQL |

**The expand/contract pattern:** Never remove something and add something in one step. First expand (add new), then migrate, then contract (remove old).

---

## 2 — Why This Matters in Real Companies

### Database Incidents That Teach

**GitHub's 2018 Database Incident:**
A network partition between data centers caused the primary database and its replica to diverge. GitHub had to choose between data consistency (take the site down) and availability (serve potentially stale data). They chose consistency. The site was partially unavailable for 24 hours. **Lesson:** CAP theorem isn't theoretical — it happens to the best companies.

**Shopify's Multi-Database Architecture:**
Shopify started with one massive MySQL database. As they grew (1M+ merchants), they sharded by shop ID. Each "pod" of shops lives on a dedicated database. **Lesson:** Single-database architecture works until it doesn't. Design for future sharding even if you don't need it yet.

### The Cost of Bad Data Modeling

A SaaS startup stores user preferences as a JSON blob: `{theme: "dark", notifications: true, ...}`. As the product grows, they need to query "all users with notifications enabled" for a batch email. They can't — the data isn't indexed or queryable efficiently. They must rewrite the schema and migrate millions of rows.

**Lesson:** Think about how data will be queried, not just how it will be stored. Design schemas for your read patterns.

---

## 3 — Architecture Mental Model

### The Database Scaling Progression

```
Stage 1: Single Database
┌──────────┐
│PostgreSQL │ ← Everything reads and writes here
└──────────┘

Stage 2: Caching Layer
┌──────────┐    ┌───────┐
│PostgreSQL │←──→│ Redis │ ← Cache frequently read data
└──────────┘    └───────┘

Stage 3: Read Replicas
┌──────────┐
│ Primary  │←── Writes
│PostgreSQL │
└────┬─────┘
     │ replication
┌────▼─────┐ ┌──────────┐
│ Replica 1│ │ Replica 2│←── Reads distributed across replicas
└──────────┘ └──────────┘

Stage 4: Vertical Partitioning (Separate DBs per domain)
┌──────────┐  ┌──────────┐  ┌──────────┐
│Users DB  │  │Orders DB │  │Analytics │
│(primary +│  │(primary +│  │DB        │
│ replicas)│  │ replicas)│  │          │
└──────────┘  └──────────┘  └──────────┘

Stage 5: Horizontal Sharding
┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐
│Shard 1   │  │Shard 2   │  │Shard 3   │  │Shard 4   │
│Users A-G │  │Users H-N │  │Users O-T │  │Users U-Z │
└──────────┘  └──────────┘  └──────────┘  └──────────┘
```

**Most companies never reach Stage 5.** PostgreSQL with read replicas + Redis caching handles enormous scale. Instagram served 30 million users before needing to go beyond Stage 3.

### The Data Flow for a Typical Query

```
Application receives request: "Get user's recent orders"

1. Check Redis cache: "orders:user_123:recent"
   ├── Cache HIT → Return cached result (< 1ms)
   └── Cache MISS → Continue

2. Query read replica:
   SELECT o.*, oi.product_name, oi.quantity
   FROM orders o
   JOIN order_items oi ON oi.order_id = o.id
   WHERE o.user_id = 'user_123'
   ORDER BY o.created_at DESC
   LIMIT 10

3. Store result in Redis with TTL of 60 seconds

4. Return result to application
```

---

## 4 — How AI Will Be Used Here

### Database Tasks AI Excels At

**Schema design:**
"Design a PostgreSQL schema for a multi-tenant project management application. Include: organizations, projects, tasks, comments, tags, and task assignments. Use Prisma schema format."

**Complex queries:**
"Write a PostgreSQL query that finds the top 10 customers by total order value in the last 30 days, including their most recent order date and total number of orders."

**Migration generation:**
"I need to add a 'status' column to the orders table with values: pending, processing, completed, cancelled. Generate the Prisma migration and backfill existing orders as 'completed'."

**Index optimization:**
"Here are my slow queries (paste EXPLAIN ANALYZE output). What indexes should I add?"

**Data modeling decisions:**
"Should I store user preferences as a JSONB column or as a separate preferences table? The app needs to filter users by specific preferences."

### What You Must Verify

- **Index coverage:** Did AI add indexes for columns used in WHERE and ORDER BY?
- **N+1 queries:** Is AI using `include` / eager loading or generating N+1 patterns?
- **Transaction boundaries:** Are multi-table operations wrapped in transactions?
- **Migration safety:** Can this migration run without locking the table for minutes?
- **Connection management:** Are connections properly pooled and returned?

---

## 5 — Common Engineering Mistakes

### Mistake 1: No Indexes on Foreign Keys
**What happens:** Posts table has `author_id` column referencing users. No index.
**Result:** "Get all posts by user" does a full table scan. Joining posts with users is extremely slow.
**Fix:** Index every foreign key. Prisma does this automatically for `@relation` fields. If using raw SQL, add indexes manually.

### Mistake 2: SELECT * Everywhere
**What happens:** Every query selects all columns: `SELECT * FROM users`.
**Result:** Fetching 50 columns when you need 3. Wasting memory, bandwidth, and time.
**Fix:** Select only what you need: `SELECT id, name, email FROM users`. In Prisma, use `select: { id: true, name: true }`.

### Mistake 3: Missing Database Transactions
**What happens:** Transfer money: debit from account A, then credit to account B. Two separate queries.
**Result:** If the server crashes between debit and credit, money vanishes.
**Fix:** Wrap related operations in a transaction:
```
BEGIN TRANSACTION;
  UPDATE accounts SET balance = balance - 100 WHERE id = 'A';
  UPDATE accounts SET balance = balance + 100 WHERE id = 'B';
COMMIT;
-- If anything fails, both operations roll back.
```

### Mistake 4: Using the Database as a Queue
**What happens:** Polling a database table for "unprocessed" rows: `WHERE status = 'pending'`.
**Result:** Constant polling, row locking, race conditions where two workers grab the same row.
**Fix:** Use a proper message queue (BullMQ, SQS, Kafka). Databases are for data, queues are for tasks.

### Mistake 5: Not Handling Migration Failures
**What happens:** Migration fails halfway. Some tables changed, some didn't.
**Result:** Database in an inconsistent state. Application crashes.
**Fix:** Test migrations on staging first. Use `BEGIN/COMMIT` for DDL transactions (PostgreSQL supports transactional DDL). Have a rollback migration ready.

### Mistake 6: Storing Computed Data Without Keeping it in Sync
**What happens:** Store `order_total` on the order AND individual `item_price * quantity` on order items.
**Result:** Someone updates an order item but forgets to update order_total. Data is inconsistent.
**Fix:** Either compute on read (calculate total from items), or use database triggers/application hooks to keep computed fields in sync. Document which fields are computed.

---

## 6 — Practical Exercises

### Exercise 1: Schema Design
Design a database schema for a learning management system (like Udemy):
- Instructors can create courses
- Courses have sections, sections have lessons
- Lessons can be video, text, or quiz
- Students can enroll in courses
- Students track progress (which lessons completed)
- Students can leave reviews (rating + text)
- Courses have categories and tags

Draw the entity-relationship diagram. Identify primary keys, foreign keys, and indexes. Where would you denormalize for performance?

### Exercise 2: Query Optimization
Given this query that takes 12 seconds on a table with 10 million rows:

```sql
SELECT u.name, COUNT(o.id) as order_count, SUM(o.total) as total_spent
FROM users u
LEFT JOIN orders o ON o.user_id = u.id
WHERE u.created_at > '2025-01-01'
  AND o.status = 'completed'
GROUP BY u.id, u.name
ORDER BY total_spent DESC
LIMIT 20;
```

What indexes would you add? Would you restructure the query? Would you pre-compute this in a materialized view?

### Exercise 3: Migration Planning
Your production `users` table has 5 million rows. You need to:
1. Add a `display_name` column (not null, default is current `name`)
2. Split the `address` text column into `street`, `city`, `state`, `zip`
3. Change `phone` from TEXT to a validated format

Plan the migration sequence. What are the risks? How do you ensure zero downtime?

### Exercise 4: Multi-Tenant Data Isolation
Design the database architecture for a B2B SaaS where:
- Each customer organization has their own data, completely isolated
- Option A: Shared database, tenant_id on every table
- Option B: Separate schema per tenant
- Option C: Separate database per tenant

Compare trade-offs for: data isolation, query complexity, migration complexity, cost, and scaling.

---

## 7 — Real Production Examples

### Instagram: PostgreSQL at Scale
Instagram ran on PostgreSQL with:
- **Sharded by user ID** — each user's data lives on a specific shard
- **Django ORM** for most queries, raw SQL for performance-critical paths
- **PgBouncer** for connection pooling (essential with app servers creating many connections)
- **Custom ID generation:** Combines timestamp + shard ID + sequence — globally unique, sortable, encodes where the data lives
- **Lesson:** PostgreSQL scales further than most people think. Don't switch databases prematurely.

### Figma: Database Scaling Journey
Figma's journey from one database to many:
1. **Started:** Single PostgreSQL database
2. **Added:** Read replicas for read-heavy queries
3. **Vertically partitioned:** Separated user data from file data
4. **Horizontally sharded:** File data sharded by team
5. **Key decision:** They built custom routing logic that determines which database shard to query based on the request
- **Lesson:** Database scaling is incremental. You don't jump from single DB to 50 shards.

### Notion: Real-Time Data Architecture
Notion stores blocks (their content unit) in PostgreSQL:
- **Block tree structure:** Each page is a tree of blocks, stored as rows with parent_id
- **Optimistic updates:** Client updates instantly, syncs to server
- **Conflict resolution:** Last-write-wins for most block properties
- **Lesson:** Even complex collaborative apps can use PostgreSQL as the source of truth.

### Stripe: Financial-Grade Data Integrity
Stripe's database architecture prioritizes correctness above all:
- **Double-write to primary and journal** — every financial operation written twice
- **Reconciliation jobs** — constantly verify primary and journal agree
- **Idempotency at the database level** — unique constraints on operation IDs prevent duplicates
- **No soft deletes for financial data** — audit requirements mean data is never deleted, only appended
- **Lesson:** Financial systems need database-level guarantees that go beyond what ORMs provide.

---

## 8 — Resources

### Books
| Title | Author | Type | Why Read It |
|-------|--------|------|-------------|
| *Designing Data-Intensive Applications* | Martin Kleppmann | Book | The definitive guide to database internals and distributed data |
| *SQL Performance Explained* | Markus Winand | Book | Understanding indexes and query optimization |
| *Database Internals* | Alex Petrov | Book | How databases actually work under the hood |
| *High Performance MySQL (4th ed)* | Silvia Botros & Jeremy Tinley | Book | Deep MySQL knowledge (concepts apply to PostgreSQL too) |

### Documentation
| Title | Type | Link |
|-------|------|------|
| Prisma Documentation | Documentation | https://www.prisma.io/docs |
| Drizzle ORM Documentation | Documentation | https://orm.drizzle.team |
| PostgreSQL Official Docs | Documentation | https://www.postgresql.org/docs |
| Supabase Database Docs | Documentation | https://supabase.com/docs/guides/database |
| PlanetScale Docs | Documentation | https://planetscale.com/docs |
| Neon Serverless Postgres | Documentation | https://neon.tech/docs |

### Online Resources
| Title | Type | Link |
|-------|------|------|
| Use The Index, Luke | Learning Resource | https://use-the-index-luke.com |
| PostgreSQL Exercises | Interactive | https://pgexercises.com |
| DB Fiddle (SQL Playground) | Tool | https://www.db-fiddle.com |
| Prisma Data Guide | Learning Resource | https://www.prisma.io/dataguide |

### Engineering Blogs
| Title | Company | Type | Link |
|-------|---------|------|------|
| How Figma Scaled to Multiple Databases | Figma | Blog | https://www.figma.com/blog/how-figma-scaled-to-multiple-databases/ |
| Sharding & IDs at Instagram | Instagram | Blog | https://instagram-engineering.com |
| How Notion Stores Data | Notion | Blog | https://www.notion.so/blog |
| Scaling PostgreSQL at Supabase | Supabase | Blog | https://supabase.com/blog |

### YouTube
| Title | Creator | Type | Link |
|-------|---------|------|------|
| Database Indexing Explained | Hussein Nasser | Video | https://www.youtube.com/@haborsen |
| SQL vs NoSQL | ByteByteGo | Video | https://www.youtube.com/@ByteByteGo |
| PostgreSQL Performance Tuning | Citus Data | Video | https://www.youtube.com/@citusdata |

---

## Summary

Database mastery is about knowing:

1. **Data modeling** — Normalization for integrity, denormalization for performance. Design for your query patterns.
2. **Indexing** — The #1 performance lever. `EXPLAIN ANALYZE` is your best friend.
3. **ORMs wisely** — Use Prisma/Drizzle for 90% of queries. Raw SQL for the complex 10%. Watch for N+1.
4. **Migrations safely** — Never manually change production schemas. Use the expand/contract pattern.
5. **Connection management** — Pool connections. Respect limits. Use tools like PgBouncer.
6. **Scaling progression** — Single DB → Cache → Read replicas → Vertical partition → Sharding. Don't skip stages.

> **Next:** [10 — DevOps & Infrastructure](10-devops-and-infrastructure.md) — Containers, CI/CD, infrastructure as code, and deploying your systems to production.
