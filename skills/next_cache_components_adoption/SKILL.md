---
name: next-cache-components-adoption
description: >
  Switch Cache Components on in a Next.js app and work through the blocking
  routes it exposes. Use when enabling, adopting, or migrating to Cache
  Components, flipping the `cacheComponents` flag, facing a flood of
  blocking-prerender or instant-validation errors, running the
  `cache-components-instant-false` codemod, or deciding between opting routes
  out with `export const instant = false` and fixing them where they stand.
metadata:
  opencode/autoinvoke: true
---

# Adopting Cache Components in Next.js

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Turn Cache Components on and walk the app to a passing build. This skill sequences the work; the per-error recipes live in the dev overlay's fix cards and the build's terminal output. The [migrating to Cache Components guide](https://nextjs.org/docs/app/guides/migrating-to-cache-components) is the canonical reference for the concepts and per-API recipes applied here — consult it whenever a step invokes a pattern (`"use cache"`, `cacheLife`, `<Suspense>` placement, and so on) and the full explanation is wanted.

## Prerequisites

- **An App Router project.** Cache Components is an App Router feature; `cacheComponents: true` does nothing for `pages/` routes. A project with a `pages/` or `src/pages/` tree but no `app/` or `src/app/` tree means stopping and telling the user: Pages → App migration is its own project, outside this skill. A hybrid app with both trees is fine — the flag affects the `app/` routes, while `pages/` routes are untouched and need no opt-outs.

- **A resolved app directory.** Locate `next.config.{js,ts,mjs,cjs}` first: that is the project root, and an agent invoked from a subdirectory would otherwise test for `app/` against the wrong `cwd` and find nothing. Look for `app/` and `src/app/` beneath it, and treat every command and glob in this skill as relative to whichever exists. If both exist, Next.js builds `app/` and never looks at `src/app/`, leaving its routes shadowed and unbuilt — tell the user and ask which tree to migrate rather than choosing.

- **An app that runs.** Verification happens against `next dev` and a browser, so the app must boot. If it reads a database or required environment at import time — an `env.ts` throwing on a missing `DATABASE_URL`, say — confirm it actually starts, with the real environment or with local data you stand up, before step 1. Adoption cannot be verified against an app that will not run.

- **Next.js 16.3 or later.** That release carries the pieces relied on here: top-level `cacheComponents`, `export const instant`, the dev-overlay instant-navigation validation warnings, and the `cache-components-instant-false` codemod. If `next --version` reports below 16.3, upgrade first:
  - `npx @next/codemod@latest upgrade latest` applies the version-to-version codemods.
  - Read the relevant [version upgrade guide](https://nextjs.org/docs/app/guides/upgrading) — [Version 16](https://nextjs.org/docs/app/guides/upgrading/version-16), for example — for whatever the codemod does not cover.

- **No incompatible config keys.** With `cacheComponents: true`, any file still exporting `dynamic`, `revalidate`, or `fetchCache` errors. Inventory those exports before running the codemod, then follow the [migration guide's per-key sections](https://nextjs.org/docs/app/guides/migrating-to-cache-components); the guide is the source of truth for translating each value, and the `cache-components-instant-false` codemod does not remove these configs.

- **`experimental.dynamicIO` is fatal.** It was renamed to top-level `cacheComponents`, and the old key now aborts before any build can run — remove it, or replace it with `cacheComponents: true`, first. `experimental.useCache` remains accepted as a deprecated alias but is redundant once `cacheComponents: true` is set; remove it for clarity.

### Notes before starting

- **There may be no passing baseline before the flag.** An app already using `"use cache"` errors pre-flag with `please enable the feature flag cacheComponents`. Enabling the flag is therefore the first move — in Incremental, before the codemod; in Direct, before fixing routes — never something done after achieving a passing build. Say so in the starting summary so it does not read as a regression.

- **Existing caches can stay.** Follow the migration guide's [`fetch` and `unstable_cache` sections](https://nextjs.org/docs/app/guides/migrating-to-cache-components#fetch-cache-options); do not rewrite them merely to enable Cache Components.

- **Offline docs exist.** Guide links have offline copies under `node_modules/next/dist/docs/` (bundled since Next.js 16.2), with directories numbered for ordering — `node_modules/next/dist/docs/01-app/02-guides/migrating-to-cache-components.md`, for instance. When the numbered prefix cannot be predicted, `find node_modules/next/dist/docs -name '<slug>.md'` resolves it. The `/docs/messages/*` error pages are not bundled.

- **Older versions without bundled docs:** suggest `npx @next/codemod@latest agents-md` to the user before starting. It downloads a version-matched copy to `.next-docs/` and writes an index into `AGENTS.md`. Because it touches files in their repo, ask first and run it only if they want it.

## The shape of the work

One loop drives everything: walk the route tree top-down, one feature at a time, adopting each route against `next dev` plus a browser. The build is a final check per feature, not the working surface.

Step 1 decides whether every route is opted out of validation first, or routes are fixed as you go. The loop is identical either way:

- **With a quiet pre-step (Incremental):** run the codemod, fix what it cannot, and fully migrate routes that previously required static rendering. The rest keep their opt-outs for follow-up PRs.
- **Without one (Direct):** enable `cacheComponents` and start the loop on whatever the build flags first. Same loop, but every fix sits on one branch until adoption completes.

The per-route success bar never changes: **the dev loop reports no errors AND `next build` passes**. Check in with the user after every feature; suggest a commit, but never make one without their confirmation. Expect most of the time to go into the loop, not the pre-step.

## Background: what "blocking" means

`cacheComponents: true` requires every route to be prerenderable. A route reading request-time data outside `<Suspense>` is "blocking" and fails the build. `export const instant = false` marks a route as allowed to block, clearing it in both dev and build; on a layout it covers the whole subtree during the build, though client navigations still validate each descendant segment individually. Reads inside a [`"use cache"`](https://nextjs.org/docs/app/api-reference/directives/use-cache) function count as cache boundaries, not blocking reads.

When a fix introduces `"use cache"`, follow the Caching guide on [choosing a data-level or UI-level boundary and setting its lifetime](https://nextjs.org/docs/app/getting-started/caching#usage) and on [revalidating after mutations](https://nextjs.org/docs/app/getting-started/revalidating). Reach for the [`use cache` cache-key reference](https://nextjs.org/docs/app/api-reference/directives/use-cache#cache-keys) when the result varies by arguments or captured values. Whenever a fix introduces `<Suspense>`, follow the Streaming guide's [granular streaming pattern](https://nextjs.org/docs/app/guides/streaming#granular-streaming-with-suspense) and its [guidance for preventing CLS](https://nextjs.org/docs/app/guides/streaming#cls-cumulative-layout-shift).

Three classes of blocker appear, usually in this order:

1. **Request-time reads** — `cookies()`, `headers()`, `await params`, `await searchParams`. All four block when awaited at the top of a page or layout. `params` and `searchParams` are often missed because they are not framed as "request data" the way cookies and headers are. The fix pushes the read into a `<Suspense>`-wrapped child; for `params` and `searchParams`, forward the promise into the child and await it there instead of awaiting at the page top.
2. **Synchronous IO at module or render time** — `new Date()`, `Date.now()`, `Math.random()`, `crypto.randomUUID()`. These fail the build even with `instant = false`; the opt-out does not suppress them. In a shared layout they block every route beneath it, and the codemod cannot fix them. After running it, use each build error and its linked documentation to decide which reported calls to translate by hand (see the incremental pre-step).
3. **`"use cache"` files that read request data.** A file with a top-level `"use cache"` directive cannot export `instant`; combining the two errors with `Only async functions are allowed to be exported in a "use cache" file.`, meaning the directive was wrong for that route. Remove it before running the codemod.

## Working surfaces

### Finding blocking routes

Prefer `next dev` over `next build` while working.

- **`next dev` is the working surface.** Visit a route and its blocking errors appear in the dev overlay with full stack traces and fix cards linking the per-error docs. Work one route at a time; errors do not accumulate in one place. The route still returns HTTP 200, so read the overlay (or `.next-dev.log`), not status codes. A cleared overlay is half of calling a route clean; browser verification and a passing build for that route are the other half.
- **`next build` is detection only.** It is `next dev`'s authoritative check, not its replacement: the last gate on each feature in the loop, and the final verification across the whole app. In Incremental it also confirms the pre-step — codemod opted every route out, no shared layout still carrying a sync-IO blocker — before that PR ships. Do not reach for the build instead of the dev loop while working a route; a passing compile says nothing about what landed in the static shell versus what streamed. By default the build stops at the first blocking route, making it poor for sizing the work. Two flags help while iterating: `--debug-build-paths` builds only the routes named, as comma-separated glob patterns of file paths relative to the project root (`--debug-build-paths="app/admin/**/page.tsx"`, not URL paths; `--debug-build-paths="app/(marketing)/about/page.tsx"`, not `/about`; `--debug-build-paths="app/admin"` matches nothing and silently builds zero routes), and `--debug-prerender` disables the early exit so the build continues past the first prerender failure, reports every blocking route, and prints a fuller stack trace naming the originating file and line.

Every blocking error has a docs page — open it. Both the dev overlay and the build terminal print a `https://nextjs.org/docs/messages/<slug>` link with each error, and that page holds the canonical recipe; the inline message is only a summary. Fetch the link for every distinct error encountered, even when the pattern looks familiar: recipes evolve, and one error class can have different correct fixes depending on what the route reads. Never improvise from the inline message alone. (`/docs/messages/*` pages are not bundled offline; without network, fall back to the per-API guides under `node_modules/next/dist/docs/` and note the limitation when reporting back.)

### Verifying each fix at runtime

A passing build or a cleared overlay does not prove the route behaves: Cache Components is a runtime concern, a static shell with streamed data. Verify after every fix, not only at the end, in this preference order:

1. **[`next-dev-loop`](https://github.com/vercel/next.js/tree/canary/skills/next-dev-loop) — strongly preferred.** It cross-checks `/_next/mcp` against the live browser via `agent-browser`, surfacing compile and runtime issues in one pass, with richer diagnostics (React tree, suspense boundaries, console and network) than poking at `next dev` by hand.

   Install it before starting the loop; do not wait for something `next dev` alone cannot explain. It ships alongside this skill, so check whether it is already available and install only if not:

   ```bash
   npx skills add https://github.com/vercel/next.js/tree/canary/skills/next-dev-loop
   ```

   The skill states its required `agent-browser` version and walks through it.

   **It requires Turbopack.** If `package.json`'s `dev` script passes `--webpack`, flag that to the user and ask whether there is a reason to stay on webpack. If not, switch to Turbopack, the Next.js 16.3+ default. If they want to keep webpack, skip the install and use the build-only loop instead.

   No permission is needed to install `next-dev-loop` itself — it is a tool, like a dev dependency. With a user present, briefly say it is being installed for verification. In a non-interactive run (CI, dashboard, sandbox), install without asking; "can't prompt the user" is not a reason to skip. The only legitimate skips are real technical blockers: no network, no npm, a read-only filesystem, a stated no-new-deps policy, or a webpack-only dev script. If skipped, name the specific blocker in the final report.

2. **A browser you can drive yourself** — Playwright, `agent-browser` directly, any browser-automation tool — only when `next-dev-loop` is genuinely blocked. The framework-side checks (`/_next/mcp`) are missed, so DOM assertions alone do not catch every regression; be more cautious about what counts as "verified".

3. **Build-only**, when no dev server can run at all. `○ (Static)` routes without `<Suspense>` are fully verified by the build, since nothing streamed. `◐ (Partial Prerender)` routes are only shell-verified — flag them when reporting back.

4. **No tooling at all:** ask the user to run the dev server or build and report what they see, or hand off the milestone reached.

## Step 1: choose a strategy

Ask the user in terms of the PRs they want, not the size of the job, and never use the internal labels (Incremental, Direct) with them — those are scaffolding. For example: _"Do you want me to first open a PR that turns on Cache Components and opts every route out of validation, then handle the actual route adoptions feature-by-feature in follow-up PRs? Or do everything on one branch?"_ Even on a tiny app the incremental path has value: a review-sized PR, revertibility, and `// TODO: Cache Components adoption` markers doubling as the work queue for the next session. Do not pick on their behalf.

With no user to ask, default to **Incremental** and document the choice. Honour an explicit choice in the request: a user asking to migrate incrementally *and* to complete the migration gets the incremental checkpoint established and verified first, then the remaining routes in the same task. "Complete" sets the stopping point; it does not change the strategy.

- **Incremental** — the quiet pre-step, then the loop. Run the codemod to opt every page and layout out of validation, get the build passing, stop and check in (see the end of the pre-step), then enter step 2's loop and ship each feature as a follow-up PR.
- **Direct** — skip the pre-step, enable `cacheComponents`, and go straight to step 2's loop, where the build's blocking routes form the work queue.

### The incremental pre-step

Before invoking the codemod, grep for `^export const (revalidate|dynamic|fetchCache)` across the app directory and follow the migration guide for every match. Mark routes using `dynamic = 'force-static'` or `dynamic = 'error'` for full migration in this PR; the codemod does not remove incompatible configs.

The codemod refuses to run on a dirty working tree. Commit or stash unrelated work first, or pass `--force` to let its edits land alongside your WIP. A common false positive: after a recent Next.js upgrade, `package.json` and the lockfile are already dirty — commit those first.

```bash
npx @next/codemod@latest cache-components-instant-false ./app
```

Pass the app directory resolved under Prerequisites. A wrong path is not an error — it reports `0 ok` and exits `0` — so read the file count and treat zero as a failed run, not an adopted app.

The codemod inserts `export const instant = false`, with a `// TODO: Cache Components adoption` comment, into every `{page,layout,default}` file under that directory, skipping files that already declare `instant` and any module marked `"use client"` or `"use server"`. Then set `cacheComponents: true`. The TODO comments become the loop's work queue.

If the codemod is unavailable — an older `@next/codemod`, a sandboxed environment, an offline run — reproduce it by hand. For every `{page,layout,default}.{js,jsx,ts,tsx}` in the app directory that is not `"use client"` or `"use server"` and does not already declare `instant`, insert this after the imports:

```ts
// TODO: Cache Components adoption. Refactor this route so this opt-out can be removed.
// See: https://nextjs.org/docs/app/guides/migrating-to-cache-components
export const instant = false
```

Opting out every segment, not only the root, is deliberate. Resolution is top-down and first-explicit-config-wins: the highest `instant = false` decides the whole subtree. With an opt-out on every segment, removing one segment's opt-out validates only that segment while descendants keep theirs and stay passing. Had only the root been opted out, removing it would re-arm validation for the entire app at once. For the same reason, remove opt-outs top-down — root layout first, then descend. Removing a leaf's opt-out accomplishes nothing while an ancestor still holds one.

Remove the opt-outs from the previously static routes and any shared segments masking their validation, resolve their errors, and confirm they still prerender. A cached data call alone does not prove a route remains static.

Next, run `next build` to surface blockers the codemod could not handle. The build is the proof, not the codemod run: a shared layout calling `new Date()` or `Math.random()` directly still fails regardless of opt-outs. If the normal build reports a sync-IO error without locating the call, rerun that route with `next build --debug-prerender --debug-build-paths="app/path/to/page.tsx"`. For each sync-IO error reported:

1. **Sync-IO at module/render time.** Locate it from the route, originating file and line, and `/docs/messages/` link in the build output. If needed, grep the whole repo for `new Date()`, `Date.now()`, `Math.random()`, and `crypto.randomUUID()` — not only `app/**/layout.{js,jsx,ts,tsx}`, since the read may live in any component a layout imports. Leave unreported matches unchanged. Apply the appropriate option from the linked error page, and above any temporary boundary introduced purely to unblock the build, add:

   ```tsx
   // TODO: Cache Components adoption. Added to unblock the build: remove this boundary to re-trigger the error and review the documented options.
   ```

   It shares the `TODO: Cache Components adoption` prefix with the codemod's comments, so the check-in grep finds both. Removing the boundary makes the error fire again with its fix cards — the same motion as removing an opt-out in the loop.

After each fix, rerun the scoped build when available, then `next build` again to find the next blocker, repeating until the normal build passes.

Once it passes, confirm every deferred route is still covered by an opt-out and no shared opt-out covers a previously static route. If the app has no previously static routes and the root layout remains deferred, confirm it received an opt-out (`grep -n "export const instant" <app dir>/layout.*`). The root layout renders every route, framework routes like `/_not-found` included, so if it was missed, add `export const instant = false` by hand.

Synthetic routes like `/_not-found` have no user file: when they block, fix the root layout's opt-out, not the synthetic route. Client Components (`"use client"`) receive no opt-out — exporting `instant` from them is a build error — yet they are a frequent blocker. The high-frequency case is a client component in the root layout's nav or header calling `usePathname()` or `useSearchParams()`: it blocks *every* dynamic route with `blocking-prerender-client-hook`, while static routes pass because the pathname is known at prerender, masking it until a dynamic segment is reached. That is not an ancestor-data fix; follow the [error's docs page](https://nextjs.org/docs/messages/blocking-prerender-client-hook) for the `<Suspense>` recipe. Only when a client route blocks on *server* data is that data fixed in its ancestor.

### End of the pre-step: check in

Incremental only — the pre-step is the shippable PR. Record the passing checkpoint before starting step 2, and unless the user already asked to continue through the full migration in the same task, stop and check in. Speak their language: no "Incremental" or other internal labels, just adoption, PRs, and what the app does now. Tell them:

- **What you did:** turned on Cache Components, ran the codemod, migrated the previously static routes, fixed the remaining blockers, confirmed the build passes.
- **What changed:** previously static routes still prerender; other pages and layouts keep a `// TODO: Cache Components adoption` opt-out.
- **What to sanity-check:** previously static routes stay fully prerendered and prefetchable, and request-specific data on deferred routes remains request-specific.
- **The question:** "Want to open this as its own PR before we start adopting Cache Components route by route? Or keep going on this branch?" Then wait for the answer.

If the user already asked for the migration to be completed, continue after recording the checkpoint instead of asking again.

### The direct path

Set `cacheComponents: true` and move to step 2. The build's blocking routes are the work queue.

## Step 2: the inner loop, one feature at a time

A "feature" is a single product surface — `app/settings/profile/**`, `app/posts/[slug]/**` — not a whole top-level area like `app/dashboard/**`. Finish one end to end before starting the next.

Within a feature, walk top-down: layouts before pages, root layout first. Removing a layout's opt-out before its descendants' exposes the layout's own blocking reads. (In Direct there are no opt-outs to remove — fix each failing route, removing any hand-written ancestor opt-out that shadows it first.)

A passing build mid-walk does not mean the layout is clean. Removing a layout's opt-out while descendant pages keep theirs leaves the build green, because each page shadows the inherited validation; the layout's actual blocking reads surface only once nothing below shadows them. Never call a feature done at the layout boundary.

Use the with-a-browser loop unless a browser is genuinely unreachable. The `next-dev-loop` skill is the source of truth for what counts as "browser available" and how to install it.

### The loop with a browser (preferred)

Per route:

- Remove the opt-out (Incremental) or target the failing route (Direct).
- Reload in dev. Overlay clean? Move to verification. Still red? Fix it.
- To fix: fetch the docs page linked from the error (`https://nextjs.org/docs/messages/<slug>`) and apply its recipe. The inline overlay text is a summary; the docs page is the source of truth.
- Verify in the browser: the visible content on first paint is what the shell was meant to contain — not stuck on a fallback, not everything silently streaming out of an empty shell.
- Re-check siblings whenever the fix touched shared code such as a layout or sidebar component. A shared-shell change can fix the current route and break a sibling.

### The build-only loop (fallback)

For when no browser can be driven — CI, a sandbox, no `next dev` running and none startable. The signal is weaker: it confirms the build passes and the route prerenders, not what ended up in the static shell versus streamed.

Per route:

- Remove the opt-out (Incremental) or target the failing route (Direct).
- Rebuild with `--debug-build-paths app/<route>/**` for that route alone, or `--debug-prerender` for a full build that continues past the first failure. Passing? Move on. Still blocking? Fix it.
- Fix from the error's docs page (`https://nextjs.org/docs/messages/<slug>`), applying its recipe.
- Re-check siblings if shared code changed.
- Flag the route as build-only-verified when handing the feature off. Every `◐` route still needs a browser pass before the feature is done.

### Loop notes

- The three blocker classes are easy to miss when fixing in place. Caching a downstream fetch (`getThing(id)`) does not clear an `await params` at the top of the page body; push the param promise into the `<Suspense>`-wrapped child.
- Ambiguous calls are user check-ins, not agent judgement. When the right fix is unclear, the blocking code looks security-sensitive, or the user might want the route to keep blocking deliberately, read [references/per-page-decisions.md](./references/per-page-decisions.md) before editing. Show the route while asking, using `next-dev-loop`'s browser handoff with a screenshot as fallback: "Should this stay blocking?" is far easier to answer while looking at the page than at a file path.
- Do not narrate the refactor with comments. The only comment the codemod — or you — should leave is `// TODO: Cache Components adoption` on opt-outs, alongside the user's existing comments. Do not annotate every `<Suspense>` boundary or `"use cache"` call with what it does; the code says that. A comment is warranted only when the *why* is not clear from the code, such as a deliberate Block with its reason.
- When many routes share one mechanical fix, verify a single representative route first. Then batch disjoint route groups under the same recipe and run the shared build and browser checks together.

Keep a todo list of the feature's routes. When every route in the feature is clean, move to step 3.

## Step 3: verify the feature

Before checking in with the user:

- `next build` completes with no blocking-route errors.
- No bare TODOs remain in the feature: `grep -rn "TODO: Cache Components adoption"` finds both the codemod's opt-out comments and the pre-step's sync-IO unblocks. Any surviving `instant = false` is a deliberate, documented Block, its comment rewritten to state the reason (see [references/per-page-decisions.md](./references/per-page-decisions.md), "when to leave a Block in place"). Any surviving `await io()` or `await connection()` has been reviewed and kept on purpose, not left over from the pre-step.
- Every route has been visited in the browser: the static shell renders first and each `<Suspense>` fallback resolves to real content. Capture both states where possible — the fallback mid-stream and the final paint — as a streaming-experience demo for the user, throttling the network if streaming is too fast to observe.
- After populating any new cache whose data can be updated, a mutation check confirms the next read returns the expected data.
- If runtime verification fails, reproduce the same route on the pre-adoption branch or with its opt-out restored. A failure that already exists is an environment or data problem, not an adoption regression.

Then check in, in the user's language — no "feature-by-feature loop" or other internal labels, just the feature adopted and what the user will see:

- **What you did:** which routes were touched, and the user-visible result per route ("the post page now streams the article body behind a skeleton while the layout stays static", for example).
- **What changed:** opt-outs removed, fallbacks added, caching boundaries introduced.
- **Show, don't tell.** Use `next-dev-loop`'s browser handoff to drive the route live through static shell → fallback → final content. If live presentation is unavailable, attach the before/after screenshots captured.
- **The click-through:** a short table of the feature's routes — the URL to open and what to look for (what renders instantly, which fallbacks appear, what streams in) — so the user can verify each one.
- **The question:** "Want to open this feature as a PR and move on to the next, or stop here?" Then wait.

**Trivial features may skip the check-in.** If adopting a feature meant only removing its `// TODO: Cache Components adoption` opt-out — no `<Suspense>` added, no `'use cache'` introduced, no render-order change — the user sees nothing different. Move to the next feature without stopping, mentioning it in passing at the next check-in.

When the loop has covered every feature — every remaining `instant = false` under a reason comment, `grep -rln "TODO: Cache Components adoption" app` returning nothing — point the user at the further reading if they want to push the experience further, or stop and ship.

### Reading the route-table glyphs

`ƒ` → `◐` is where adoption usually lands. `◐ (Partial Prerender)` means a static shell prerenders while request-time content streams in: the goal state for any route reading `cookies()`, `headers()`, `params`, or `searchParams`. Some routes legitimately stay `ƒ` when they do request-time work through a documented escape hatch — a layout using `await connection()`, say. Such a page is no longer *opted out*; it is genuinely dynamic. Do not remove the escape hatch merely to chase a `◐`. The inverse also holds: `instant = false` does not force a route to be `ƒ`. The glyph reflects what the route does at prerender time, not which validation knobs it exports.

`◐` says a shell exists, not what is in it. A `<Suspense>` boundary placed too high — wrapping the entire page body, or `<Suspense fallback={null}>` around the article content — pushes visible content out of the static shell into the streamed payload, yet the build still reports `◐` because *some* shell prerendered, often only `<html><body>` with framework markup. The route table cannot reveal the shell's contents; a browser can. If the shell is empty and everything streams, pull the `<Suspense>` boundary down closer to the actual dynamic read.

## Further reading

Optional follow-on work, living in the docs. Link the user to it and let them decide; do not walk it through inside this skill.

- [Sweep for more instant navigations](./references/dev-only-validations.md) — an optional follow-up once adoption is done, never a requirement. A passing build is not the last word: dev validates every route on each page load, simulating both page loads and client navigations, catching what the build's first-error exit and descendant shadowing skipped. Offer it as the smaller path to instant navigation for a user who does not want Partial Prefetching. Adopting Partial Prefetching (below) runs the same kind of loop and meets these insights anyway, so recommend both and let the user pick which, or whether. The reference contains the loop to execute.
- [`next-partial-prefetching-adoption`](https://github.com/vercel/next.js/tree/canary/skills/next-partial-prefetching-adoption) — the follow-up skill adopting Partial Prefetching: it enables `partialPrefetching` and audits every `<Link prefetch={true}>` against a decision table, or adopts incrementally with the flag off, driven by the `instant-link-prefetch-partial` insight. It sequences the work as this skill sequences Cache Components, but its insights are dev-only, making it a browser click-through rather than a build loop. Recommended after instant navigation, since those fixes feed directly into how much of each route the shell can prefetch. Concepts live in the [Adopting Partial Prefetching guide](https://nextjs.org/docs/app/guides/adopting-partial-prefetching).
- [Prevent regressions with e2e tests](https://nextjs.org/docs/app/guides/instant-navigation#prevent-regressions-with-e2e-tests) — the `@next/playwright` [`instant()`](https://nextjs.org/docs/app/api-reference/file-conventions/route-segment-config/instant#testing-instant-navigation) helper asserts on the UI available immediately on navigation, so regressions surface in CI. Recommend it once a route is instant: `next-dev-loop` confirms it *now*; an `instant()` test keeps it that way.
- [`next-cache-components-optimizer`](https://github.com/vercel/next.js/tree/canary/skills/next-cache-components-optimizer) — a separate skill growing each route's static shell so more of the page prerenders and less streams in. Pure optimisation, not part of adoption.
