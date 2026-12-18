# Ground-Up Full-Stack Engineering (2026) - Mastery Blueprint

## Standard Solo Engineering Workflow & Guardrails (Mandatory Every Node)
Every node (`NODE-01` through `NODE-24`) is a solo project completed independently in VS Code and tracked on personal GitHub. Follow these operating rules on every node:
1. **Mastery-Paced, Not Calendar-Paced (Fast Test-Out Rule):** Never drag out familiar material to fit a 1-week quota. If you can already build a node's solo project from scratch, pass its Mastery Gate, and answer 2–3 diagnostic edge-case questions in 1–2 hours, mark it `Fast Test-Out`, merge the PR, and bank the extra time for heavier Modules 4–5 nodes.
2. **15-Minute Primary Docs Rule:** When stuck during a solo build, spend at least 15 minutes reading official documentation (MDN, TypeScript, React, Next.js, PostgreSQL, Prisma) and inspecting DevTools or terminal logs before asking DeepTutor for help.
3. **Ruthlessly Light Ceremony:** Keep `NOTES.md` to a maximum of 5 scrappy bullet points (trade-offs and edge cases only) and keep PR descriptions to 3 short lines (**Mastery Gate**, **What Broke**, **Verification**). Never let tracking overhead eat coding time.
4. **Branch-Per-Node Loop:**
   - Pull `main` and cut a dedicated branch (`git checkout -b node-XX-short-slug`).
   - Prime the mental model in DeepTutor and commit a 5-bullet `NOTES.md` (`docs(node-XX): ...`).
   - Build the solo project locally in VS Code with small Conventional Commits (`feat(node-XX): ...`, `refactor(node-XX): ...`). Modules 1–2 live in standalone folders under `modules/m1-foundations/` and `modules/m2-async-ts/`; Modules 3–5 evolve one persistent app in `modules/m3-m5-fullstack-app/`; `NODE-24` lives in its own standalone repository.
   - Complete one targeted bug-hunt or failure-injection drill and commit the fix (`fix(node-XX): ...`).
5. **Adversarial Senior Code Review & Merge:** Before merging, paste your key `git diff` into DeepTutor and explicitly prompt it to act as a strict senior engineer flagging edge cases, naming, unnecessary re-renders, and security flaws. Once fixed and verified against the Mastery Gate, push the branch, open and merge your GitHub PR into `main`, and check off `PROGRESS.md`.

## Module 1: Web Foundations, Git & Semantic UI
Unlocks daily VS Code + GitHub discipline, accessible responsive interfaces, and bug-free vanilla JavaScript in the browser without framework abstractions. Fast Test-Out friendly if you already clear the Mastery Gates cleanly.

### NODE-01: Git Workflows, Terminal & Semantic HTML5
- **Type & Effort:** `PROCEDURE` | 2–5h | Bloom: Apply | Prereqs: None
- **Solo Project:** **Accessible Developer Profile & Intake Form** (`modules/m1-foundations/node-01-html-git/`).
- **Core Focus:** Configure CLI/Git branching, merge conflict resolution, and landmark-driven HTML5 documents with accessible form semantics using MDN as primary reference.
- **Mastery Gate:** Build a multi-section semantic HTML5 page with an accessible intake form, intentionally create and resolve a merge conflict across two local branches, pass an automated accessibility audit with zero landmark or label errors, pass adversarial diff review, and merge `node-01-git-html` via PR.
- **Review Refresher:** Name three semantic HTML5 tags that replace generic `div` wrappers and state the exact Git command sequence to safely undo a local commit without rewriting shared remote history.

### NODE-02: Modern CSS Layout — Flexbox, Grid & Responsive Design
- **Type & Effort:** `PROCEDURE` | 3–6h | Bloom: Apply | Prereqs: NODE-01
- **Solo Project:** **Responsive Analytics Dashboard Shell** (`modules/m1-foundations/node-02-css-layout/`).
- **Core Focus:** Master the CSS box model, cascade specificity, Flexbox (1D alignment), CSS Grid (2D layout), CSS custom properties, and mobile-first responsive breakpoints with zero frameworks.
- **Mastery Gate:** Build a standalone multi-panel dashboard shell adapting cleanly across 375px, 768px, and 1440px viewports using CSS Grid for page structure and Flexbox for card internals, fix an injected `overflow`/`sticky` layout bug, pass adversarial diff review, and merge `node-02-css-layout` via PR.
- **Review Refresher:** Explain when CSS Grid outperforms Flexbox and diagnose why a `position: sticky` header stops sticking inside a parent with `overflow: hidden`.

