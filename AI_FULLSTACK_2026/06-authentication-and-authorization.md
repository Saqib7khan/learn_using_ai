# 06 — Authentication & Authorization

> **Prerequisite:** Chapter 05 (System Design fundamentals)
> **What you'll learn:** How identity, access control, and security boundaries work in production systems — from login flows to enterprise-grade multi-tenant permission models.

---

## 1 — Concept Explanation

Authentication and authorization are two different questions:

- **Authentication (AuthN):** "Who are you?" — Verifying identity.
- **Authorization (AuthZ):** "What can you do?" — Verifying permissions.

```
User clicks "Login"
  → Authentication: Is this really user@email.com? (verify credentials)
  → Authorization: Can user@email.com access /admin/dashboard? (verify permissions)
```

These are **the most critical security boundaries** in any application. Get them wrong and you have data breaches, unauthorized access, and legal liability.

### 1.1 Authentication Methods

**Session-Based Authentication (The Classic)**

```
1. User submits email + password
2. Server verifies credentials against database (hashed password)
3. Server creates a session → stores session ID in database/Redis
4. Server sends session ID as HTTP cookie to browser
5. Browser sends cookie with every subsequent request
6. Server looks up session ID → finds user → processes request
```

```
Browser                    Server                     Redis/DB
  │── POST /login ──────────→│                            │
  │   {email, password}      │── Verify credentials ─────→│
  │                          │←── User found ─────────────│
  │                          │── Store session ───────────→│
  │←── Set-Cookie: sid=abc ──│                            │
  │                          │                            │
  │── GET /dashboard ────────→│                            │
  │   Cookie: sid=abc        │── Lookup session "abc" ───→│
  │                          │←── User data ──────────────│
  │←── 200 OK (dashboard) ──│                            │
```

**Pros:** Simple, server has full control (can instantly revoke), battle-tested.
**Cons:** Stateful — requires server-side storage. Doesn't work well across domains. Hard to scale across multiple backends without shared session store.

**JWT (JSON Web Tokens) — The Modern Standard**

```
1. User submits email + password
2. Server verifies credentials
3. Server creates a JWT (digitally signed token containing user info)
4. Server returns JWT to browser
5. Browser stores JWT (usually in memory or httpOnly cookie)
6. Browser sends JWT in Authorization header with every request
7. Server verifies JWT signature → extracts user info → processes request
```

A JWT has three parts (Base64-encoded, dot-separated):
```
Header.Payload.Signature

Header:  { "alg": "RS256", "typ": "JWT" }
Payload: { "sub": "user_123", "email": "user@email.com", "role": "admin", "exp": 1735689600 }
Signature: RS256(header + payload, private_key)
```

**Access Token + Refresh Token Pattern:**
```
Access Token:  Short-lived (15 min). Used for API requests.
Refresh Token: Long-lived (7–30 days). Used only to get a new access token.

Why two tokens?
- If access token is stolen, damage is limited to 15 minutes
- Refresh token is stored more securely and used less frequently
- Server can revoke refresh tokens to force re-login
```

**Pros:** Stateless — server doesn't store sessions. Works across domains/services. Good for microservices.
**Cons:** Can't be revoked until expiration (unless you add a blocklist, which reintroduces statefulness). Larger than session cookies. Must handle token refresh flow.

**OAuth 2.0 — "Login with Google/GitHub"**

OAuth 2.0 is a **delegation framework**. It lets a user grant a third-party app limited access to their data on another service without sharing their password.

**Authorization Code Flow (the most secure, used by web apps):**

```
1. User clicks "Login with Google"
2. Your app redirects user to Google's authorization server
3. User logs in to Google and approves access
4. Google redirects back to your app with an authorization code
5. Your server exchanges the code for an access token (server-to-server)
6. Your server uses the token to fetch user info from Google
7. Your server creates a session/JWT for the user in YOUR system
```

```
Browser          Your Server         Google Auth         Google API
  │── Click ──────→│                      │                   │
  │←── Redirect ───│──→ Authorization ───→│                   │
  │                │    URL               │                   │
  │── Login at ────────────────────────→│                   │
  │   Google                            │                   │
  │←── Redirect back with code ─────────│                   │
  │── Send code ──→│                      │                   │
  │                │── Exchange code ─────→│                   │
  │                │←── Access token ──────│                   │
  │                │── GET /userinfo ──────────────────────→│
  │                │←── User profile ──────────────────────│
  │←── Session ────│                      │                   │
```

