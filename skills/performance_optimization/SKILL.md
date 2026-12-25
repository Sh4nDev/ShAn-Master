---
name: performance-optimization
description: Make applications faster across frontend, backend, queries, and databases. Use when performance requirements exist, a regression is suspected, Core Web Vitals or load times need work, N+1 query patterns need fixing, or profiling has exposed a bottleneck. Also use when asked why code is slow or how to speed it up — even when the code is pasted inline and the fix looks obvious.
---

# Performance Work, Measured First

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## The principle

Measure before optimising. Without measurement, performance work is guessing, and guessing produces premature optimisation: extra complexity that improves nothing that matters. Profile, find the actual bottleneck, fix that one thing, measure again. Optimise only what the numbers prove is worth it.

Use this when:

- the spec carries performance requirements — load-time budgets, response-time SLAs;
- users or monitoring report slowness;
- Core Web Vitals sit below their thresholds;
- a change is suspected of introducing a regression;
- the feature being built handles large datasets or heavy traffic.

Do not use it before there is evidence of a problem. Premature optimisation costs more in complexity than it returns in speed.

## Core Web Vitals targets

| Metric | Good | Needs improvement | Poor |
|--------|------|-------------------|------|
| **LCP** (Largest Contentful Paint) | ≤ 2.5s | ≤ 4.0s | > 4.0s |
| **INP** (Interaction to Next Paint) | ≤ 200ms | ≤ 500ms | > 500ms |
| **CLS** (Cumulative Layout Shift) | ≤ 0.1 | ≤ 0.25 | > 0.25 |

## The workflow

```
1. MEASURE  → a baseline from real data
2. IDENTIFY → the actual bottleneck, not the assumed one
3. FIX      → that specific bottleneck
4. VERIFY   → measure again; keep or revert
5. GUARD    → monitoring or tests so it cannot regress quietly
```

### Step 1 — Measure

Two approaches complement each other; use both.

- **Synthetic** (Lighthouse, the DevTools Performance tab): controlled, reproducible conditions. Best for CI regression detection and isolating a specific issue.
- **RUM** (the web-vitals library, CrUX): real users in real conditions. Required to confirm a fix actually improved anyone's experience.

Frontend:

```javascript
// Synthetic: Lighthouse in Chrome DevTools (or CI)
// Chrome DevTools → Performance tab → Record
// Chrome DevTools MCP → Performance trace

// RUM: the web-vitals library, in code
import { onLCP, onINP, onCLS } from 'web-vitals';

onLCP(console.log);
onINP(console.log);
onCLS(console.log);
```

Backend:

```javascript
// Response-time logging
// Application Performance Monitoring (APM)
// Database query logging with timings

// Or simply:
console.time('db-query');
const result = await db.query(...);
console.timeEnd('db-query');
```

#### Let the symptom choose the first measurement

```
What is slow?
├── First page load
│   ├── Large bundle? --> measure bundle size, check code splitting
│   ├── Slow server response? --> measure TTFB in the DevTools Network waterfall
│   │   ├── DNS long? --> dns-prefetch / preconnect for known origins
│   │   ├── TCP/TLS long? --> HTTP/2, edge deployment, keep-alive
│   │   └── Waiting (server) long? --> profile the backend, check queries and caching
│   └── Render-blocking resources? --> network waterfall for blocking CSS/JS
├── Interaction feels sluggish
│   ├── UI freezes on click? --> profile the main thread, look for long tasks (>50ms)
│   ├── Form input lag? --> re-renders, controlled-component overhead
│   └── Animation jank? --> layout thrashing, forced reflows
├── Page after navigation
│   ├── Data loading? --> API response times, request waterfalls
│   └── Client rendering? --> component render time, N+1 fetches
└── Backend / API
    ├── One endpoint slow? --> database queries, indexes
    ├── Every endpoint slow? --> connection pool, memory, CPU
    └── Intermittent slowness? --> lock contention, GC pauses, external dependencies
```

### Step 2 — Identify the bottleneck

Frontend patterns:

| Symptom | Likely cause | Where to look |
|---------|-------------|---------------|
| Slow LCP | Large images, render-blocking resources, slow server | Network waterfall, image sizes |
| High CLS | Images without dimensions, late-loading content, font shifts | Layout-shift attribution |
| Poor INP | Heavy JavaScript on the main thread, large DOM updates | Long tasks in the Performance trace |
| Slow initial load | Large bundle, many network requests | Bundle size, code splitting |

Backend patterns:

| Symptom | Likely cause | Where to look |
|---------|-------------|---------------|
| Slow API responses | N+1 queries, missing indexes, unoptimised queries | Database query log |
| Memory growth | Leaked references, unbounded caches, large payloads | Heap snapshot analysis |
| CPU spikes | Synchronous heavy computation, regex backtracking | CPU profiling |
| High latency | Missing caching, redundant computation, network hops | Request traces through the stack |

### Step 3 — Fix that one bottleneck