### NODE-03: JavaScript Core — Execution Model, Closures & Array Pipelines
- **Type & Effort:** `CONCEPT` | 3–7h | Bloom: Analyze | Prereqs: NODE-01
- **Solo Project:** **Pure-JS Expense Analytics Engine** (`modules/m1-foundations/node-03-js-core/`).
- **Core Focus:** Build an accurate mental model of lexical scope, closures, reference vs. value semantics, `this` binding, ES modules, and immutable data transformations (`map`, `filter`, `reduce`).
- **Mastery Gate:** Build a modular ES module expense processor using a closure-based budget tracker factory and pure immutable transforms, include a `bug-lab.js` diagnosing and fixing five closure/mutation bugs without guessing, pass adversarial diff review, and merge `node-03-js-core` via PR.
- **Review Refresher:** Explain how a closure retains access to an outer variable after the outer function returns, and state why mutating an array in place causes subtle bugs in shared state.

### NODE-04: DOM Manipulation, Events & Browser DevTools Debugging
- **Type & Effort:** `PROCEDURE` | 3–6h | Bloom: Apply | Prereqs: NODE-02, NODE-03
- **Solo Project:** **Vanilla JS Task & Habit Tracker** (`modules/m1-foundations/node-04-dom-tracker/`).
- **Core Focus:** Wire dynamic UIs directly to the DOM using event delegation, form state handling, `localStorage` persistence, and DevTools breakpoints rather than `console.log` spam.
- **Mastery Gate:** Ship a solo vanilla JS task tracker supporting create, filter, inline edit, and delete through a single delegated event listener with `localStorage` persistence, diagnose an injected state-desync bug using DevTools breakpoints, pass adversarial diff review, and merge `node-04-dom-events` via PR.
- **Review Refresher:** Explain why event delegation avoids memory leaks on dynamically rendered lists and distinguish `event.target` from `event.currentTarget`.

## Module 2: Asynchronous JS, HTTP & TypeScript Foundations
Unlocks end-to-end client-server communication, strict compile-time type safety, and runtime validation at untrusted data boundaries.

### NODE-05: HTTP, REST, CORS & Browser-Server Lifecycle
- **Type & Effort:** `MEMORY` | 3–5h | Bloom: Remember | Prereqs: NODE-01
- **Solo Project:** **Local HTTP & CORS Inspector Workbench** (`modules/m2-async-ts/node-05-http-cors/`).
- **Core Focus:** Internalize HTTP request/response anatomy, idempotent vs. non-idempotent methods, status code families (2xx/3xx/4xx/5xx), cookies/headers, and same-origin CORS preflights.
- **Mastery Gate:** Build a lightweight Node HTTP server and browser test page exercising 12 core status codes (200, 201, 204, 301, 304, 400, 401, 403, 404, 409, 422, 500), break and fix a credentialed cross-origin `POST` preflight verified in the DevTools Network tab, pass adversarial diff review, and merge `node-05-http-cors` via PR.
- **Review Refresher:** Contrast `401 Unauthorized` vs. `403 Forbidden` and state which response headers a server must return to allow a credentialed cross-origin `POST` with `Content-Type: application/json`.

### NODE-06: Async JavaScript — Event Loop, Promises & Fetch Error Handling
- **Type & Effort:** `CONCEPT` | 4–6h | Bloom: Analyze | Prereqs: NODE-03, NODE-05
- **Solo Project:** **Resilient Live Search & Multi-Source API Client** (`modules/m2-async-ts/node-06-async-client/`).
- **Core Focus:** Reason accurately about the call stack, microtask queue, macrotask queue, `async/await`, `Promise.all` vs. `Promise.allSettled`, and `AbortController` cancellation.
- **Mastery Gate:** Build a solo search and multi-endpoint dashboard powered by a custom `fetch` wrapper that checks `response.ok`, enforces timeouts via `AbortController`, cancels stale search requests to eliminate race conditions, handles partial failures with `Promise.allSettled`, passes adversarial diff review, and merges `node-06-async-fetch` via PR.
- **Review Refresher:** Explain why `fetch()` does not reject on HTTP 404/500 responses and trace whether a resolved Promise callback runs before or after `setTimeout(fn, 0)`.