**PKCE (Proof Key for Code Exchange):** Additional security for public clients (mobile apps, SPAs). Prevents authorization code interception attacks.

**OpenID Connect (OIDC):** An identity layer built on top of OAuth 2.0. Adds an **ID token** (a JWT containing user identity claims) to the OAuth flow. This is what "Login with Google" actually uses.

**Passkeys / WebAuthn — The Passwordless Future**

```
Registration:
1. Server sends a challenge to the browser
2. Browser asks device for biometric/PIN verification
3. Device generates a public-private key pair
4. Public key sent to server and stored
5. Private key stays on device (never leaves)

Authentication:
1. Server sends a challenge
2. Device signs the challenge with private key (after biometric/PIN)
3. Server verifies signature with stored public key
```

**Why this matters:** No passwords to steal, phish, or leak. Google, Apple, and Microsoft are pushing passkeys as the default.

**Magic Links:**
1. User enters email
2. Server generates a unique, time-limited token
3. Server sends email with link: `https://app.com/auth/verify?token=abc123`
4. User clicks link → server verifies token → creates session
5. Token is single-use and expires in 10-15 minutes

**MFA (Multi-Factor Authentication):**
- **Something you know:** Password
- **Something you have:** Phone (TOTP app, SMS code), hardware key (YubiKey)
- **Something you are:** Biometric (fingerprint, face)

Best practice: TOTP (Time-based One-Time Password) via authenticator apps (Google Authenticator, Authy). SMS is weak (SIM swapping attacks).

### 1.2 Authorization Models

**RBAC (Role-Based Access Control)**

The most common model. Users are assigned roles, roles have permissions.

```
User "alice@company.com"
  → Role: "Editor"
    → Permissions: [read, write, publish]

User "bob@company.com"
  → Role: "Viewer"
    → Permissions: [read]

Check: Can Bob delete a post?
  → Bob's role: Viewer
  → Viewer permissions: [read]
  → "delete" not in permissions → DENIED
```

**Pros:** Simple to understand and implement. Works for most apps.
**Cons:** Role explosion in complex systems. Hard to express "Bob can edit only HIS posts."

**ABAC (Attribute-Based Access Control)**

Policies based on attributes of the user, resource, and environment.

```
Policy: "Users in the 'engineering' department can access 'internal' documents 
         during business hours from the office network"

Attributes checked:
- user.department == "engineering"
- resource.classification == "internal"
- environment.time BETWEEN 9:00 AND 18:00
- environment.ip IN office_network_range
```

**Pros:** Very flexible. Handles complex rules.
**Cons:** Complex to manage. Harder to audit "what can user X access?"

**ReBAC (Relationship-Based Access Control) — The Google Zanzibar Model**

Authorization based on relationships between entities. "Can user Alice access document X?"

```
Organization: Acme Corp
  └── Team: Engineering
       └── Member: Alice
            └── Role: Editor

Document: "Q4 Plans"
  └── Owner: Engineering Team

Question: Can Alice edit "Q4 Plans"?
  → Alice is a Member of Engineering
  → Engineering is the Owner of "Q4 Plans"
  → Members with Editor role can edit owned documents
  → ALLOWED
```

**This is how Google Drive, Notion, and most modern SaaS apps work.** You share a document with a team, and anyone on that team can access it based on their role.

**Tools that implement Zanzibar-style auth:** SpiceDB, Ory Keto, Authzed, Warrant.

**Row-Level Security (RLS) — Database-Enforced Authorization**

The database itself enforces who can see which rows.

```sql
-- PostgreSQL RLS Policy
CREATE POLICY user_isolation ON orders
  FOR ALL
  USING (user_id = current_setting('app.current_user_id')::uuid);
```

Now even if application code has a bug, a user can never see another user's orders. **Supabase uses RLS extensively** as its primary authorization mechanism.

---

## 2 — Why This Matters in Real Companies

### The Cost of Getting Auth Wrong

- **2023 Okta breach:** Attackers accessed customer data through a stolen session token. Cost: massive trust damage, stock price drop.
- **2021 Colonial Pipeline:** Compromised VPN credentials (no MFA) led to the largest fuel pipeline shutdown in U.S. history.
- **Broken access control is OWASP #1** — the most common and most dangerous web application vulnerability.

### How Startups Handle Auth

Most startups in 2026 **do not build authentication from scratch**. They use:

