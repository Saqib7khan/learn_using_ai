# 07 — Frontend Architecture

> **Prerequisite:** Chapters 05–06 (System Design, Authentication)
> **What you'll learn:** How modern frontends are architected — rendering strategies, state management, performance optimization, and component systems — so you can design UIs that AI implements correctly.

---

## 1 — Concept Explanation

In 2026, AI writes most of your frontend code — components, styles, forms, animations. But you need to understand **how the frontend system works** to make good architectural decisions that AI cannot make for you:

- Should this page be server-rendered or client-rendered?
- Where should this state live?
- Why is this page slow?
- How should we structure our component library?

### 1.1 The DOM and How Browsers Work

When a browser receives HTML, it builds the **DOM (Document Object Model)** — a tree structure representing every element on the page.

```
<html>
├── <head>
│   └── <title>My App</title>
└── <body>
    ├── <header>
    │   └── <nav>...</nav>
    ├── <main>
    │   ├── <h1>Dashboard</h1>
    │   └── <div class="cards">
    │       ├── <div class="card">...</div>
    │       └── <div class="card">...</div>
    └── <footer>...</footer>
```

**The Critical Rendering Path:**
1. **Parse HTML** → Build DOM tree
2. **Parse CSS** → Build CSSOM (CSS Object Model)
3. **Combine** → Render Tree (only visible elements)
4. **Layout** → Calculate size and position of every element
5. **Paint** → Fill in pixels
6. **Composite** → Layer elements and display

**Why this matters:** Every DOM change triggers some of these steps. Many changes = slow UI. React's **Virtual DOM** minimizes real DOM updates by diffing a virtual copy first.

### 1.2 Rendering Patterns

This is the **most important architectural decision** for any web application. Each pattern has different performance, SEO, and complexity trade-offs.

**CSR (Client-Side Rendering) — The SPA Model**

```
1. Browser downloads an almost-empty HTML file
2. Browser downloads a large JavaScript bundle
3. JavaScript executes and renders the entire page
4. Browser makes API calls to fetch data
5. Page becomes interactive

Timeline:
├── Download HTML ──── tiny, fast
├── Download JS ────── could be 500KB+
├── Execute JS ─────── depends on device
├── Fetch Data ─────── network dependent
└── Page is usable ──── could be 3-5 seconds on slow devices
```

**Pros:** Rich interactivity. Simple deployment (just static files + CDN). Good for dashboards, admin panels.
**Cons:** Slow initial load. Bad SEO (search engines may not execute JS well). Blank page while JS loads.
**Frameworks:** React SPA, Vue SPA, Angular.

**SSR (Server-Side Rendering)**

```
1. Browser requests page
2. Server runs your React/Vue/etc. code ON THE SERVER
3. Server fetches data from database/API
4. Server generates complete HTML
5. Browser receives a fully rendered page (user sees content immediately)
6. Browser downloads JavaScript
7. "Hydration" — JS attaches event handlers to make the page interactive

Timeline:
├── Request to Server ── network latency
├── Server generates HTML ── server processing time
├── Browser shows content ── FAST (no JS required to see content)
├── Download JS ────────── happens in background
└── Page becomes interactive ── after hydration
```

**Pros:** Fast first paint. Great SEO. Works without JS (initial content is HTML).
**Cons:** Server load (every request requires server computation). TTFB (Time to First Byte) depends on server speed. More complex infrastructure.
**Frameworks:** Next.js, Nuxt.js, Remix, SvelteKit.

**SSG (Static Site Generation)**

```
At build time:
1. Framework pre-renders every page to static HTML files
2. HTML files are deployed to CDN

At request time:
1. Browser requests page
2. CDN serves pre-built HTML file (ultra-fast, no server computation)
3. Optional: JavaScript hydrates for interactivity
```

**Pros:** Fastest possible delivery (static files from CDN). Cheapest to host. Most secure (no server to hack).
**Cons:** Pages are built at build time — stale until rebuilt. Not suitable for personalized or frequently changing content.
**Best for:** Marketing pages, documentation, blogs, landing pages.

**ISR (Incremental Static Regeneration) — The Hybrid**

```
First request → Serve cached static page
Background → Server rebuilds the page with fresh data
Next request → Serve newly built page

You get static performance with dynamic freshness.
```

**Revalidation strategies:**
- **Time-based:** Rebuild every N seconds (`revalidate: 60`)
- **On-demand:** Rebuild when data changes (webhook triggers rebuild)