### NODE-07: TypeScript Type System — Narrowing, Generics & Discriminated Unions
- **Type & Effort:** `PROCEDURE` | 5–7h | Bloom: Apply | Prereqs: NODE-03, NODE-04
- **Solo Project:** **Strict TypeScript Task Tracker Migration** (`modules/m2-async-ts/node-07-ts-tracker/`).
- **Core Focus:** Configure strict TypeScript (`strict: true`, `noUncheckedIndexedAccess`), model domain state with discriminated unions, author reusable generics, and eliminate unsafe `any` casts via type guards.
- **Mastery Gate:** Rewrite the Module 1 Task Tracker into strict TypeScript with zero `any` or `@ts-ignore` escapes, model async states (`idle | loading | success | error`) via a discriminated union with an exhaustive `never` check, build a generic typed `localStorage` adapter, pass `tsc --noEmit` and adversarial diff review, and merge `node-07-typescript-core` via PR.
- **Review Refresher:** Contrast `unknown` vs. `any` and write a 3-line discriminated union that makes an invalid "loading + error message simultaneously" state unrepresentable.

### NODE-08: Runtime Validation with Zod & Typed API Contracts
- **Type & Effort:** `PROCEDURE` | 4–6h | Bloom: Apply | Prereqs: NODE-06, NODE-07
- **Solo Project:** **Zod-Validated API Contract & Env Config SDK** (`modules/m2-async-ts/node-08-zod-sdk/`).
- **Core Focus:** Bridge compile-time TypeScript types and untrusted runtime payloads (external JSON, form inputs, environment variables) using Zod schemas and `z.infer`.
- **Mastery Gate:** Build a solo typed API client package that validates startup env variables and external JSON responses with `safeParse`, surfaces clean field-level errors against an intentionally malformed mock payload fixture, passes adversarial diff review, and merges `node-08-zod-contracts` via PR.
- **Review Refresher:** Explain why TypeScript interfaces disappear at runtime and why `schema.safeParse()` is preferred over `schema.parse()` at user-facing input boundaries.

## Module 3: React 19 & Next.js 16 App Router Architecture
Unlocks modern component architecture, Server/Client rendering boundaries, streaming data flows, and type-safe full-stack mutations inside one evolving full-stack app.

### NODE-09: React Component Model — State, Immutability & Rendering Mechanics
- **Type & Effort:** `CONCEPT` | 5–6h | Bloom: Analyze | Prereqs: NODE-04, NODE-07
- **Solo Project:** **React 19 Interactive Inventory & Cart Workbench** (`modules/m3-m5-fullstack-app/`).
- **Core Focus:** Master React's render-commit cycle, reconciliation keys, derived state vs. stored state, lifting state up, and strict immutability.
- **Mastery Gate:** Build a solo typed React 19 filterable inventory and cart view with zero redundant state variables, include a commit fixing three injected bugs (stale closure update, array-index key corruption on reorder, direct state mutation), pass adversarial diff review, and merge `node-09-react-state` via PR.
- **Review Refresher:** Explain why storing derived values (like `filteredItems`) in `useState` causes sync bugs and when React preserves vs. resets component state across renders.

### NODE-10: Effects, Custom Hooks & Client State Architecture
- **Type & Effort:** `PROCEDURE` | 5–6h | Bloom: Apply | Prereqs: NODE-06, NODE-09
- **Solo Project:** **URL-Synced Filterable Directory & Custom Hook Suite** (`modules/m3-m5-fullstack-app/`).
- **Core Focus:** Restrict `useEffect` strictly to external system sync with proper cleanup, extract reusable custom hooks, and choose cleanly between URL params, Context, and client stores.
- **Mastery Gate:** Build a solo directory view with a custom debounced URL-synced search hook (including timer/listener cleanup), commit a refactor removing three unnecessary `useEffect` calls, document state-placement trade-offs in 5 bullets inside `NOTES.md`, pass adversarial diff review, and merge `node-10-hooks-client-state` via PR.
- **Review Refresher:** Name two things that do NOT belong inside `useEffect` and explain what breaks if a subscription or fetch effect omits its cleanup function.

