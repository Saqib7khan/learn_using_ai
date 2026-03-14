# 15 — Payments & Billing

> **Money is the lifeblood of every software business.** Getting payments wrong means lost revenue, legal liability, and angry customers. Getting it right requires understanding payment processing, subscription management, tax compliance, fraud prevention, and the intricate world of financial regulations. This chapter teaches you how production payment systems actually work.

---

## 1️⃣ Concept Explanation

### 1.1 How Online Payments Actually Work

When a customer clicks "Pay $49.99," here's what happens in ~2 seconds:

```
Customer                Your App              Payment Processor        Card Network        Issuing Bank
   │                       │                        │                      │                    │
   │  Enter card info      │                        │                      │                    │
   │──────────────────────▶│                        │                      │                    │
   │                       │  Tokenized card data   │                      │                    │
   │                       │───────────────────────▶│                      │                    │
   │                       │                        │  Authorization req   │                    │
   │                       │                        │─────────────────────▶│                    │
   │                       │                        │                      │  Verify funds      │
   │                       │                        │                      │───────────────────▶│
   │                       │                        │                      │                    │
   │                       │                        │                      │  Approved/Declined │
   │                       │                        │                      │◀───────────────────│
   │                       │                        │  Auth response       │                    │
   │                       │                        │◀─────────────────────│                    │
   │                       │  Payment confirmed     │                      │                    │
   │                       │◀───────────────────────│                      │                    │
   │  "Payment successful" │                        │                      │                    │
   │◀──────────────────────│                        │                      │                    │
```

**Key concepts in this flow:**
- **Tokenization:** Card numbers never touch your servers. Stripe.js/Elements collects card data client-side and returns a token.
- **Authorization:** "Does this card have $49.99?" — holds the funds, doesn't transfer them yet.
- **Capture:** Actually moves money. Can be immediate or delayed (hotels authorize first, capture at checkout).
- **Settlement:** Money actually lands in your bank account (1-3 business days).

### 1.2 Payment Models

| Model | How It Works | Examples |
|-------|-------------|----------|
| **One-Time Payment** | Customer pays once for a product/service | E-commerce, digital downloads |
| **Subscription (Recurring)** | Customer pays on a schedule (monthly/yearly) | SaaS, streaming services |
| **Usage-Based** | Customer pays for what they use | AWS, OpenAI API, Twilio |
| **Metered Billing** | Usage tracked, billed at end of period | API calls, storage, compute |
| **Per-Seat Pricing** | Price × number of users | Slack, Jira, Notion |
| **Tiered Pricing** | Different feature sets at different prices | Free/Pro/Enterprise |
| **Hybrid** | Base subscription + usage overage | Vercel, PlanetScale |
| **Marketplace** | Platform takes a cut of transactions | Uber, Airbnb, Etsy |

### 1.3 Subscription Lifecycle

```
┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐
│  Trial   │────▶│  Active  │────▶│  Past    │────▶│ Canceled │
│  (free)  │     │ (paying) │     │  Due     │     │          │
└──────────┘     └────┬─────┘     └────┬─────┘     └──────────┘
                      │                │
                      │ Upgrade/       │ Payment
                      │ Downgrade      │ Recovery
                      │                │
                      ▼                ▼
                ┌──────────┐     ┌──────────┐
                │ Plan     │     │ Dunning  │
                │ Changed  │     │ (retry   │
                │          │     │  payment)│
                └──────────┘     └──────────┘
```

**Critical subscription concepts:**
- **Proration:** When a user upgrades mid-cycle, charge the difference.
- **Dunning:** Automated retry of failed payments (retry day 1, 3, 7, then cancel).
- **Grace Period:** Continue service for X days after payment failure.
- **Cancellation:** Immediate vs end-of-period. Most SaaS: access continues until period ends.
- **Reactivation:** Resume a canceled subscription (with or without past-due balance).

### 1.4 Webhooks: The Heart of Payment Systems

You **never** rely on client-side confirmation for payment status. Instead, Stripe (or your processor) sends webhooks — server-to-server HTTP callbacks:

```
Stripe Server                          Your Server
     │                                      │
     │  POST /webhooks/stripe               │
     │  {                                   │
     │    "type": "invoice.payment_succeeded"│
     │    "data": { subscription, amount }  │
     │  }                                   │
     │─────────────────────────────────────▶│
     │                                      │  1. Verify signature
     │                                      │  2. Process event
     │                                      │  3. Update database
     │         200 OK                       │  4. Activate feature
     │◀─────────────────────────────────────│
```

