---
name: figma-implement-motion
description: Translate Figma motion and animation into production-ready application code. Use when implementing animation/motion from a Figma design — "implement this motion", "add animation from Figma", "animate this component", a Figma URL whose node is animated, or `get_design_context` returning motion data or pointing at `get_motion_context`.
disable-model-invocation: false
metadata:
  opencode/autoinvoke: true
---

# Implementing Figma motion in code

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## Overview

Figma animations and transitions become runnable code here — motion.dev, CSS keyframes,
or whatever framework library fits.

Motion surfaces through two tools:

- `get_motion_context` — the authoritative motion tool: the complete animated-node
  inventory, precomputed snippets (CSS `@keyframes` and motion.dev), fallback keyframe
  bindings where snippets are unavailable, and recursive timeline coordination hints
  (`timelineCohorts`). **Source of truth for animation data and for which node IDs animate.**
- `get_design_context` — the design's **structure**: layout, sizing, assets, styling, Code
  Connect hints, screenshot context, and sometimes **motion placement markers** on animated
  elements (`data-node-id`; on split nodes, `data-motion-keys` / `data-motion-wrapper-for`
  / `data-motion-transform-template`). An animated node may appear as a plain element
  (`div`, `p`, `span`) or a motion element (`motion.div`); animation values are never inlined.

**Node id links the two, and that link is the whole workflow.** `get_motion_context` says
which nodes animate and supplies keyframe values, easing, timing and snippets;
`get_design_context` says what those nodes look like and where they sit. For each node in
`get_motion_context.nodes`, find the matching `data-node-id` in design context and merge
the motion into that structure — adding or wrapping a `motion.{tag}` where the structural
element is plain. Where design context reused a Figma component, the motion node may carry
`fallbackNodeId`; it's a fallback only, after the exact `nodeId` has been tried.

## Boundaries

- This skill is for motion code landing in the user's repository.
- Creating or editing animations inside Figma itself belongs to
  [figma-use](../figma-use/SKILL.md).
- Coverage is **animations** as `get_motion_context` emits them — snippets plus fallback
  keyframe tracks, preset-authored motion resolved into those forms included. Broader
  interactive variant flows may still need product-specific state handling in code.

## Prerequisites

- Figma MCP server connected and reachable
- Node ID parsed from the user's Figma URL:
  `https://figma.com/design/:fileKey/:fileName?node-id=1-2` — `fileKey` is the segment
  after `/design/`, `nodeId` the `node-id` query value (e.g. `42-15`)