Fix what Step 2 identified and nothing else. The anti-patterns below are the usual suspects; each gives the rule, the signature that identifies it, and a link to a worked fix in [references/optimization-patterns.md](references/optimization-patterns.md). Open the relevant one when you reach that code, not before.

**Backend**

- **N+1 queries.** One query per row is the most common backend bottleneck of all. Fetch the relation inside the same query (join/include) instead of inside the loop. [Pattern](references/optimization-patterns.md#n1-queries-backend).
- **Unbounded data fetching.** Every list endpoint paginates, with a limit and a stable ordering. [Pattern](references/optimization-patterns.md#unbounded-data-fetching).
- **Queries that ignore their index.** "Add an index" is a guess; `EXPLAIN ANALYZE` is the measurement. A `Seq Scan` where an index was expected, a `rows=` estimate wrong by an order of magnitude, and a `Sort` node sitting above the scan each demand a different fix — a bad `rows=` estimate means stale statistics, so run `ANALYZE` rather than adding an index. Shape the index to the query: equality columns first, then the range or sort column. A plain index will not rescue a query on a low-selectivity dominant value (a partial index serves the rare value), a leading wildcard (that needs trigram or full-text), or a function applied to the column (index the expression, as in `WHERE lower(email) = ?`) — and every index taxes every write. Re-run the plan afterwards; an index that changed nothing gets reverted. [Pattern](references/optimization-patterns.md#queries-that-ignore-their-index).
- **Connection pool exhaustion.** The signature: *every* endpoint slows at once, time goes on waiting for a connection rather than executing, and the database shows mostly idle sessions. Keep one pool per process, sized so `instances × max` stays beneath the database's connection ceiling. Bigger is not faster — it moves the queue into the database, where it is harder to see. With unbounded instance counts (serverless, autoscaling), multiplex through a proxy (pgbouncer, RDS Proxy) instead of raising `max`. [Pattern](references/optimization-patterns.md#connection-pool-exhaustion).
- **Missing caching.** Cache what is expensive to produce and read far more often than it changes; caching an already-fast query buys a network hop and a staleness bug in exchange for nothing. Choose the layer deliberately — in-process, shared, CDN. Every input that changes the response belongs in the key (tenant, locale, permissions, feature flags): a key omitting the viewer is how one user's data reaches another. Pick one invalidation strategy — TTL, event- or tag-based, versioned keys — and state the acceptable staleness window explicitly. Protect hot keys from the stampede by serving stale while one request recomputes, or coalescing concurrent misses behind a single in-flight promise. Never cache what must be fresh: balances, permissions, inventory at checkout. [Pattern](references/optimization-patterns.md#missing-caching-backend); request coalescing, write strategies, and negative caching are covered in `references/shared/performance-checklist.md`.

**Frontend**

- **Missing image optimisation.** Every image declares `width` and `height` (that is the CLS fix). The LCP image gets `fetchpriority="high"`, modern formats (AVIF, WebP) through `<picture>`, and `srcset`/`sizes` for resolution switching; below-the-fold images get `loading="lazy"` and `decoding="async"`. [Pattern](references/optimization-patterns.md#missing-image-optimization-frontend).
- **Unnecessary re-renders.** An object or function created during render is a new reference every time, re-rendering every child that receives it. Hoist constants out; reserve `React.memo` and `useMemo` for work the profile shows is expensive, because overuse is its own cost. [Pattern](references/optimization-patterns.md#unnecessary-re-renders-react).
- **Large bundle size.** Modern bundlers tree-shake ESM named imports unaided; the real gains come from route-level code splitting and lazy-loading heavy, rarely used features behind `Suspense`. Profile before changing import styles. [Pattern](references/optimization-patterns.md#large-bundle-size).

### Step 4 — Verify, then keep or revert

Until it is re-measured, a fix is only a hypothesis. This step decides whether it survives.

**Measure the same way as the baseline:** same command, same conditions, same fixed budget — wall-clock, sample count, or request count. A cold-cache baseline against a warm-cache result measures the cache, not your change.

**One change at a time.** Three optimisations landed together yield one number that cannot be attributed. If they must ship together, measure each in isolation first.

**Beat the noise, not just the mean.** Repeat the measurement and set the delta against run-to-run variance. A 3% gain inside ±5% variance is not a gain; it is a different sample.

Then decide, strictly:

| Result against baseline | Action |
|---|---|
| Past the threshold, tests green | **Keep.** Commit with the before/after numbers in the message. |
| Within noise — no measurable change | **Revert.** |
| Worse | **Revert.** |
| Improved, but a test went red | **Revert.** A regression wearing a win's clothing. |

**"Neutral" means revert, not keep.** This is the step teams skip: the change is already written, discarding it feels wasteful, so it lands unmeasured and the codebase accretes complexity that never bought anything. Code you keep, you maintain forever. Make it pay for itself.

**Correctness gates the metric.** The suite stays green *and* the number moves. An "optimisation" that wins by dropping work the product needed — skipping a validation, caching something that must stay fresh, removing a load-bearing `await` — is a regression, not a win.

#### Log every attempt, reverted ones included

Reverted work leaves no trace in git history, which is precisely why the same dead idea returns next quarter. Keep a short ledger so a discarded idea stays discarded:

| Idea | Baseline → result | Verdict | Why |
|---|---|---|---|
| Memoize the row component | INP 240ms → 235ms | reverted | Inside noise (±15ms). Rows were not the bottleneck. |
| Virtualize the list | INP 240ms → 90ms | kept | Long tasks gone from the trace. |
| Preconnect to the API origin | LCP 2.8s → 2.8s | reverted | Already same-origin. |

A section in the PR description or a `PERF.md` in the repo both serve. What matters is that the next person — or the next agent — reads it before proposing an experiment, and does not re-run one that already failed.

### Step 5 — Guard against regression

Guard the metric the user actually feels, not every number available: the same LCP, INP, p95 latency, or other primary metric that justified the fix.

For a user-facing surface, use two complementary layers:

- **A synthetic CI gate** catches reproducible regressions before merge, through a performance budget. Repeat noisy measurements or compare a median or trend, so ordinary variance does not turn the gate flaky.
- **Field monitoring** alerts on a meaningful p75 movement in RUM data. Attributed `web-vitals` data locates the cause; CrUX's rolling window confirms rather than alerts immediately.

When either guard fires, return to Step 1 and establish a fresh baseline before proposing another fix.

**Budgets worth enforcing:**

```
JavaScript bundle: < 200KB gzipped (initial load)
CSS: < 50KB gzipped
Images: < 200KB per image (above the fold)
Fonts: < 100KB total
API response time: < 200ms (p95)
Time to Interactive: < 3.5s on 4G
Lighthouse Performance score: ≥ 90
```

**Enforcement in CI:**

```bash
# Bundle size check
npx bundlesize --config bundlesize.config.json

# Lighthouse CI. The CLI package is @lhci/cli; unscoped `lhci` on npm is not it.
npx --package=@lhci/cli lhci autorun
```

Detailed checklists, optimisation commands, and the anti-pattern reference live in `references/shared/performance-checklist.md`.

## Excuses, and why they fail

| Excuse | Reality |
|---|---|
| "We'll optimize later" | Performance debt compounds. Fix obvious anti-patterns now; defer micro-optimisations. |
| "It's fast on my machine" | Your machine is not the user's. Profile on representative hardware and networks. |
| "This optimization is obvious" | Without measuring, you do not know. Profile first. |
| "Users won't notice 100ms" | Research links 100ms delays to conversion rates. Users notice more than you think. |
| "The framework handles performance" | Frameworks prevent some problems; they cannot fix N+1 queries or oversized bundles. |
| "The query is slow — add an index" | Read the plan first. The index may exist and be unusable, and every index taxes writes forever. |
| "Just cache it" | Caching a cheap call buys nothing and adds a staleness bug. Cache what is expensive *and* re-read far more than written. |
| "Raise the pool size, we're out of connections" | A pool larger than the database can serve relocates the queue somewhere less visible. Find what holds connections. |
| "It didn't help much, but it doesn't hurt" | Neutral changes get reverted. You pay their maintenance forever and received nothing. |
| "We already wrote it — keep it" | Sunk cost. The measurement does not care how long the change took to write. |
| "The improvement is obvious; no need to re-measure" | Then re-measuring is cheap and proves it. Unmeasured wins are how neutral complexity lands. |

## Warning signs

- Optimisation with no profiling data behind it
- N+1 query patterns in data fetching
- An index added without query plans before and after to justify it
- A cache key omitting an input the response depends on (tenant, locale, viewer)
- A cache with no stated staleness window and no invalidation strategy
- Pool size raised in response to exhaustion, without finding what holds connections
- List endpoints with no pagination
- Images without dimensions, lazy loading, or responsive sizes
- Bundle size growing without review
- No performance monitoring in production
- `React.memo` and `useMemo` everywhere — overuse is as bad as underuse
- Optimisations kept without a re-measurement justifying them
- Several optimisations bundled into one measurement, so none can be attributed
- A "win" that required a test to be changed, skipped, or deleted
- The same failed optimisation attempted twice because nobody recorded the first attempt

## Final verification

After any performance-related change:

- [ ] Before and after measurements exist, as specific numbers
- [ ] The result was re-measured exactly as the baseline was (same command, same conditions)
- [ ] The improvement exceeds run-to-run variance, not merely the mean
- [ ] Changes that did not beat the baseline were reverted, not kept as neutral
- [ ] Attempts are logged, kept and reverted alike, so a dead idea is not re-run
- [ ] The specific bottleneck is identified and addressed
- [ ] Core Web Vitals sit within the "Good" thresholds
- [ ] Bundle size has not grown significantly
- [ ] No N+1 queries in new data-fetching code
- [ ] Any new index is justified by query plans before and after, write cost considered
- [ ] Any new cache states what it keys on and how it goes stale
- [ ] The measured user-facing metric has a synthetic budget or field monitor able to detect regression
- [ ] Existing tests still pass — the optimisation broke no behaviour
