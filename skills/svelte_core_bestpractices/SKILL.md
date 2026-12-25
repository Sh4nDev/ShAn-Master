---
name: svelte-core-bestpractices
description: How to write fast, robust, modern Svelte. Load in any Svelte project when writing, editing, or analysing a component or module — reactivity, events, styling, library integration, and more.
metadata:
  opencode/autoinvoke: true
---

## `$state`

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Reserve the `$state` rune for variables that genuinely need reactivity — ones whose changes should re-run an `$effect`, a `$derived`, or a template expression. Anything else is just a normal variable.

Wrapping an object or array (`$state({...})`, `$state([...])`) makes it deeply reactive, so mutation triggers updates. The cost is proxying, which carries performance overhead in exchange for that fine-grained tracking. For large objects that are only ever reassigned wholesale rather than mutated — API responses are the classic case — `$state.raw` skips the proxies.

## `$derived`

Compute from state with `$derived`, not `$effect`:

```js
// do this
let square = $derived(num * num);

// don't do this
let square;

$effect(() => {
	square = num * num;
});
```

> [!NOTE] `$derived` takes an expression, _not_ a function. When the computation is complex enough to want a function body, use `$derived.by`.

Derived values are writable: you can assign to them like `$state`, and they re-evaluate when their expression's dependencies change.

An object or array coming out of a derived expression is returned as-is, without deep reactivity. In the rare case you need that, `$state` can be used inside `$derived.by`.

## `$effect`

Treat effects as an escape hatch, to be avoided where possible — and especially avoid writing state inside them.

- Syncing state into an external library such as D3 is usually neater with [`{@attach ...}`](references/attach.md)
- Code responding to user interaction belongs in an event handler, or a [function binding](references/bind.md) where appropriate
- Debugging output is [`$inspect`](references/inspect.md)'s job
- Observing something outside Svelte calls for [`createSubscriber`](references/svelte-reactivity.md)

Never wrap an effect's body in `if (browser) {...}` or similar — effects simply do not run on the server.

## `$props`

Assume props will change. Anything computed from them should normally go through `$derived`:

```js
// @errors: 2451
let { type } = $props();

// do this
let color = $derived(type === 'danger' ? 'red' : 'green');

// don't do this — `color` will not update if `type` changes
let color = type === 'danger' ? 'red' : 'green';
```

## `$inspect.trace`

A reactivity debugging tool. When something fails to update, or updates more often than it should, put `$inspect.trace(label)` as the first line of an `$effect` or `$derived.by` (or any function they call) to trace dependencies and find which one triggered the update.

## `#key` blocks

Useful when a changing expression should replay transitions or animations, but expensive: everything inside is unmounted and remounted on each change. Use sparingly. In particular, rather than forcing a child component's `<script>` expressions to re-run with `#key`, wrap those expressions in `$derived`.

## Events

Any attribute beginning with `on` is an event listener:

```svelte
<button onclick={() => {...}}>click me</button>

<!-- attribute shorthand also works -->
<button {onclick}>...</button>

<!-- so do spread attributes -->
<button {...props}>...</button>
```

For `window` and `document` listeners, use `<svelte:window>` and `<svelte:document>` instead of `onMount` or `$effect`:

```svelte
<svelte:window onkeydown={...} />
<svelte:document onvisibilitychange={...} />
```

## Snippets

[Snippets](references/snippet.md) define reusable markup chunks, instantiated with [`{@render ...}`](references/render.md) or passed to components as props. They must be declared inside the template.

```svelte
{#snippet greeting(name)}
	<p>hello {name}!</p>
{/snippet}

{@render greeting('world')}
```

> [!NOTE] A snippet declared at a component's top level (not nested in elements or blocks) can be referenced from `<script>`. One that does not touch component state is also available in `<script module>`, where it can be exported for other components to use.

## Each blocks

Prefer [keyed each blocks](references/each.md): Svelte can then insert or remove items surgically instead of updating the DOM of items that stay put.

> [!NOTE] The key _must_ uniquely identify the item. The index is not a valid key.

If the item needs mutation (e.g. `bind:value={item.count}`), avoid destructuring it.

## JavaScript values inside CSS

Expose a JS variable to CSS as a custom property via the `style:` directive:

```svelte
<div style:--columns={columns}>...</div>
```

Then reference `var(--columns)` in the component's `<style>`.

## Styling child components

A component's `<style>` is scoped to that component. When a parent needs to influence a child's appearance, CSS custom properties are the preferred channel:

```svelte
<!-- Parent.svelte -->
<Child --color="red" />

<!-- Child.svelte -->
<h1>Hello</h1>

<style>
	h1 {
		color: var(--color);
	}
</style>
```

When that is impossible — the child comes from a library, say — fall back to `:global` overrides:

```svelte
<div>
	<Child />
</div>

<style>
	div :global {
		h1 {
			color: red;
		}
	}
</style>
```

## Context

Prefer context over state declared in a shared module: it scopes state to the part of the app that needs it and removes any chance of it leaking between users during server-side rendering.

Use `createContext` rather than `setContext`/`getContext` for type safety.

## Async Svelte

From version 5.36, [await expressions](references/await-expressions.md) and [hydratable](references/hydratable.md) let promises be used directly inside components. Both require the `experimental.async` option in the plugin options in `vite.config.js` or in `svelte.config.js`, as they are not yet considered fully stable.

## Leave legacy features behind

New code is always runes mode. Where a modern replacement exists, use it:

- `$state` instead of implicit reactivity (`let count = 0; count += 1`)
- `$derived` and `$effect` instead of `$:` assignments and statements (effects only when nothing better fits)
- `$props` instead of `export let`, `$$props`, `$$restProps`
- `onclick={...}` instead of `on:click={...}`
- `{#snippet ...}` and `{@render ...}` instead of `<slot>`, `$$slots`, `<svelte:fragment>`
- `<DynamicComponent>` instead of `<svelte:component this={DynamicComponent}>`
- `import Self from './ThisComponent.svelte'` with `<Self>` instead of `<svelte:self>`
- Classes with `$state` fields for shared reactivity, instead of stores
- `{@attach ...}` instead of `use:action`
- clsx-style arrays and objects in `class` attributes, instead of the `class:` directive
