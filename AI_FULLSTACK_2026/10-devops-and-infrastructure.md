# 10 — DevOps & Infrastructure

> **Prerequisite:** Chapters 05–09 (System Design through Databases)
> **What you'll learn:** Containers, CI/CD pipelines, infrastructure as code, deployment platforms, and the operational knowledge needed to ship and run software in production.

---

## 1 — Concept Explanation

DevOps is the bridge between writing code and running code in production. In 2026, AI generates Dockerfiles, CI/CD configs, and Terraform files — but you must understand **what** to deploy, **where** to deploy it, **how** to automate it, and **what happens when it fails**.

### 1.1 Containers — Docker

**The Problem Docker Solves**

```
Without Docker:
  "It works on my machine" ≠ "It works on the server"
  
  Your laptop: Node 20, PostgreSQL 15, Redis 7, Ubuntu 22
  Production:  Node 18, PostgreSQL 14, Redis 6, Amazon Linux 2
  
  Result: bugs that only happen in production, painful setup for new developers

With Docker:
  Your laptop: Docker → runs identical container
  Production:  Docker → runs identical container
  CI/CD:       Docker → runs identical container
  
  Same environment everywhere. Always.
```

**How Docker Works**

```
Dockerfile (recipe)
  → docker build → Image (snapshot of app + dependencies)
    → docker run → Container (running instance of the image)
```

A Dockerfile is a set of instructions to build an image:

```dockerfile
# Dockerfile
FROM node:20-alpine          # Start from a Node.js base image (lightweight Alpine)

WORKDIR /app                  # Set working directory

COPY package*.json ./         # Copy dependency manifests
RUN npm ci --production       # Install dependencies (clean install, production only)

COPY . .                      # Copy application code
RUN npm run build             # Build the application

EXPOSE 3000                   # Document which port the app uses
CMD ["node", "dist/server.js"] # Command to run when container starts
```

**Key Docker Concepts:**

**Layers:** Each instruction in a Dockerfile creates a layer. Layers are cached — if `package.json` hasn't changed, `npm ci` is skipped on rebuild. Order matters: put things that change least at the top.

**Multi-stage builds — Keep images small:**
```dockerfile
# Stage 1: Build
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Stage 2: Production (only the built app)
FROM node:20-alpine
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
CMD ["node", "dist/server.js"]
# Final image doesn't include source code, devDependencies, or build tools
```

**Volumes:** Persist data outside the container (databases, uploads):
```
Container is ephemeral — when it stops, its data is gone.
Volume maps a host directory into the container → data persists.
```

**Networking:** Containers communicate via Docker's internal network:
```
app container ←→ postgres container ←→ redis container
     Uses hostname: "postgres"    Uses hostname: "redis"
```

### Docker Compose — Multi-Container Development

Run your entire stack locally with one command:

```yaml
# docker-compose.yml
services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      DATABASE_URL: postgresql://postgres:password@db:5432/myapp
      REDIS_URL: redis://cache:6379
    depends_on:
      - db
      - cache

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: myapp
      POSTGRES_PASSWORD: password
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"

  cache:
    image: redis:7-alpine
    ports:
      - "6379:6379"

volumes:
  postgres_data:
```

`docker compose up` → Your app, database, and Redis all start together with correct networking.

### 1.2 Container Orchestration — Kubernetes (K8s)

Docker runs containers. Kubernetes manages containers at scale: hundreds of containers across dozens of servers.

```
What Kubernetes does:
- Runs multiple copies of your app (replicas) for reliability
- Automatically restarts crashed containers
- Scales up/down based on demand
- Routes traffic to healthy instances
- Manages secrets and configuration
- Handles rolling deployments (zero downtime updates)
```

**Key K8s Concepts (What You Need to Know, Not Master):**

