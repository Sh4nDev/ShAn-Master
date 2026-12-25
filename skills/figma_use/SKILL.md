---
name: figma-use
description: "**Required first step** — load this skill BEFORE every `use_figma` call; never call `use_figma` without it, or common hard-to-debug failures follow. Applies to any write action, and to unique reads needing JavaScript in the Figma file context: creating/editing/deleting nodes, variables and tokens, components and variants, auto-layout and fills, binding variables, inspecting file structure programmatically."
disable-model-invocation: false
metadata:
  opencode/autoinvoke: true
---

# use_figma: the Figma Plugin API

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

`use_figma` executes JavaScript inside Figma files through the Plugin API. Detailed
reference docs live in `references/`.

Where available, call `create_session` with `fileKey` and `description` before reading or
editing a file (creating the file first if needed), then pass the returned `sessionId`
unchanged to every call accepting it — follow-ups and cross-file work included.

**Every `use_figma` call carries `figma-use` in its comma-separated `skillNames`.** Loaded
via an MCP resource? Prefix it: `resource:figma-use`. The parameter only logs skill usage.

**Deferred Figma MCP tools get batch-loaded** — all schemas in one `ToolSearch` call with
`select:` syntax, e.g.
`ToolSearch query="select:use_figma,get_screenshot,get_metadata,create_new_file"`. One
round trip beats six.

**Visible design changes require a companion skill.** Before the first mutating
`use_figma` call, load [figma-generate-design](../figma-generate-design/SKILL.md)
alongside this one and include both names in every mutating call's `skillNames` — from a
single visible property or element up to a full page, screen or composed multi-section
view, even when the user calls that view a component. `figma-use` supplies Plugin API
rules; `figma-generate-design` supplies design-system discovery via
`search_design_system`, asset importing and incremental assembly.

**Reusable library exception:** when the deliverable is primarily a reusable component,
component set, variant system, variable/token collection, style foundation or other
library asset for reuse or publication, load
[figma-generate-library](../figma-generate-library/SKILL.md) instead — it carries the
component-creation workflow (variable foundations, variant sets, design-token bindings)
this skill doesn't. Library assets plus a composed design using them → both companions.
Read-only calls need neither.

Start with [plugin-api-standalone.index.md](references/plugin-api-standalone.index.md) for
what's possible. Writing Plugin API code, grep
[plugin-api-standalone.d.ts](references/plugin-api-standalone.d.ts) for the relevant
types, methods and properties — the definitive API surface, and a large typings file, so
grep sections rather than loading it whole.

Design-system work always begins with
[working-with-design-systems/wwds.md](references/working-with-design-systems/wwds.md) for
the key concepts, processes and guidelines, then the specific references for components,
variables, text styles and effect styles as needed.

## 1. Critical rules

1. **Data comes back via `return`.** The value is JSON-serialised automatically (objects,
   arrays, strings, numbers). No `figma.closePlugin()`, no async IIFE wrapper — handled for you.
2. **Plain JavaScript, top-level `await` and `return`.** Code is wrapped in an async
   context automatically; `(async () => { ... })()` is never written by hand.
3. `figma.notify()` **throws "not implemented"** — never used.
3a. **Node IDs returned; workflow state kept outside the file.** Human-readable purpose and
   usage go in `node.description` on a `COMPONENT` or `COMPONENT_SET` only — never a frame
   or instance.
3b. **Narrow before touching type-specific properties.** Check `node.type`, use a
   capability guard (`"characters" in node`), or prefilter with `findAllWithCriteria`.
   `characters` needs a text-capable node; optional chaining doesn't make unsupported
   access safe.
4. `console.log()` **is not returned** — `return` is the output.
5. **Calls sized for safe retry; validation from evidence.** Working operations aren't
   split just to create checkpoints. Related work batches when the script stays safe to
   retry — a whole section or page can be one call. Split when crossing page context, when
   partial execution would be hard to recover from, or after a failure needing a targeted
   retry. Each write returns affected IDs plus relevant counts, names or bounds: that's
   the structural validation. A separate structural check only when evidence is missing or
   a mutation invalidated it. Screenshots: normally one after composition, one after a
   visual fix; the latest passing screenshot is final and isn't repeated when nothing
   relevant changed. Stop once requirements pass.