| Provider | Best For |
|----------|----------|
| **Clerk** | Modern React/Next.js apps. Beautiful prebuilt components. |
| **Auth0** | Enterprise features. Multiple identity providers. |
| **Supabase Auth** | If you're already using Supabase. Integrates with RLS. |
| **Firebase Auth** | Google ecosystem. Mobile-friendly. |
| **NextAuth.js / Auth.js** | Open source. Self-hosted. Flexible. |
| **Lucia** | Lightweight, framework-agnostic. |
| **Kinde** | Modern alternative to Auth0, developer-friendly. |

**Why not build your own?**
- Password hashing, token management, session security, MFA, OAuth flows, social logins, email verification, password reset, brute force protection, CSRF protection, XSS prevention... All of these must be correct. One mistake = data breach.
- Auth providers have dedicated security teams and SOC 2 compliance.
- Your time is better spent building your product.

### Enterprise Auth Patterns

**Multi-Tenant SaaS:**
```
User belongs to Organization
Organization has Roles
User has Role within Organization

Example:
- Alice is Admin at Acme Corp
- Alice is Viewer at Beta Inc
- Same user, different permissions per organization
```

**SSO (Single Sign-On) for enterprise customers:**
- Employee logs in once to their identity provider (Okta, Azure AD)
- All company applications accept that login automatically
- Protocol: SAML (legacy) or OIDC (modern)
- **Why it matters:** Enterprise customers demand SSO. If you're building B2B SaaS, you'll implement it.

**API Key Authentication:**
- For server-to-server communication
- Long-lived tokens with specific scopes
- Must be rotatable, revocable, and audited
- **Never send API keys to the frontend**

---

## 3 — Architecture Mental Model

### The Auth Architecture

```
┌──────────────────────────────────────────────────────────┐
│                      CLIENT                               │
│  ┌─────────────┐  ┌─────────────┐  ┌──────────────────┐ │
│  │Login Form   │  │OAuth Buttons│  │Passkey Prompt     │ │
│  └──────┬──────┘  └──────┬──────┘  └────────┬─────────┘ │
└─────────┼────────────────┼───────────────────┼───────────┘
          │                │                   │
          ▼                ▼                   ▼
┌─────────────────────────────────────────────────────────┐
│                   AUTH SERVICE                           │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌───────────┐ │
│  │Credential│ │OAuth     │ │WebAuthn  │ │Token      │ │
│  │Validator │ │Handler   │ │Handler   │ │Manager    │ │
│  └────┬─────┘ └────┬─────┘ └────┬─────┘ └─────┬─────┘ │
│       │             │            │              │        │
│  ┌────▼─────────────▼────────────▼──────────────▼────┐  │
│  │              Session / Token Store                 │  │
│  │            (Redis / Database)                      │  │
│  └───────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
          │
          ▼
┌─────────────────────────────────────────────────────────┐
│                   API GATEWAY                            │
│  ┌──────────────────────────────────────────────────┐   │
│  │ Middleware: Verify Token → Extract User → Attach  │   │
│  │ to Request Context → Check Permissions            │   │
│  └──────────────────────────────────────────────────┘   │
│       │              │              │                    │
│       ▼              ▼              ▼                    │
│  ┌─────────┐  ┌──────────┐  ┌──────────┐              │
│  │User API │  │Order API │  │Admin API │              │
│  │(public) │  │(authed)  │  │(admin)   │              │
│  └─────────┘  └──────────┘  └──────────┘              │
└─────────────────────────────────────────────────────────┘
```

### The Token Lifecycle

```
Login
  → Generate Access Token (15 min TTL) + Refresh Token (30 day TTL)
  → Store refresh token in database (for revocation)
  → Return both to client

Each API Request
  → Client sends Access Token in Authorization header
  → Server validates signature + expiration
  → If valid → process request
  → If expired → client uses Refresh Token to get new Access Token

Logout
  → Delete refresh token from database
  → Client clears stored tokens
  → Access token will naturally expire in ≤15 minutes

Force Logout (compromise detected)
  → Delete all refresh tokens for user
  → Optionally: add access token to a blocklist (checked on each request)
```

---

## 4 — How AI Will Be Used Here

### What AI Does Well in Auth

**Implementing OAuth flows:**
"Implement Google OAuth login for my Next.js app using Auth.js. Include the callback handler and session management."

**Setting up auth middleware:**
"Create a middleware that validates JWTs, extracts the user, and attaches it to the request context in Express.js."