**Critical webhook events for SaaS:**
- `checkout.session.completed` — User completed payment
- `invoice.payment_succeeded` — Subscription renewed successfully
- `invoice.payment_failed` — Payment failed (start dunning)
- `customer.subscription.updated` — Plan changed
- `customer.subscription.deleted` — Subscription canceled

### 1.5 PCI Compliance

**PCI DSS (Payment Card Industry Data Security Standard)** governs how you handle card data.

| Level | Requirement | How to Achieve |
|-------|-------------|----------------|
| **SAQ A** (simplest) | Card data never touches your servers | Use Stripe Elements, hosted checkout |
| **SAQ A-EP** | Your server controls payment page but doesn't see card data | Custom payment forms with tokenization |
| **SAQ D** (hardest) | You handle raw card data | Don't do this unless you're a payment processor |

**Rule:** Always use Stripe Elements, PaymentIntents, or hosted checkout. Never handle raw card numbers.

### 1.6 Tax Compliance

Tax is the hidden complexity monster in payments:

- **Sales Tax (US):** Varies by state, county, city. Nexus rules determine where you owe tax. SaaS taxability varies by state.
- **VAT (EU/UK):** Value Added Tax. Must collect and remit. Different rates per country.
- **GST (Australia, India, Singapore):** Goods & Services Tax.
- **Digital Services Tax:** Some countries tax digital services specifically.

**Solution:** Use Stripe Tax, Paddle (acts as Merchant of Record), or specialized tax services (TaxJar, Avalara). Never calculate tax yourself.

**Merchant of Record (MoR):** Services like Paddle or Lemon Squeezy handle tax, compliance, refunds, and act as the legal seller. You just receive payouts. Great for small teams.

---

## 2️⃣ Why This Matters in Real Companies

### Startups
- **Revenue is survival.** A broken checkout flow loses customers permanently.
- Most startups use Stripe + a billing library (Stripe Billing, Orb, Lago).
- Free tier → paid conversion is the most important metric. Friction kills it.
- Pricing changes are the highest-leverage product decision.

### Enterprise
- **Enterprise billing is complex:** Annual contracts, invoicing (Net 30/60/90), purchase orders, custom pricing.
- Need to support multiple payment methods: credit cards, ACH/bank transfer, wire transfer.
- Revenue recognition (ASC 606) — accounting rules for when you can "count" revenue.
- Multi-currency support for global customers.

### Marketplace Companies
- **Split payments:** Platform takes fee, rest goes to seller.
- **Connected accounts:** Each seller has their own Stripe account (Stripe Connect).
- **Payouts:** When and how sellers get their money.
- **Disputes:** When a buyer charges back, who absorbs the loss?

---

## 3️⃣ Architecture Mental Model

### SaaS Billing Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Client Application                    │
│                                                          │
│  Pricing Page → Checkout → Customer Portal → Usage UI   │
│                                                          │
│  Stripe.js / Stripe Elements (PCI-safe card collection) │
└───────────────────────┬─────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────────┐
│                    Your API Server                        │
│                                                          │
│  ┌─────────────┐  ┌──────────────┐  ┌───────────────┐  │
│  │ Subscription │  │ Usage        │  │ Entitlement   │  │
│  │ Management   │  │ Tracking     │  │ Service       │  │
│  │              │  │              │  │               │  │
│  │ Create sub   │  │ Record API   │  │ "Can user X   │  │
│  │ Upgrade      │  │ calls,       │  │  access       │  │
│  │ Downgrade    │  │ storage,     │  │  feature Y?"  │  │
│  │ Cancel       │  │ compute      │  │               │  │
│  └──────┬──────┘  └──────┬───────┘  └───────┬───────┘  │
│         │                │                   │           │
│         ▼                ▼                   ▼           │
│  ┌─────────────────────────────────────────────────┐    │
│  │                  Database                        │    │
│  │                                                  │    │
│  │  users: plan, status, trial_ends_at             │    │
│  │  subscriptions: stripe_sub_id, plan, status     │    │
│  │  usage_records: user_id, metric, quantity, ts   │    │
│  │  invoices: amount, status, stripe_invoice_id    │    │
│  └─────────────────────────────────────────────────┘    │
└───────────────────────┬─────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────────┐
│                    Stripe                                 │
│                                                          │
│  Customers │ Subscriptions │ Invoices │ Payment Methods  │
│  Products  │ Prices        │ Coupons  │ Tax              │
│                                                          │
│  Webhooks ──────▶ Your /api/webhooks/stripe endpoint    │
└─────────────────────────────────────────────────────────┘
```

### Entitlement System (Feature Gating)

```
Request: "Can this user use AI features?"

