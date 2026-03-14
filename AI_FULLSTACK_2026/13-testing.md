# 13 — Testing

> **Prerequisite:** Chapters 07-08 (Frontend & Backend Architecture)
> **What you'll learn:** Testing strategies, the testing pyramid, test types, what to test and what not to, and how AI changes the testing workflow in 2026.

---

## 1 — Concept Explanation

In 2026, AI writes most of your tests. But you must know **what to test, how to structure tests, and how to evaluate test quality**. A passing test suite means nothing if it's testing the wrong things.

### 1.1 The Testing Pyramid

```
          /\
         /  \       End-to-End Tests (E2E)
        /    \      - Slow, expensive, test full user flows
       /──────\     - "Does the checkout flow work?"
      /        \    
     / Integra- \   Integration Tests
    /   tion     \  - Medium speed, test components working together
   /──────────────\ - "Does the API correctly create an order in the DB?"
  /                \
 /    Unit Tests    \  Unit Tests
/                    \ - Fast, cheap, test individual functions
/────────────────────\ - "Does calculateTax() return the right amount?"
```

**Unit Tests (70% of your tests):** Test individual functions and modules in isolation.
- Fast (milliseconds per test)
- No external dependencies (database, API, file system)
- Mock/stub external dependencies
- Run on every save, every commit

**Integration Tests (20% of your tests):** Test components working together.
- Test API endpoints with a real database (test database)
- Test service layer with real dependencies
- Slower (seconds per test)
- Run in CI/CD pipeline

**End-to-End Tests (10% of your tests):** Test complete user workflows through the actual UI.
- Simulate a real user: open browser, click buttons, fill forms
- Slowest (minutes per test)
- Most fragile (sensitive to UI changes)
- Test critical paths: sign up, checkout, core features

### 1.2 What to Test (and What Not To)

**Test:**
- Business logic (calculations, validations, transformations)
- API endpoints (correct responses, error handling, authorization)
- Data transformations (input → expected output)
- Edge cases (empty inputs, maximum values, invalid data)
- Error scenarios (what happens when dependencies fail?)
- Security boundaries (unauthorized access attempts)
- Critical user flows (end-to-end)