**This is the default recommendation for most Next.js pages in 2026.**

**Streaming SSR — The Modern Approach**

```
Traditional SSR: Server waits for ALL data → sends complete HTML
Streaming SSR:   Server sends HTML as each component resolves

Browser sees:
├── Header rendered immediately (no data needed)
├── Navigation rendered immediately
├── Main content shows loading skeleton
├── Main content streams in when data is ready
├── Sidebar streams in when its data is ready
```

React Server Components (RSC) in Next.js App Router enable this pattern. Components that need data render on the server and stream to the client as they resolve.

**The Decision Framework:**

| Content Type | Pattern | Example |
|-------------|---------|---------|
| Static, rarely changes | SSG | Blog, docs, marketing page |
| Dynamic, SEO important | SSR or ISR | Product pages, articles |
| Dynamic, personalized | SSR with streaming | Dashboard, feed |
| Highly interactive, no SEO needed | CSR | Admin panel, internal tools |
| Mix of static + dynamic | ISR + Streaming | E-commerce site |

### 1.3 Hydration — The Bridge Between Server and Client

When the server sends rendered HTML, it's essentially a "screenshot" — text and images, but no interactivity. **Hydration** is the process of:

1. Browser receives server-rendered HTML (user sees content)
2. JavaScript bundle downloads
3. React/framework "attaches" event handlers to existing HTML
4. Page becomes interactive

**The hydration problem:** On slow devices, there's a gap where the page looks ready but doesn't respond to clicks. This is called the **Uncanny Valley** of SSR.

**Solutions:**
- **Selective Hydration:** Only hydrate components that need interactivity
- **Progressive Hydration:** Hydrate visible components first, off-screen later
- **React Server Components:** Some components never hydrate — they run only on the server and send pure HTML

### 1.4 Code Splitting and Bundle Optimization

Every byte of JavaScript that ships to the browser must be downloaded, parsed, and executed. Less JavaScript = faster page.

**Code Splitting:**
```
Without splitting:
  bundle.js (2MB) — user downloads everything on first page

With splitting:
  vendor.js    (200KB) — React, libraries (cached across pages)
  common.js    (100KB) — shared components
  home.js       (50KB) — only loaded on home page
  dashboard.js (150KB) — only loaded on dashboard page
```

**Lazy Loading:**
```jsx
// Component is only loaded when user navigates to the settings page
const Settings = lazy(() => import('./pages/Settings'));
```

**Tree Shaking:** Build tool removes unused code. If you import one function from a library, only that function (and its dependencies) ships to the browser.

---

## 2 — State Management

State management is one of the most debated topics in frontend engineering. The key insight: **there are different types of state that need different solutions.**

### Types of State

**Local State (Component State)**
Data that belongs to a single component.
```
Examples: Is this dropdown open? What's the current form input value?
Solution: useState, useReducer
```

**Global Client State**
Data shared across many components that doesn't come from the server.
```
Examples: Current theme (light/dark), sidebar collapsed?, user preferences
Solution: Zustand, Jotai, Redux Toolkit, Context API
```

**Server State (Remote State)**
Data that lives on the server and is cached on the client.
```
Examples: User list, product catalog, dashboard metrics
Solution: TanStack Query (React Query), SWR, RTK Query
```

This distinction is **critical**. Before TanStack Query, developers would put server data into Redux, creating massive complexity. Now we know: server state needs a dedicated caching layer, not a global state store.

**URL State**
State encoded in the URL — shareable, bookmarkable, survives page refresh.
```
Examples: Search filters (?query=shoes&color=red), pagination (?page=3), active tab (#settings)
Solution: URL search params, router state
```

**Form State**
Complex state for form inputs, validation, dirty tracking, and submission.
```
Solution: React Hook Form, Formik + validation with Zod, Yup
```

### Why TanStack Query Changed Everything

Before TanStack Query, fetching data looked like this:
```
Component mounts
  → Set loading = true
  → Fetch data from API
  → On success: set data, set loading = false
  → On error: set error, set loading = false
  → Handle caching yourself (or don't — fetch again on every mount)
  → Handle stale data yourself
  → Handle refetching yourself
  → Handle optimistic updates yourself
```

TanStack Query handles all of this:
```
- Automatic caching with configurable stale time
- Background refetching when data might be stale
- Deduplication — multiple components requesting the same data = one fetch
- Optimistic updates — UI updates immediately, rolls back on failure
- Pagination and infinite scroll support built-in
- Retry logic built-in
- Devtools for inspecting cache state
```