┌──────────┐     ┌──────────────┐     ┌───────────────┐
│ Request  │────▶│ Entitlement  │────▶│ Feature Gate  │
│          │     │ Check        │     │               │
└──────────┘     │              │     │ AI Features:  │
                  │ User's plan? │     │  Free: 10/day │
                  │ Usage quota? │     │  Pro: 1000/day│
                  │ Feature flag?│     │  Enterprise:  │
                  │              │     │    unlimited  │
                  └──────────────┘     └───────────────┘
```

**Best practice:** Never hardcode plan checks. Use an entitlement abstraction:
```
// WRONG
if (user.plan === 'pro') { allowAIFeature() }

// RIGHT  
if (entitlements.check(user, 'ai_features')) { allowAIFeature() }
```
This way, changing what each plan includes doesn't require code changes.

---

## 4️⃣ How AI Will Be Used Here

### AI-Assisted Payment Integration
```
"Implement Stripe Checkout for my Next.js SaaS app with three pricing tiers:
 - Free: $0/month, 100 API calls
 - Pro: $29/month, 10,000 API calls  
 - Enterprise: $199/month, unlimited
 Include webhook handling for subscription lifecycle events."
```

AI can generate the complete Stripe integration, but you must verify:
- Webhook signature verification is present
- Idempotency keys are used for payment creation
- No raw card data touches your server
- Error handling for failed payments
- Proper PCI compliance (Stripe Elements, not raw inputs)

### AI for Billing Logic
- Generate proration calculations 
- Build dunning email sequences
- Create usage metering systems
- Implement feature gating middleware

### AI for Testing Payment Flows
- Generate test scenarios for subscription lifecycle
- Create mock webhook payloads
- Build integration tests using Stripe test mode
- Test edge cases: expired cards, insufficient funds, currency conversion

---

## 5️⃣ Common Engineering Mistakes

### Mistake 1: Trusting Client-Side Payment Confirmation
```
WRONG: Client calls Stripe → gets success → tells your server "I paid"
RIGHT: Only trust server-to-server webhooks. Client-side confirmation is for UX only.
  
An attacker can modify client-side JavaScript to skip payment entirely.
```

### Mistake 2: Not Making Webhooks Idempotent
```
WRONG: 
  webhook received → create subscription record
  (Stripe retries webhook → duplicate subscription)
  
RIGHT:
  webhook received → check if event already processed →
  if not, process and record event ID →
  if yes, return 200 OK (no-op)
```

### Mistake 3: Hardcoding Prices
```
WRONG: if (amount === 2999) { grantProAccess() }
RIGHT: 
  - Use Stripe Price IDs (price_xxx)
  - Map plan features in a config, not scattered through code
  - Use Stripe metadata to tag plans
