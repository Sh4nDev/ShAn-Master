---
name: svelte-code-writer
description: Command-line tools for looking up Svelte 5 documentation and analysing Svelte code. Required whenever creating, editing, or analysing a Svelte component (`.svelte`) or module (`.svelte.ts`/`.svelte.js`). Run inside the `svelte-file-editor` subagent when possible for best results.
metadata:
  opencode/autoinvoke: true
---

## The CLI tools

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Svelte-specific help comes from the `@sveltejs/mcp` CLI, invoked through `npx`:

### See what documentation exists

```bash
npx @sveltejs/mcp list-sections
```

Prints every Svelte 5 and SvelteKit documentation section with its title and path.

### Fetch documentation

```bash
npx @sveltejs/mcp get-documentation "<section1>,<section2>,..."
```

Returns the full text of the named sections. Use `list-sections` first to find the right ones.

**Example:**

```bash
npx @sveltejs/mcp get-documentation "$state,$derived,$effect"
```

### Check code with the autofixer

```bash
npx @sveltejs/mcp svelte-autofixer "<code_or_path>" [options]
```

Analyses Svelte code and proposes fixes for common problems.

**Options:**

- `--async` — enable async Svelte mode (default: false)
- `--svelte-version` — target version; ideally the full version from `package.json` (e.g. `5.16.0`) so version-specific advice kicks in. Major version must be 4 or 5 (default: 5)

**Examples:**

```bash
# Analyse inline code (escape $ as \$)
npx @sveltejs/mcp svelte-autofixer '<script>let count = \$state(0);</script>'

# Analyse a file
npx @sveltejs/mcp svelte-autofixer ./src/lib/Component.svelte

# Target Svelte 4
npx @sveltejs/mcp svelte-autofixer ./Component.svelte --svelte-version 4
```

**Watch out:** rune names (`$state`, `$derived`, …) passed through the terminal need their `$` escaped as `\$`, or the shell will try to substitute a variable.

## How to work

1. **Unsure of the syntax?** `list-sections`, then `get-documentation` for the relevant topics.
2. **Reviewing or debugging?** Run `svelte-autofixer` over the code to surface issues.
3. **Always validate:** no Svelte component is final until `svelte-autofixer` has checked it.