**This is the default choice for server state in React apps in 2026.** AI tools know this pattern well.

### State Management Decision Tree

```
Is it server data? ──→ YES ──→ TanStack Query / SWR
                   └── NO
                        │
Is it in the URL? ──→ YES ──→ URL params / router state
                   └── NO
                        │
Used by one component? ──→ YES ──→ useState / useReducer
                       └── NO
                            │
Is it form data? ──→ YES ──→ React Hook Form + Zod
                  └── NO
                       │
              ──→ Zustand (simple) or Jotai (atomic)
```

---

## 3 — Performance

### Core Web Vitals (What Google Measures)

These are the metrics Google uses for search ranking. They represent real user experience:

**LCP (Largest Contentful Paint):** How long until the main content is visible.
- Target: < 2.5 seconds
- Fix: Optimize images, reduce server response time, preload critical assets

**INP (Interaction to Next Paint):** How long until the UI responds to user interaction.
- Target: < 200 milliseconds
- Fix: Break up long JavaScript tasks, avoid blocking the main thread

**CLS (Cumulative Layout Shift):** How much does the page content shift unexpectedly.
- Target: < 0.1
- Fix: Set explicit dimensions on images/ads, use font-display: swap, avoid injecting content above the viewport

### Image Optimization (Biggest Performance Win)

Images are typically 50%+ of page weight. Optimization:

```
Unoptimized:  hero-image.png (2.4 MB, 4000x3000)
Optimized:    hero-image.webp (180 KB, 1200x800, responsive, lazy loaded)

Savings: 92% reduction
```

**Techniques:**
- **Modern formats:** WebP (30% smaller than JPEG) and AVIF (50% smaller)
- **Responsive images:** Serve different sizes for different devices
- **Lazy loading:** Only load images when they scroll into view
- **Blur placeholders:** Show a blurred preview while the full image loads
- **CDN:** Serve images from edge locations near the user

In Next.js, the `<Image>` component handles all of this automatically.

### Font Loading

Fonts can cause layout shifts and slow renders.

```
Problem:
1. Page loads with system font
2. Custom font downloads
3. Text re-renders with custom font → layout shifts

Solution:
- font-display: swap (show system font immediately, swap when ready)
- Preload critical fonts
- Use variable fonts (one file instead of multiple weights)
- Self-host fonts (don't depend on Google Fonts CDN)
```

---

## 4 — Accessibility (a11y)

### Why This Matters

Accessibility isn't optional:
- **Legal:** ADA lawsuits against inaccessible websites are common
- **Business:** ~15% of the world's population has some form of disability
- **SEO:** Accessible sites tend to rank better
- **Quality:** Accessible sites are more usable for everyone

### What You Need to Know

**Semantic HTML:** Use the right elements for the right purpose.
```html
Bad:  <div class="button" onclick="submit()">Submit</div>
Good: <button type="submit">Submit</button>
```
The `<button>` is keyboard-focusable, announced by screen readers, and clickable with Enter/Space by default. The `<div>` does none of that without extra ARIA attributes.

**Key Principles:**
- All functionality reachable via keyboard (Tab, Enter, Escape, Arrow keys)
- All images have `alt` text (or `alt=""` for decorative images)
- Sufficient color contrast (4.5:1 for normal text, 3:1 for large text)
- Form inputs have associated labels
- Error messages are announced to screen readers
- Focus is managed properly in modals and dynamic content

**WCAG 2.1 Level AA** is the standard target for most applications.

### How This Affects AI-Generated Code

AI often generates inaccessible HTML. When reviewing AI-generated code, check:
- Does it use semantic HTML? (header, nav, main, section, button vs div soup)
- Are images missing alt text?
- Are form inputs labeled?
- Can you use the component with keyboard only?

---

## 5 — UI Component Systems

### The Component Library Landscape (2026)

**Tailwind CSS** — Utility-first CSS framework. Not a component library, but the foundation most component libraries build on.
```html
<button class="bg-blue-500 hover:bg-blue-600 text-white font-bold py-2 px-4 rounded">
  Click me
</button>
```
Every style is a class. No CSS files to maintain. AI generates Tailwind exceptionally well.

**shadcn/ui** — The 2026 default for React. Not a library you install — it generates component code directly into your project. You own the code and customize freely. Built on Radix UI primitives + Tailwind CSS.