```
Pod:         One or more containers running together. The smallest deployable unit.
Deployment:  "Run 3 copies of my app." Manages pod lifecycle.
Service:     Internal DNS name + load balancer for pods. Other services connect to it.
Ingress:     External traffic → routes to internal services. Like a reverse proxy.
ConfigMap:   Configuration data (non-secret). ENV variables.
Secret:      Sensitive data (API keys, passwords). Encrypted at rest.
Namespace:   Logical isolation. staging vs production in the same cluster.
Helm Chart:  Package manager for K8s. Pre-configured deployments.
```

**When you need Kubernetes:**
- 10+ services, complex orchestration requirements
- Need for sophisticated autoscaling, rolling deployments, self-healing
- Regulatory requirements that mandate specific infrastructure control

**When you DON'T need Kubernetes (most apps):**
- Small-medium apps → Use Vercel, Railway, Fly.io, or AWS ECS
- The complexity of K8s is a tax that small teams can't afford

### 1.3 CI/CD Pipelines

**Continuous Integration (CI):** Every code push automatically triggers linting, testing, building, and type checking. Catch bugs before they reach production.

**Continuous Deployment (CD):** After CI passes, automatically deploy to staging or production.

**The Pipeline:**

```
Developer pushes code to GitHub
  │
  ▼
┌──────────────────────────────────────────────┐
│              CI Pipeline                      │
│                                              │
│  1. Checkout code                            │
│  2. Install dependencies (npm ci)            │
│  3. Lint (eslint)                            │
│  4. Type check (tsc --noEmit)                │
│  5. Unit tests (vitest)                      │
│  6. Integration tests                        │
│  7. Build application                        │
│  8. Security audit (npm audit)               │
│                                              │
│  Any step fails → Pipeline fails → No deploy │
└──────────────────────┬───────────────────────┘
                       │ All pass
                       ▼
┌──────────────────────────────────────────────┐
│             CD Pipeline                       │
│                                              │
│  If branch = main:                           │
│    9. Build Docker image                     │
│    10. Push to container registry            │
│    11. Deploy to staging                     │
│    12. Run smoke tests on staging            │
│    13. Deploy to production                  │
│    14. Run health checks                     │
│    15. Notify team (Slack)                   │
│                                              │
│  Deploy fails → Auto-rollback → Alert team   │
└──────────────────────────────────────────────┘
```

**GitHub Actions — The 2026 Standard:**

```yaml
# .github/workflows/ci.yml
name: CI/CD Pipeline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'
      - run: npm ci
      - run: npm run lint
      - run: npm run typecheck
      - run: npm run test
      - run: npm run build

  deploy:
    needs: test              # Only runs if test job passes
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      # Deploy steps here (varies by platform)
```

### 1.4 Infrastructure as Code (IaC)

**The Problem:**

```
Manual infrastructure:
  1. Log into AWS console
  2. Click through 47 screens to set up VPC, subnets, security groups,
     load balancer, database, Redis, S3 bucket, IAM roles...
  3. Forget one setting → security hole
  4. New environment needed → repeat all 47 screens
  5. "What exactly is configured?" → Nobody knows for sure
```

**The Solution: Define infrastructure in code.**

**Terraform — The Industry Standard:**

```hcl
# main.tf — Defines your entire production infrastructure

resource "aws_db_instance" "postgres" {
  engine               = "postgres"
  engine_version       = "16.1"
  instance_class       = "db.t3.medium"
  allocated_storage    = 100
  db_name              = "myapp"
  
  backup_retention_period = 7    # 7 days of automated backups
  multi_az              = true    # Redundancy across availability zones
  storage_encrypted     = true    # Encryption at rest
}

resource "aws_elasticache_cluster" "redis" {
  engine               = "redis"
  node_type            = "cache.t3.medium"
  num_cache_nodes      = 1
}
```

```
terraform plan   → Shows what will change (dry run)
terraform apply  → Creates/updates infrastructure
terraform destroy → Tears down infrastructure
```