- A target codebase; output format adapts to its stack
  (see [Framework recommendations](#framework-recommendations))

## Which tool for what

| Situation | Tool | Why |
|---|---|---|
| Static structure, assets, styles, Code Connect, visual layout | `get_design_context` | Component/page code reference and asset URLs for placing animated nodes |
| Animation data for any node | `get_motion_context` | Purpose-built; source of truth for timing, easing, snippets, keyframes |
| Node carries motion markers (`data-motion-keys`, `data-motion-wrapper-for`) | Markers for split *placement*, `get_motion_context` for *values* | Markers say which tracks go on which element; keyframes/easing/timing and the inventory come from motion context |

`get_motion_context` takes `recursive: true` (capped at 500 nodes) for descendants' motion
in one call.

## Workflow

### Step 1: static design context in hand

```
get_design_context(fileKey=":fileKey", nodeId="<node-id>")
```

Already called for this node? Reuse the output. Otherwise call it now, normally.

It's the **structure of record** — hierarchy, sizing, styling, assets, Code Connect hints,
screenshot context, any motion placement markers (Step 3). The animated-node inventory and
values come from `get_motion_context` (Step 2).

### Step 2: authoritative motion data

```
get_motion_context(fileKey=":fileKey", nodeId="<node-id>", recursive=true)
```

One entry per animated node:

- `codeSnippets` — pre-generated CSS `@keyframes` and motion.dev strings. **Use directly**;
  never regenerate from fallback track data.
- `textAnimations` — always implemented. Snippets present as well? Apply both; the
  snippet doesn't replace `textAnimations`.
  - Timing from `derivedTimingInfo`: each group starts at
    `startMs + orderPosition * staggerStepMs`, plays for `groupDurationMs`. `startMs`
    already includes `delayMs` — don't add it again. `presetDurationMs` spans the whole
    staggered sequence, not one group.
  - `orderPosition` derives from `grouping` and `order`, not always character index
    (`CENTER_OUT` starts symmetric pairs together). Milliseconds become seconds for
    Motion.dev; the supplied easing — springs included — fits inside `groupDurationMs`.
- `keyframeBindings` — bound keyframe tracks, preset-derived motion resolved into track
  data included; fallback only, present when both snippet formats are missing.
- `motionSummary` — natural-language description, one line per field, **only when there's
  no snippet** (bindings-only motion codegen couldn't express as CSS/motion.dev). Build
  from it when present; ignore it when a snippet exists.
- `fallbackNodeId` — optional match for componentized design context. An instance-qualified
  id like `I4005:6111;30:8005` may render in D2R as the reusable component body under the
  backing component id, e.g. `4002:3957` — that's the `data-node-id` to try when exact
  `nodeId` lookup fails.

Recursive responses add `timelineCohorts` — a **top-level** array (not per-node) of nodes
sharing one timeline: `{ rootNodeId, durationMs, loopMode: 'once' | 'loop' | 'boomerang',
memberNodeIds[] }`. Coordinated multi-node motion runs all `memberNodeIds` from one shared
lifecycle using `durationMs` (÷1000 for seconds) and `loopMode`; timing is never inferred
from sibling order.

Details that matter:

- With a snippet present, `motionSummary`, `timelineDurationMs` and `transformOrigin` may
  be omitted to shrink the payload — duration and transform-origin already ride in the
  snippet (motion.dev `duration` / `style={{ transformOrigin }}`, CSS `animation` /
  `transform-origin`), and the cohort carries `durationMs`. A missing field never means
  "no animation".
- Recursive responses dedupe exact duplicate snippets; one may be replaced by a comment
  pointing at the first node with identical motion. Reuse that component, variant, class
  or constants — don't write a second animation.
- CSS vs motion.dev snippet choice is inferred from `clientFrameworks`; one format only
  means adapt it to the user's stack, not that the other failed.

### Step 3: merge structure and motion

- Start from `get_motion_context.nodes`, not from visible `motion.*` tags in static JSX.
  **Every returned node animates.** Match by exact `nodeId` / `data-node-id` first; only
  with no exact match, try `fallbackNodeId` / `data-node-id`; node name/type and
  screenshot position are the last resort.
- **Exact id beats `fallbackNodeId`.** The fallback points at the backing component id D2R
  may emit inside a reusable component, shared by every instance. Exact `nodeId` present
  in design context → motion goes there, fallback ignored. Root-instance animation depends
  on this: one instance rotating or moving differently from its siblings must not animate
  the shared component body and every instance with it.
- **Motion lands on the matching structure, keyed by `data-node-id`** — but that element is
  the structural anchor, not always the final DOM node receiving motion. Snippet shape and
  placement markers decide: exact element, wrapper, inner element, or inlined SVG path.
  Design context may emit `motion.{tag}` with values stripped, or a plain element (`div`,
  `p`, `span`, component root). Plain element, snippet targeting it → convert to the right
  `motion.{tag}` or add a motion wrapper, preserving text, children, classes/styles,
  attributes and `data-node-id`. Worked examples:
  [references/examples-and-anti-examples.md](references/examples-and-anti-examples.md).
- **Componentized child motion usually matches by fallback.** An instance extracted into a
  reusable React component holds backing component ids (`4002:3957`) in its body while
  motion context reports live instance ids (`I4005:6111;30:8005`): find the component-body
  `data-node-id` via `fallbackNodeId`, keeping motion scoped to the instance being
  implemented. Multiple instances, one with different root motion → exact id matching keeps
  that motion separate.
- Split nodes carry `data-motion-keys` / `data-motion-wrapper-for` — see interleaved
  transforms below.
- **`display: contents` wrappers stay — unless the group itself animates.**
  Layout-transparent groups arrive as `contents` (Tailwind `contents`), usually with a
  dead `absolute`/`inset-[…]` beside it (inert on a `contents` box). Static group: keep
  `display: contents`, children positioning against the nearest real ancestor — turning
  the wrapper's `inset` into a positioned box reparents children into something smaller,
  rendering them too small and shifted inward. Animated group: `display: contents` can't
  carry a transform, so it becomes a real positioned wrapper holding the group motion.
  Load [references/gotchas.md](references/gotchas.md) before implementing that case.
- **`get_motion_context` is the complete inventory.** Animated nodes can render as plain
  elements — component instance roots (positioning `<div>`), text (`<p>`), masks — still
  carrying `data-node-id`. Walk every motion node; apply motion to the matching element,
  wrapping or converting as needed. An animated node with no element at all (animated mask
  flattened into a static `mask-image`) is never dropped silently: leave
  `// TODO: <nodeId> motion unsupported` and call it out in the summary.
- Motion node missing from static JSX → add the element representing it. Design-context
  code is a reference, not a complete animation inventory.
- Design vs motion context conflict (timing/easing/values) → `get_motion_context` wins.
- **Path-level SVG motion means inlining the SVG and animating the real `<path>`.**
  Motion targeting a vector's path (`PATH_TRIM`, `motion.path`, `stroke-dasharray`) while
  design context renders an `<img>`: inline the SVG, apply the snippet to the `<path>`,
  keep the layout wrapper. Full how-to:
  [references/svg-and-path-motion.md](references/svg-and-path-motion.md) (motion.path,
  `pathLength="1"`, wrapper+path layering, CSS path-trim).

#### Interleaved transforms

A node with **both** a static base transform and animated transforms splits across nested
elements so they compose instead of fighting: an id-less `motion.div` with
`data-motion-wrapper-for="<nodeId>"` (OUTER wrapper) around a static-transform div (e.g.
`rotate-45` + `hypot()` sizing — or the wrapper carrying
`data-motion-transform-template="<css>"`) around the INNER node (`data-node-id`). The
`wrapper > static-transform div > inner` nesting stays; collapsing it breaks sizing and
the base transform.

- **Tracks placed by `data-motion-keys`:** the wrapper's keys (transform tracks —
  `x`/`y`/`rotate`/`scaleX`/`scaleY`/`skewX`) on the OUTER wrapper; the inner element's
  keys on the INNER element.
- **`data-motion-transform-template` re-applied:** wrapper carrying one gets
  `transformTemplate={(_, generated) => "<css> " + generated}`, composing the animated
  transform over the static layout transform.
- **Animated transform offset by the static base — no double rotation.**
  `get_motion_context` reports the node's *absolute* transform, static base included. A
  `rotate` snippet of `[45, 125, 125]` over a `rotate-45` base means the wrapper animates
  the **offset** `[0, 80, 80]` (absolute − 45); animating the absolute applies 45° twice
  and rests at 90°. Tracks without a static base (`x`/`y` from 0) pass through unchanged.
- **Layout transforms kept apart from Motion transforms.** Any `motion.*` element
  animating `rotate`, `scale` or `skew` must not also depend on Tailwind layout transforms
  (`-translate-x-1/2`, `-translate-y-1/2`) for centring/positioning — they share the CSS
  `transform` Motion.dev writes inline, and Motion's transform can erase the layout
  translate. Both needed → static layout wrapper carrying the centring transform, inner
  `motion.*` carrying animated rotate/scale/opacity; or encode the offset in Motion
  (`x: "-50%"`) present in every keyframe.

### Step 4: apply the motion

- **motion.dev snippets:** verbatim for React targets, imported from `motion/react` —
  unless the codebase already runs another motion library (Framer Motion, React Spring,
  GSAP), in which case adapt. Adapting or choosing:
  [references/framework-recommendations.md](references/framework-recommendations.md).
- **CSS keyframes:** vanilla/non-React targets, or a codebase with no React motion library.
- **No snippets (bindings only):** equivalent motion.dev/CSS built from
  `keyframeBindings` + `motionSummary`, loop timing from the cohort's `durationMs` /
  `loopMode`, `transformOrigin`/duration from the structured fields. Rare — snippets are
  normally present, SwiftUI/iOS included (CSS format).

### Step 5: validate

- Existing motion imports/conventions read before new ones are added; Framer Motion /
  React Spring / anime.js already in use → adapt, don't force motion.dev.
- One animation spot-checked end-to-end (reload, observe, iterate) before batching across nodes.
- [references/gotchas.md](references/gotchas.md) loaded — known Figma motion bugs and
  edge cases — and any such cases in the generated code corrected.

## Critical rules

General principles here; specific gotchas (rotation pivots, HOLD semantics, colour
interpolation…) live in the [references](#references). A reference named inline, situation
applying → load it before continuing.

1. **Tool values respected, layout not worshipped.** Exact timing, easing, keyframe values
   and `transformOrigin` from `codeSnippets` are preserved — never regenerated from
   `keyframeBindings` or structured fields when snippets exist (regeneration loses custom
   bezier easings, spring approximations, overshoot values). `transformOrigin` is **per
   element**: every scaling/rotating node gets its own, nested scalers included, or it
   pivots from default centre and grows/spins from the wrong corner. But a snippet is one
   node's data, not a paste template: shared by many nodes, it's factored per Rule 7.
2. **The existing motion stack wins.** Imports and sibling animations read before
   dependencies are added; Framer Motion, React Spring, anime.js or GSAP already present
   → output adapted to that stack.
3. **`prefers-reduced-motion` honoured.** Added motion softens or disables under
   `@media (prefers-reduced-motion: reduce)` — skip the `animate` (resting state) or cut
   duration to near-zero. Accessibility default, not opt-in.
4. **One animation validated end-to-end before batching.** Build, reload, watch a full
   timeline loop; each node appears when its keyframe track says. "Renders without error"
   is not "renders correctly", and batched motion failures compound: one wrong easing is
   easy to spot, the same bug across twenty nodes is hours of untangling.
5. **No fabricated motion.** No motion data → static node. Easing/duration defaults aren't
   borrowed from elsewhere in the design, and nothing auto-animates because its neighbours do.
6. **Assets downloaded, referenced locally.** `get_design_context` / `get_motion_context`
   assets are expiring URLs (`/api/mcp/asset/...`), often SVG: download each into the
   project with `curl -L` and reference the file, or inline its contents (inline SVG
   rendered via `NSImage(data:)` on SwiftUI). Temporary asset URLs never appear in
   application code. Path-level SVG motion inlines the SVG and animates the real path, not
   an `<img>`. Downloaded SVGs aren't passed to the `Read` tool as images — unsupported
   format, reads can fail or stall.
7. **Repeated motion factored, never pasted per element.** Nodes usually share one
   animation differing by stagger delay, offset or target value: implement it **once** — a
   reusable animated component or parameterised `variants` — render from a mapped array
   (`items.map(...)`), repeated literals (durations, easing arrays, offsets) pulled into
   named constants. Values stay verbatim (Rule 1); code stays DRY. One transition object
   pasted 15+ times (800 lines that should be 150) is low quality; fidelity and
   maintainability are both graded.

## Framework recommendations

Rule 2 is the posture — existing stack first. With none, defaults:

- **React:** [motion.dev](https://motion.dev) (the `motion` package); the tool returns
  motion.dev code directly — use it.
- **Vanilla / non-React web:** CSS `@keyframes` with `animation` shorthand, returned directly.
- **SwiftUI:** native `.animation(...)` modifiers translated from the **CSS** snippet
  (`get_motion_context` emits no SwiftUI code; SwiftUI/iOS clients still get CSS;
  `keyframeBindings` / `motionSummary` / cohort only when snippet-less). **Real SwiftUI
  APIs only** — no modifier takes a Figma/CSS easing directly, so load
  [references/framework-recommendations.md](references/framework-recommendations.md#swiftui-translation),
  map the easing to its SwiftUI equivalent, verify rather than invent. The path is
  evolving; confirm with the user if unsure.

**Established effect classes prefer a library to hand-rolled CSS** — glass/glassmorphism,
confetti, particle systems, physics-based interactions, scroll-linked motion all have
battle-tested implementations handling cross-browser quirks, accessibility and performance
better than generated keyframes. The library-by-effect-class table:
[references/framework-recommendations.md](references/framework-recommendations.md).
Recommendations, not mandates; the user decides.

## Examples

[references/examples-and-anti-examples.md](references/examples-and-anti-examples.md) —
worked examples and failure patterns: the simple merge, plain text needing `motion.*`,
interleaved static+animated transforms, SVG path-level motion, anti-examples for DOM
rebuilding, node-id/position drift, missing per-element `transformOrigin`.

## References

Six deep dives, fetched on demand, focused on Figma-specific signal (general frontend
concerns — performance, units, accessibility mechanics — are covered by the critical rules
above). A file named in an inline instruction gets loaded before that part of the task.

- [references/examples-and-anti-examples.md](references/examples-and-anti-examples.md) —
  worked examples, failure patterns; load for the merge workflow, interleaved transforms,
  or checking for rebuilt DOM, swapped node positions, dropped `transformOrigin`.
- [references/gotchas.md](references/gotchas.md) — Figma motion bugs and fixes: nested
  rotation/scale origin, HOLD easing, CUSTOM_SPRING preservation, independent axis scaling
  ambiguity, colour interpolation. Load when runtime behaviour surprises. **Always with
  [references/motion-lint-rules.md](references/motion-lint-rules.md)** — gotcha entries
  cite lint rules that must reach the user.
- [references/svg-and-path-motion.md](references/svg-and-path-motion.md) — motion
  targeting an SVG vector path (inline asset, `motion.path`, `pathLength="1"`,
  wrapper+path layering, CSS path-trim). Load when a snippet targets the path.
- [references/framework-recommendations.md](references/framework-recommendations.md) —
  motion.dev, CSS keyframes, SwiftUI defaults, library-by-effect-class table. Load before
  hand-rolling an effect.
- [references/unsupported-and-fallbacks.md](references/unsupported-and-fallbacks.md) —
  features that don't export cleanly (text animations, path animations, masks/booleans,
  variants/transitions), video/lottie fallback guidance. Load when the response seems
  incomplete. **Always with
  [references/motion-lint-rules.md](references/motion-lint-rules.md)**.
- [references/motion-lint-rules.md](references/motion-lint-rules.md) — known export
  limitations (errors and warnings) to surface. Load when generating motion code, to check
  which limitations apply.
