---
name: vercel-react-view-transitions
description: Implement smooth, native-feeling animation with React's View Transition API — the `<ViewTransition>` component, `addTransitionType`, and CSS view-transition pseudo-elements. Use whenever someone wants page transitions, animated route changes, shared-element animations, enter/exit animation for components, animated list reordering, directional forward/back navigation, or view transitions inside Next.js. Also when they mention view transitions, `startViewTransition`, `ViewTransition`, transition types, or animating between UI states in React without third-party animation libraries.
license: MIT
metadata:
  author: vercel
  version: "1.0.0"
---

# View transitions in React

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Animate between UI states on the browser's native `document.startViewTransition`. The division of labour: `<ViewTransition>` declares *what* animates, `startTransition`, `useDeferredValue`, and `Suspense` decide *when*, and CSS classes control *how*. Browsers without support simply skip the animation.

## Animate with intent

Every `<ViewTransition>` should communicate a spatial relationship or a continuity. If you cannot say what it communicates, leave it out.

Work through the applicable patterns in this order — it is an implementation sequence, not a menu to pick one from. Implement every pattern the app has a use for; skip only those with no use case.

| Priority | Pattern | What it says |
| --- | --- | --- |
| 1 | **Shared element** (`name`) | "Same thing — going deeper" |
| 2 | **Suspense reveal** | "Data loaded" |
| 3 | **List identity** (per-item `key`) | "Same items, new arrangement" |
| 4 | **State change** (`enter`/`exit`) | "Something appeared or disappeared" |
| 5 | **Route change** (page-level) | "Going to a new place" |

### Matching style to context

| Context | Animation | Reasoning |
| --- | --- | --- |
| Hierarchical navigation (list → detail) | Type-keyed `nav-forward` / `nav-back` | Communicates spatial depth |
| Lateral navigation (tab to tab) | Bare `<ViewTransition>` fade, or `default="none"` | No depth to communicate |
| Suspense reveal | `enter`/`exit` string props | Content arriving |
| Revalidation or background refresh | `default="none"` | Silent; no animation wanted |

Directional slides are reserved for hierarchical navigation and ordered sequences — prev/next photo, carousel, paginated results — where direction itself carries position: "next" arrives from the right, "previous" from the left. Lateral, unordered navigation such as tab-to-tab must not slide; it would falsely imply depth.

## Availability

- **Next.js:** do **not** install `react@canary`; the App Router already bundles React canary internally, so `ViewTransition` works out of the box. `npm ls react` showing a stable-looking version is expected.
- **Without Next.js:** stable `react` and `react-dom` 19.3 or newer, the release where `ViewTransition` and `addTransitionType` became stable. Earlier stable React lacks these APIs.
- **Browsers:** Chromium 125+ (React needs the v2 object form of `startViewTransition`), Firefox 144+, Safari 18.2+, with graceful degradation elsewhere.

## Implementation workflow

Adding view transitions to an existing app means following [references/implementation.md](references/implementation.md) step by step, starting with its audit — do not skip that. Take the CSS from [references/css-recipes.md](references/css-recipes.md) and adapt it to the app.

## Core concepts

### The `<ViewTransition>` component

```jsx
import { ViewTransition } from 'react';

<ViewTransition>
  <Component />
</ViewTransition>
```

React assigns a unique `view-transition-name` automatically and calls `document.startViewTransition` behind the scenes. Never call `startViewTransition` yourself.

### What triggers what

| Trigger | Fires when |
| --- | --- |
| **enter** | A `<ViewTransition>` is first inserted during a Transition |
| **exit** | A `<ViewTransition>` is first removed during a Transition |
| **update** | The DOM mutates inside a `<ViewTransition>`, or the boundary itself changes size or position because of an immediate sibling; with nested VTs the innermost one takes the mutation |
| **share** | A named VT unmounts while another with the same `name` mounts in the same Transition |

Only `startTransition`, `useDeferredValue`, and `Suspense` activate view transitions. A plain `setState` does not animate.

### Placement is critical

Enter and exit activate only when `<ViewTransition>` appears **before any DOM nodes**:

```jsx
// Works
<ViewTransition enter="auto" exit="auto">
  <div>Content</div>
</ViewTransition>

// Broken — the wrapping div suppresses enter/exit
<div>
  <ViewTransition enter="auto" exit="auto">
    <div>Content</div>
  </ViewTransition>
</div>
```

