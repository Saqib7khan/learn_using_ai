# 03 — Environment, Configuration & Secrets

> Your application runs in multiple places: your laptop, a staging server, and production. The code is the same everywhere. What changes is the **configuration** — database URLs, API keys, feature toggles, and service endpoints. Understanding how configuration works is the difference between "it works on my machine" and "it works everywhere, securely."

---

## 1. Concept Explanation

### The Core Problem

Your code needs a database URL. On your laptop, it's `localhost:5432`. In staging, it's `staging-db.internal:5432`. In production, it's `prod-db-primary.us-east-1.rds.amazonaws.com:5432`.

You can't hardcode these values. You can't commit production credentials to git. You need a system that injects the right values in the right environment.

This is what **environment configuration** solves.

### Environment Variables (.env Files)

Environment variables are key-value pairs available to your application at runtime.

**The .env file hierarchy:**

```
.env                    # Default values. Often committed (no secrets!)
.env.local              # Local overrides. NEVER committed. Your personal config.
.env.development        # Development-specific defaults
.env.staging            # Staging-specific config
.env.production         # Production-specific config (no secrets here either!)
.env.development.local  # Local dev overrides (highest priority)
.env.production.local   # Local production overrides (highest priority)
```

**Load order (Next.js example):**
```
.env → .env.local → .env.development → .env.development.local
```

Later files override earlier files. `.env.development.local` wins.

**What goes where:**

| File | Committed to Git? | Contains Secrets? | Example |
|------|--------------------|-------------------|---------|
| `.env` | Yes | **Never** | `NEXT_PUBLIC_APP_NAME=MyApp` |
| `.env.local` | **No** | Yes (for development) | `DATABASE_URL=postgresql://localhost/mydb` |
| `.env.production` | Yes (sometimes) | **Never** | `NEXT_PUBLIC_API_URL=https://api.myapp.com` |

**Public vs Private Variables:**

Frameworks separate variables that are safe for the browser (public) from those that must stay on the server (private):

| Framework | Public Prefix | Example |
|-----------|--------------|---------|
| Next.js | `NEXT_PUBLIC_` | `NEXT_PUBLIC_STRIPE_KEY=pk_live_...` |
| Vite | `VITE_` | `VITE_API_URL=https://api.example.com` |
| Create React App | `REACT_APP_` | `REACT_APP_GA_ID=UA-12345` |

**Critical rule**: If a variable doesn't have the public prefix, it is **only available on the server**. This prevents accidental exposure of secret keys in browser JavaScript.

```
# SAFE - Public key, visible in browser (this is fine)
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_live_abc123

# DANGER - Without prefix, server-only. But if you accidentally add NEXT_PUBLIC_...
STRIPE_SECRET_KEY=sk_live_xyz789
# ...this would expose your secret key in the browser bundle!
```

### The 12-Factor App Methodology

Published in 2011 by Heroku engineers, the **12-Factor App** remains the bible of application configuration. Factor III states:

> **"Store config in the environment."**

This means:
- No config files with environment-specific values in the codebase
- Environment determines behavior through environment variables
- The same build artifact (Docker image, JS bundle) runs in any environment

**Why this matters**: If your Docker image contains hardcoded `DATABASE_URL=production-db`, you can't test it locally. If you inject `DATABASE_URL` at runtime, the same image works everywhere.

```
# Bad: environment-specific config in code
if (process.env.NODE_ENV === 'production') {
  dbUrl = 'postgresql://prod-server/mydb';
} else {
  dbUrl = 'postgresql://localhost/mydb';
}

# Good: read from environment
const dbUrl = process.env.DATABASE_URL;
// The environment provides the right value
```

### Secrets Management (Production)

**Rule #1: NEVER store secrets in code or .env files in production.**

Your production secrets (database passwords, API keys, encryption keys) must live in a **secrets manager** — a secure vault that:
- Encrypts secrets at rest and in transit
- Controls who (and what) can access each secret
- Logs every access (audit trail)
- Supports rotation without redeployment

**Production Secrets Managers:**