### NODE-11: Next.js 16 App Router — Server vs. Client Components & Layouts
- **Type & Effort:** `CONCEPT` | 5–7h | Bloom: Analyze | Prereqs: NODE-08, NODE-09
- **Solo Project:** **Next.js 16 Multi-Route Workspace Shell** (`modules/m3-m5-fullstack-app/`).
- **Core Focus:** Architect file-system routing, nested layouts, React Server Components (RSC) vs. `"use client"` boundaries, serialization rules, and server-only secret isolation.
- **Mastery Gate:** Scaffold the persistent Next.js 16 App Router workspace with nested layouts and dynamic `[id]` routes, compose a Client interactive island inside a Server Component via `children` without pulling the parent tree onto the client, fix a non-serializable prop error, pass adversarial diff review, and merge `node-11-nextjs-rsc` via PR.
- **Review Refresher:** State the two rules governing imports between Server Components and Client Components, and explain how the composition (`children`) pattern keeps client bundles small.

### NODE-12: Data Fetching, Streaming Suspense & Caching Boundaries
- **Type & Effort:** `PROCEDURE` | 5–7h | Bloom: Apply | Prereqs: NODE-10, NODE-11
- **Solo Project:** **Streaming Multi-Panel Dashboard with Cache Tags** (`modules/m3-m5-fullstack-app/`).
- **Core Focus:** Eliminate request waterfalls with parallel server fetches, stream slow subtrees with `<Suspense>` and `loading.tsx`, handle failures with `error.tsx`/`not-found.tsx`, and control explicit Next.js 16 revalidation.
- **Mastery Gate:** Build a multi-widget dashboard route refactored from a sequential waterfall into parallel server fetches with targeted `<Suspense>` boundaries, verify faster initial shell delivery in DevTools, wire `revalidateTag`/`revalidatePath`, pass adversarial diff review, and merge `node-12-streaming-cache` via PR.
- **Review Refresher:** Contrast `revalidatePath` vs. `revalidateTag` and explain how wrapping a slow database query in `<Suspense>` prevents it from blocking the entire initial HTML shell.

### NODE-13: Server Actions, Form Validation & Optimistic UI
- **Type & Effort:** `PROCEDURE` | 5–7h | Bloom: Apply | Prereqs: NODE-08, NODE-11, NODE-12
- **Solo Project:** **Optimistic CRUD Task Board with Server Actions** (`modules/m3-m5-fullstack-app/`).
- **Core Focus:** Build end-to-end mutations using Next.js Server Actions, server-side Zod validation, React 19 form hooks (`useActionState`, `useOptimistic`), and automatic rollback on failure.
- **Mastery Gate:** Ship a solo full CRUD board powered by Server Actions that validates inputs with Zod on the server, displays inline field errors without full page reloads, applies optimistic UI updates with clean rollback on simulated failure, passes adversarial diff review, and merges `node-13-server-actions` via PR.
- **Review Refresher:** Explain why Server Actions must always re-validate inputs and re-check authorization even when the client form already validated them.

## Module 4: Relational Databases, PostgreSQL & Backend Security
Unlocks production-grade relational schema design, query optimization, resilient REST APIs, and defense-in-depth authentication and authorization. Expect heavier nodes here to take 1.5–2 weeks using banked time.

