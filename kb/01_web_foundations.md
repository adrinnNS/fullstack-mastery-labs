# Module 1: Web Foundations, Git & Semantic UI

## Module Overview & Fast Test-Out Rules
Module 1 builds daily VS Code + GitHub habits and removes blind spots in semantic HTML5, modern CSS layout, core JavaScript execution, and browser DevTools debugging.
- **Fast Test-Out Rule:** If you already know a node's fundamentals, skip Session 1's walkthrough, build the Solo Project from scratch, complete the Bug-Hunt Drill, pass DeepTutor's 2–3 diagnostic checks and adversarial diff review, and merge the PR in 1–2 hours.
- **15-Minute Primary Docs Rule:** Consult official MDN documentation, the Pro Git reference, and browser DevTools for at least 15 minutes before asking DeepTutor to unblock a bug.
- **Ceremony Cap:** Keep `NOTES.md` to 5 bullets maximum and PR descriptions to 3 short lines.

### NODE-01: Git Workflows, Terminal & Semantic HTML5
- **Metadata:** `PROCEDURE` | 2–5h | Bloom: Apply | Prereqs: None | Branch: `node-01-git-html`
- **Primary Docs (15-Minute Rule):** Pro Git (Branching, Rebasing vs. Merging, Undoing Things); MDN Web Docs (HTML elements reference, ARIA landmarks, HTML forms and constraint validation).

**Core Mental Models**
- **Git's Three Trees:** Working directory, staging area (index), and repository history (HEAD). Staging hunks selectively prevents half-finished code and debug leftovers from polluting commits.
- **Safe vs. Destructive Undo:** Use `git revert` on shared or pushed commits (creates a new inverse commit) and reserve `git reset` for unpushed local commits only.
- **Semantic Landmarks & Form Association:** Native HTML5 landmarks (`header`, `nav`, `main`, `section`, `article`, `aside`, `footer`) and explicit `<label for="id">` bindings give screen readers, keyboard navigation, and automated tests a structured accessibility tree for free.

**Solo Project Spec: Accessible Developer Profile & Intake Form**
- **Location:** `modules/m1-foundations/node-01-html-git/`
- Build a single-page HTML5 document (`index.html`, zero CSS frameworks, zero JS required) containing:
  1. Proper document metadata (`lang`, `charset`, responsive `viewport`, descriptive `<title>`).
  2. Skip-to-main-content link, `<header>` with `<nav>`, one `<main>` containing a profile `<article>` and structured project list, and `<footer>`.
  3. An accessible project intake `<form>` using `<fieldset>` and `<legend>`, explicit `<label>` elements, appropriate input types (`email`, `url`, `tel`, `date`, `select`, `textarea`), native validation (`required`, `minlength`, `pattern`), and `aria-describedby` helper hints.
  4. Strict heading hierarchy (`h1` once, no skipped heading levels).

**Bug-Hunt & Workflow Drill (Intentional Merge Conflict)**
1. From `node-01-git-html`, create two temporary local branches (`conflict-a` and `conflict-b`) that edit the exact same `<section>` lines in `index.html` differently.
2. Merge `conflict-a` into `node-01-git-html`, then merge `conflict-b` to trigger a real merge conflict.
3. Resolve the `<<<<<<<`, `=======`, `>>>>>>>` markers cleanly in VS Code without leaving stray markers, verify valid HTML, commit the merge resolution (`fix(node-01): resolve section heading merge conflict`), and delete the two temporary branches.
4. Run Chrome Lighthouse Accessibility audit (or axe DevTools) on `index.html` and fix every landmark, label, or heading-order violation until zero errors remain.

**3-Point Mastery Rubric**
- **1 (Not Ready):** Uses generic `div`/`span` soup for structure, omits `<label>` bindings, or resolves the Git conflict by deleting and re-cloning instead of resolving conflict markers.
- **2 (Developing):** Semantic HTML passes basic visual inspection, but has skipped heading levels, missing `<fieldset>`/`aria-describedby` associations, or uncleaned commits (`git add .` dump with vague commit messages).
- **3 (Mastered):** Zero Lighthouse/axe accessibility errors on landmarks and form controls, clean merge conflict resolution visible in `git log --graph`, 5-bullet `NOTES.md`, adversarial diff review passed, and `node-01-git-html` merged via PR.

### NODE-02: Modern CSS Layout — Flexbox, Grid & Responsive Design
- **Metadata:** `PROCEDURE` | 3–6h | Bloom: Apply | Prereqs: NODE-01 | Branch: `node-02-css-layout`
- **Primary Docs (15-Minute Rule):** MDN Web Docs (CSS Box Model, Specificity, CSS Flexible Box Layout, CSS Grid Layout, CSS Custom Properties, `position: sticky`).