| Tool | Provider | Best For |
|------|----------|----------|
| AWS Secrets Manager | AWS | AWS-native apps |
| AWS Systems Manager Parameter Store | AWS | Simple key-value secrets (cheaper) |
| Google Secret Manager | GCP | GCP-native apps |
| Azure Key Vault | Azure | Azure-native apps |
| HashiCorp Vault | Self-hosted / Cloud | Multi-cloud, advanced policies |
| Doppler | SaaS | Team-wide secrets sync |
| Infisical | Open Source | Self-hosted secrets management |
| 1Password Secrets Automation | 1Password | Small teams |

**How it works in production:**

```
Application starts
    ↓
Reads SECRET_ID from environment variable
    ↓
Calls AWS Secrets Manager API with SECRET_ID
    ↓
Secrets Manager checks IAM permissions
    ↓
Returns decrypted secret value
    ↓
Application uses the secret (never writes it to disk)
```

**Secret Rotation:**

Secrets should be rotatable **without redeployment**. If your database password is compromised:

1. Generate new password in Secrets Manager
2. Update the database to accept the new password
3. Applications automatically pick up the new secret on next fetch
4. Revoke old password

If your secrets are hardcoded or in env files, this process requires redeployment of every service — a much longer exposure window.

### Feature Flags

Feature flags (also called feature toggles) let you change application behavior **at runtime without deploying code**.

```
if (featureFlags.isEnabled('new-checkout-flow', { userId: user.id })) {
  renderNewCheckout();
} else {
  renderOldCheckout();
}
```

**Types of Feature Flags:**

| Type | Lifespan | Example |
|------|----------|---------|
| Release Toggle | Days-weeks | "Show new dashboard to 10% of users" |
| Experiment Toggle | Weeks | "A/B test pricing page layout" |
| Ops Toggle | Permanent | "Enable verbose logging" |
| Kill Switch | Permanent | "Disable external API calls if provider is down" |
| Permission Toggle | Permanent | "Enable admin-only features" |

**Feature Flag Platforms:**

| Tool | Type | Best For |
|------|------|----------|
| LaunchDarkly | SaaS | Enterprise-grade, complex targeting |
| PostHog | Open Source / SaaS | Feature flags + analytics combined |
| Unleash | Open Source | Self-hosted, simple |
| Statsig | SaaS | Statistical rigor for experiments |
| Flagsmith | Open Source / SaaS | Flexible, good free tier |
| ConfigCat | SaaS | Simple, affordable |

**Why feature flags matter:**

- **Canary Releases**: Deploy code to 100% of servers but enable the feature for only 1% of users. If errors spike, kill the flag.
- **Trunk-Based Development**: Everyone commits to `main`. Incomplete features are behind flags. No long-lived feature branches.
- **Instant Rollback**: Feature causing problems? Flip the flag. No deployment needed. Takes 10 seconds instead of 10 minutes.
- **A/B Testing**: Show version A to 50% of users, version B to 50%. Measure which converts better.

---

## 2. Why This Matters in Real Companies

### The $100K Secret Leak
A developer commits an AWS access key to a public GitHub repository. Automated bots scan GitHub for exposed keys. Within **minutes**, someone spins up thousands of crypto-mining EC2 instances. The company gets a $100,000 AWS bill.

This happens **every week** across the industry. GitHub's secret scanning blocks millions of exposed secrets per year, but it's not foolproof.

### Netflix's Feature Flag System
Netflix uses feature flags extensively. When they roll out a new recommendation algorithm:

1. Flag enabled for Netflix employees (internal testing)
2. Flag enabled for 1% of users in a single region
3. Monitor metrics: engagement, streaming hours, error rates
4. Gradually increase to 10%, 50%, 100%
5. If any metric degrades, instant rollback via flag

This process lets Netflix deploy to production **thousands of times per day** without fear.

### Stripe's Environment Management
Stripe provides separate API keys for testing and production:
- `sk_test_...` — connects to Stripe's test environment (no real charges)
- `sk_live_...` — connects to production (real money moves)

This is environment configuration in action. Same code, different behavior based on which key is injected.

---

## 3. Architecture Mental Model