### NODE-14: Relational Data Modeling, Normalization & Core SQL
- **Type & Effort:** `MEMORY` | 6–8h | Bloom: Apply | Prereqs: NODE-05
- **Solo Project:** **Multi-Tenant PostgreSQL Schema & SQL Reporting Pack** (`modules/m3-m5-fullstack-app/db/sql/`).
- **Core Focus:** Design 3NF relational schemas (1:1, 1:N, M:N join tables, foreign key cascades, unique/check constraints) and write raw PostgreSQL `SELECT`, `JOIN`, `GROUP BY`, `HAVING`, and CTE queries.
- **Mastery Gate:** Author raw PostgreSQL DDL for users, workspaces, projects, memberships, and tasks with strict integrity constraints, seed realistic data via a repeatable SQL script, write five analytical reporting queries with zero ORM assistance, pass adversarial diff review, and merge `node-14-sql-modeling` via PR.
- **Review Refresher:** Distinguish `INNER JOIN` from `LEFT JOIN` and explain when `ON DELETE CASCADE` is dangerous compared to `ON DELETE RESTRICT` or soft deletes.

### NODE-15: PostgreSQL Indexing, Joins, Transactions & Query Plans
- **Type & Effort:** `CONCEPT` | 6–9h | Bloom: Analyze | Prereqs: NODE-14
- **Solo Project:** **100k-Row Postgres Performance & Concurrency Benchmark** (`modules/m3-m5-fullstack-app/db/bench/`).
- **Core Focus:** Interpret `EXPLAIN ANALYZE` plans, design selective B-tree and composite indexes, spot N+1 query patterns, and guarantee invariants with ACID transactions.
- **Mastery Gate:** Build a seed and benchmark harness inserting 100,000+ rows into local PostgreSQL, commit before/after `EXPLAIN ANALYZE` plans proving at least a 5x speedup via a composite index, write an atomic transaction preventing concurrent double-booking or negative balances, pass adversarial diff review, and merge `node-15-postgres-indexing` via PR.
- **Review Refresher:** Explain why column order matters in a composite index `(tenant_id, created_at)` and identify the telltale symptom of an N+1 query in server logs.

### NODE-16: Prisma ORM 8 (or Supabase Postgres) Schema, Migrations & Type-Safe Queries
- **Type & Effort:** `PROCEDURE` | 6–8h | Bloom: Apply | Prereqs: NODE-07, NODE-14, NODE-15
- **Solo Project:** **Type-Safe Prisma 8 Persistence Layer & Cursor Feed** (`modules/m3-m5-fullstack-app/`).
- **Core Focus:** Manage versioned migrations, hot-reload-safe singleton connection pooling, selective projections (`select`), N+1-free relations, and interactive `$transaction` blocks.
- **Mastery Gate:** Replace mock data in the Next.js 16 app with versioned Prisma migrations against PostgreSQL, wire a hot-reload-safe singleton client, ship a cursor-paginated feed with zero N+1 queries, implement one multi-table `$transaction`, pass adversarial diff review, and merge `node-16-prisma-migrations` via PR.
- **Review Refresher:** Explain why `prisma db push` is unsafe for production compared to versioned migrations (`prisma migrate deploy`), and why connection pooling is critical in serverless/Next.js runtimes.

### NODE-17: Route Handlers, Error Envelopes & API Pagination/Rate Limiting
- **Type & Effort:** `DESIGN` | 6–8h | Bloom: Create | Prereqs: NODE-08, NODE-11, NODE-16
- **Solo Project:** **Versioned `/api/v1` REST Surface with Rate Limiting** (`modules/m3-m5-fullstack-app/`).
- **Core Focus:** Design clean Next.js Route Handlers (`route.ts`) for external consumers and webhooks with standardized JSON error envelopes, cursor pagination, idempotency keys, and request rate limiting.
- **Mastery Gate:** Implement a versioned `/api/v1` resource API featuring Zod input validation, cursor pagination, consistent RFC-style error responses, and a rate-limiter returning `429 Too Many Requests` with `Retry-After` headers verified via reproducible `curl`/HTTP scripts, pass adversarial diff review, and merge `node-17-route-handlers` via PR.
- **Review Refresher:** Compare offset pagination vs. cursor pagination on rapidly changing tables and state when to use a Route Handler instead of a Next.js Server Action.