**Generating RBAC systems:**
"Build a role-based access control system with PostgreSQL. Include roles, permissions, and user-role assignments. Generate the Prisma schema and authorization middleware."

**Writing RLS policies:**
"Write PostgreSQL Row-Level Security policies for a multi-tenant application where users can only access data belonging to their organization."

### What You Must Verify (AI Gets This Wrong)

1. **Token storage:** AI sometimes suggests storing JWTs in localStorage. This is vulnerable to XSS. Use httpOnly cookies or in-memory storage.
2. **Password hashing:** Verify that AI uses bcrypt/argon2 with proper salt rounds, not MD5 or SHA-256.
3. **Authorization checks on the server:** AI might generate only frontend permission checks. Authorization must ALWAYS be enforced server-side.
4. **Refresh token rotation:** Each time a refresh token is used, a new one should be issued and the old one invalidated.
5. **CSRF protection:** When using cookies for auth, CSRF tokens are mandatory.
6. **Rate limiting on auth endpoints:** Login, signup, password reset must be rate-limited to prevent brute force.

---

## 5 — Common Engineering Mistakes

### Mistake 1: Checking Permissions Only on the Frontend
**What happens:** Frontend hides the "Delete" button for non-admins, but the API endpoint `/api/posts/:id` doesn't check permissions.
**Result:** Anyone with curl or Postman can delete any post.
**Fix:** Authorization is ALWAYS enforced server-side. Frontend checks are for UX, not security.

### Mistake 2: Storing JWTs in localStorage
**What happens:** XSS vulnerability lets attacker's JavaScript read the token.
**Result:** Full account takeover.
**Fix:** Store access tokens in memory (JavaScript variable), refresh tokens in httpOnly, Secure, SameSite cookies.

### Mistake 3: Long-Lived Access Tokens
**What happens:** Access tokens valid for 30 days.
**Result:** Stolen token = 30 days of unauthorized access with no way to revoke.
**Fix:** Access tokens: 15 minutes max. Use refresh tokens for longevity.

### Mistake 4: Not Rate-Limiting Auth Endpoints
**What happens:** No rate limit on `/api/login`.
**Result:** Attacker brute-forces passwords at thousands of attempts per second.
**Fix:** Rate limit to 5–10 attempts per minute per IP. Add progressive delays. Lock accounts after N failures.

### Mistake 5: Rolling Your Own Crypto
**What happens:** Developer implements custom token generation or password hashing.
**Result:** Cryptographic weakness. Tokens are predictable. Passwords are crackable.
**Fix:** Use battle-tested libraries. bcrypt for passwords. Standard JWT libraries. Established auth providers.

### Mistake 6: Ignoring Token Revocation
**What happens:** User changes password but old tokens still work.
**Result:** If the password change was due to a compromise, the attacker still has access.
**Fix:** On password change/security events: revoke all refresh tokens, optionally blocklist active access tokens.

---

## 6 — Practical Exercises

### Exercise 1: Design an Auth System
Design the authentication system for a multi-tenant B2B SaaS application. Requirements:
- Email/password login
- Google and GitHub social login
- SSO via SAML for enterprise customers
- User belongs to one or more organizations
- Different roles per organization (Owner, Admin, Member, Viewer)

Draw the database schema. Diagram the login flows. Question: Where do you store sessions/tokens? How do you handle "user has different roles in different orgs"?

### Exercise 2: Security Audit
An application has this auth flow:
1. User logs in → server returns a JWT with 7-day expiration
2. JWT stored in localStorage
3. Frontend checks `user.role === 'admin'` to show admin pages
4. API endpoints don't check authorization
5. Password reset sends a link that never expires

Identify all security vulnerabilities and propose fixes for each.

### Exercise 3: Design Authorization for a Document Collaboration Tool
Users can create documents, share them with individuals or teams, and set permissions (View, Comment, Edit, Admin). Documents can be in folders, and folder permissions cascade to documents.

Design the authorization data model. How do you check "Can User X edit Document Y?" efficiently? Consider: What if a document is in a folder shared with Team A, but the document itself has a specific share with User B as "View only"?

### Exercise 4: Token Lifecycle Design
Design the complete token lifecycle for a mobile banking app:
- What happens on login?
- What happens when the access token expires?
- What happens when the user changes their password?
- What happens when fraud is detected?
- What happens on a new device login?
- How do you handle biometric authentication?

---

## 7 — Real Production Examples