## Styling with classes

### Props

Each prop takes `"auto"` (the browser cross-fade), `"none"` (disabled), a `"class-name"` for custom CSS, or a `{ [type]: value }` map for type-specific animation:

```jsx
<ViewTransition default="none" enter="slide-in" exit="slide-out" share="morph" />
```

With `default="none"`, every trigger is off unless explicitly listed.

### CSS pseudo-elements

- `::view-transition-old(.class)` — the outgoing snapshot
- `::view-transition-new(.class)` — the incoming snapshot
- `::view-transition-group(.class)` — the container
- `::view-transition-image-pair(.class)` — the old/new pair

Ready-made recipes are in [references/css-recipes.md](references/css-recipes.md).

## Transition types

Tag a transition with `addTransitionType` so boundaries can choose animations by context. Calls stack — different VTs in the tree react to different types:

```jsx
startTransition(() => {
  addTransitionType('nav-forward');
  addTransitionType('select-item');
  router.push('/detail/1');
});
```

An object maps types to CSS classes, and works on `enter`, `exit`, **and** `share`:

```jsx
<ViewTransition
  enter={{ 'nav-forward': 'slide-from-right', 'nav-back': 'slide-from-left', default: 'none' }}
  exit={{ 'nav-forward': 'slide-to-left', 'nav-back': 'slide-to-right', default: 'none' }}
  share={{ 'nav-forward': 'morph-forward', 'nav-back': 'morph-back', default: 'morph' }}
  default="none"
>
  <Page />
</ViewTransition>
```

Enter and exit need not mirror each other — fade in, slide out directionally:

```jsx
<ViewTransition
  enter={{ 'nav-forward': 'fade-in', 'nav-back': 'fade-in', default: 'none' }}
  exit={{ 'nav-forward': 'nav-forward', 'nav-back': 'nav-back', default: 'none' }}
  default="none"
>
```

In TypeScript, `ViewTransitionClassPerType` requires a `default` key in the object. In multi-page apps, extract the type-keyed boundary into a reusable wrapper:

```jsx
export function DirectionalTransition({ children }: { children: React.ReactNode }) {
  return (
    <ViewTransition
      enter={{ 'nav-forward': 'nav-forward', 'nav-back': 'nav-back', default: 'none' }}
      exit={{ 'nav-forward': 'nav-forward', 'nav-back': 'nav-back', default: 'none' }}
      default="none"
    >
      {children}
    </ViewTransition>
  );
}
```

### Back navigation carries no types

`router.back()` and the browser's back/forward buttons attach **no transition types**, so type-keyed animations such as directional slides resolve to their `default` and do not play; untyped shared-element morphs still apply. For typed animation, navigate with `router.push()` and an explicit URL.

### Types stop at Suspense

Types exist during navigation but **not** during later Suspense reveals, which are separate, untyped transitions. Type maps belong on page-level enter/exit; Suspense reveals take simple string props.

### Shared elements must both exist

A shared-element transition can pair elements only when old and new views render within the same Transition. If incoming content suspends, only its fallback exists for that update; the resolved content arrives in a later Suspense transition and animates separately.

## Shared-element transitions

The same `name` on two boundaries — one unmounting, one mounting — produces a morph:

```jsx
<ViewTransition name="hero-image">
  <img src="/thumb.jpg" onClick={() => startTransition(() => onSelect())} />
</ViewTransition>

// On the other view — same name
<ViewTransition name="hero-image">
  <img src="/full.jpg" />
</ViewTransition>
```

- Only one VT with a given `name` may be mounted at once, so names are unique (`photo-${id}`). Beware reusable components: a named VT rendered in both a modal or popover *and* a page mounts twice and breaks the morph. Make the name conditional via a prop, or move the named VT out of the shared component into the specific consumer.
- `share` outranks `enter`/`exit`. Walk each navigation path: where no pair forms — the target page lacks the name, say — `enter`/`exit` fires instead, so consider whether a fallback animation is needed there.
- Two ways a wired-up morph silently never fires: `default="none"` with no explicit `share` prop, so share resolves to none; and a type-keyed `share` whose type the navigation never adds, so a plain link click resolves the map's `default`. Every link meant to morph must add the type, via `transitionTypes` on `next/link` or `addTransitionType`.
- Pages with shared morphs never exit with a fade-out; use a directional slide.