**Don't test:**
- Framework code (React renders components — React's tests cover that)
- Third-party library internals (Prisma queries the database — Prisma's tests cover that)
- Implementation details (don't test that a function calls another function — test the output)
- CSS/styling (unless it affects functionality)
- Every permutation (test representative cases, not every possible input)

### 1.3 Test Types in Detail

**Unit Test Example:**

```typescript
// calculateOrderTotal.ts
function calculateOrderTotal(items, taxRate, discountCode) {
  const subtotal = items.reduce((sum, item) => sum + item.price * item.quantity, 0);
  const discount = getDiscount(subtotal, discountCode);
  const tax = (subtotal - discount) * taxRate;
  return subtotal - discount + tax;
}

// calculateOrderTotal.test.ts
describe('calculateOrderTotal', () => {
  it('calculates total with no discount', () => {
    const items = [{ price: 10, quantity: 2 }, { price: 5, quantity: 1 }];
    expect(calculateOrderTotal(items, 0.1, null)).toBe(27.50);
    // subtotal: 25, discount: 0, tax: 2.50, total: 27.50
  });

  it('applies percentage discount', () => {
    const items = [{ price: 100, quantity: 1 }];
    expect(calculateOrderTotal(items, 0.1, 'SAVE10')).toBe(99);
    // subtotal: 100, discount: 10, tax: 9, total: 99
  });

  it('handles empty cart', () => {
    expect(calculateOrderTotal([], 0.1, null)).toBe(0);
  });

  it('throws on negative prices', () => {
    const items = [{ price: -10, quantity: 1 }];
    expect(() => calculateOrderTotal(items, 0.1, null)).toThrow('Invalid price');
  });
});
```

**Integration Test Example:**

```typescript
// orders.integration.test.ts
describe('POST /api/orders', () => {
  beforeEach(async () => {
    await db.reset(); // Clean database between tests
    await db.seed();  // Insert test data
  });

  it('creates an order and returns 201', async () => {
    const response = await request(app)
      .post('/api/orders')
      .set('Authorization', `Bearer ${testUserToken}`)
      .send({ items: [{ productId: 'prod_1', quantity: 2 }] });

    expect(response.status).toBe(201);
    expect(response.body.order.items).toHaveLength(1);
    expect(response.body.order.total).toBe(59.98); // 29.99 × 2

    // Verify database state
    const order = await db.orders.findFirst({ where: { id: response.body.order.id } });
    expect(order).not.toBeNull();
    expect(order.status).toBe('pending');
  });

  it('returns 401 without authentication', async () => {
    const response = await request(app)
      .post('/api/orders')
      .send({ items: [{ productId: 'prod_1', quantity: 2 }] });

    expect(response.status).toBe(401);
  });

  it('returns 400 for empty cart', async () => {
    const response = await request(app)
      .post('/api/orders')
      .set('Authorization', `Bearer ${testUserToken}`)
      .send({ items: [] });

    expect(response.status).toBe(400);
    expect(response.body.error).toContain('at least one item');
  });
});
```

**E2E Test Example (Playwright):**

```typescript
// checkout.e2e.test.ts
test('complete checkout flow', async ({ page }) => {
  // Login
  await page.goto('/login');
  await page.fill('[name="email"]', 'test@example.com');
  await page.fill('[name="password"]', 'testpassword');
  await page.click('button[type="submit"]');
  await page.waitForURL('/dashboard');

  // Add item to cart
  await page.goto('/products');
  await page.click('[data-testid="product-widget"] button');
  await page.click('[data-testid="cart-icon"]');

  // Checkout
  await page.click('[data-testid="checkout-button"]');
  await page.fill('[name="card-number"]', '4242424242424242');
  await page.fill('[name="expiry"]', '12/28');
  await page.fill('[name="cvc"]', '123');
  await page.click('[data-testid="pay-button"]');

  // Verify success
  await expect(page.locator('[data-testid="order-confirmation"]')).toBeVisible();
  await expect(page.locator('[data-testid="order-total"]')).toContainText('$29.99');
});
```

### 1.4 Testing Tools (2026)

| Category | Tool | Best For |
|----------|------|----------|
| **Unit/Integration** | Vitest | TypeScript/JavaScript projects. Fast. Vite-native. |
| **Unit/Integration** | Jest | Legacy standard. Still widely used. |
| **E2E** | Playwright | Cross-browser E2E testing. Microsoft-backed. |
| **E2E** | Cypress | Developer-friendly E2E. Single browser at a time. |
| **API Testing** | Supertest | HTTP assertions in integration tests |
| **Component** | Testing Library | React/Vue component testing without implementation details |
| **Mocking** | MSW (Mock Service Worker) | Mock API responses at the network level |
| **Visual** | Chromatic | Visual regression testing for Storybook components |
| **Load** | k6 | Performance and load testing |
| **Mutation** | Stryker | Tests the quality of your tests |

### 1.5 Mocking & Test Doubles

**When to mock:**
- External APIs (Stripe, SendGrid) — don't call real APIs in tests
- Time-dependent code (mock `Date.now()`)
- Random values (mock `crypto.randomUUID()`)
- Expensive operations that aren't what you're testing

**When NOT to mock:**
- Your own database (use a test database instead)
- Your service layer (test real behavior, not mocked behavior)
- Core business logic (never mock what you're testing)

**MSW (Mock Service Worker) pattern:**
```
Instead of mocking fetch() or axios directly (brittle),
MSW intercepts at the network level.

Your code makes a real fetch() call.
MSW intercepts it and returns mock data.
Your code doesn't know it's in a test.
→ Tests are realistic and not coupled to implementation.
```

---

## 2 — Why This Matters in Real Companies

### The Cost of Not Testing
- **Knight Capital (2012):** Software bug caused $440 million in losses in 45 minutes. The bug would have been caught by integration tests.
- **Therac-25:** Software bug in a radiation therapy machine caused patient deaths. Lack of testing and safety standards.
- **2020 Iowa Caucus App:** Untested app crashed on caucus night, delaying results for days.

### How Teams Actually Test

**Startup (move fast, test critical paths):**
- Unit tests for business logic
- Integration tests for API endpoints
- 1-2 E2E tests for the most critical flow (signup, checkout)
- AI generates test skeletons, developer adds assertions

**Growth company:**
- Comprehensive unit and integration tests
- E2E tests for all user-facing flows
- CI/CD blocks deployment on any test failure
- Code coverage tracking (>80% target)
- Visual regression tests for UI components

**Enterprise:**
- All of the above
- Performance tests (load testing, stress testing)
- Security tests (SAST, DAST)
- Contract testing between services
- Chaos testing (deliberately break things)

---

## 3 — Architecture Mental Model

### Test Architecture for a Full-Stack App

```
┌─────────────────────────────────────────────────────────┐
│  E2E Tests (Playwright)                                  │
│  Test complete user flows through the real UI            │
│  Run against: staging environment or local docker-compose│
└─────────────────────────┬───────────────────────────────┘
                          │ uses
┌─────────────────────────▼───────────────────────────────┐
│  Frontend Component Tests (Testing Library + Vitest)     │
│  Test individual React components with mocked props/state│
│  MSW mocks API responses                                │
└─────────────────────────┬───────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────┐
│  API Integration Tests (Vitest + Supertest)              │
│  Test endpoints against a real test database             │
│  Test auth, validation, business logic, error handling   │
└─────────────────────────┬───────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────┐
│  Service/Unit Tests (Vitest)                             │
│  Test business logic functions with mocked dependencies  │
│  Pure functions: input → output                          │
└─────────────────────────────────────────────────────────┘
```

### The Test Database Pattern

```
CI/CD or Local Development:
  1. Spin up a PostgreSQL container (Docker)
  2. Run Prisma migrations (create schema)
  3. Before each test suite: seed test data
  4. After each test: reset database (truncate tables)
  5. After all tests: destroy container

Benefits:
  - Tests run against a REAL database (not mocked)
  - Tests are isolated (each starts clean)
  - Same schema as production (catches migration bugs)
  - Runs in CI/CD (GitHub Actions has service containers)
```

---

## 4 — How AI Will Be Used Here

### AI-Assisted Testing in 2026

This is one of the areas where AI is **most transformative**:

**Test generation:**
"Generate unit tests for this calculateOrderTotal function. Cover: normal case, empty cart, negative prices, maximum quantity, discount codes, and tax calculation."

**Integration test generation:**
"Generate integration tests for this POST /api/orders endpoint. Test: successful creation, authentication required, validation errors, insufficient inventory, and duplicate order prevention."

**E2E test generation:**
"Generate a Playwright E2E test for the signup flow: navigate to /signup, fill in name, email, password, submit, verify redirect to dashboard, verify welcome email triggered."

**Test review:**
"Review these tests. Are they testing behavior or implementation details? Are edge cases covered? Are there missing test scenarios?"

### What You Must Decide

AI writes the tests. You decide:
1. **What to test** — Which functions, endpoints, and flows need tests
2. **Test quality** — Are the assertions meaningful? Testing behavior, not implementation?
3. **Test architecture** — Where tests live, how they're organized, what infrastructure they need
4. **Coverage priorities** — Focus on business-critical paths, not 100% coverage
5. **Test maintenance** — When to update vs rewrite tests after code changes

### The AI Testing Workflow

```
1. You implement a feature (or AI implements it)
2. Ask AI: "Generate tests for this feature"
3. AI generates test file with multiple test cases
4. You review:
   - Are the right scenarios covered?
   - Are assertions meaningful?
   - Are edge cases included?
   - Is the test testing behavior (good) or implementation details (bad)?
5. You add/modify tests as needed
6. Tests run in CI/CD on every push
```

---

## 5 — Common Engineering Mistakes

### Mistake 1: Testing Implementation Details
**What happens:** Test verifies that function A calls function B with specific arguments.
**Result:** Refactoring breaks tests even though behavior is unchanged. Tests become a maintenance burden.
**Fix:** Test inputs and outputs. "Given this input, does the function return the correct output?" Don't test HOW it gets there.

### Mistake 2: Flaky Tests
**What happens:** Tests pass sometimes, fail sometimes. Race conditions, timing dependencies, shared state.
**Result:** Team loses trust in tests. Starts ignoring failures. Real bugs slip through.
**Fix:** Tests must be deterministic. No shared state between tests. Mock time and random values. Use proper async/await (no arbitrary `sleep()`).

### Mistake 3: No Integration Tests (Only Unit Tests)
**What happens:** All functions pass unit tests. But the API endpoint returns 500 because the functions don't work together correctly.
**Result:** Bug in the glue between components. Missed data transformations.
**Fix:** Integration tests that exercise real combinations: API → Service → Database.

### Mistake 4: Testing Everything with E2E
**What happens:** 500 E2E tests. Each takes 30 seconds. Total: 4+ hours.
**Result:** CI/CD pipeline takes hours. Developers don't run tests locally. Tests are fragile.
**Fix:** Follow the pyramid. Business logic tested by fast unit tests. Interactions tested by integration tests. Only critical user flows tested end-to-end.

### Mistake 5: Chasing 100% Coverage
**What happens:** Team mandates 100% code coverage. Tests are written to hit coverage, not to verify behavior.
**Result:** Tests like `expect(true).toBe(true)` that technically cover a line but verify nothing.
**Fix:** Coverage is a tool, not a goal. 80% meaningful coverage > 100% superficial coverage. Focus on critical paths and complex logic.

---

## 6 — Practical Exercises

### Exercise 1: Test Strategy Design
You're building a SaaS invoicing application. Design the test strategy:
- What functions/modules get unit tests?
- What API endpoints get integration tests?
- What user flows get E2E tests?
- What do you mock and what do you test for real?
- How do you handle the payment provider in tests?

### Exercise 2: Spot the Bad Tests
What's wrong with each test?

```typescript
// Test 1
test('creates user', async () => {
  await createUser({ name: 'Alice', email: 'alice@test.com' });
  // No assertion!
});

// Test 2
test('calculates tax', () => {
  const spy = jest.spyOn(taxService, 'lookupRate');
  calculateTax(100);
  expect(spy).toHaveBeenCalledWith('US');
  // Tests implementation, not the actual tax amount
});

// Test 3
test('user flow', async () => {
  await createUser({ name: 'Alice', email: 'alice@test.com' });
  const users = await getUsers();
  expect(users).toHaveLength(1);
  await createOrder({ userId: users[0].id, items: [...] });
  const orders = await getOrders(users[0].id);
  expect(orders).toHaveLength(1);
  // Multiple concerns in one test. If it fails, which part broke?
});
```

### Exercise 3: Design a CI Test Pipeline
Design the testing section of a CI/CD pipeline for a Next.js + Fastify + PostgreSQL application:
- What tests run and in what order?
- How do you set up the test database?
- How do you parallelize for speed?
- What happens if E2E tests pass but integration tests fail?
- What's the maximum acceptable pipeline duration?

---

## 7 — Real Production Examples

### Stripe: Testing Financial Systems
- **Contract tests** between every pair of services
- **Property-based testing** for payment calculations (generate random inputs, verify invariants always hold)
- **Chaos experimentation** — deliberately inject failures to verify error handling
- **Test every edge case for money** — rounding, currency conversion, partial refunds
- **Lesson:** Financial software requires the most rigorous testing because bugs cost real money — literally.

### Google: Testing at Scale
- **70/20/10 rule** — 70% unit, 20% integration, 10% E2E
- **Hermetic tests** — every test runs in its own isolated environment
- **Test infrastructure** — Google runs millions of tests per day across their codebase
- **Presubmit tests** — tests run before code can be merged, blocking bad code
- **Lesson:** Testing at scale requires purpose-built infrastructure, not just "run vitest."

### Netflix: Chaos Engineering as Testing
- **Chaos Monkey** randomly kills production instances → verifies auto-recovery works
- **Latency Monkey** injects artificial delays → verifies timeout handling
- **Conformity Monkey** finds instances that don't adhere to best practices
- **Lesson:** Traditional tests verify what you expect. Chaos testing reveals what you don't expect.

---

## 8 — Resources

### Books
| Title | Author | Type | Why Read It |
|-------|--------|------|-------------|
| *Unit Testing Principles, Practices, and Patterns* | Vladimir Khorikov | Book | The best book on writing valuable tests |
| *Testing JavaScript Applications* | Lucas da Costa | Book | Practical testing for modern JS/TS |
| *Release It! (2nd ed)* | Michael Nygard | Book | Testing for production resilience |

### Documentation
| Title | Type | Link |
|-------|------|------|
| Vitest Documentation | Documentation | https://vitest.dev |
| Playwright Documentation | Documentation | https://playwright.dev |
| Testing Library Documentation | Documentation | https://testing-library.com |
| MSW Documentation | Documentation | https://mswjs.io |
| Stryker Mutation Testing | Documentation | https://stryker-mutator.io |

### Engineering Blogs
| Title | Company | Type | Link |
|-------|---------|------|------|
| Testing at Stripe | Stripe | Blog | https://stripe.com/blog/engineering |
| Kent C. Dodds Testing Blog | Individual | Blog | https://kentcdodds.com/blog |
| How Netflix Tests | Netflix | Blog | https://netflixtechblog.com |

### YouTube
| Title | Creator | Type | Link |
|-------|---------|------|------|
| Testing Library Workshop | Kent C. Dodds | Video | https://testingjavascript.com |
| Playwright Introduction | Playwright | Video | https://www.youtube.com/@playwright |
| Testing Best Practices | Theo Browne | Video | https://www.youtube.com/@t3dotgg |

---

## Summary

Testing in 2026 is a partnership between you and AI:

1. **Follow the testing pyramid** — Many unit tests, some integration tests, few E2E tests.
2. **Test behavior, not implementation** — What the function returns, not how it works internally.
3. **AI generates tests, you review quality** — Are the right things being tested? Are assertions meaningful?
4. **Integration tests are the highest value** — They catch the bugs that unit tests miss.
5. **Flaky tests are worse than no tests** — Fix or delete them immediately.
6. **Test critical paths thoroughly** — Payment, authentication, data integrity.

> **Next:** [14 — AI & LLM Architecture](14-ai-llm-architecture.md) — Understanding large language models, RAG systems, embeddings, and building AI-powered features.