```
DEVELOPMENT ENVIRONMENT
├── .env.local (developer's personal secrets)
├── Docker Compose (local services: Postgres, Redis)
├── Feature Flags: all features enabled
└── Connects to: test databases, mock services
    │
    ▼ (git push → CI/CD pipeline)

STAGING ENVIRONMENT  
├── Secrets from: AWS Secrets Manager (staging)
├── Infrastructure: mirrors production (smaller scale)
├── Feature Flags: matches production
└── Connects to: staging databases, sandbox APIs
    │
    ▼ (manual promotion after QA)

PRODUCTION ENVIRONMENT
├── Secrets from: AWS Secrets Manager (production)
├── Infrastructure: full scale, multi-region
├── Feature Flags: controlled rollout
└── Connects to: production databases, live APIs
```

**Key principle**: The application code is identical across all three environments. Only the configuration changes. If your code has `if (environment === 'production')` logic, you're likely doing it wrong.

---

## 4. How AI Is Used Here

### Generating .env Templates
```
Prompt: "I'm building a Next.js app with Supabase, Stripe, and Resend. 
Generate a .env.example file with all the variables I'll need, 
with clear comments explaining each one. 
Separate public (NEXT_PUBLIC_) and private variables."
```

### Secrets Management Setup
```
Prompt: "Write a Terraform configuration to:
1. Create an AWS Secrets Manager secret for our database credentials
2. Create an IAM policy that only allows our ECS task role to read it
3. Inject the secret as an environment variable in the ECS task definition"
```

### Feature Flag Implementation
```
Prompt: "Implement a feature flag system using PostHog in our Next.js app. 
I need:
1. A provider component wrapping the app
2. A useFeatureFlag hook
3. Server-side flag evaluation in API routes
4. Example of a canary release flag targeting 10% of users"
```

### Environment Audit
```
Prompt: "Review this .env.example file for security issues. 
Are any values that should be NEXT_PUBLIC_ missing the prefix? 
Are any secrets that should be server-only accidentally exposed? 
[paste .env.example]"
```

**How engineers use AI here**: AI generates boilerplate configuration quickly. Your job is to review it for security — making sure secrets aren't exposed, environment separation is correct, and production secrets aren't in code.

---

## 5. Common Engineering Mistakes

### Mistake 1: Committing .env.local to Git
Even once. Even if you delete it in the next commit. **Git history is permanent.** Anyone can check out the old commit and read your secrets. If this happens, immediately rotate every secret in that file.

**Prevention**: Ensure `.env.local` and `.env*.local` are in `.gitignore` from the very first commit.

### Mistake 2: Using .env Files in Production
`.env` files on a production server are a security risk — they're plain text files on disk. If an attacker gains file system access, they read all your secrets. Use a proper secrets manager.

### Mistake 3: Same Secrets Across Environments
Your staging Stripe key should NOT be the live key. Your staging database password should NOT be the production password. **Blast radius containment**: if staging is compromised, production remains secure.

### Mistake 4: Not Rotating Secrets
That API key you set up 3 years ago? Still active. Still the same key. What if a former employee has it? Secrets should be rotated regularly (90 days is a common policy).

### Mistake 5: Over-Relying on Feature Flags
Feature flags are powerful but dangerous if not cleaned up. A codebase with 500 active flags becomes impossible to reason about. **Rule: remove feature flags within 2 weeks of full rollout.** Dead flags are tech debt.

### Mistake 6: Exposing Server Variables to the Client
Forgetting that `NEXT_PUBLIC_` makes things visible in the browser bundle. A developer names their secret `NEXT_PUBLIC_DATABASE_URL` and exposes the database connection string to every user.

---

## 6. Practical Exercises

### Exercise 1: Environment Audit
Take any open-source Next.js project on GitHub. Read their `.env.example` file. Answer:
- Which variables should be public vs private?
- Are any misategorized?
- What secrets manager would you recommend for production?
- Draft a secrets rotation plan.

### Exercise 2: Design an Environment Strategy
You're building a SaaS app with:
- Frontend (Next.js on Vercel)
- Backend API (FastAPI on Railway)
- Database (PostgreSQL on Supabase)
- Payments (Stripe)
- Email (Resend)
- Feature flags (PostHog)