**Why shadcn/ui dominates:** You get accessible, well-designed components that you fully control. No dependency version conflicts. AI tools can read and modify the component code because it lives in your project.

**Radix UI / Headless UI** — Unstyled, accessible component primitives. All behavior and accessibility, zero visual styling. You apply your own styles.

**Design Tokens** — Systematic values that bridge design and code:
```
colors:
  primary: "#3B82F6"
  primary-hover: "#2563EB"
  background: "#FFFFFF"
  text: "#111827"

spacing:
  sm: "0.5rem"
  md: "1rem"
  lg: "1.5rem"

typography:
  heading: "Inter, sans-serif"
  body: "Inter, sans-serif"
```

Design tokens ensure consistency. Designers define tokens in Figma, developers use them in code. Changing the primary color in one place updates it everywhere.

**Storybook** — Documentation and development environment for components. Every component is documented with its variants, props, and states. Engineers and designers preview components without running the full application.

---

## 6 — Architecture Mental Model

### The Modern Frontend Architecture (Next.js App Router, 2026)

```
┌─────────────────────────────────────────────────┐
│                   Browser                        │
│  ┌───────────────────────────────────────────┐  │
│  │ Client Components (interactive)           │  │
│  │  - Event handlers, useState, animations   │  │
│  │  - Hydrated from server-rendered HTML     │  │
│  ├───────────────────────────────────────────┤  │
│  │ Server Component HTML (static parts)      │  │
│  │  - Content, layout, non-interactive UI    │  │
│  │  - Streamed from server, never hydrated   │  │
│  └───────────────────────────────────────────┘  │
└─────────────────┬───────────────────────────────┘
                  │ API calls, server actions
                  ▼
┌─────────────────────────────────────────────────┐
│              Next.js Server                      │
│  ┌───────────────────────────────────────────┐  │
│  │ Server Components (render on server)      │  │
│  │  - Direct database access                 │  │
│  │  - File system access                     │  │
│  │  - Secret API keys (never reach browser)  │  │
│  ├───────────────────────────────────────────┤  │
│  │ Server Actions (mutations)                │  │
│  │  - Form submissions                       │  │
│  │  - Data mutations with revalidation       │  │
│  ├───────────────────────────────────────────┤  │
│  │ Route Handlers (API endpoints)            │  │
│  │  - Webhook receivers                       │  │
│  │  - External API proxies                   │  │
│  └───────────────────────────────────────────┘  │
└─────────────────┬───────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────┐
│              Data Layer                          │
│  ┌──────┐  ┌──────┐  ┌────────┐  ┌──────────┐ │
│  │Prisma│  │Redis │  │External│  │   S3     │ │
│  │(DB)  │  │(cache)│  │APIs    │  │(storage) │ │
│  └──────┘  └──────┘  └────────┘  └──────────┘ │
└─────────────────────────────────────────────────┘
```

### Key Decision: Server Component vs Client Component

```
Server Component (default in Next.js App Router):
  ✓ Direct database/API access
  ✓ Access to secrets and environment variables
  ✓ Zero JavaScript shipped to browser
  ✓ Better performance
  ✗ No useState, no event handlers, no browser APIs

Client Component ('use client' directive):
  ✓ Interactive — event handlers, useState, useEffect
  ✓ Browser APIs (localStorage, geolocation)
  ✓ Third-party libraries that use browser features
  ✗ Cannot directly access server resources
  ✗ JavaScript shipped to browser (increases bundle size)

Strategy: Use Server Components by default.
Add 'use client' only for interactive pieces.
```

---

## 7 — How AI Will Be Used Here

### Frontend Tasks AI Excels At

1. **Component generation:** "Create a responsive pricing table with three tiers using shadcn/ui and Tailwind" — AI generates this perfectly.

2. **Form building:** "Create a multi-step onboarding form with validation using React Hook Form and Zod. Steps: personal info, company info, plan selection." — AI handles complex forms well.

3. **Responsive layouts:** "Convert this desktop layout to be responsive. Mobile: single column. Tablet: two columns. Desktop: three columns with sidebar." — AI generates correct responsive Tailwind classes.

4. **Data display components:** "Create a data table with sorting, filtering, pagination, and row selection using TanStack Table and shadcn/ui." — AI knows these library APIs well.

5. **Animation:** "Add a fade-in animation to these cards that triggers when they scroll into view using Framer Motion." — AI generates smooth animations.