```

### Mistake 4: No Graceful Degradation on Payment Failure
```
WRONG: Payment fails → immediately revoke access
RIGHT:
  Payment fails → dunning starts →
  Day 1: "Please update your card" email →
  Day 3: Retry payment, another reminder →
  Day 7: Final warning, limit but don't remove features →
  Day 14: Downgrade to free tier (don't delete data!) →
  Day 90: Optionally archive account data
```

### Mistake 5: Ignoring Refunds and Disputes
```
WRONG: No refund flow, disputes handled manually
RIGHT:
  - Self-service refund (within 30 days)
  - Automatic subscription adjustment on refund
  - Chargeback evidence automation
  - Track refund rates (high rates get you penalized by Stripe)
```

### Mistake 6: Not Planning for Tax
```
WRONG: "We'll figure out tax later"
RIGHT: Implement Stripe Tax or a MoR from day one.
  Tax obligations trigger the moment you start selling.
  Retroactive tax compliance is painful and expensive.
```

---

## 6️⃣ Practical Exercises

### Exercise 1: Design a SaaS Billing System
You're building a project management tool (like Linear). Design the billing system:
- Three tiers: Free, Team ($12/user/month), Enterprise (custom pricing)
- Annual discount (20% off)
- Free trial (14 days, no credit card required)
- Usage limit: Free users get 10 projects, Team gets unlimited

**Think about:** Database schema, Stripe integration points, webhook handling, entitlement checking, upgrade/downgrade proration, trial-to-paid conversion.

### Exercise 2: Design a Marketplace Payment System
You're building a freelance marketplace (like Upwork). Design the payment system:
- Clients fund escrow when hiring
- Freelancers get paid when milestones are approved
- Platform takes 15% fee
- Support disputes and refunds

**Think about:** Stripe Connect, escrow modeling, split payments, payout schedules, dispute resolution, tax implications for marketplace.

### Exercise 3: Design a Usage-Based Billing System
You're building an AI API platform (like OpenAI). Design billing:
- Charge per 1,000 API tokens
- Different rates for different models
- Real-time usage dashboard
- Spending limits and alerts
- Prepaid credits option

**Think about:** Usage metering, real-time aggregation, billing period rollups, rate limiting tied to billing, credit balance management.

---

## 7️⃣ Real Production Examples

### Stripe
- **Self-eating dog food:** Stripe uses its own billing to charge its customers.
- **Key Architecture:** Event-driven. Every state change emits an event. Webhooks propagate state externally.
- **Lesson:** Build billing as an event stream, not a set of API calls.

### Netflix
- **Billing Scale:** 230M+ subscribers across 190 countries.
- **Key Challenge:** Multi-currency billing, local payment methods (not everyone has Visa), tax compliance in every jurisdiction.
- **Architecture:** Custom billing system with per-country payment orchestration.
- **Lesson:** At Netflix scale, you need your own billing system. Below that scale, use Stripe.

### Slack
- **Per-Seat Billing:** Only charge for active users (fair billing). If someone doesn't use Slack for a month, you get a credit.
- **Architecture:** Active user detection → daily billing adjustment → prorated invoices.
- **Lesson:** Fair billing increases trust and reduces churn.

### Vercel
- **Hybrid Pricing:** Free tier → $20/month Pro with usage limits → Enterprise.
- **Overage Handling:** When you exceed limits, charges apply per unit.
- **Architecture:** Real-time usage metering → aggregation → end-of-period billing.
- **Lesson:** Usage-based pricing needs real-time metering infrastructure.

---

## 8️⃣ Resources

### Documentation
| Title | Author/Company | Type | Link |
|-------|---------------|------|------|
| Stripe Documentation | Stripe | Docs | stripe.com/docs |
| Stripe Billing Guide | Stripe | Docs | stripe.com/docs/billing |
| Stripe Connect (Marketplaces) | Stripe | Docs | stripe.com/docs/connect |
| Paddle Documentation | Paddle | Docs | developer.paddle.com |
| Lemon Squeezy Docs | Lemon Squeezy | Docs | docs.lemonsqueezy.com |

### Engineering Blogs
| Title | Author/Company | Type | Link |
|-------|---------------|------|------|
| Designing Stripe's Billing System | Stripe | Blog | stripe.com/blog/engineering |
| How Figma Thinks About Pricing | Figma | Blog | figma.com/blog |
| Scaling Subscription Billing | Chargebee | Blog | chargebee.com/blog |
| Revenue Recognition for SaaS | Baremetrics | Blog | baremetrics.com/blog |

### Books
| Title | Author | Type | Link |
|-------|--------|------|------|
| *Monetizing Innovation* | Madhavan Ramanujam | Book | Available on Amazon |
| *The Subscription Economy* | Tien Tzuo | Book | Available on Amazon |

### YouTube
| Title | Channel | Type | Link |
|-------|---------|------|------|
| Stripe Integration Deep Dive | Traversy Media | Video | youtube.com/@TraversyMedia |
| SaaS Billing Architecture | CodeWithAntonio | Video | youtube.com/@codewithantonio |
| Payment Processing Explained | ByteByteGo | Video | youtube.com/@ByteByteGo |

---

## Summary

```
Payment System Knowledge Hierarchy:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Level 1: Payment Basics
  └── Tokenization, authorization, capture, settlement

Level 2: Subscription Management  
  └── Lifecycle, proration, dunning, cancellation

Level 3: Webhook Architecture
  └── Event-driven billing, idempotency, reliability

Level 4: Advanced Billing
  └── Usage-based, metered, marketplace, multi-currency

Level 5: Compliance & Operations
  └── PCI DSS, tax, revenue recognition, fraud prevention
```

**The key insight:** Never build payment infrastructure yourself. Use Stripe (or equivalent). But you MUST understand how it works architecturally — webhook reliability, idempotency, entitlement design, and failure handling are YOUR responsibility regardless of which provider you use.
