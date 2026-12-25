---
name: vercel-react-best-practices
description: Performance guidance for React and Next.js work. Consult it while writing, reviewing, or refactoring React/Next.js code so the fast patterns are the default. Relevant whenever components, Next.js pages, data fetching, bundle size, or speed come up.
license: MIT
metadata:
  author: vercel
  version: "1.0.0"
---

# Fast React and Next.js, by Priority

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Seventy performance rules for React and Next.js, grouped into eight categories and ordered by how much each group tends to matter. The ordering is the point: fix waterfalls and bundle weight before micro-optimising loops.

## When this applies

- Building new React components or Next.js pages
- Fetching data, on the client or the server
- Reviewing code with performance in mind
- Refactoring existing React/Next.js code
- Shrinking bundles or cutting load times

## The eight categories

| Priority | Category | Impact | Prefix |
|----------|----------|--------|--------|
| 1 | Eliminating Waterfalls | CRITICAL | `async-` |
| 2 | Bundle Size Optimization | CRITICAL | `bundle-` |
| 3 | Server-Side Performance | HIGH | `server-` |
| 4 | Client-Side Data Fetching | MEDIUM-HIGH | `client-` |
| 5 | Re-render Optimization | MEDIUM | `rerender-` |
| 6 | Rendering Performance | MEDIUM | `rendering-` |
| 7 | JavaScript Performance | LOW-MEDIUM | `js-` |
| 8 | Advanced Patterns | LOW | `advanced-` |

## Rule index

### 1. Waterfalls (CRITICAL)

- `async-cheap-condition-before-await` — settle cheap synchronous conditions before awaiting flags or remote values
- `async-defer-await` — push each await into the branch that actually needs it
- `async-parallel` — run independent work together with Promise.all()
- `async-dependencies` — reach for better-all when dependencies are only partial
- `async-api-routes` — in API routes, start promises early and await them late
- `async-suspense-boundaries` — stream content through Suspense boundaries

### 2. Bundle weight (CRITICAL)

- `bundle-barrel-imports` — import from the source file, not through barrel files
- `bundle-analyzable-paths` — keep import and file-system paths statically analysable so bundles and traces stay narrow
- `bundle-dynamic-imports` — load heavy components with next/dynamic
- `bundle-defer-third-party` — hold analytics and logging until after hydration
- `bundle-conditional` — pull a module in only once its feature activates
- `bundle-preload` — preload on hover or focus so navigation feels instant

### 3. Server side (HIGH)

- `server-auth-actions` — guard server actions the way you guard API routes
- `server-cache-react` — deduplicate within a request using React.cache()
- `server-cache-lru` — cache across requests with an LRU cache
- `server-dedup-props` — avoid serialising the same data twice in RSC props
- `server-hoist-static-io` — lift static I/O such as fonts and logos to module level
- `server-no-shared-module-state` — never keep mutable per-request state at module level in RSC/SSR
- `server-serialization` — send client components as little data as possible
- `server-parallel-fetching` — shape components so their fetches run in parallel
- `server-parallel-nested-fetching` — chain per-item nested fetches inside Promise.all
- `server-after-nonblocking` — move non-blocking work into after()

### 4. Client data fetching (MEDIUM-HIGH)

- `client-swr-dedup` — let SWR deduplicate requests automatically
- `client-event-listeners` — register global listeners once, not per component
- `client-passive-event-listeners` — mark scroll listeners passive
- `client-localstorage-schema` — version what you store in localStorage and keep it small

### 5. Re-renders (MEDIUM)

- `rerender-defer-reads` — do not subscribe to state that only callbacks read
- `rerender-memo` — pull expensive work into memoised components
- `rerender-memo-with-default-value` — hoist non-primitive default props so memo holds
- `rerender-dependencies` — keep effect dependencies primitive
- `rerender-derived-state` — subscribe to derived booleans rather than raw values
- `rerender-derived-state-no-effect` — derive during render instead of in an effect
- `rerender-functional-setstate` — use functional setState for stable callbacks
- `rerender-lazy-state-init` — initialise expensive state with a function passed to useState
- `rerender-simple-expression-in-memo` — skip memo for simple primitive expressions
- `rerender-split-combined-hooks` — separate hooks whose dependencies differ
- `rerender-move-effect-to-event` — interaction logic belongs in event handlers, not effects
- `rerender-transitions` — mark non-urgent updates with startTransition
- `rerender-use-deferred-value` — defer heavy renders so typing stays responsive
- `rerender-use-ref-transient-values` — keep fast-changing transient values in refs
- `rerender-no-inline-components` — never define a component inside another component

### 6. Rendering (MEDIUM)

- `rendering-animate-svg-wrapper` — animate a wrapping div rather than the SVG element
- `rendering-content-visibility` — apply content-visibility to long lists
- `rendering-hoist-jsx` — move static JSX outside the component
- `rendering-svg-precision` — trim SVG coordinate precision
- `rendering-hydration-no-flicker` — use an inline script for client-only data to avoid flicker
- `rendering-hydration-suppress-warning` — suppress hydration warnings only where a mismatch is expected
- `rendering-activity` — show and hide with the Activity component
- `rendering-conditional-render` — prefer a ternary over && for conditionals
- `rendering-usetransition-loading` — drive loading state with useTransition
- `rendering-resource-hints` — preload through React DOM resource hints
- `rendering-script-defer-async` — give script tags defer or async

### 7. Plain JavaScript (LOW-MEDIUM)

- `js-batch-dom-css` — batch style changes through classes or cssText
- `js-index-maps` — build a Map when lookups repeat
- `js-cache-property-access` — cache property reads inside loops
- `js-cache-function-results` — memoise function results in a module-level Map
- `js-cache-storage` — cache localStorage/sessionStorage reads
- `js-combine-iterations` — fold chained filter/map passes into one loop
- `js-length-check-first` — check length before an expensive comparison
- `js-early-exit` — return from functions as early as possible
- `js-hoist-regexp` — create RegExp objects outside loops
- `js-min-max-loop` — find min/max with a loop instead of sorting
- `js-set-map-lookups` — use Set/Map for O(1) membership checks
- `js-tosorted-immutable` — sort immutably with toSorted()
- `js-flatmap-filter` — map and filter in a single flatMap pass
- `js-request-idle-callback` — defer non-critical work to browser idle time

### 8. Advanced patterns (LOW)

- `advanced-effect-event-deps` — keep useEffectEvent results out of effect dependencies
- `advanced-event-handler-refs` — hold event handlers in refs
- `advanced-init-once` — initialise the app once per page load
- `advanced-use-latest` — useLatest gives stable callback refs

## Going deeper

Each rule has its own file with the reasoning and code:

```
rules/async-parallel.md
rules/bundle-barrel-imports.md
```

Inside a rule file you will find why it matters, an incorrect example with its explanation, a correct example with its explanation, and further context or references.

For every rule expanded in one place, see `REFERENCE.md`.