**Why IaC matters:**
- **Reproducible:** Create identical staging and production environments
- **Version controlled:** Infrastructure changes are PR-reviewed like code
- **Auditable:** Git history shows every infrastructure change
- **Automatable:** CI/CD can apply infrastructure changes

**Alternatives to Terraform:**
- **Pulumi:** IaC in real programming languages (TypeScript, Python, Go)
- **AWS CDK:** IaC for AWS specifically, using TypeScript/Python
- **SST (Serverless Stack):** IaC optimized for serverless on AWS, developer-friendly

### 1.5 Hosting & Deployment Platforms

**The Decision Matrix:**

| I'm building... | Use... | Why |
|------------------|--------|-----|
| Next.js app | **Vercel** | Built by the Next.js creators. Zero-config deployment. |
| Full-stack with database | **Railway** or **Render** | App + Postgres + Redis in one platform. Simple. |
| Containers globally | **Fly.io** | Deploy Docker containers to 30+ regions. |
| Full AWS control | **AWS ECS** or **EKS** | Enterprise. Maximum flexibility. Steep learning curve. |
| Static site | **Cloudflare Pages** or **Netlify** | Free, fast, global CDN. |
| Edge-first app | **Cloudflare Workers** | Code runs at 300+ PoPs. Fastest possible latency. |
| Backend as a Service | **Supabase** | Postgres + Auth + Storage + Realtime in one platform. |
| Serverless database | **Neon** or **PlanetScale** | Scale-to-zero databases. Pay per use. |

**Deployment Strategies:**

**Rolling Deployment:**
```
Old version: [v1] [v1] [v1] [v1]
Step 1:      [v2] [v1] [v1] [v1]  ← Replace one at a time
Step 2:      [v2] [v2] [v1] [v1]
Step 3:      [v2] [v2] [v2] [v1]
Step 4:      [v2] [v2] [v2] [v2]

Pro: Zero downtime. Gradual. Easy rollback.
Con: During rollout, mixed versions handle traffic.
```

**Blue-Green Deployment:**
```
Blue (current):  [v1] [v1] [v1] ← All traffic here
Green (new):     [v2] [v2] [v2] ← Fully deployed, tested, no traffic

Switch: Route all traffic to Green
Rollback: Route traffic back to Blue

Pro: Instant switchover. Clean rollback.
Con: Double infrastructure during deployment.
```

**Canary Deployment:**
```
[v1] [v1] [v1] [v1] [v1] [v1] [v1] [v1] [v1] [v2]
                                                  ↑
                                          5% of traffic goes here
                                          Monitor for errors
                                          Gradually increase to 100%

Pro: Catch bugs with minimal user impact.
Con: Requires traffic splitting infrastructure.
```

### 1.6 Domains & DNS in Production

```
1. Buy domain: myapp.com (Cloudflare Registrar, Namecheap, Google Domains)

2. Configure DNS records:
   A     myapp.com        → 203.0.113.50    (server IP)
   CNAME www.myapp.com    → myapp.com       (redirect www to non-www)
   CNAME api.myapp.com    → api-lb.cloud.com (API load balancer)
   CNAME staging.myapp.com → staging-app.railway.app (staging environment)
   MX    myapp.com        → mail provider   (email receiving)
   TXT   myapp.com        → SPF/DKIM records (email authentication)

3. SSL Certificate:
   - Let's Encrypt (free, auto-renewing) or
   - Cloudflare (automatic if using their DNS)

4. CDN Setup:
   Cloudflare in front of everything:
   User → Cloudflare Edge → Your Server
   Benefits: DDoS protection, caching, SSL, performance
```

---

## 2 — Why This Matters in Real Companies

### The DevOps Evolution

**Before DevOps (the old world):**
- Development team writes code, throws it over the wall to Operations team
- Operations team deploys it (manually) to production
- Takes days/weeks for a deploy. Deploys are scary. Rollbacks are manual.

