# 04 — Git & Collaboration

> Git is the version control system that every software company on Earth uses. Understanding it beyond `add/commit/push` is what makes you a professional developer. Teams of 5 to 5,000 engineers coordinate their work through Git workflows, and your ability to navigate these workflows directly determines your effectiveness.

---

## 1. Concept Explanation

### What Git Actually Is

Git is a **distributed version control system**. Every developer has a complete copy of the repository history. This means:
- You can work offline
- No single point of failure (if GitHub goes down, your code is still on your machine)
- Branching and merging are fast (they're just pointer operations)

**The Git mental model:**

```
Working Directory → Staging Area → Local Repository → Remote Repository
    (your files)     (git add)      (git commit)       (git push)
```

Think of it as a save system with four layers:
1. **Working Directory**: Your actual files
2. **Staging Area (Index)**: Files you've chosen to include in the next commit
3. **Local Repository**: Your committed history (on your machine)
4. **Remote Repository**: The shared history (on GitHub/GitLab/Bitbucket)

### Branching Strategies

In a real company, you never commit directly to `main`. Instead, you work on **branches** and merge them through a review process.

#### Git Flow (Traditional)
```
main ─────────●─────────────────●──────── (production releases)
               \               /
release ────────●─────────●───● ────── (release preparation)
                 \       /
develop ──●───●───●───●───●─────── (integration branch)
            \   /       \
feature ─────●─●         ●───● ─── (individual features)
```

- `main`: Always production-ready
- `develop`: Integration branch for features
- `feature/*`: One branch per feature
- `release/*`: Preparation for production release
- `hotfix/*`: Emergency production fixes

**Pros**: Clear structure, good for scheduled releases
**Cons**: Complex, slow. Overkill for most modern teams.

#### GitHub Flow (Modern/Simple)
```
main ─────●───────●───────●─────── (always deployable)
            \     ↑     /
feature ─────●───●    /
                  PR  / 
feature ──────────●──●
                  PR
```

- `main`: Always deployable
- Feature branches: Short-lived (hours to days, not weeks)
- Pull Request: Review, CI passes, merge to main
- Deploy on merge

**Pros**: Simple, fast, CI/CD friendly
**Cons**: Requires good CI/CD and feature flags for incomplete features

#### Trunk-Based Development (What Big Tech Uses)
```
main ────●──●──●──●──●──●──●──●──── (everyone commits here)
          ↑  ↑  ↑  ↑  ↑  ↑  ↑  ↑
         dev dev dev dev dev dev     (very short branches or direct commits)
```

- Everyone works on `main` (the "trunk")
- Branches live for hours, not days
- Feature flags hide incomplete work
- Requires: excellent CI, automated testing, feature flags

**Google, Meta, Netflix** all use trunk-based development. It's the most efficient strategy when you have strong CI/CD.

### Conventional Commits

Conventional Commits standardize commit messages so tools can auto-generate changelogs and version numbers.

**Format:**
```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

**Types:**
| Type | When to Use | Example |
|------|-------------|---------|
| `feat` | New feature | `feat(auth): add Google OAuth login` |
| `fix` | Bug fix | `fix(checkout): resolve race condition in payment` |
| `chore` | Maintenance | `chore(deps): update prisma to v6.2` |
| `docs` | Documentation | `docs(api): add rate limiting section to README` |
| `style` | Formatting only | `style: fix indentation in user service` |
| `refactor` | Code restructure | `refactor(db): extract connection pooling logic` |
| `perf` | Performance improvement | `perf(search): add index on users.email` |
| `test` | Adding tests | `test(auth): add integration tests for JWT refresh` |
| `ci` | CI/CD changes | `ci: add Playwright E2E tests to pipeline` |

**Breaking changes:**
```
feat(api)!: change user endpoint response format

BREAKING CHANGE: The /api/users endpoint now returns 
paginated results by default. Previously returned all users.
```

**Why this matters**: Tools like `semantic-release` read these commits and automatically:
- Bump version numbers (feat = minor, fix = patch, breaking = major)
- Generate CHANGELOG.md
- Create GitHub releases

### Pull Request (PR) Best Practices

A Pull Request is where code review happens. At every professional company, code goes through PR review before merging.

**Writing a good PR:**

```markdown
## What
Add rate limiting to the /api/login endpoint

## Why
We're seeing brute force attempts averaging 10,000 requests/minute 
from some IPs. This protects user accounts.

## How
- Added express-rate-limit middleware
- 5 attempts per IP per 15-minute window
- Returns 429 with Retry-After header
- Logs rate-limited attempts for monitoring

## Testing
- Unit tests for rate limiter config
- Integration test for 429 response
- Load tested with k6 (verified 429 after 5 attempts)

## Screenshots
[screenshot of 429 response in Postman]

## Ticket
LINEAR-1234
```

**PR etiquette:**
- **Keep PRs small** — under 400 lines changed. Large PRs don't get reviewed properly.
- **One concern per PR** — don't mix a bug fix with a refactor.
- **Respond to feedback within 24 hours** — blocking a review blocks the team.
- **Address all comments** before requesting re-review.
- **Use draft PRs** for work-in-progress that you want early feedback on.

### Code Review: What to Look For

When reviewing someone else's code:

| Category | Look For |
|----------|----------|
| **Correctness** | Does it do what the ticket asks? Edge cases handled? |
| **Security** | SQL injection? XSS? Auth bypass? Exposed secrets? |
| **Performance** | N+1 queries? Missing indexes? Unbounded loops? |
| **Readability** | Can you understand it without explanation? Clear names? |
| **Architecture** | Does it follow the codebase patterns? Is it in the right place? |
| **Testing** | Are tests adequate? Do they test behavior, not implementation? |
| **Error Handling** | What happens when things fail? Graceful degradation? |

### Merge vs Rebase vs Squash

When your feature branch is ready to merge to `main`, you have three options:

**Merge Commit:**
```
main: A → B → C → M (merge commit)
                ↗
feature: D → E → F
```
- Preserves full branch history
- Creates a merge commit
- Good for: seeing exactly what was in each branch

**Rebase:**
```
main: A → B → C → D' → E' → F' (linear history)
```
- Replays your commits on top of main
- Creates a linear history (no merge commits)
- Good for: clean, linear history
- **Never rebase public/shared branches** — it rewrites history

**Squash:**
```
main: A → B → C → S (single squash commit)
```
- Combines all feature commits into one
- Good for: keeping main history clean when PRs have "fix typo" commits
- Most popular at companies

**Most startups and scale-ups use squash merge**. It keeps `main` clean — each commit represents one complete feature or fix.

### Monorepos

A monorepo contains multiple packages, applications, or services in a single repository.

```
monorepo/
├── apps/
│   ├── web/              # Next.js frontend
│   ├── api/              # Express backend
│   └── admin/            # Admin dashboard
├── packages/
│   ├── ui/               # Shared component library
│   ├── database/         # Prisma schema + client
│   ├── config/           # Shared ESLint, TSConfig
│   └── utils/            # Shared utilities
├── turbo.json            # Turborepo configuration
├── package.json          # Root package.json
└── pnpm-workspace.yaml   # Workspace definition
```

**Monorepo Tools:**
| Tool | Creator | Strengths |
|------|---------|-----------|
| Turborepo | Vercel | Simple, fast caching, good for JS/TS |
| Nx | Nrwl | Full-featured, supports many languages |
| Bazel | Google | Enterprise-scale, any language |
| Lerna | Nrwl (now) | Package publishing, older but stable |

**Why monorepos?**
- Shared code without publishing packages to npm
- Atomic commits across multiple apps ("change API + frontend in one PR")
- Consistent tooling and configuration
- Easier refactoring across packages

**Why NOT monorepos?**
- CI gets slow (must be smart about which tests to run)
- Git operations slow down with huge repos
- Team boundaries are less clear
- Not every tool supports them well

**Google famously uses a single monorepo** for almost all their code. It contains billions of lines of code, but they built custom tooling (Piper, CitC) to make it work.

### Git Hooks

Git hooks are scripts that run automatically at specific points in the Git workflow.

```
Pre-commit:   → Run linter, formatter → Reject if fails
Pre-push:     → Run tests → Reject if fails  
Commit-msg:   → Validate conventional commit format → Reject if wrong
```

**Tools:**
- **Husky**: Manages Git hooks in a project. Configured in `package.json`.
- **lint-staged**: Runs linters only on staged files (fast).

```json
// package.json
{
  "lint-staged": {
    "*.{ts,tsx}": ["eslint --fix", "prettier --write"],
    "*.css": ["prettier --write"]
  }
}
```

### .gitignore: What Never Goes Into Git

```gitignore
# Dependencies
node_modules/
vendor/
venv/

# Environment files with secrets
.env.local
.env*.local

# Build outputs
.next/
dist/
build/
out/

# IDE files
.vscode/settings.json
.idea/
*.swp

# OS files
.DS_Store
Thumbs.db

# Debug logs
npm-debug.log*
yarn-error.log*

# Test coverage
coverage/

# Sensitive files
*.pem
*.key
```

---

## 2. Why This Matters in Real Companies

### The Cost of Bad Git Hygiene
- **Long-lived feature branches** (weeks or months) cause "merge hell" — massive conflicts that take days to resolve and introduce bugs
- **No code review** means bugs and security vulnerabilities ship to production unchecked
- **No CI hooks** means broken code gets merged regularly
- **Poor commit messages** make debugging impossible ("fix stuff", "wip", "asdf")

### How Top Companies Use Git

**Google**: Single monorepo, trunk-based development. Every commit is reviewed. Custom review tool (Critique). Over 100,000 commits per day.

**Meta**: Single monorepo (largest Mercurial/Git repo in the world). Custom tooling to handle the scale. Trunk-based. Automated testing on every diff.

**Stripe**: Monorepo. Every PR requires at least two reviewers. Automated security scanning on all commits. Squash merge policy.

**Netflix**: Multiple repos (microservices). GitHub Flow. Heavy automation. Custom CI/CD (Spinnaker) for safe deployments.

---

## 3. Architecture Mental Model

```
Developer Workflow (daily):
    │
    ├── 1. Pull latest main: git pull origin main
    ├── 2. Create branch: git checkout -b feat/user-search
    ├── 3. Work + commit (small, focused commits)
    ├── 4. Push branch: git push origin feat/user-search
    ├── 5. Open Pull Request
    │       │
    │       ├── CI Pipeline runs automatically:
    │       │   ├── Lint (ESLint, Prettier)
    │       │   ├── Type check (TypeScript)
    │       │   ├── Unit tests
    │       │   ├── Integration tests
    │       │   ├── Build check
    │       │   └── Security scan (Dependabot, Snyk)
    │       │
    │       ├── Code Review (team member):
    │       │   ├── Logic correctness
    │       │   ├── Architecture alignment
    │       │   ├── Security review
    │       │   └── Performance check
    │       │
    │       └── Approval → Squash Merge to main
    │
    └── 6. Automated deployment triggered
            ├── Deploy to staging
            ├── Run E2E tests on staging
            └── Deploy to production (if E2E passes)
```

**Key insight**: The Git workflow IS the development process. Every company's development speed, code quality, and deployment confidence depends on how well this workflow is designed.

---

## 4. How AI Is Used Here

### AI-Powered Code Review
```
# GitHub Copilot Code Review
# AI reviews PRs and suggests:
- Logic errors ("This loop doesn't handle empty arrays")
- Security issues ("This SQL query is vulnerable to injection")
- Performance ("This could cause N+1 queries — consider using include()")
- Style ("This should use the project's error handling pattern")
```

### Generating Git Commands
```
Prompt: "I accidentally committed to main instead of a feature branch. 
I have 3 commits I need to move. How do I fix this without losing work?"

AI: 
  git branch feat/my-feature          # Create branch at current position
  git checkout main                     
  git reset --hard HEAD~3              # Move main back 3 commits
  git checkout feat/my-feature         # Your commits are here
```

### Commit Message Generation
```
Prompt: "Generate a conventional commit message for these changes:
- Added a new UserService class
- Moved database queries from controller to service
- Added error handling for user not found
- Added unit tests for the service"

AI: "refactor(users): extract user logic into service layer

- Move database queries from UserController to UserService
- Add proper error handling for user not found (throws 404)
- Add unit tests for UserService (12 tests, 100% coverage)

Ticket: LINEAR-456"
```

### PR Description Generation
Most AI coding tools (Copilot, Cursor) can generate PR descriptions from your diff. The AI reads the changed files and writes a structured PR description with what changed, why, and how.

### Resolving Merge Conflicts
```
Prompt: "I have a merge conflict in this file. Here's the conflict markers:
<<<<<<< HEAD
const MAX_RETRIES = 3;
=======
const MAX_RETRIES = 5;
const RETRY_DELAY = 1000;
>>>>>>> feature/retry-logic

The feature branch added retry delay. Main bumped retries. 
What should the resolved version be?"

AI: "Keep both changes:
const MAX_RETRIES = 5;
const RETRY_DELAY = 1000;
(The feature branch intended 5 retries with a delay)"
```

---

## 5. Common Engineering Mistakes

### Mistake 1: Long-Lived Feature Branches
A branch that lives for 3 weeks will have massive merge conflicts, because `main` has moved on. Keep branches short (1-3 days max). If the feature takes longer, use feature flags to merge incomplete work behind a toggle.

### Mistake 2: Force Pushing to Shared Branches
`git push --force` on a shared branch rewrites history that other people are working on. It causes their local repos to diverge and creates confusion. **Only force push your own personal branches, never shared or main.**

### Mistake 3: Not Using .gitignore from the Start
If `node_modules` or `.env.local` gets committed even once, the files are in history forever (unless you rewrite history). Set up `.gitignore` as the very first file in any project.

### Mistake 4: Giant Commits
A commit with 2,000 lines changed across 40 files is impossible to review and impossible to revert partially. **One logical change per commit.** If you're working and realize you need a refactor, commit the refactor separately.

### Mistake 5: Skipping Code Review for "Simple" Changes
"It's just a config change." Famous last words. Config changes cause some of the worst production outages. Every change gets reviewed. No exceptions.

### Mistake 6: Not Understanding Git Internals
When something goes wrong (detached HEAD, lost commits, messed-up rebase), developers panic because they don't understand that Git almost never loses data. `git reflog` shows every state change. You can almost always recover.

---

## 6. Practical Exercises

### Exercise 1: Branching Strategy Decision
Your team has 8 engineers, deploys 5 times per day, and uses Next.js on Vercel. Which branching strategy would you recommend? Write a one-page proposal including:
- The strategy and why
- Branch naming conventions
- PR size limits
- Merge policy (merge/rebase/squash)
- Required CI checks before merge

### Exercise 2: Code Review Practice
Find an open-source PR on GitHub (search for recently merged PRs in popular repos like Next.js, Prisma, or shadcn/ui). Review it as if you were on the team:
- What would you approve?
- What would you question?
- Are there security, performance, or architecture concerns?

### Exercise 3: Git Recovery Scenarios
Without actually running the commands (just write them), solve these scenarios:
1. You committed a secret key. The commit has been pushed. What do you do?
2. You were on `main` and meant to create a branch. You have 4 unpushed commits.
3. You rebased and lost commits. How do you find them?
4. You need to cherry-pick a bug fix from a feature branch to main.
5. You need to see who last changed line 47 of `user-service.ts` and why.

### Exercise 4: Design a Monorepo
You're building a platform with: web app, mobile app (React Native), shared component library, API server, and a Prisma database package. Design the monorepo structure:
- Directory layout
- What's shared between packages?
- How do you run just the web app locally?
- How does CI know which packages to test on a given PR?

---

## 7. Real Production Examples

### Linux Kernel Development
The Linux kernel — one of the most critical pieces of software on Earth — is managed with Git (Linus Torvalds created Git specifically for the kernel). The kernel has:
- 30+ million lines of code
- Thousands of contributors
- A strict review process: patches reviewed on mailing lists, accepted by subsystem maintainers, integrated by Linus
- Release every 2-3 months

**Lesson**: Even the world's largest software project uses fundamentally the same Git workflow (branch, review, merge). Your project doesn't need anything more complex.

### GitLab's Merge Request Process
GitLab itself is built using GitLab (dogfooding). Their process:
- Every MR (their term for PR) must be reviewed by at least one person
- CI runs ~90 minutes of tests per MR
- Certain directories require domain experts (CODEOWNERS file)
- Auto-merge: approves + CI green = auto-merge (no manual clicking)

### Chromium's Code Review Infrastructure
Chrome uses a custom review tool (Gerrit). Every change, no matter how small, requires:
- At least one reviewer who owns the modified file (OWNERS file)
- All tests passing
- Approved by a "committer" (not everyone can merge)
- No unapproved changes to security-sensitive code

**Lesson**: The more critical the software, the more rigorous the review process. But ALL software benefits from review.

---

## 8. Resources

### Books
| Title | Author | Type | Link |
|-------|--------|------|------|
| Pro Git | Scott Chacon & Ben Straub | Free Book | https://git-scm.com/book |
| Git for Teams | Emma Jane Hogbin Westby | Book | https://www.oreilly.com/library/view/git-for-teams/9781491911204/ |

### Articles & Blogs
| Title | Author/Company | Type | Link |
|-------|---------------|------|------|
| Conventional Commits | Community | Specification | https://www.conventionalcommits.org |
| Trunk-Based Development | Paul Hammant | Website | https://trunkbaseddevelopment.com |
| A successful Git branching model | Vincent Driessen | Blog (Git Flow) | https://nvie.com/posts/a-successful-git-branching-model/ |
| How Google stores billions of lines of code | Rachel Potvin | Article | https://cacm.acm.org/magazines/2016/7/204032-why-google-stores-billions-of-lines-of-code-in-a-single-repository |
| Monorepo Explained | Nrwl | Guide | https://monorepo.tools |

### YouTube
| Title | Channel | Type | Link |
|-------|---------|------|------|
| Git for Professionals | Fireship | Video | https://youtube.com/@fireship |
| Git Internals | The Coding Train | Video Series | https://youtube.com/@TheCodingTrain |
| Monorepos with Turborepo | Vercel | Video | https://youtube.com/@vercel |
| Advanced Git | Tobias Günther (Tower) | Video Series | https://youtube.com/@GitTower |

### Documentation & Tools
| Title | Author/Company | Type | Link |
|-------|---------------|------|------|
| Atlassian Git Tutorials | Atlassian | Guide | https://www.atlassian.com/git/tutorials |
| GitHub Pull Request Docs | GitHub | Documentation | https://docs.github.com/en/pull-requests |
| Turborepo Documentation | Vercel | Documentation | https://turbo.build/repo/docs |
| Husky | typicode | Tool | https://typicode.github.io/husky |
| lint-staged | okonet | Tool | https://github.com/lint-staged/lint-staged |

---

*Next: [05 — System Design](05-system-design.md) — The single most important skill for an AI-era developer. You design systems; AI writes the code.*