### NODE-18: Authentication, Sessions/JWTs, RBAC & OWASP Web Security
- **Type & Effort:** `CONCEPT` | 8–10h | Bloom: Evaluate | Prereqs: NODE-05, NODE-13, NODE-17
- **Solo Project:** **Auth, Workspace RBAC & 5-Case Security Audit** (`modules/m3-m5-fullstack-app/`).
- **Core Focus:** Implement Argon2/bcrypt password hashing or OAuth, `HttpOnly`/`Secure`/`SameSite` session cookies, data-layer RBAC, and defenses against IDOR, CSRF, XSS, and SQL injection.
- **Mastery Gate:** Ship complete authentication and workspace-scoped RBAC (Owner, Editor, Viewer) enforced inside the data-access layer, run and commit a 5-case security verification script proving cross-tenant IDOR reads return `403`/`404`, pass adversarial security diff review, and merge `node-18-auth-rbac-security` via PR.
- **Review Refresher:** Explain why storing a session token in `localStorage` is vulnerable to XSS compared to an `HttpOnly` cookie, and define IDOR with a one-sentence code fix.

## Module 5: Automated Testing, Docker, CI/CD & Production Capstone
Unlocks automated regression protection, reproducible containers, hands-off deployment pipelines, observability, and shipping a standalone portfolio capstone.

### NODE-19: Unit & Integration Testing with Vitest and React Testing Library
- **Type & Effort:** `PROCEDURE` | 5–7h | Bloom: Apply | Prereqs: NODE-10, NODE-17, NODE-18
- **Solo Project:** **Vitest & RTL Automated Regression Suite** (`modules/m3-m5-fullstack-app/`).
- **Core Focus:** Apply the Testing Trophy by prioritizing integration tests over brittle mocks, testing domain logic and API handlers with Vitest, and asserting accessible UI behavior with React Testing Library.
- **Mastery Gate:** Build a deterministic Vitest suite covering Zod validators, RBAC policy helpers, one `/api/v1` handler against an isolated test DB, and two React components queried strictly by accessible roles (`getByRole`), pass adversarial diff review, and merge `node-19-vitest-rtl` via PR.
- **Review Refresher:** Explain why querying by `getByRole` catches real accessibility regressions that `data-testid` misses, and distinguish a unit test from an integration test.

### NODE-20: End-to-End Browser Testing with Playwright
- **Type & Effort:** `PROCEDURE` | 5–7h | Bloom: Apply | Prereqs: NODE-13, NODE-18, NODE-19
- **Solo Project:** **Playwright Critical User Journey Test Harness** (`modules/m3-m5-fullstack-app/`).
- **Core Focus:** Automate end-to-end user journeys (sign-up, login, CRUD persistence, authorization denial) across real browsers with deterministic DB seeding and Playwright trace debugging.
- **Mastery Gate:** Ship a headless Playwright suite that seeds test data, logs in, verifies create-reload-persist and RBAC denial flows, captures and diagnoses an intentional failure trace artifact, passes adversarial diff review, and merges `node-20-playwright-e2e` via PR.
- **Review Refresher:** Name three criteria for choosing which flows deserve slow E2E Playwright tests vs. faster Vitest integration tests.

### NODE-21: Containerization with Docker & Multi-Service Docker Compose
- **Type & Effort:** `PROCEDURE` | 6–8h | Bloom: Apply | Prereqs: NODE-16, NODE-17
- **Solo Project:** **Containerized Production App & Compose Stack** (`modules/m3-m5-fullstack-app/`).
- **Core Focus:** Write optimized multi-stage Dockerfiles (Next.js standalone output, non-root user, `.dockerignore`, dependency layer caching) and orchestrate Next.js + PostgreSQL locally with `docker compose` healthchecks.
- **Mastery Gate:** Package the evolving app in a non-root multi-stage Dockerfile, log the image size reduction against a naive single-stage build in `NOTES.md`, boot the full app + Postgres stack from scratch with one `docker compose up` command, pass adversarial diff review, and merge `node-21-docker-compose` via PR.
- **Review Refresher:** Explain why copying `package.json` and installing dependencies before `COPY . .` dramatically speeds up Docker rebuilds, and why containers should not run as `root`.

