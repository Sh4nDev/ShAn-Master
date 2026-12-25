---
name: vercel-react-best-practices
description: Performance rules for React and Next.js work — components, pages, data fetching, bundle size. Consult when writing, reviewing or refactoring such code, or when load time is the complaint.
license: MIT
metadata:
  author: vercel
  version: "1.0.0"
---

# Making React and Next.js fast

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Seventy rules in eight groups, ordered by how much they matter, so automated refactoring and code generation spend effort where it pays. Apply them to new components and pages, client or server data fetching, performance reviews, refactors, and bundle/load-time work.

| Priority | Group | Impact | Prefix |
|---|---|---|---|
| 1 | Eliminating waterfalls | CRITICAL | `async-` |
| 2 | Bundle size | CRITICAL | `bundle-` |
| 3 | Server-side performance | HIGH | `server-` |
| 4 | Client-side data fetching | MEDIUM-HIGH | `client-` |
| 5 | Re-render optimisation | MEDIUM | `rerender-` |
| 6 | Rendering performance | MEDIUM | `rendering-` |
| 7 | JavaScript performance | LOW-MEDIUM | `js-` |
| 8 | Advanced patterns | LOW | `advanced-` |

## 1. Waterfalls (CRITICAL)

- `async-cheap-condition-before-await` — test cheap synchronous conditions before awaiting flags or remote values.
- `async-defer-await` — push each `await` into the branch that actually needs it.
- `async-parallel` — independent work goes through `Promise.all()`.
- `async-dependencies` — partial dependencies call for better-all.
- `async-api-routes` — in API routes, start promises early and await them late.
- `async-suspense-boundaries` — stream content behind Suspense boundaries.

## 2. Bundle size (CRITICAL)

- `bundle-barrel-imports` — import from the source file, not barrel indexes.
- `bundle-analyzable-paths` — keep import and filesystem paths statically analysable so bundles and traces stay narrow.
- `bundle-dynamic-imports` — heavy components load via `next/dynamic`.
- `bundle-defer-third-party` — analytics/logging wait until after hydration.
- `bundle-conditional` — a module loads only when its feature activates.
- `bundle-preload` — preload on hover/focus so interaction feels instant.

## 3. Server side (HIGH)

- `server-auth-actions` — server actions get the same authentication as API routes.
- `server-cache-react` — `React.cache()` deduplicates within one request.
- `server-cache-lru` — an LRU cache carries data across requests.
- `server-dedup-props` — do not serialise the same data twice in RSC props.
- `server-hoist-static-io` — static I/O (fonts, logos) belongs at module level.
- `server-no-shared-module-state` — no mutable module-level request state in RSC/SSR.
- `server-serialization` — send client components as little data as possible.
- `server-parallel-fetching` — shape components so fetches run in parallel.
- `server-parallel-nested-fetching` — per-item nested fetches chain inside `Promise.all`.
- `server-after-nonblocking` — `after()` handles work that must not block the response.

## 4. Client data fetching (MEDIUM-HIGH)

- `client-swr-dedup` — SWR deduplicates requests automatically.
- `client-event-listeners` — global listeners are registered once, not per component.
- `client-passive-event-listeners` — scroll listeners are passive.
- `client-localstorage-schema` — localStorage data is versioned and minimal.

## 5. Re-renders (MEDIUM)

- `rerender-defer-reads` — do not subscribe to state only callbacks read.
- `rerender-memo` — expensive work moves into memoised components.
- `rerender-memo-with-default-value` — default non-primitive props are hoisted.
- `rerender-dependencies` — effect dependencies are primitives.
- `rerender-derived-state` — subscribe to derived booleans rather than raw values.
- `rerender-derived-state-no-effect` — derive during render, not in effects.
- `rerender-functional-setstate` — functional setState keeps callbacks stable.
- `rerender-lazy-state-init` — expensive initial state is a function passed to `useState`.
- `rerender-simple-expression-in-memo` — simple primitives need no memo.
- `rerender-split-combined-hooks` — hooks with independent dependencies split apart.
- `rerender-move-effect-to-event` — interaction logic lives in event handlers.
- `rerender-transitions` — non-urgent updates go through `startTransition`.
- `rerender-use-deferred-value` — defer heavy renders so typing stays responsive.
- `rerender-use-ref-transient-values` — fast-changing transient values live in refs.
- `rerender-no-inline-components` — never define a component inside another component.

## 6. Rendering (MEDIUM)

- `rendering-animate-svg-wrapper` — animate a wrapping div, not the SVG element.
- `rendering-content-visibility` — long lists use `content-visibility`.
- `rendering-hoist-jsx` — static JSX is extracted outside the component.
- `rendering-svg-precision` — trim SVG coordinate precision.
- `rendering-hydration-no-flicker` — client-only data uses an inline script to avoid flicker.
- `rendering-hydration-suppress-warning` — expected mismatches get suppressed warnings.
- `rendering-activity` — show/hide uses the Activity component.
- `rendering-conditional-render` — ternaries, not `&&`, for conditional rendering.
- `rendering-usetransition-loading` — loading state prefers `useTransition`.
- `rendering-resource-hints` — preload via React DOM resource hints.
- `rendering-script-defer-async` — script tags carry `defer` or `async`.

## 7. JavaScript (LOW-MEDIUM)

- `js-batch-dom-css` — batch CSS changes through classes or `cssText`.
- `js-index-maps` — repeated lookups get a prebuilt Map.
- `js-cache-property-access` — cache property reads inside loops.
- `js-cache-function-results` — cache results in a module-level Map.
- `js-cache-storage` — cache localStorage/sessionStorage reads.
- `js-combine-iterations` — several filter/map passes become one loop.
- `js-length-check-first` — length checks precede expensive comparisons.
- `js-early-exit` — return early.
- `js-hoist-regexp` — RegExp creation moves outside loops.
- `js-min-max-loop` — min/max by loop, not by sorting.
- `js-set-map-lookups` — Set/Map give O(1) membership tests.
- `js-tosorted-immutable` — `toSorted()` keeps sorting immutable.
- `js-flatmap-filter` — `flatMap` maps and filters in one pass.
- `js-request-idle-callback` — non-critical work waits for idle time.

## 8. Advanced patterns (LOW)

- `advanced-effect-event-deps` — `useEffectEvent` results stay out of effect deps.
- `advanced-event-handler-refs` — handlers stored in refs.
- `advanced-init-once` — app initialisation runs once per load.
- `advanced-use-latest` — `useLatest` for stable callback refs.

## Using the rule files

Each rule has its own file with the reasoning, a wrong example and a right one, plus references:

```
rules/async-parallel.md
rules/bundle-barrel-imports.md
```

The fully expanded compilation of every rule is `AGENTS.md`.