**Modern DevOps:**
- Developers push code, CI/CD pipeline deploys it automatically
- Deploys happen multiple times per day
- Rollbacks are one click or automatic
- Infrastructure is code, reviewed by the team

**At Google, Amazon, and Netflix:** Hundreds of deployments per day, per team. This is only possible with robust CI/CD and infrastructure automation.

### When to Set Up DevOps

**Day 1:** CI pipeline (lint + test + build). Automated deploy to Vercel/Railway. Done.
**Month 3:** Add integration tests. Staging environment. Preview deployments for PRs.
**Month 12:** Docker for local development parity. Infrastructure as Code. Monitoring + alerting.
**Year 2+:** Multiple services. Container orchestration. Multi-region deployment.

---

## 3 — Architecture Mental Model

### The Modern Deployment Architecture

```
Developer Machine
  │
  ├── git push
  ▼
GitHub Repository
  │
  ├── PR opened → Preview Deployment (unique URL for review)
  ├── PR merged to main → CI/CD Pipeline triggers
  ▼
CI/CD Pipeline (GitHub Actions)
  │
  ├── Lint → Type Check → Test → Build → Security Audit
  │
  ├── Pass? → Build Docker Image → Push to Registry
  │
  ├── Deploy to Staging
  │     ├── Run smoke tests
  │     └── Pass? → Continue
  │
  ├── Deploy to Production
  │     ├── Rolling deployment
  │     ├── Health checks
  │     └── Fail? → Auto-rollback
  │
  └── Notify team (Slack/Discord)

Production Infrastructure:
  ┌─────────────────────────────────────────┐
  │          CDN (Cloudflare)                │ ← Static assets, DDoS protection
  └──────────────┬──────────────────────────┘
                 │
  ┌──────────────▼──────────────────────────┐
  │        Load Balancer                     │ ← Distribute traffic
  └──────┬──────────┬──────────┬────────────┘
         │          │          │
  ┌──────▼──┐ ┌────▼────┐ ┌──▼────────┐
  │ App v2  │ │ App v2  │ │  App v2   │     ← Multiple instances
  └────┬────┘ └────┬────┘ └────┬──────┘
       │           │           │
  ┌────▼───────────▼───────────▼──────────┐
  │      Internal Network                  │
  │  ┌────────┐ ┌──────┐ ┌────────────┐  │
  │  │Postgres│ │Redis │ │Message Queue│  │
  │  │Primary │ │Cache │ │(BullMQ)    │  │
  │  │+ Replica│ │      │ │            │  │
  │  └────────┘ └──────┘ └────────────┘  │
  └───────────────────────────────────────┘
```

---

## 4 — How AI Will Be Used Here

### DevOps Tasks AI Excels At

**Dockerfile generation:**
"Generate a multi-stage Dockerfile for a Next.js application. Optimize for small image size. Use Alpine base."

**CI/CD pipeline configuration:**
"Create a GitHub Actions workflow that runs lint, type check, and tests on PRs. On merge to main, build a Docker image, push to AWS ECR, and deploy to ECS."

**Terraform/IaC generation:**
"Generate Terraform configuration for a production PostgreSQL RDS instance with read replica, automated backups, encryption at rest, and a Redis ElastiCache cluster."

**Docker Compose:**
"Create a Docker Compose file for local development with: Next.js app, PostgreSQL, Redis, MinIO (S3-compatible storage), and Mailhog (email testing)."

### What You Must Verify

- [ ] **Secrets are not in Docker images** — Use build args for build-time secrets, ENV for runtime, never COPY `.env` into the image
- [ ] **Docker images are minimal** — Multi-stage builds. Alpine base. No dev dependencies.
- [ ] **CI pipeline fails on security issues** — `npm audit`, dependency scanning
- [ ] **Deployments are reversible** — Rollback strategy is defined
- [ ] **Health checks exist** — Platform knows when your app is unhealthy
- [ ] **Environment parity** — Dev, staging, and production use the same Docker images

---

## 5 — Common Engineering Mistakes