6. **Colours are 0–1**, not 0–255: `{r: 1, g: 0, b: 0}` is red. Paint `color` is
   `{r, g, b}` **only, no `a`**; opacity lives at paint level
   (`{ type: 'SOLID', color: {...}, opacity: 0.5 }`).
7. **Fills/strokes are read-only arrays** — clone, modify, reassign.
8. **Text edits follow one recipe: load font → `await` → mutate → return affected node
   IDs.** Skipping the load throws `Cannot write to node with unloaded font "<family>
   <style>"`, and it covers far more than `characters`: any operation on nodes with
   unloaded fonts (`appendChild`, `insertChild`, `setBoundVariable`,
   `setExplicitVariableModeForCollection`, `setValueForMode`, `findAll` callbacks touching
   text). Existing text loads its *current* fonts via
   `getStyledTextSegments(['fontName'])`, never a hardcoded default. Inter is preloaded in
   most environments, so other families surface this bug more; the recipe is identical for
   every font. Unverified style strings get checked with
   `await figma.listAvailableFontsAsync()` — **never guessed** (`"SemiBold"` vs
   `"Semi Bold"` is the classic footgun). `FONT_FAMILY`-scoped variables: every value
   across every relevant mode loaded before `setBoundVariable("fontFamily", …)`,
   `setValueForMode` or `setExplicitVariableModeForCollection`. `lineHeight` and
   `letterSpacing` take `{unit, value}`, not bare numbers. See
   [Canonical text-edit recipe](references/gotchas.md#canonical-text-edit-recipe-font-load--await--mutate--return-ids).
9. **Pages load incrementally:** `await figma.setCurrentPageAsync(page)` switches and loads.
   The sync setter `figma.currentPage = page` **throws** `"Setting figma.currentPage is
   not supported"`. Context resets to the **first page** at every call's start, so
   re-switch each call, **at most once per call**, fanning multi-page work out in parallel
   — see [Page rules](#2-page-rules-critical) and
   [gotchas.md](references/gotchas.md#set-current-page-once-per-use_figma-call--split-multi-page-work-into-parallel-calls).
10. `setBoundVariableForPaint` returns a **new** paint — capture and reassign it.
11. `createVariable` takes a collection **object or ID string**; object preferred.
12. **`layoutSizingHorizontal/Vertical` values are restricted by structure — `FIXED` always
    works, `HUG` and `FILL` often don't.** `'HUG'` only on an auto-layout frame itself or
    a **TEXT** child of one. `'FILL'` only on a child of an auto-layout frame that isn't
    absolute-positioned, inside an immutable frame, or a canvas-grid child. Consequence:
    append to an auto-layout parent **first**, then set `HUG`/`FILL` — a new or unparented
    node can't satisfy the rule. The property exists on every `SceneNode`; failures are
    value rejection, not missing property. See
    [Gotchas](references/gotchas.md#layoutsizinghorizontallayoutsizingvertical-value-rules-fixed-hug-fill).
12a. **Related children live in auto-layout.** Stacked, side-by-side, aligned, gapped or
    hugged children belong in `figma.createAutoLayout()`, not `figma.createFrame()` with
    absolute `x`/`y`. Absolute coordinates place a container on the canvas; auto-layout
    governs children inside it. No container, no protection against text reflow, content
    changes or overlap.
12b. **`layoutSizing*` and `*AxisSizingMode` are different enums.** Child-side
    `layoutSizingHorizontal`/`layoutSizingVertical` take `'FIXED'|'HUG'|'FILL'`;
    frame-side `primaryAxisSizingMode`/`counterAxisSizingMode` take `'FIXED'|'AUTO'`.
    `layoutSizingVertical = 'AUTO'` is invalid (use `'HUG'`);
    `counterAxisSizingMode = 'FILL'` throws `Expected 'FIXED' | 'AUTO', received 'FILL'`
    (use `'FIXED'`/`'AUTO'`). `Error: in set_layoutSizingHorizontal: node must be an
    auto-layout frame or a child of an auto-layout frame` and `Error: in
    set_layoutSizingHorizontal: FILL can only be set on children of auto-layout frames`
    both mean no auto-layout context yet — **make the parent auto-layout
    (`figma.createAutoLayout()`) and `appendChild` first** (Rule 12). See
    [Gotchas](references/gotchas.md#layoutsizing-vs-axissizingmode-two-different-sizing-enums).
12c. **`resize()` resets sizing modes to `FIXED` — call it before setting
    `layoutSizing*`.** A wrapping **TEXT** block needs `textAutoResize = 'HEIGHT'` plus an
    explicit FIXED width via `resize()`, not `FILL` alone: default `WIDTH_AND_HEIGHT`
    ignores `FILL` and collapses the node to a near-zero-width thread. Verify
    `node.width > 0` after.
13. **New top-level nodes go away from (0,0)** — page-appended nodes default there. Scan
    `figma.currentPage.children` for clear space (right of the rightmost node, say).
    Page-level only; nested nodes are positioned by their parent. See
    [Gotchas](references/gotchas.md).
14. **Errors obey `safeToRetryWithoutCanvasRead`.** `true` → fix and retry. `false` → read
    the canvas, work out what changed, then change things. See
    [Error recovery](#7-error-recovery--self-correction).
15. **All created/mutated node IDs are returned.** Every script creating or mutating canvas
    nodes collects the IDs into a structured object
    (`return { createdNodeIds: [...], mutatedNodeIds: [...] }`) for later reference,
    validation or cleanup. No state persists between calls, so IDs from earlier calls pass
    as **string literals**, not variables. Worked multi-step examples:
    [common-patterns.md](references/common-patterns.md).
16. **`variable.scopes` always set explicitly.** Default `ALL_SCOPES` pollutes every
    property picker. Specific scopes instead: `["FRAME_FILL", "SHAPE_FILL"]` backgrounds,
    `["TEXT_FILL"]` text colours, `["GAP"]` spacing. Full list:
    [variable-patterns.md](references/variable-patterns.md).
17. **Every Promise `await`ed.** Unawaited async calls (`figma.loadFontAsync(...)`,
    `figma.setCurrentPageAsync(page)`) fire-and-forget into silent failures and races; the
    script can return before completion, losing data or half-applying changes.
18. **`componentPropertyDefinitions` never read from a variant component.** Narrow the
    owner: the node itself if `COMPONENT_SET`; a `COMPONENT` only when its parent isn't a
    `COMPONENT_SET`; otherwise promote the variant to its parent set. Optional chaining
    doesn't make the getter safe. See
    [Component-property owner narrowing](references/component-patterns.md#component-property-owner-narrowing).

> WRONG/CORRECT examples per rule: [Gotchas & Common Mistakes](references/gotchas.md).

## 2. Page rules (critical)

Rule 9 covers the async-only setter and per-call reset. The rule needing a worked example:
**one page switch per script maximum; multi-page work fans out in parallel.**

Looping `figma.root.children` switching pages reloads the file every switch. Work spanning
pages splits into **N `use_figma` calls, one per page, emitted in parallel** — one message
holding N tool-use blocks, run concurrently, each script setting `currentPage` once.

> **Explicitly:** the N calls go in **one message**. Not across turns, not awaiting one
> before issuing the next — sequential per-page calls waste the entire benefit.

```js
// AVOID — N switches in one script, file reloaded each time
for (const page of figma.root.children) {
  await figma.setCurrentPageAsync(page);
  // ... touch this page ...
}

// PREFER — read-only discovery for page IDs, then in the NEXT message
// N parallel use_figma calls (one per page), each setting currentPage once.
```

Parallel fan-out is the default for multi-page work, reads and writes alike. Incremental
building across calls is also fine (return metadata, modify in a later script). Rationale:
[gotchas.md → Set current page once per `use_figma` call](references/gotchas.md#set-current-page-once-per-use_figma-call--split-multi-page-work-into-parallel-calls).

## 3. `return` is the output channel

Only the returned value is visible — `console.log()` is invisible (Rule 4), thrown errors
auto-captured (let them propagate, or `throw` deliberately). Rule 15 is the hard
requirement: scripts creating or mutating nodes return **all** affected IDs plus actionable
status, structured — `return { createdNodeIds: [...], mutatedNodeIds: [...], count: 5,
errors: [] }` — so later calls can reference, validate or clean up.

## 4. Editor mode

`use_figma` works in **design mode** (editorType `"figma"`, the default). FigJam
(`"figjam"`) and Slides (`"slides"`) allow different node types: most design nodes blocked
in FigJam, FigJam-only nodes blocked in Slides.

**Read the editor from the URL:** Design `figma.com/design/...`, FigJam
`figma.com/board/...`, Slides `figma.com/slides/...`. Confirm before assuming an API exists.

Design mode allows: Rectangle, Frame, Component, Text, Ellipse, Star, Line, Vector,
Polygon, BooleanOperation, Slice, Page, Section, TextPath.
**Blocked** there: Sticky, Connector, ShapeWithText, CodeBlock, Slide, SlideRow,
SlideGrid, InteractiveSlideElement, Webpage.

Slides mode allows: Rectangle, Frame, Component, Text, Ellipse, Star, Line, Vector,
Polygon, BooleanOperation, Slice, Section, TextPath, Slide, SlideRow, SlideGrid,
InteractiveSlideElement.
**Blocked** there: Sticky, Connector, ShapeWithText, CodeBlock, Webpage, Page.

**Design-only APIs:** `figma.createPage()` exists only in Design files. In FigJam and
Slides it throws `TypeError: figma.createPage no such property 'createPage' on the figma
global object` — never emitted in those workflows.

> **Slides:** no dedicated read tool yet. Inspection via read-only `use_figma` scripts
> (Section 6 "Inspect first"), visual context via `get_screenshot` / `await
> node.screenshot()`. Slides API guidance: [figma-use-slides](../figma-use-slides/SKILL.md).

## 5. Efficient APIs over verbose alternatives

Less boilerplate, fewer ordering errors, compressed output. **Always preferred.**

### `node.query(selector)` — CSS-like search

Subtree search with CSS-like selectors, replacing `findAll` + filter loops:

```js
const texts = frame.findAll(n => n.type === 'TEXT' && n.name === 'Title') // verbose
const texts = frame.query('TEXT[name=Title]')                              // one line
```

**Selector syntax:**

- Type: `FRAME`, `TEXT`, `RECTANGLE`, `ELLIPSE`, `COMPONENT`, `INSTANCE`, `SECTION`
  (case-insensitive)
- Attribute exact: `[name=Card]`, `[visible=true]`, `[opacity=0.5]`
- Attribute substring: `[name*=art]` contains, `[name^=Header]` starts-with,
  `[name$=Nav]` ends-with
- Dot-path: `[fills.0.type=SOLID]`, `[fills.*.type=SOLID]` (wildcard index)
- Instance: `[mainComponent=nodeId]`, `[mainComponent.name=Button]`
- Combinators: `FRAME > TEXT` direct child, `FRAME TEXT` any descendant, `A + B` adjacent
  sibling, `A ~ B` general sibling
- Pseudo-classes: `:first-child`, `:last-child`, `:nth-child(2)`, `:not(TYPE)`,
  `:is(FRAME, RECTANGLE)`, `:where(TEXT, ELLIPSE)`
- Node ID: `#nodeId` or bare GUID
- Comma union: `TEXT, RECTANGLE`
- Wildcard: `*`

**QueryResult methods:**

| Method | Does |
|---|---|
| `.length` | Match count |
| `.first()` / `.last()` | First/last match, or `null` |
| `.toArray()` | Regular array |
| `.each(fn)` | Iterate; returns `this` for chaining |
| `.map(fn)` | Map to a new array |
| `.filter(fn)` | Filter to a new QueryResult |
| `.values(keys)` | Property values: `.values(['name', 'x', 'y'])` → `[{name, x, y}, ...]` |
| `.set(props)` | Set properties on all matches (see `node.set()`) |
| `.query(selector)` | Sub-query inside matches |
| `for...of` | Iterable |

**Scope:** a node's subtree. Whole page: `figma.currentPage.query('...')`. No global
`figma.query()` exists.

```js
// Recolour all text inside cards
figma.currentPage.query('FRAME[name^=Card] TEXT').set({
  fills: [{type: 'SOLID', color: {r: 0.2, g: 0.2, b: 0.8}}]
})

// Names and positions of all frames
return figma.currentPage.query('FRAME').values(['name', 'x', 'y'])

// First component named "Button"
const btn = figma.currentPage.query('COMPONENT[name=Button]').first()

// All instances of one component
figma.currentPage.query(`INSTANCE[mainComponent=${compId}]`)

// Solid fills via dot-path
figma.currentPage.query('[fills.0.type=SOLID]')
```

### `node.set(props)` — batch updates

Many properties, one call, returns `this` for chaining:

```js
frame.opacity = 0.5          // one line each…
frame.cornerRadius = 8
frame.name = "Card"

frame.set({ opacity: 0.5, cornerRadius: 8, name: "Card" })  // …or one call
```

**Priority ordering:** `layoutMode` applies before everything else (width/height included)
regardless of key order, preventing the bug where `resize()` behaves differently depending
on whether `layoutMode` is set.

**Width/height** route through `node.resize()` automatically: `{ width: 200 }` calls
`resize(200, currentHeight)`.

**Chained with query:**

```js
figma.currentPage.query('RECTANGLE[name=Divider]').set({
  fills: [{type: 'SOLID', color: {r: 0.9, g: 0.9, b: 0.9}}],
  cornerRadius: 2
})
```

### `figma.createAutoLayout(direction?, props?)`

An auto-layout frame, both axes hugging content — **the default container for structurally
related children (Rule 12a)**:

```js
const frame = figma.createFrame()              // manual, ordering-prone
frame.layoutMode = 'VERTICAL'
frame.primaryAxisSizingMode = 'AUTO'
frame.counterAxisSizingMode = 'AUTO'
frame.layoutSizingHorizontal = 'HUG'
frame.layoutSizingVertical = 'HUG'

const frame = figma.createAutoLayout('VERTICAL')  // one call, layout ready
```

Appended children can take `layoutSizingHorizontal/Vertical = 'FILL'` immediately; no
manual sizing modes. Optional props as first or second argument:

```js
figma.createAutoLayout({ name: 'Card', itemSpacing: 12 })               // HORIZONTAL + props
figma.createAutoLayout('VERTICAL', { name: 'Column', itemSpacing: 8 })  // VERTICAL + props
```

### `node.placeholder` — in-progress shimmer

A shimmer overlay marking work in progress. **Always removed when done** — leftovers read
as incomplete work:

```js
frame.placeholder = true
// ... build the content ...
frame.placeholder = false   // never leave shimmers on finished nodes
```

Complex layouts: `placeholder = true` on sections before populating, `false` per section
as each completes.

### `await node.screenshot(opts?)` — inline screenshots

PNG capture returned inline; no separate `get_screenshot` call:

```js
await frame.screenshot()                          // inline in the response
await frame.screenshot({ scale: 2 })              // default auto: 0.5x, max dimension ≤ 1024px
await frame.screenshot({ contentsOnly: false })   // include overlapping siblings
```

**When:** per Rule 5 — a composition screenshot when visual evidence is needed, one
post-fix screenshot if a fix follows, that passing shot final, no extra unchanged "final".

**Auto-naming:** captions carry node metadata — `"Card (300x150 at 0,60).png"` — spatial
context without parsing. **Default scaling** 0.5x capped at 1024px largest dimension;
explicit `{ scale: N }` bypasses the cap.

## 6. Incremental workflow

Waste comes from unnecessary fragmentation, redundant validation and scripts that can't be
retried safely. **Rule 5's safe-retry, evidence-based contract governs.**

### Key rules

- **Call boundaries chosen for recoverability, not validation cadence.** Related creation,
  property updates, parenting and targeted diagnostics batch when safe; a complete page
  may be one call — no header/content/footer splits just to validate sections. **Slides
  override:** slides are isolated subtrees, so the limit is complexity per slide, not
  total nodes. Building 3–5 new slides in one call is safe, as is one edit (footer added,
  heading recoloured) across every slide at once. Deck workflow:
  [figma-use-slides](../figma-use-slides/SKILL.md).
- **Top-down, placeholders first.** Outer structure created with `placeholder = true` per
  section; real content replaces placeholders in later calls.

### The pattern

1. **Inspect first.** Read-only `use_figma` discovers what exists — pages, components,
   variables, naming conventions. Match it.
2. **Skeleton.** Top-level structure, placeholder sections, `placeholder = true` showing progress.
3. **Content in retry-safe batches.** Related sections together where retry stays safe;
   `placeholder = false` as each finishes.
4. **IDs returned every call** (Rule 15) — node/variable/collection IDs feed later calls.
5. **Validation evidence returned from writes** — IDs, counts, names, hierarchy, bounds.
   Separate audits only for missing evidence or invalidated earlier evidence; visual
   checks per Rule 5.
6. **Fix before moving on.** Problems found get fixed before the next step; nothing builds
   on a broken foundation.

### Step order for complex tasks

```
Step 1: Inspect file — pages, components, variables, conventions
Step 2: Tokens/variables if needed → collection, variable, mode counts
Step 3: Individual components → component IDs, child/variant counts
Step 4: Layouts composed from instances → layout IDs/bounds + composition screenshot
Step 5: Targeted visual fix if needed → one post-fix screenshot, final
Step 6: Stop if nothing relevant changed
```

### Validating each step

| After… | `get_metadata` checks | `get_screenshot` checks |
|---|---|---|
| Creating variables | Collection/variable counts, mode names | — |
| Creating components | Child count, variant names, property definitions | Variants visible, not collapsed, grid readable |
| Binding variables | Node properties reflect bindings | Colours/tokens resolved correctly |
| Composing layouts | Instances have mainComponent, hierarchy correct | No cropped/clipped text, overlaps, spacing right |

## 7. Error recovery and self-correction

`safeToRetryWithoutCanvasRead` decides (Rule 14): `true` → correct the error, retry, no
diagnostic canvas read; `false` → read the canvas, determine what changed, then act. The
same API/property error twice → inspect its definition once, fix the root cause, then
retry; never keep decomposing around one invalid mutation. Errors already covered by a
Critical Rule are diagnosed there: `"not implemented"` (`figma.notify`, Rule 3),
`layoutSizing*` HUG/FILL rejections (Rules 12, 12b),
`"Setting figma.currentPage is not supported"` (Rule 9), `componentPropertyDefinitions` on
a variant (Rule 18), `characters`/`description` on the wrong node type (Rules 3a, 3b).
The rest:

| Error | Likely cause | Fix |
|---|---|---|
| Property value out of range | Colour channel > 1 (0–255 used) | Divide by 255 |
| `"Cannot read properties of null"` | Node missing (wrong ID/page) | Check page context, verify ID |
| Script hangs / no response | Infinite loop, unresolved promise | Hunt `while(true)`, missing `await`; ensure termination |
| `"The node with id X does not exist"` | Parent instance implicitly detached by a child `detachInstance()`, IDs changed | Re-discover by traversal from a stable non-instance parent |

### Success, but it looks wrong

`get_metadata` for structure (hierarchy, counts, positions), `get_screenshot` for visuals
— cropped/clipped text (line heights cutting content) and overlapping elements are common
and easy to miss. Decide structural vs visual, then a **targeted** fix script touching
only the broken parts; never recreate everything.

> Full workflow: [Validation & Error Recovery](references/validation-and-recovery.md).

## 8. Pre-flight checklist

Before any `use_figma` call, re-read the script against
[Section 1](#1-critical-rules). The gates live there now; violating any means not ready:

- [ ] **Output** — `return`, not `figma.closePlugin()`; no async IIFE; no `console.log()`
  output; structured data with **all** created/mutated IDs (Rules 1, 2, 4, 15)
- [ ] **Colour & fills** — 0–1 range; paint `color` `{r, g, b}` only; fills/strokes
  reassigned as new arrays (Rules 6, 7)
- [ ] **Type narrowing** — `characters`, `description`, `componentPropertyDefinitions`
  guarded before access (Rules 3a, 3b, 18)
- [ ] **Pages** — `await figma.setCurrentPageAsync(page)`, once per call at most (Rule 9)
- [ ] **Layout & sizing** — related children in `figma.createAutoLayout()`; top-level nodes
  away from (0,0); `HUG`/`FILL` after `appendChild`; `resize()` before sizing modes;
  wrapping TEXT `textAutoResize='HEIGHT'` + FIXED width (Rules 12, 12a, 12b, 12c, 13)
- [ ] **Text** — canonical font recipe, style names verified via
  `listAvailableFontsAsync()`; `lineHeight`/`letterSpacing` as `{unit, value}`;
  `FONT_FAMILY` variables load every mode's value first (Rule 8)
- [ ] **Async & state** — every Promise awaited; multi-step IDs as string literals (Rules 15, 17)

## 9. Discover conventions before creating

**The file gets inspected before anything is created.** Naming conventions, variable
structures and component patterns differ per file; code matches what's there rather than
imposing new conventions. Doubt about a convention (naming, scoping, structure) → the
Figma file first, then the user's codebase; common patterns only when neither exists.

### Quick inspection scripts

**Pages and top-level nodes:**

```js
const pages = figma.root.children.map(p => `${p.name} id=${p.id} children=${p.children.length}`);
return pages.join('\n');
```

**Components across all pages** — `search_design_system` covers published components;
on-canvas ones use the two-step fan-out, **never a page loop in one script**:

Step 1, page IDs:

```js
return figma.root.children.map(p => ({ id: p.id, name: p.name }));
```

Step 2, **next turn, one `use_figma` per page in parallel** (N blocks, one message), each:

```js
const page = await figma.getNodeByIdAsync(PAGE_ID);
await figma.setCurrentPageAsync(page);
// findAllWithCriteria: indexed type lookup, hundreds of times faster than
// the findAll(n => n.type === '…') side-effect-in-predicate antipattern
const matches = page.findAllWithCriteria({ types: ['COMPONENT', 'COMPONENT_SET'] });
return matches.map(n => ({ page: page.name, name: n.name, type: n.type, id: n.id }));
```

**Variable collections and conventions:**

```js
const collections = await figma.variables.getLocalVariableCollectionsAsync();
const results = collections.map(c => ({
  name: c.name, id: c.id,
  varCount: c.variableIds.length,
  modes: c.modes.map(m => m.name)
}));
return results;
```

## 10. Reference docs

Loaded as the task demands:

| Doc | Load when | Covers |
|-----|-----------|--------|
| [gotchas.md](references/gotchas.md) | Before any `use_figma` | Every known pitfall, WRONG/CORRECT code; start with the [canonical text-edit recipe](references/gotchas.md#canonical-text-edit-recipe-font-load--await--mutate--return-ids) |
| [common-patterns.md](references/common-patterns.md) | Working examples needed | Script scaffolds: shapes, text, auto-layout, variables, components, multi-step workflows |
| [plugin-api-patterns.md](references/plugin-api-patterns.md) | Creating/editing nodes | Fills, strokes, auto layout, effects, grouping, cloning, styles |
| [api-reference.md](references/api-reference.md) | Exact API surface needed | Node creation, variables API, core properties, what works |
| [validation-and-recovery.md](references/validation-and-recovery.md) | Multi-step writes, error recovery | `get_metadata` vs `get_screenshot`, mandatory recovery steps |
| [component-patterns.md](references/component-patterns.md) | Components/variants | combineAsVariants, component properties, INSTANCE_SWAP, variant layout, discovering components, metadata traversal |
| [variable-patterns.md](references/variable-patterns.md) | Creating/binding variables | Collections, modes, scopes, aliasing, binding, discovering variables |
| [text-style-patterns.md](references/text-style-patterns.md) | Text styles | Type ramps, font discovery via `listAvailableFontsAsync`, listing/applying styles |
| [effect-style-patterns.md](references/effect-style-patterns.md) | Effect styles | Drop shadows, listing/applying styles |
| [plugin-api-standalone.index.md](references/plugin-api-standalone.index.md) | Full API surface | Index of all Plugin API types, methods, properties |
| [plugin-api-standalone.d.ts](references/plugin-api-standalone.d.ts) | Exact type signatures | Full typings — grep symbols, never load whole |

## 11. Snippets

Documentation throughout carries Plugin API snippets: useful code to repurpose as-is or as
starter code. Key concepts documented as generic snippets are worth calling out and saving
to disk for reuse.