**Core Mental Models**
- **Box Sizing & Cascade:** Always normalize with `box-sizing: border-box` so padding and borders stay inside declared widths. Keep specificity flat using semantic classes rather than deeply nested selectors or `!important`.
- **Grid vs. Flexbox:** Use CSS Grid for 2D page macro-layouts (defining rows and columns simultaneously with `grid-template-areas` or `minmax(0, 1fr)`) and Flexbox for 1D content alignment inside components (toolbars, badges, card footers).
- **Intrinsic Responsiveness:** Combine mobile-first `@media (min-width: ...)` queries with fluid primitives like `repeat(auto-fit, minmax(240px, 1fr))` and `clamp()` to eliminate fragile pixel breakpoints.

**Solo Project Spec: Responsive Analytics Dashboard Shell**
- **Location:** `modules/m1-foundations/node-02-css-layout/`
- Build a framework-free dashboard shell (`index.html`, `styles.css`) using CSS custom properties (`:root` design tokens for spacing, colors, and radii):
  1. **Page Grid:** Collapsible sidebar, sticky top bar, KPI summary row, main chart/activity panel, and secondary feed panel using CSS Grid.
  2. **Component Flexbox:** Navigation links, KPI cards with trend pills, and action toolbars aligned with Flexbox.
  3. **Three Verified Viewports:** Must render cleanly at `375px` (single column, no horizontal scroll), `768px` (2-column adaptive grid), and `1440px` (full sidebar + multi-panel grid).

**Bug-Hunt Drill (Sticky Header & Grid Blowout)**
1. Deliberately wrap the main dashboard container in `overflow: hidden` and place a long unbreakable string (such as a 60-character token or URL) inside a `1fr` Grid card.
2. Observe two classic CSS failures: `position: sticky` stops sticking, and the Grid track blows out past `375px` causing horizontal overflow.
3. Diagnose why both happen using DevTools Computed/Layout inspectors, then fix both properly (`overflow: clip` or removing unnecessary overflow clipping, plus `minmax(0, 1fr)` / `min-width: 0` and `overflow-wrap: anywhere`) in a dedicated `fix(node-02): ...` commit.

**3-Point Mastery Rubric**
- **1 (Not Ready):** Uses absolute positioning or fixed pixel widths to force layout, causes horizontal overflow at 375px, or relies on `!important` hacks.
- **2 (Developing):** Looks acceptable on desktop, but breaks at 768px or uses Grid/Flexbox interchangeably without clear separation of 2D macro-layout and 1D alignment.
- **3 (Mastered):** Clean responsive rendering across 375px/768px/1440px with zero horizontal overflow, verified sticky + grid-blowout bug fix commit, semantic custom properties, adversarial diff review passed, and `node-02-css-layout` merged via PR.

### NODE-03: JavaScript Core — Execution Model, Closures & Array Pipelines
- **Metadata:** `CONCEPT` | 3–7h | Bloom: Analyze | Prereqs: NODE-01 | Branch: `node-03-js-core`
- **Primary Docs (15-Minute Rule):** MDN Web Docs (Closures, JavaScript modules, `Array.prototype.map`/`filter`/`reduce`, `structuredClone`, `this` operator).

**Core Mental Models**
- **Lexical Scope & Closures:** Functions remember the lexical environment where they were defined, not where they are called. Closures encapsulate private state cleanly without exposing mutable globals.
- **Value vs. Reference Semantics:** Primitives copy by value; objects and arrays copy by reference. Shallow copies (`{ ...obj }`, `[...arr]`) still share nested object references, causing silent cross-mutation bugs.
- **Pure Data Pipelines:** Composing `filter`, `map`, and `reduce` over immutable inputs produces predictable, testable transformations with zero side effects on caller data.