### Mistake 1: No CI/CD Pipeline
**What happens:** Manual deployments via SSH or FTP.
**Result:** Deployments are scary, infrequent, and error-prone. Bugs reach production uncaught.
**Fix:** Set up CI/CD on day one. Even a simple "lint + test + auto-deploy" saves hundreds of hours.

### Mistake 2: Secrets in Docker Images
**What happens:** `.env` file COPY'd into Docker image, or API key in Dockerfile.
**Result:** Anyone who pulls your image can extract your secrets.
**Fix:** Pass secrets at runtime via environment variables or secrets management (AWS Secrets Manager, Doppler).

### Mistake 3: No Staging Environment
**What happens:** Code goes straight from developer machine to production.
**Result:** Bugs that only appear in production (different database, different config).
**Fix:** Staging environment that mirrors production. Test everything there first.

### Mistake 4: Manual Infrastructure
**What happens:** Infrastructure set up by clicking through cloud consoles.
**Result:** Can't reproduce the environment. No one knows what's configured. Drift between environments.
**Fix:** Infrastructure as Code (Terraform, Pulumi, SST). Everything reproducible from a git repo.

### Mistake 5: No Health Checks
**What happens:** App is deployed but no one checks if it's actually working.
**Result:** Load balancer routes traffic to crashed/hung instances. Users get errors.
**Fix:** Health check endpoint (`GET /health`) that verifies app is running and can reach the database. Configure load balancer to check it every 10 seconds.

### Mistake 6: Giant Docker Images
**What happens:** `FROM node:20` (1GB+ image), no multi-stage build, dev dependencies included.
**Result:** Slow builds, slow deploys, high storage costs, large attack surface.
**Fix:** Alpine base images. Multi-stage builds. Production dependencies only. `.dockerignore` for node_modules, .git, etc.

---

## 6 — Practical Exercises

### Exercise 1: Design a CI/CD Pipeline
Design a CI/CD pipeline for a Next.js application with:
- A PostgreSQL database (Prisma migrations)
- Redis for caching
- S3 for file storage

What are the pipeline steps? When do migrations run? How do you handle database migrations in a zero-downtime deployment? What's your rollback plan if a migration fails?

### Exercise 2: Docker Architecture
Design the Docker setup for local development of:
- Frontend (Next.js)
- Backend API (Fastify)
- PostgreSQL
- Redis
- MinIO (S3-compatible)
- Background worker (BullMQ)

Write out the `docker-compose.yml` structure and explain the networking.

### Exercise 3: Deployment Strategy Selection
For each scenario, choose and justify a deployment strategy:
1. A banking application (zero tolerance for errors)
2. A social media feature rollout (want to test with 5% of users first)
3. A documentation site update (static content)
4. An API version upgrade (breaking changes)
5. A real-time chat service (WebSocket connections must not drop)

### Exercise 4: Infrastructure Design
Design the production infrastructure for a SaaS application with:
- 10,000 daily active users
- API server, background workers, scheduled jobs
- PostgreSQL, Redis, S3
- Hosted on AWS

Draw the architecture. What services do you use? How do you handle scaling? What monitoring do you set up?

---

## 7 — Real Production Examples

### Netflix: Deployment at Scale
- **Spinnaker:** Netflix's open-source deployment platform. Manages deployments across thousands of instances across multiple clouds.
- **Automated canary analysis:** Deploy new version to small percentage, automatically analyze metrics (error rate, latency, CPU), decide whether to proceed or roll back — without human intervention.
- **Chaos Engineering:** Chaos Monkey randomly kills production instances to verify the system recovers. They run this continuously.
- **Lesson:** At Netflix scale, humans can't review every deployment. Automated analysis and self-healing are essential.

### GitHub: Actions & Container Infrastructure
- GitHub runs on **Kubernetes** across multiple regions
- **GitHub Actions** itself runs millions of CI/CD jobs daily, using ephemeral containers
- **Feature flags** control rollouts — new features enabled for a small percentage of users, monitored, then fully enabled
- **Lesson:** Even GitHub's own deployment uses progressive rollouts, not big-bang releases.