Design the complete environment strategy:
- What `.env` files exist in each repo?
- What variables are in each file?
- Where do production secrets live?
- How are secrets accessed at runtime?
- Document it as if writing onboarding docs for a new engineer.

### Exercise 3: Feature Flag Rollout Plan
You're launching a new AI-powered search feature. Design the rollout:
1. What feature flags do you create?
2. What's the rollout percentage schedule?
3. What metrics do you monitor at each stage?
4. What's the rollback procedure?
5. When do you remove the flag?

### Exercise 4: Incident Response — Leaked Secret
At 2PM on Tuesday, you discover your production database password was committed to a public GitHub repository 6 hours ago. Write the incident response plan:
- Immediate actions (first 15 minutes)
- Short-term actions (first 2 hours)
- Long-term actions (next week)
- Post-mortem action items

---

## 7. Real Production Examples

### GitHub's Secret Scanning
GitHub scans every public commit for patterns matching known secret formats (AWS keys, Stripe keys, etc.). When found:
1. GitHub notifies the secret provider (AWS, Stripe, etc.)
2. The provider automatically revokes the key
3. The developer gets an email

In 2023, GitHub blocked over 100 million secret leaks. Despite this, secrets still leak through private-to-public repo conversions, screenshots, and non-standard formats.

### Vercel's Environment Variables
Vercel provides a built-in environment variable management UI:
- Variables are scoped to environments (Production, Preview, Development)
- Sensitive values are encrypted at rest
- Team members can have different access levels
- Variables are automatically injected at build time and runtime

When you deploy a Next.js app to Vercel, `process.env.DATABASE_URL` in server-side code reads from Vercel's encrypted storage, not a file.

### LaunchDarkly at Scale
LaunchDarkly manages feature flags for companies like IBM, Microsoft, and GoDaddy. Their system:
- Evaluates flags in ~10ms (local SDK cache)
- Streams flag changes to all connected SDKs in real-time
- Supports targeting: "Enable for users where `email ends with @company.com` AND `plan === 'enterprise'`"
- Maintains audit logs of every flag change
- Integrates with incident management: auto-kill flags when Datadog alerts fire

---

## 8. Resources

### Books & Articles
| Title | Author/Company | Type | Link |
|-------|---------------|------|------|
| The Twelve-Factor App | Adam Wiggins (Heroku) | Manifesto | https://12factor.net |
| How to Manage Secrets in Production | Doppler | Guide | https://www.doppler.com/blog |
| Feature Toggles (Feature Flags) | Martin Fowler | Article | https://martinfowler.com/articles/feature-toggles.html |

### YouTube
| Title | Channel | Type | Link |
|-------|---------|------|------|
| .env Files Explained | Fireship | Video | https://youtube.com/@fireship |
| Feature Flags in 100 Seconds | Fireship | Video | https://youtube.com/@fireship |
| Secrets Management with HashiCorp Vault | TechWorld with Nana | Video | https://youtube.com/@TechWorldwithNana |
| Environment Variables — How They Work | Travis Media | Video | https://youtube.com/watch?v=ADh_OFBfdEE |

### Documentation
| Title | Author/Company | Type | Link |
|-------|---------------|------|------|
| Next.js Environment Variables | Vercel | Documentation | https://nextjs.org/docs/app/building-your-application/configuring/environment-variables |
| AWS Secrets Manager | AWS | Documentation | https://docs.aws.amazon.com/secretsmanager/ |
| Doppler Documentation | Doppler | Documentation | https://docs.doppler.com |
| PostHog Feature Flags | PostHog | Documentation | https://posthog.com/docs/feature-flags |
| LaunchDarkly Docs | LaunchDarkly | Documentation | https://docs.launchdarkly.com |

### Tools
| Title | Author/Company | Type | Link |
|-------|---------------|------|------|
| dotenv | motdotla | npm package | https://github.com/motdotla/dotenv |
| direnv | direnv | Tool | https://direnv.net |
| git-secrets | AWS Labs | Tool | https://github.com/awslabs/git-secrets |
| truffleHog | Truffle Security | Tool | https://github.com/trufflesecurity/trufflehog |

---

*Next: [04 — Git & Collaboration](04-git-and-collaboration.md) — How teams work on the same codebase without stepping on each other's toes.*