### NODE-22: CI/CD Pipelines with GitHub Actions & Zero-Downtime Migrations
- **Type & Effort:** `PROCEDURE` | 6–8h | Bloom: Apply | Prereqs: NODE-19, NODE-20, NODE-21
- **Solo Project:** **Automated GitHub Actions CI/CD & Safe Migration Pipeline** (`modules/m3-m5-fullstack-app/`).
- **Core Focus:** Automate lint, `tsc --noEmit`, Vitest, Playwright, Docker build verification, and expand-and-contract PostgreSQL migrations on every pull request.
- **Mastery Gate:** Author a `.github/workflows/ci.yml` pipeline running lint, typecheck, Vitest, and Playwright against a Postgres service container, demonstrate a blocked PR on a deliberate type/test failure followed by a green fix commit, deploy cleanly from `main`, pass adversarial diff review, and merge `node-22-github-actions-cicd` via PR.
- **Review Refresher:** Describe the expand-and-contract migration pattern for renaming a production database column without breaking live traffic.

### NODE-23: Production Observability — Structured Logging, Error Tracking & Web Vitals
- **Type & Effort:** `CONCEPT` | 5–7h | Bloom: Evaluate | Prereqs: NODE-17, NODE-22
- **Solo Project:** **Observability Instrumentation & Web Vitals Audit** (`modules/m3-m5-fullstack-app/`).
- **Core Focus:** Instrument PII-scrubbed structured JSON logging with request correlation IDs, integrate source-mapped error tracking (e.g., Sentry), expose `/api/health` readiness probes, and optimize Core Web Vitals (LCP, INP, CLS).
- **Mastery Gate:** Ship `/api/health` verifying live Postgres connectivity, emit structured JSON logs with request IDs and scrubbed PII, trigger and inspect a source-mapped production error event, fix one Lighthouse Core Web Vitals bottleneck with before/after scores, pass adversarial diff review, and merge `node-23-observability-vitals` via PR.
- **Review Refresher:** Contrast liveness vs. readiness health checks and state three fields that should never be written to production application logs.

### NODE-24: Full-Stack Capstone — End-to-End Architecture, Deployment & Post-Mortem
- **Type & Effort:** `DESIGN` | 12–16h | Bloom: Create | Prereqs: NODE-18, NODE-20, NODE-22, NODE-23
- **Solo Project:** **Standalone Production Full-Stack Capstone** (dedicated personal GitHub repository).
- **Core Focus:** Architect, build, test, containerize, and deploy an original multi-user full-stack web application end-to-end with an Architecture Decision Record (ADR), threat model, CI/CD pipeline, and incident-response README.
- **Mastery Gate:** Ship a live, publicly accessible Next.js 16 + PostgreSQL app in its own GitHub repository featuring RBAC auth, at least 4 normalized tables, Server Actions + versioned `/api/v1` handlers, green Vitest + Playwright GitHub Actions CI, multi-stage Docker reproducibility, live error monitoring, adversarial final code review, and a completed 1-page architecture and trade-off post-mortem.
- **Review Refresher:** Walk through the exact lifecycle of a single authenticated mutation in your capstone from browser click to database commit, cache revalidation, and structured log emission.

## Mastery-Paced Weekly Cadence
Designed for **5–7 hours/week** across ~24 weeks, pacing by mastery rather than fixed weekly slots:
- **Session 1 (1.5–2h — Branch, Prime & Lean Notes):** Cut branch `node-XX-...` in VS Code, run DeepTutor's concept explanation and diagnostic checks, and commit max 5 bullets in `NOTES.md`. (Skip straight to Session 2 on Fast Test-Out nodes.)
- **Session 2 (2.5–3h — Solo Build & Primary Docs):** Build the node's solo project locally from scratch using official docs and DevTools for at least 15 minutes whenever stuck before consulting DeepTutor, committing small logical Conventional Commits.
- **Session 3 (1.5–2h — Bug Hunt, Senior Diff Review & PR Merge):** Solve one bug-hunt drill (`fix(node-XX): ...`), run an adversarial senior code review on your key `git diff` in DeepTutor, verify the **Mastery Gate** for `Mastered` sign-off, complete two 2-minute **Review Refreshers** on `Needs Review` nodes, merge the 3-line GitHub PR into `main`, and check off `PROGRESS.md`.