---
name: wp-block-development
description: "WordPress (Gutenberg) block development: block.json metadata, register_block_type(_from_metadata), attributes and serialization, supports, dynamic rendering via render.php/render_callback, deprecations and migrations, viewScript vs viewScriptModule, @wordpress/scripts and @wordpress/create-block build/test workflows."
compatibility: "Targets WordPress 7.0+ (PHP 7.4.0+). Filesystem-based agent with bash + node. Some workflows require WP-CLI."
metadata:
  opencode/autoinvoke: true
---

# Building Gutenberg blocks

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Covers creating or updating blocks, editing `block.json` (scripts, styles, supports, attributes, render, viewScriptModule), fixing "block invalid / not saving / attributes not persisting", dynamic rendering (`render.php` / `render_callback`), deprecations and migrations, and block build tooling (`@wordpress/scripts`, `@wordpress/create-block`, `wp-env`).

Inputs needed: repo root and target (plugin, theme or full site); block name/namespace and location (path to `block.json` if known); target WordPress version range, especially where modules/`viewScriptModule` are involved.

## 0. Triage and locate

```bash
node skills/wp-project-triage/scripts/detect_wp_project.mjs
node skills/wp-block-development/scripts/list_blocks.mjs
```

Identify the block root — the directory holding `block.json`. In a full site (`wp-content/` present), state explicitly which plugin or theme contains the block.

## 1. New blocks: scaffold, don't hand-roll

`@wordpress/create-block` produces a modern block/plugin setup; needing the Interactivity API from day one means its interactive template. Detail: `references/creating-new-blocks.md`. Afterwards rerun the block list, confirm the new root, and continue through model choice, metadata, registration and serialization.

## 2. apiVersion 3 (WordPress 6.9+)

WordPress 6.9 enforces `apiVersion: 3` in the block.json schema; version 2 or lower draws console warnings under `SCRIPT_DEBUG`. It matters because WordPress 7.0 runs the post editor in an iframe regardless of apiVersion, and version 3 is what makes a block behave inside that iframe (style isolation, viewport units, media queries).

Migrating 2 → 3 is usually just updating the `apiVersion` field, but then: test locally with the iframe editor enabled; confirm every style handle is declared in `block.json`, since styles missing from the iframe never apply; watch third-party scripts attached to a specific `window` for scoping problems. Schema detail: `references/block-json.md`.

## 3. Choose the block model

- **Static** — markup saved into post content: implement `save()`, keep attribute serialization stable.
- **Dynamic** — server-rendered: `render` in `block.json` or `render_callback` in PHP, with `save()` minimal or `null`.
- **Interactive frontend** — prefer `viewScriptModule` for module-based view scripts where supported; work centred on `data-wp-*` directives or stores also pulls in `wp-interactivity-api`.

## 4. Edit block.json carefully

Changes go in the block's `block.json`, with registration confirmed to match the metadata. Field-by-field guidance: `references/block-json.md`. Classic pitfalls: renaming `name` breaks compatibility (it is stable API); changing saved markup without a `deprecated` entry produces "Invalid block"; attributes added without correct source/serialization produce "attribute not saving".

## 5. Register server-side

PHP registration from metadata is preferred, particularly for dynamic rendering, translations (`wp_set_script_translations`) or conditional asset loading. See `references/registration.md`.

## 6. Edit, save, render

Wrapper attributes follow the standard pattern: `useBlockProps()` in the editor, `useBlockProps.save()` for static save, `get_block_wrapper_attributes()` in dynamic PHP render. See `references/supports-and-wrappers.md` and, for dynamic blocks, `references/dynamic-rendering.md`.

## 7. Inner blocks

Container blocks nesting other blocks treat Inner Blocks as first-class: `useInnerBlocksProps()` integrates them with wrapper props, and changing inner markup has migration consequences. See `references/inner-blocks.md`.

## 8. Attributes and serialization

Before touching attributes, confirm where each value lives — comment delimiter, HTML, or context — and avoid the deprecated `meta` attribute source. See `references/attributes-and-serialization.md`.

## 9. Deprecations, so "Invalid block" never appears

Changed saved markup or attributes require: a `deprecated` entry ordered newest → oldest, `save` implementations for the old versions, and optionally `migrate` to normalise attributes. See `references/deprecations.md`.

## 10. Tooling

Use what the repo already uses: `@wordpress/scripts` (run its existing npm scripts) or `wp-env` for local WordPress plus E2E. See `references/tooling-and-testing.md`.

## Verification

- The block appears in the inserter and inserts cleanly.
- Save plus reload produces no "Invalid block".
- Frontend output matches expectations (saved markup for static, server output for dynamic).
- Assets load where expected, editor versus frontend.
- Repo lint/build/tests recommended by triage pass.

## Debugging entry points

`references/debugging.md` for common failures and fastest checks; `references/attributes-and-serialization.md` when attributes will not save; `references/deprecations.md` for invalid-block-after-change.

## Escalation

Uncertain about upstream behaviour or version support: canonical docs first — WordPress Developer Resources (Block Editor, Theme and Plugin Handbooks), and the Gutenberg repo docs for bleeding-edge behaviour.