### Cloudflare: Edge Deployment
- **Workers are deployed globally in seconds** — code pushed to 300+ edge locations
- **No cold starts** — Workers use V8 isolates (lighter than containers)
- **Terraform provider** for managing Cloudflare infrastructure as code
- **Lesson:** Edge deployment is the fastest path from code push to user access.

### Vercel: Zero-Config Deployment
- `git push` to main → automatic deployment to production
- Every PR gets a **preview deployment** with a unique URL
- **Serverless functions** scale to zero (pay nothing when no traffic)
- **Edge network** serves static content from 70+ global locations
- **Lesson:** The best DevOps is invisible. Developers push code, users get updates.

---

## 8 — Resources

### Books
| Title | Author | Type | Why Read It |
|-------|--------|------|-------------|
| *Docker Deep Dive* | Nigel Poulton | Book | Comprehensive Docker knowledge from basics to production |
| *Kubernetes in Action (2nd ed)* | Marko Lukša | Book | Best K8s book if you need to learn it |
| *The Phoenix Project* | Gene Kim et al. | Book (Novel) | Understanding DevOps culture through a story |
| *Accelerate* | Nicole Forsgren et al. | Book | Research-proven practices for high-performing teams |

### Documentation
| Title | Type | Link |
|-------|------|------|
| Docker Documentation | Documentation | https://docs.docker.com |
| GitHub Actions Documentation | Documentation | https://docs.github.com/en/actions |
| Terraform Learn Tutorials | Documentation | https://developer.hashicorp.com/terraform/tutorials |
| Kubernetes Documentation | Documentation | https://kubernetes.io/docs |
| Vercel Documentation | Documentation | https://vercel.com/docs |

### Engineering Blogs
| Title | Company | Type | Link |
|-------|---------|------|------|
| How Netflix Deploys Code | Netflix | Blog | https://netflixtechblog.com |
| GitHub's Kubernetes Migration | GitHub | Blog | https://github.blog/engineering |
| Cloudflare Workers Architecture | Cloudflare | Blog | https://blog.cloudflare.com |
| How Shopify Manages Flash Sales | Shopify | Blog | https://shopify.engineering |

### YouTube
| Title | Creator | Type | Link |
|-------|---------|------|------|
| Docker Crash Course | TechWorld with Nana | Video | https://www.youtube.com/@TechWorldwithNana |
| Kubernetes Explained | ByteByteGo | Video | https://www.youtube.com/@ByteByteGo |
| GitHub Actions CI/CD | Fireship | Video | https://www.youtube.com/@Fireship |
| DevOps Roadmap | TechWorld with Nana | Video | https://www.youtube.com/@TechWorldwithNana |

### Online Resources
| Title | Type | Link |
|-------|------|------|
| DevOps Roadmap | Learning Path | https://roadmap.sh/devops |
| Play with Docker | Interactive | https://labs.play-with-docker.com |
| AWS Well-Architected Labs | Hands-On | https://wellarchitectedlabs.com |

---

## Summary

DevOps in 2026 is about automation and reliability:

1. **Docker for parity** — Same environment from laptop to production. Multi-stage builds for small images.
2. **CI/CD from day one** — Lint, test, build, deploy automatically. Every push.
3. **Infrastructure as Code** — Never click through consoles. Terraform/Pulumi/SST for everything.
4. **Choose the right platform** — Vercel for Next.js, Railway for full-stack, AWS for enterprise. Don't over-engineer.
5. **Deployment strategies** — Rolling for most apps, canary for critical changes, blue-green for instant rollback.
6. **Production readiness** — Health checks, rollback plan, staging environment, monitoring.

> **Next:** [11 — Security](11-security.md) — The OWASP Top 10, practical security measures, and protecting your systems from attack.