**Solo Project Spec: Pure-JS Expense Analytics Engine**
- **Location:** `modules/m1-foundations/node-03-js-core/`
- Build a Node-runnable ES module (`"type": "module"` in `package.json`) with clean module boundaries:
  1. `budgetTracker.js`: Export a `createBudgetTracker(monthlyLimit)` factory using a closure to hold private transactions, exposing immutable methods (`addExpense`, `getSummary`, `getTransactions` returning a defensive copy so callers cannot mutate internal state).
  2. `analytics.js`: Export pure functions using `filter`, `map`, and `reduce` to group totals by category, compute remaining budget percentage, and find top N expenses without mutating the input array (note: `.sort()` mutates in place; use `.toSorted()` or copy first).
  3. `index.js`: Run reproducible assertion checks (`console.assert` or Node's built-in `node:assert/strict`) verifying immutability and edge cases (empty list, negative amounts rejected, zero budget).

**Bug-Hunt Drill (`bug-lab.js`)**
Create `bug-lab.js` containing and fixing these five exact bug patterns—first predicting each broken output in `NOTES.md` before running Node:
1. `var` loop variable capture inside delayed callbacks vs. `let` block scope.
2. Shallow spread `{ ...user }` mutating a nested `user.settings.currency` property shared with the original object.
3. Calling `Array.prototype.sort()` directly on a shared array argument, mutating caller state.
4. Losing `this` binding when passing an object method as a bare callback (`const fn = tracker.log; fn()`).
5. `reduce()` without an initial value throwing a `TypeError` on an empty array.

**3-Point Mastery Rubric**
- **1 (Not Ready):** Mutates input arrays in place, relies on global variables instead of closures, or fixes `bug-lab.js` by trial-and-error without explaining the causal mechanism.
- **2 (Developing):** Working ES modules and pipeline functions, but leaks internal array references from `getTransactions()` or misses edge cases like empty inputs.
- **3 (Mastered):** Cleanly encapsulated closure factory with defensive copying, 100% pure immutable analytics functions passing `node:assert/strict` checks, all 5 `bug-lab.js` diagnoses explained accurately, adversarial diff review passed, and `node-03-js-core` merged via PR.

### NODE-04: DOM Manipulation, Events & Browser DevTools Debugging
- **Metadata:** `PROCEDURE` | 3–6h | Bloom: Apply | Prereqs: NODE-02, NODE-03 | Branch: `node-04-dom-events`
- **Primary Docs (15-Minute Rule):** MDN Web Docs (Event delegation, `Event.target` vs. `Event.currentTarget`, `Element.closest()`, `Window.localStorage`, `textContent` vs. `innerHTML`, Chrome DevTools Sources breakpoints).

**Core Mental Models**
- **Single Source of Truth:** Hold application state in a plain JavaScript data structure (`tasks[]`), derive DOM output from that state on changes, and persist that state to `localStorage` wrapped in `try/catch` (handling corrupted JSON or quota errors).
- **Event Delegation:** Attach one listener to a stable parent container (`ul`) and inspect `event.target.closest("[data-action]")` instead of attaching individual listeners to every rendered `<li>`. This prevents memory leaks and handles dynamically added items automatically.
- **XSS-Safe Rendering & Breakpoint Debugging:** Build text nodes with `textContent` (never interpolate raw user strings into `innerHTML`). Use DevTools conditional breakpoints, Call Stack, and Scope panels instead of `console.log` spam to catch state-DOM desynchronization.

**Solo Project Spec: Vanilla JS Task & Habit Tracker**
- **Location:** `modules/m1-foundations/node-04-dom-tracker/`
- Build a standalone browser app (`index.html`, `styles.css`, `app.js`) with zero frameworks:
  1. **CRUD + Filter:** Create tasks via an accessible form, toggle completion, edit task text inline (supporting Enter to save and Escape to cancel), delete tasks, and filter by `All | Active | Completed`.
  2. **Single Delegated Listener:** Handle toggle, edit, and delete actions on the task list through one delegated `click` listener on the parent list container using `data-id` and `data-action` attributes.
  3. **Resilient Persistence:** Save and hydrate state from `localStorage` with a safe JSON parse guard that falls back gracefully if storage contains malformed JSON.
  4. **XSS Guard:** Verify that entering `<img src=x onerror=alert(1)>` as a task title renders harmless literal text rather than executing script.

**Bug-Hunt Drill (State-Desync & Breakpoint Diagnosis)**
1. Inject a realistic bug where canceling an inline edit or deleting a task while filtered to `Active` removes the DOM node directly without updating the underlying `tasks[]` array (or deletes by filtered index instead of stable `task.id`).
2. Set a breakpoint in DevTools inside the delegated click handler (do not use `console.log`), step through the Call Stack and Scope values to observe the mismatch between `tasks[]` and rendered DOM, and record the root cause in `NOTES.md`.
3. Fix the bug cleanly using stable IDs (`crypto.randomUUID()`) and state-driven re-rendering in a dedicated `fix(node-04): ...` commit.

**3-Point Mastery Rubric**
- **1 (Not Ready):** Attaches new click listeners inside every render loop, uses `innerHTML` with raw user input (vulnerable to XSS), or mutates DOM nodes independently of state.
- **2 (Developing):** Working CRUD and `localStorage`, but breaks when deleting/editing under an active filter or lacks corrupted-JSON fallback handling.
- **3 (Mastered):** Accessible vanilla tracker with single delegated list listener, XSS-safe DOM updates, resilient `localStorage` hydration, verified DevTools breakpoint bug fix, adversarial diff review passed, and `node-04-dom-events` merged via PR.