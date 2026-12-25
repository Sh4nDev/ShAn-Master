---
name: next-cache-components-optimizer
description: >
  Grow the meaningful UI a Next.js route shows immediately, on an initial load
  (hard navigation) or a named client-side navigation (soft navigation).
  Encode the goal as a failing @next/playwright instant() e2e test and work it
  to green, one verified route and entry point at a time; the shipped test then
  guards against regression. Use when asked to grow a static shell, fix a slow
  first paint or a non-instant navigation, diagnose which Suspense boundary
  blocks useful UI, or add instant() regression coverage. Requires Next.js
  16.3+ with Cache Components already adopted.
metadata:
  opencode/autoinvoke: true
---

# Optimising the Instant UI of a Next.js Route

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

This skill sets up an agentic loop that takes a Next.js route from "not instant" to "instant" and keeps it there. The loop is test-driven: state the goal as a failing `@next/playwright` `instant()` test, work until it passes, and ship that test as the regression guard. Run it once per target route and entry point, working phases P through G in order; each phase ends in a gate.

Before changing the route, read the bundled **Optimizing the static shell** guide at `node_modules/next/dist/docs/01-app/02-guides/optimizing-the-static-shell.md`, or the [online guide](https://nextjs.org/docs/app/guides/optimizing-the-static-shell) if the bundled copy is unavailable. Framework behaviour and implementation patterns belong to that guide. This skill owns the navigation contract, the production rig, a trustworthy RED-to-GREEN loop, the parity check, the differential, and the report.

## What is fixed and what is yours

One element is invariant; the rest is yours. Read this before treating any command, platform, or environment variable below as a requirement.

- **Invariant: the verification loop.** A bigger shell is worthless without proof. The proof is an automated check that, under a lock gating dynamic data, the static shell still commits. RED exposes the gap, GREEN shows it closed, and the test ships as the regression guard. It must run against a production-like build and must be incapable of passing vacuously. Stand the loop up once and every later optimisation is verifiable by construction. The loop is the deliverable, not any single route.
- **The mechanism: `@next/playwright` `instant()`.** Here [`instant()`](https://nextjs.org/docs/app/guides/instant-navigation#prevent-regressions-with-e2e-tests) serves as a ruler, not a stopwatch (phase A). It comes from `@next/playwright`, installed alongside `@playwright/test` on the same release line as `next`, so no host ties it down. Keep it: timing a navigation by hand is too flaky to trust, and that is exactly the failure mode this skill exists to prevent.
- **Yours: the rig.** How the app is built, deployed, authenticated, and tested, and how Playwright is configured, belongs to your stack rather than this skill. A local `next build && next start`, a CI or staging container, and a per-push preview deploy are equally valid rigs; the verdict comes from the build, never the platform. Phase 0 maps the invariant onto your repo. Read every platform name, env-var spelling, and command below as an example to translate, not a requirement.

## Two entry points, two contracts

A route reaches the user in two ways:

- **Initial load (hard navigation)** commits the route's prerendered static shell, with deferred parts streaming in behind their loading skeletons — Suspense fallbacks and `loading.tsx`.
- **Client-side navigation (soft navigation)** reuses shared layouts and commits the available App Shell for whichever destination segments change.

The same implementation patterns can make either entry point instant. Tests differ only in how the navigation is driven (see Driving the navigation in tests), and the available UI can differ because a soft navigation reuses layouts above the point where source and destination diverge. Guard the entry point the user named, and both when both matter. See [What "instant" means](https://nextjs.org/docs/app/guides/instant-navigation#what-instant-means).

So this skill is not confined to enlarging the direct-load static shell. It can also repair a non-instant client navigation when caching reusable work, or moving request-time work behind a focused boundary, lets the destination's available App Shell commit immediately. When that App Shell is already instant and the goal becomes fetching additional URL-specific content before the click, hand off to `next-partial-prefetching-optimizer`.

## The goal

Have the most meaningful available App Shell UI commit immediately, leaving only genuinely request-time work to stream afterwards. The shipped test deterministically encodes **present ∧ instant**. **Non-blank** is the further bar enforced by judgement, because an `instant()` pass alone is satisfied by an empty shell.

`instant()` is a ruler, not a stopwatch: assert that the shell appears under the lock; do not time it. A trustworthy verdict needs a production build (phase A), and the GREEN under the lock is that deterministic verdict, with each gate keeping it trustworthy.

## Reporting to the user

The loop is designed to run unattended, so it does not stop to ask between steps. Work the navigation the user named, finish it, and stop. What matters is how results are worded and presented, not how often you interrupt. The mechanics below — the rig, RED, GREEN, the gates — are scaffolding the user never needs to hear about.

- **Speak their language.** Describe the gap and the result through what the user sees — "navigating to the dashboard waited on the charts query before anything painted; now the layout and skeletons paint instantly and the charts stream in" — not RED/GREEN, the lock, or phase letters.
- **Show, don't tell.** When reporting a route, drive the browser, or attach before/after screenshots, so the user watches the shell commit immediately and the data stream in rather than reading a claim. Identical before and after means the fix did nothing: roll it back.
- **Present a run as results the user can click through** — one line per navigation: the route, what commits instantly, and what streams in. Not a transcript of the loop.
- **Raise a question only at a genuine fork:** a fix that would change behaviour, a security-sensitive read, or a route dynamic by design (a per-link-prefetch candidate rather than a shell to grow). A clean instant fix is not a fork; keep going. With nobody to ask, as in an unattended run, do not block: take the safe default and note the assumption. For a cache-freshness choice, that means deferring the read behind `<Suspense>` — always fresh, still instant — rather than guessing a `cacheLife`.

## The workflow at a glance

```
- [ ] P  PREREQS      Next.js 16.3+ with cacheComponents: true; upgrade first → below
- [ ] 0  SETUP        once per repo: discover + write instant-nav.rig.md     → rig-template.md
- [ ] A  RIG          production build with the testing API exposed          → below
- [ ] B  BASELINE     unlocked: the marker renders for the test user         → test-template.md
- [ ] C  RED          locked instant(): the shell does not commit            → test-template.md
- [ ] C-gate          VERIFY-RED: stop until the RED is trustworthy          → reference/red-test-robustness.md
- [ ] D  FIX          apply the matching documented pattern                 → guide links below
- [ ]      D1 reuse existing loading UI; keep the shell meaningful
- [ ]      D2 preserve layout and responsive behavior
- [ ] E  PARITY       the refactor changed only whether the route is instant
- [ ] F  DIFFERENTIAL revert only the fix → RED; re-apply → GREEN            → reference/red-test-robustness.md
- [ ] G  REVIEW       PR checklist (below)
```

Phases B and C build the test; only the locked test from C ships.

## P. Prerequisites: current Next.js with Cache Components

The workflow depends on framework capabilities in current Next.js:

- **Next.js 16.3+ with `cacheComponents: true`** in `next.config.ts`. Without Cache Components there is no static shell to optimise.
- **`@next/playwright`** on the same release line as the project's `next`, providing `instant()`. Verify with `npm ls next @next/playwright` (or the project's package manager) and align them if they differ. The matching testing API lives in the `next` runtime, gated by the [`experimental.exposeTestingApiInProductionBuild`](https://nextjs.org/docs/app/api-reference/config/next-config-js/exposeTestingApiInProductionBuild) config flag (phase A).

If the project falls short, upgrade first — `npx @next/codemod upgrade` automates most of it — then enable Cache Components in `next.config.ts`:

```ts
export default { cacheComponents: true }
```

Enabling the flag surfaces the blocking routes that must be resolved first, and the [`next-cache-components-adoption`](https://github.com/vercel/next.js/tree/canary/skills/next-cache-components-adoption) skill drives that adoption. Reach for this optimiser once the app builds under Cache Components. The gate is deliberate: the skill targets current Next.js, and none of the verdicts below mean anything on older versions.

## 0. Setup: discover this project's rig, once per repo

The principles are fixed; the infrastructure is yours. On first use in a repository, discover how the project builds, deploys, authenticates, and tests — inspecting the repository first and asking the user only what it cannot answer — then write the answers into a committed `instant-nav.rig.md`. Later runs read that file instead of rediscovering. The required build, test context, navigation contracts, iteration loop, and file template are all in **`rig-template.md`**.

If the repo has no Playwright e2e harness yet, standing up a minimal one — `@next/playwright`, a config with `baseURL`, one authenticated path — is part of this step. The loop assumes no pre-existing suite.

## A. Rig: a production build exposing the testing API

Stand up the rig `instant-nav.rig.md` describes. Two invariants hold on every platform:

1. **Never measure on `next dev`.** It does not prefetch, and its lock is unreliable for blocking routes, so a dev `instant()` result is neither a valid RED nor a valid GREEN.
2. **The measured build must expose the testing API.** Otherwise `instant()` silently no-ops and the test passes vacuously (see `reference/red-test-robustness.md`). The proof that the lock engages is the phase-C RED itself: the unfixed target route is the known-blocking route, and its RED under the lock demonstrates engagement on this build (the C-gate), with the self-validating variant in `test-template.md` as the in-band guarantee. Wire `experimental.exposeTestingApiInProductionBuild` to a condition true for every build you measure and never true in production:

   ```ts
   experimental: {
     // Use the condition your platform provides, and record it in the rig file:
     //   local:       an explicit opt-in, as below
     //   generic CI:  process.env.DEPLOY_ENV === 'staging'
     //   Vercel:      process.env.VERCEL_ENV === 'preview'
     exposeTestingApiInProductionBuild:
       process.env.EXPOSE_TESTING_API === '1',
   }
   ```

Any production-like build exposing the testing API qualifies as the rig: a local `next build && next start`, a CI or staging container, and a preview deploy are all equally valid, and the verdict comes from the build rather than the platform. Setup requirements are in `rig-template.md`.

For a deployed or remote build, poll the rig's LIVENESS probe to confirm the artifact contains `HEAD` before trusting any verdict — a stale deploy reads as a false RED or GREEN. A local `next build && next start` needs no probe. The mechanism is described in `rig-template.md`.

## B. Baseline, unlocked: a scaffold that does not ship

Drive the real navigation with no `instant()` lock and assert that the destination's `SHELL_MARKER` renders **as the test user**: the account the e2e suite authenticates as — the CI account in CI, your e2e login fixture locally — with its flags, plan, role, and data. This establishes the marker as real and reachable: not flag-gated, not redirected away, not a guessed selector. The suite runs as the test account, not the author's session, and that environment drift (the rig's DRIFT list) is a common source of untrustworthy REDs. The scaffold and run command are in **`test-template.md`**. **Delete this baseline before the PR.**

## C. RED, locked — and the VERIFY-RED gate

Wrap the same navigation in `instant()` and assert the shell commits under the lock. A RED here is the gap, and **this is the test that ships** (`test-template.md`).

Assert the complete intended contract: meaningful shell markers and existing loading states visible, request-time UI absent under the lock, and the completed UI rendered after release. Do not change an existing data source, production selector, or required route variant to make the test easier; a required contract may not be skipped or weakened.

Prefer the self-validating variant when the route has deferred content. If the route cannot build while blocked, or a cookie/session read stays GREEN, use the RED recipes in `reference/red-test-robustness.md`.

> **C-gate: do not start optimising until the RED is verified trustworthy.** A RED that is red for the wrong reason sends you optimising a route that was never broken.

One question settles it: **does `SHELL_MARKER` render without the lock, as the test user?** Answer by re-running phase B as the test user, not by adding assertions to the shipped test. The two-branch resolution (No → a marker or environment bug; Yes → a genuine gap, proceed to D), the full taxonomy of untrustworthy REDs, the checklist, and worked cases are in **`reference/red-test-robustness.md`**. Read it now.

## D. Fix: apply the documented pattern

Use the **Optimizing the static shell** guide read at the start, following the section matching the blocker instead of duplicating its framework guidance here:

| Blocker | Guide pattern |
| -------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| Stable UI hidden by a broader loading state | [Keep static UI in the shell](https://nextjs.org/docs/app/guides/optimizing-the-static-shell#keep-static-ui-in-the-shell) |
| A layout or page awaiting request-time data too high in the tree | [Push data access down](https://nextjs.org/docs/app/guides/optimizing-the-static-shell#push-data-access-down) |
| New or moved boundaries needing useful, stable fallbacks | [Design loading states](https://nextjs.org/docs/app/guides/optimizing-the-static-shell#design-loading-states) |
| A result safely reusable across requests | [Cache reusable work](https://nextjs.org/docs/app/guides/optimizing-the-static-shell#cache-reusable-work) |

The guide's example covers the common implementation shapes:

- [`params`, `searchParams`, and focused boundaries](https://nextjs.org/docs/app/guides/optimizing-the-static-shell#step-1-move-url-dependent-work-behind-suspense)
- [authentication, `cookies()`, and `headers()`](https://nextjs.org/docs/app/guides/optimizing-the-static-shell#step-2-move-authentication-behind-suspense)
- [cache placement and revalidation](https://nextjs.org/docs/app/guides/optimizing-the-static-shell#step-3-cache-the-reusable-plan-data)

Preserve the route's existing data source, freshness, authorisation, and completed behaviour. Never replace a mutable read with a build-time import to make it look static: cache the existing read when it can be reused, and stream it when it must be computed per request.

If development or a build surfaces another instant-navigation Insight during the refactor, follow [validation as you refactor](https://nextjs.org/docs/app/guides/optimizing-the-static-shell#follow-validation-as-you-refactor) and then the canonical Insight it provides — especially for API-specific blockers such as metadata, viewport, and nondeterministic values.

Reuse the existing loading UI and keep the resulting shell meaningful at every supported breakpoint. An empty fallback is valid only when the resolved component also has no visual footprint.

When the optimisation adds or expands a cache boundary, follow [Revalidating](https://nextjs.org/docs/app/getting-started/revalidating). Where a writer can change the cached data, populate the cache, perform the mutation, and verify the next read returns the updated value: `instant()` proves readiness, not mutation freshness.

Do not reach for `export const instant = false`, weaken the contract, or ship an empty document shell and call it the optimisation.

> **D-gate: phase D is complete when the locked test from phase C passes GREEN under the lock on the production-build rig** — not when the code compiles. That GREEN is the deterministic stop for the fix loop; proceed to E.

If URL-specific content is the only missing instant UI, stop at [Include URL-specific content in the instant UI](https://nextjs.org/docs/app/guides/optimizing-the-static-shell#include-url-specific-content-in-the-instant-ui) and hand off to `next-partial-prefetching-optimizer`.

## E. Parity: only instantness changed

The push-down is a mechanical transform, not a redesign. Afterwards the route must render the same tree, data, ordering, empty and error states, redirects, and interactions as before; the sole observable difference is that the shell now commits instantly. Verify:

- **Same render output.** The moved `await`s compute and return the same values, and after the stream the route shows the same content as the base branch for the test user.
- **Request inputs still work.** Exercise the authentication, cookie, parameter, search-parameter, and data variants the route or rig names.
- **Side effects still fire.** A deferred `redirect()` or `notFound()` still happens at request time; confirm unauthorised and missing-record behaviour. Where an HTTP status must be preserved, account for [streaming status-code behaviour](https://nextjs.org/docs/app/guides/streaming#status-codes).
- **Supported viewports reach the real UI** once the stream completes.
- **Client state survives.** Because layout UI is hoisted into the stable shell rather than swapped on resolve, open menus, scroll position, focus, and input state persist across the stream. See [Preserving UI state](https://nextjs.org/docs/app/guides/preserving-ui-state).
- **Pre-existing failures stay separate.** If the route errors after the change, reproduce it on the base branch; the same failure there is an environment or data problem, not an optimiser regression.

If anything beyond whether the route is instant changed, reduce the refactor.

## F. Differential

Revert only the fix and expect RED; re-apply it and expect GREEN; link both runs (`reference/red-test-robustness.md`). Every contract meant to distinguish the optimisation must be RED after the revert and GREEN after the re-apply. On a deployed rig, confirm each run is live (LIVENESS, phase A) before trusting its colour.

After the final re-apply, run the complete in-scope command from the rig. A filtered subset, a merely written command, or a suite with a required test skipped is not a final GREEN.

## G. Review: the PR checklist

A green final state means nothing if the RED was never trustworthy. Confirm the test-trustworthiness items from the robustness checklist (`reference/red-test-robustness.md`), then require these PR-specific items:

- [ ] **Differential shown** — RED without the fix, GREEN with it, runs linked.
- [ ] **Parity confirmed (E)** — same content, redirects, and state.
- [ ] **Mutations verified where applicable** — after populating any cache whose data can be updated, a mutation test confirms the next read returns the expected data.
- [ ] **Freshness preserved** — new cache scopes follow the data's existing or explicitly chosen lifetime.
- [ ] **Existing loading UI reused (D1)** — no new page-mirroring skeleton.
- [ ] **Shell matches the real render at supported viewports (D2)**.
- [ ] **Baseline removed** — only the locked test from C remains.

**Stop condition for the whole workflow:** the locked test from C is GREEN on the rig, the differential (F) holds, and every item above is checked. Until all three hold, the work is not done.

## Driving the navigation in tests

- **Soft navigation** means driving a real `<Link>` click. **Initial load** means `page.goto()` inside `instant()`, with the `baseURL` option. Never substitute `goto` for a soft-navigation verdict; the two contracts can differ (`test-template.md`).
- With parallel routes, only the slots that change re-render on a soft navigation, and client-rendered navigation UI does not re-render at all. Do not chase a slot the navigation never touches. See [Loading and Error UI with Parallel Routes](https://nextjs.org/docs/app/api-reference/file-conventions/parallel-routes#loading-and-error-ui).

## Files

- `rig-template.md` — phase 0: production build, test context, navigation contract, and unattended-loop discovery.
- `test-template.md` — the shipped `instant()` specs for both navigation types (phase C), and the delete-before-PR baseline scaffold (phase B).
- `reference/red-test-robustness.md` — the C-gate and phase F: the taxonomy of untrustworthy REDs, the checklist, the differential recipe, the vacuous-pass failure mode, and worked cases.

## After optimisation

Once the target routes are instant, check whether the app has already adopted Partial Prefetching — `partialPrefetching: true`, or the relevant destination still using `prefetch = 'partial'` during an incremental rollout. Make the check mechanically:

```bash
rg -n "partialPrefetching|prefetch\s*=\s*['\"]partial['\"]" --glob 'next.config.*' --glob 'app/**' --glob 'src/app/**'
```

`partialPrefetching: true` in config means global adoption. If only `prefetch = 'partial'` matches, treat those destination segments as adopted during an incremental rollout and keep checking any other target routes.

- **Already adopted:** when the requested instant UI is URL-specific and the destination App Shell is already instant, continue with `next-partial-prefetching-optimizer`, which owns the per-link value and cost decision.
- **Not adopted yet:** recommend [`next-partial-prefetching-adoption`](https://github.com/vercel/next.js/tree/canary/skills/next-partial-prefetching-adoption). That skill moves the app onto the better prefetching model: shared App Shell prefetches by default, fewer duplicated full-prefetch requests for visible links, a link audit for existing `<Link prefetch={true}>` usage, and optional per-link prefetching only where URL-specific content justifies the extra server work.