## Common patterns

### Enter and exit

```jsx
{show && (
  <ViewTransition enter="fade-in" exit="fade-out"><Panel /></ViewTransition>
)}
```

### List reorder

```jsx
{items.map(item => (
  <ViewTransition key={item.id}><ItemCard item={item} /></ViewTransition>
))}
```

Trigger the change inside `startTransition`, and keep wrapper `<div>`s out from between the list and the VT.

### Layout displacement

Only content inside an activated boundary animates to its new position; everything else teleports. Wrap the sibling content below a growing or shrinking list in a bare `<ViewTransition>` so it glides instead of jumping. See [Layout Displacement Morph](references/patterns.md#layout-displacement-morph).

### Shared elements inside lists

List identity and shared elements are independent concerns. When a list item contains a shared element — an image morphing into a detail view — nest two boundaries:

```jsx
{items.map(item => (
  <ViewTransition key={item.id}>                                      {/* list identity */}
    <Link href={`/items/${item.id}`}>
      <ViewTransition name={`item-image-${item.id}`} share="morph">   {/* shared element */}
        <Image src={item.image} />
      </ViewTransition>
      <p>{item.name}</p>
    </Link>
  </ViewTransition>
))}
```

The outer boundary handles reorder and enter; the inner handles the cross-route morph. Omit either layer and that animation silently does not happen.

### Forcing re-entry with `key`

```jsx
<ViewTransition key={searchParams.toString()} enter="slide-up" default="none">
  <ResultsGrid />
</ViewTransition>
```

**Caution:** wrapping `<Suspense>` this way remounts the boundary on key change and refetches.

### Suspense fallback to content

A simple cross-fade:

```jsx
<ViewTransition>
  <Suspense fallback={<Skeleton />}><Content /></Suspense>
</ViewTransition>
```

A directional reveal:

```jsx
<Suspense fallback={<ViewTransition exit="slide-down"><Skeleton /></ViewTransition>}>
  <ViewTransition enter="slide-up" default="none"><Content /></ViewTransition>
</Suspense>
```

More patterns are in [references/patterns.md](references/patterns.md).

## How multiple boundaries interact

Every VT matching the trigger fires together inside a single `document.startViewTransition`. Boundaries in **different** transitions — navigation versus a later Suspense resolution — never compete.

### Use `default="none"` deliberately

Without it, every boundary plays the browser cross-fade on **every** transition: Suspense resolutions, `useDeferredValue` updates, background revalidations. Named/shared elements and type-keyed page VTs get `default="none"`.

But it also disables `update` (layout and reflow morphs) and `share` (a named pair with no explicit `share` prop never morphs). Keyed list items and displaced siblings want `update`, so leave those bare or set `update="auto"`.

### Two patterns, coexisting

**Pattern A, directional slides:** a type-keyed VT on each page, firing during navigation. **Pattern B, Suspense reveals:** simple string props, firing when data loads, with no type. They coexist because they fire at different moments, and `default="none"` on both prevents cross-interference. Always pair `enter` with `exit`, and place directional VTs in page components, not layouts.

### The nested-boundary limitation

When a parent VT mounts or unmounts **as one unit** with nested VTs inside, the nested ones do not fire their own enter/exit; only the outermost animates. A child VT mounted inside a *persistent* parent fires normally. Per-item staggered animation during page navigation is not currently available in Next.js; [troubleshooting](references/troubleshooting.md) covers the upstream experimental status.

## Next.js integration

`transitionTypes` on `next/link` and `useRouter`, App Router patterns, and Server Components are covered in [references/nextjs.md](references/nextjs.md).

## Accessibility

Always include the reduced-motion CSS from [references/css-recipes.md](references/css-recipes.md#reduced-motion) in the global stylesheet.

## Reference files

- **[references/implementation.md](references/implementation.md)** — the step-by-step implementation workflow.
- **[references/patterns.md](references/patterns.md)** — patterns, animation timing, and the events API.
- **[references/troubleshooting.md](references/troubleshooting.md)** — symptom-driven debugging and runtime limitations.
- **[references/css-recipes.md](references/css-recipes.md)** — ready-to-use CSS animation recipes.
- **[references/nextjs.md](references/nextjs.md)** — Next.js App Router patterns and Server Component details.

Everything expanded into one document: `REFERENCE.md`.