### What You Must Decide (AI Cannot)

1. **Rendering strategy:** SSR vs CSR vs ISR for each route
2. **State architecture:** Where each piece of state lives
3. **Data fetching strategy:** When to cache, how long, when to revalidate
4. **Performance budgets:** Maximum bundle size, target Core Web Vitals scores
5. **Component boundaries:** Which parts are Server Components vs Client Components
6. **Feature prioritization:** What to build first based on user needs

### Reviewing AI Frontend Code — Your Checklist

- [ ] Is it using semantic HTML?
- [ ] Are images optimized (next/image, lazy loading, alt text)?
- [ ] Is the component accessible (keyboard, screen reader)?
- [ ] Is client-side JavaScript minimized (Server Components where possible)?
- [ ] Are heavy libraries lazy-loaded?
- [ ] Is state in the right place (server state vs client state)?
- [ ] Does it handle loading, error, and empty states?
- [ ] Is it responsive?

---

## 8 — Common Engineering Mistakes

### Mistake 1: Everything is a Client Component
**What happens:** Developer adds `'use client'` to every component because they're used to SPA patterns.
**Result:** Massive JavaScript bundles. Slow initial load. Server Components' benefits wasted.
**Fix:** Start with Server Components. Only add `'use client'` when you need interactivity, browser APIs, or state.

### Mistake 2: Putting Server State in Global State
**What happens:** All API data goes into Redux/Zustand. Component mounts → dispatch fetch action → store in global state.
**Result:** Complex state management code. Manual cache invalidation. Stale data. Race conditions.
**Fix:** Use TanStack Query for server state. Global state stores are for client-only state.

### Mistake 3: No Loading or Error States
**What happens:** AI generates the happy path. No loading skeleton. No error boundary. No empty state.
**Result:** Users see blank screens during loading. Errors crash the page. Empty states are confusing.
**Fix:** Every data-dependent component needs three states: loading (skeleton), success (content), error (message + retry). In Next.js App Router, use `loading.tsx` and `error.tsx` files.

### Mistake 4: Ignoring Bundle Size
**What happens:** Importing entire libraries (`import _ from 'lodash'` instead of `import debounce from 'lodash/debounce'`). Using heavy libraries for simple tasks.
**Result:** 500KB+ JavaScript bundles. 5+ second load times on mobile.
**Fix:** Analyze bundle with `@next/bundle-analyzer`. Lazy load heavy components. Use tree-shakeable imports.

### Mistake 5: Fighting the Framework
**What happens:** Using Next.js but bypassing its routing, data fetching, and rendering patterns.
**Result:** Missing out on optimizations. Complex workarounds. Bugs when framework updates.
**Fix:** Learn the framework's patterns and use them. If a framework's opinions don't match your needs, choose a different framework rather than fighting it.

---

## 9 — Practical Exercises

### Exercise 1: Rendering Strategy Decision
For each of these pages, decide the rendering strategy and justify your choice:
1. A blog post page (content changes occasionally, SEO important)
2. A real-time stock trading dashboard (data changes every second, no SEO needed)
3. A product page on an e-commerce site (price changes, SEO critical)
4. An internal admin dashboard (no SEO, complex interactivity)
5. A documentation site (content changes on deploy, SEO very important)

### Exercise 2: State Architecture
Design the state architecture for a project management app (like Linear/Jira):
- Where does the project list state live?
- Where does the currently selected project live?
- Where does the theme preference live?
- Where do form edits (unsaved ticket changes) live?
- Where do real-time presence indicators ("Alice is viewing this ticket") live?

### Exercise 3: Performance Audit Plan
A web application has the following Lighthouse scores: Performance 45, Accessibility 62, SEO 78. The LCP is 6.2 seconds. Design your investigation and optimization plan. What would you check first? What are the likely causes?

### Exercise 4: Component Architecture
Design the component architecture for a data-heavy dashboard with:
- A sidebar navigation
- A header with user menu and notifications
- A main content area with: charts, data tables, and metric cards
- Real-time data updates every 30 seconds
- Filters that affect all components

Which components are Server Components? Which are Client Components? Where do you place `'use client'` boundaries? How does data flow between components?

---

## 10 — Real Production Examples