### Google Zanzibar — The Industry Standard for Authorization
Google built Zanzibar to handle authorization across all their products (Drive, YouTube, Cloud). Key concepts:
- **Relation tuples:** `document:readme#viewer@user:alice` — "Alice is a viewer of document readme"
- **Namespace configs:** Define what relationships are valid
- **Check API:** Can user X do action Y on resource Z?
- **Expand API:** Who has access to resource Z?
- **Watch API:** Get notifications when authorization data changes
- Handles **billions** of authorization checks per second with <10ms latency
- **Lesson:** Authorization at scale requires purpose-built infrastructure, not ad-hoc if-statements.

### Clerk — Modern Auth Provider Architecture
Clerk handles auth for thousands of applications:
- Prebuilt UI components (sign-in, sign-up, user profile)
- Session management with automatic token refresh
- Organizations and role-based access built-in
- Webhook-based sync to your database
- **Lesson:** Modern auth providers reduce months of security-critical work to days of integration.

### Stripe's API Authentication
Stripe's API uses a unique authentication approach:
- API keys (publishable + secret) for server-to-server auth
- **Restricted keys** with specific permission scopes
- **Key rolling:** Can have two active keys during rotation
- Every request is logged and auditable
- **Lesson:** API authentication for B2B services needs scoping, rotation, and audit trails from day one.

### Auth0's Architecture
Auth0 processes billions of logins:
- **Universal Login:** Redirect-based flow (most secure — your app never sees passwords)
- **Rules and Actions:** Custom logic that runs during the auth pipeline
- **Passwordless, MFA, Anomaly Detection** built-in
- **Lesson:** Enterprise auth is incredibly complex. Even Facebook-scale companies buy auth solutions for some use cases.

---

## 8 — Resources

### Books
| Title | Author | Type | Why Read It |
|-------|--------|------|-------------|
| *API Security in Action* | Neil Madden | Book | Comprehensive coverage of auth patterns for APIs |
| *OAuth 2 in Action* | Justin Richer & Antonio Sanso | Book | Deep dive into OAuth 2.0 implementation |
| *Bulletproof SSL and TLS* | Ivan Ristić | Book | Understanding the cryptographic fundamentals |

### Online Resources
| Title | Type | Link |
|-------|------|------|
| OAuth 2.0 Simplified | Guide | https://oauth.com |
| JWT.io | Tool + Docs | https://jwt.io |
| OWASP Authentication Cheat Sheet | Reference | https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html |
| Google Zanzibar Paper | Research Paper | https://research.google/pubs/pub48190 |
| Auth0 Architecture Docs | Documentation | https://auth0.com/docs/get-started/architecture-scenarios |
| Clerk Documentation | Documentation | https://clerk.com/docs |
| Supabase Auth Documentation | Documentation | https://supabase.com/docs/guides/auth |

### Engineering Blogs
| Title | Company | Type | Link |
|-------|---------|------|------|
| How Zanzibar Powers Google's Auth | Google | Blog | https://research.google/pubs/pub48190 |
| Building a Secure Auth System | Clerk | Blog | https://clerk.com/blog |
| Supabase Row Level Security | Supabase | Blog | https://supabase.com/blog |
| How We Built Passwordless at Stripe | Stripe | Blog | https://stripe.com/blog/engineering |

### YouTube
| Title | Creator | Type | Link |
|-------|---------|------|------|
| OAuth 2.0 Explained | ByteByteGo | Video | https://www.youtube.com/@ByteByteGo |
| Session vs JWT Authentication | Hussein Nasser | Video | https://www.youtube.com/@haborsen |
| Authorization at Scale (Zanzibar) | Gaurav Sen | Video | https://www.youtube.com/@gaborsen |

---

## Summary

Authentication and authorization are not just features — they are **security boundaries**. Key takeaways:

1. **Use established auth providers** (Clerk, Auth0, Supabase Auth) — don't build from scratch.
2. **JWT access tokens must be short-lived** (15 minutes). Use refresh tokens for longevity.
3. **Authorization is always enforced server-side.** Frontend checks are cosmetic.
4. **For complex permissions, use ReBAC** (Zanzibar model) — it handles the real-world complexity of organizations, teams, and shared resources.
5. **Every auth decision must be logged** — you'll need audit trails for compliance and security investigations.

> **Next:** [07 — Frontend Architecture](07-frontend-architecture.md) — Understanding rendering patterns, state management, and building UIs that AI generates for you.