### Vercel (Next.js Creators) — Eating Their Own Dog Food
Vercel.com is built with Next.js and showcases their own patterns:
- **Partial Prerendering:** Static shell renders instantly, dynamic content streams in
- **Edge rendering:** Pages render at the edge location nearest to the user
- **Image optimization:** Automatic WebP/AVIF conversion, responsive sizing
- **Lesson:** The framework creators' own patterns are the best reference for how to build with it.

### Shopify — Hydrogen + Remix
Shopify rebuilt their storefront framework for modern commerce:
- **Streaming SSR:** Product pages stream to the browser as data resolves
- **Optimistic UI:** Cart updates appear instant, sync in background
- **Edge rendering:** Storefronts render at 300+ edge locations
- **Lesson:** E-commerce demands fast rendering (every 100ms of latency = ~1% revenue loss).

### Linear — The Fastest Web App
Linear (issue tracker) is renowned for its performance:
- **Offline-first architecture:** Syncs data to local storage, works without internet
- **Optimistic updates:** Every action feels instant (update local first, sync later)
- **Custom sync engine:** Their own solution for real-time data synchronization
- **60fps animations:** Carefully optimized rendering pipeline
- **Lesson:** Premium developer experience requires thinking about performance at every layer.

### Netflix — A/B Testing at Scale
Netflix runs thousands of UI experiments simultaneously:
- **Server-side A/B allocation:** User gets variant assignment before page renders
- **Component-level experiments:** Individual UI components can be different per variant
- **Metric tracking:** Every experiment has defined success metrics
- **Lesson:** At scale, feature flags and experimentation are core frontend infrastructure.

---

## 11 — Resources

### Books
| Title | Author | Type | Why Read It |
|-------|--------|------|-------------|
| *Refactoring UI* | Adam Wathan & Steve Schoger | Book | Design principles for developers. Learn to make AI-generated UIs look professional. |
| *Don't Make Me Think* | Steve Krug | Book | Usability fundamentals that apply to every frontend. |
| *High Performance Browser Networking* | Ilya Grigorik | Book (free online) | How browsers fetch and render content. |

### Documentation
| Title | Type | Link |
|-------|------|------|
| Next.js Documentation | Documentation | https://nextjs.org/docs |
| React Documentation | Documentation | https://react.dev |
| TanStack Query Documentation | Documentation | https://tanstack.com/query |
| Tailwind CSS Documentation | Documentation | https://tailwindcss.com/docs |
| shadcn/ui Documentation | Documentation | https://ui.shadcn.com |
| Web Vitals | Documentation | https://web.dev/vitals |
| Radix UI Documentation | Documentation | https://www.radix-ui.com |

### Engineering Blogs
| Title | Company | Type | Link |
|-------|---------|------|------|
| How We Built the Vercel Dashboard | Vercel | Blog | https://vercel.com/blog |
| Airbnb Design System | Airbnb | Blog | https://airbnb.design |
| Shopify Hydrogen Architecture | Shopify | Blog | https://shopify.engineering |
| Linear's Performance Approach | Linear | Blog | https://linear.app/blog |

### YouTube
| Title | Creator | Type | Link |
|-------|---------|------|------|
| Next.js App Router Deep Dive | Vercel | Video | https://www.youtube.com/@VercelHQ |
| React Server Components Explained | Theo Browne | Video | https://www.youtube.com/@t3dotgg |
| Web Performance Fundamentals | Google Chrome | Video | https://www.youtube.com/@GoogleChromeDevelopers |

### Online Resources
| Title | Type | Link |
|-------|------|------|
| patterns.dev | Learning Resource | https://www.patterns.dev |
| web.dev | Learning Resource | https://web.dev |
| Can I Use | Reference | https://caniuse.com |
| Bundle Phobia | Tool | https://bundlephobia.com |

---

## Summary

Frontend architecture in 2026 is about making smart decisions that AI then implements:

1. **Choose the right rendering pattern** for each page (SSG, SSR, ISR, CSR, Streaming)
2. **Put state in the right place** — server state in TanStack Query, client state in Zustand, URL state in the URL
3. **Default to Server Components** — add `'use client'` only when needed
4. **Performance is a feature** — optimize images, minimize JS, measure Core Web Vitals
5. **Accessibility is non-negotiable** — semantic HTML, keyboard navigation, screen reader support
6. **Use established component systems** — shadcn/ui + Tailwind is the 2026 default

> **Next:** [08 — Backend Architecture](08-backend-architecture.md) — Server frameworks, architecture patterns, background jobs, and the services your API depends on.
