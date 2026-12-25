---
name: shadcn
description: Manage shadcn components and projects — adding, searching, fixing, debugging, styling, and composing UI, chat interfaces included. Supplies project context, component docs, and usage examples. Applies to shadcn/ui work, component registries, presets and --preset codes, and any project containing a components.json file. Also triggers on "shadcn init", "create an app with --preset", "switch to --preset", and on building a design system or applying a DESIGN.md or brand spec to shadcn/ui.
user-invocable: false
allowed-tools: Bash(npx shadcn@latest *), Bash(pnpm dlx shadcn@latest *), Bash(bunx --bun shadcn@latest *)
metadata:
  opencode/autoinvoke: true
---

# Working with shadcn/ui

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

A framework for building UI, components, and design systems, where components arrive as source code inside the user's project, added through the CLI.

> **Important:** every CLI command runs through the project's own package runner — `npx shadcn@latest`, `pnpm dlx shadcn@latest`, or `bunx --bun shadcn@latest`, chosen by the project's `packageManager`. Examples below write `npx shadcn@latest`; substitute the correct runner.

## Current project context

```json
```

The JSON above holds the project config and its installed components. Documentation and example URLs for any component come from `npx shadcn@latest docs <component>`.

## Principles

1. **Existing components first.** Before writing custom UI, search the registries with `npx shadcn@latest search` — community registries included.
2. **Compose rather than reinvent.** A settings page is Tabs plus Card plus form controls; a dashboard is Sidebar plus Card plus Chart plus Table.
3. **Built-in variants before custom styles** — `variant="outline"`, `size="sm"`, and their kin.
4. **Semantic colours only.** `bg-primary` and `text-muted-foreground`, never raw values such as `bg-blue-500`.

## Critical rules

Always enforced. Each group links to a file of incorrect/correct code pairs.

### Styling and Tailwind → [styling.md](./rules/styling.md)

- **`className` handles layout, not styling.** Component colours and typography are never overridden through it.
- **No `space-x-*` or `space-y-*`.** Use `flex` with `gap-*`; vertical stacks are `flex flex-col gap-*`.
- **`size-*` when width equals height** — `size-10`, not `w-10 h-10`.
- **`truncate` shorthand**, not `overflow-hidden text-ellipsis whitespace-nowrap`.
- **No manual `dark:` colour overrides**; semantic tokens (`bg-background`, `text-muted-foreground`) carry both modes.
- **Conditional classes go through `cn()`**, not hand-written template-literal ternaries.
- **No manual `z-index` on overlays.** Dialog, Sheet, Popover, and friends manage their own stacking.

### Forms and inputs → [forms.md](./rules/forms.md)

- **Forms are `FieldGroup` plus `Field`.** Raw `div`s with `space-y-*` or `grid gap-*` never lay out a form.
- **`InputGroup` contains `InputGroupInput`/`InputGroupTextarea`**, never a raw `Input` or `Textarea`.
- **Buttons inside inputs** use `InputGroup` with `InputGroupAddon`.
- **Option sets of 2–7 choices use `ToggleGroup`**, not a loop of `Button`s with hand-managed active state.
- **Related checkboxes and radios group under `FieldSet` + `FieldLegend`**, not a `div` with a heading.
- **Validation state:** `data-invalid` on the `Field`, `aria-invalid` on the control. Disabled mirrors it: `data-disabled` on the `Field`, `disabled` on the control.

### Component structure → [composition.md](./rules/composition.md)

- **Items live inside their group:** `SelectItem` in `SelectGroup`, `DropdownMenuItem` in `DropdownMenuGroup`, `CommandItem` in `CommandGroup`.
- **Custom triggers use `asChild` (radix) or `render` (base)**; the `base` field from `npx shadcn@latest info` says which. See [base-vs-radix.md](./rules/base-vs-radix.md).
- **Dialog, Sheet, and Drawer always carry a title** — `DialogTitle`, `SheetTitle`, `DrawerTitle` — for accessibility, with `className="sr-only"` when it should stay visually hidden.
- **Cards use their full composition:** `CardHeader`, `CardTitle`, `CardDescription`, `CardContent`, `CardFooter`. Everything dumped into `CardContent` is wrong.
- **`Button` has no `isPending` or `isLoading`.** Compose the state from `Spinner`, `data-icon`, and `disabled`.
- **`TabsTrigger` sits inside `TabsList`**, never rendered directly in `Tabs`.
- **`Avatar` always includes `AvatarFallback`** for when the image fails.

### Components, not custom markup → [composition.md](./rules/composition.md)

- Check whether a component exists before writing a styled `div`.
- **Callouts are `Alert`**, not custom styled divs.
- **Empty states are `Empty`**, not bespoke markup.
- **Toast follows the project base:** `toast` from the `toast` component in Base UI projects; `toast()` from `sonner` in Radix and React Aria projects.
- **`Separator`** replaces `<hr>` and `<div className="border-t">`.
- **`Skeleton`** provides loading placeholders; no custom `animate-pulse` divs.
- **`Badge`** replaces custom styled spans.

### Icons → [icons.md](./rules/icons.md)

- **Icons inside `Button` carry `data-icon`** — `data-icon="inline-start"` or `data-icon="inline-end"`.
- **No sizing classes on icons inside components.** Component CSS handles icon size; `size-4` and `w-4 h-4` stay off.
- **Icons pass as objects, not string keys:** `icon={CheckIcon}`, never a string lookup.

### Chat and messaging → [chat.md](./rules/chat.md)

- **Chat UI composes the chat primitives:** `MessageScroller` for conversations, `Message` for rows, `Bubble` for surfaces. Hand-rolled bubble `div`s and raw scroll containers are out.
- **`MessageScroller` owns scrolling** — streaming follow, anchoring, and jump-to-latest (`MessageScrollerButton`) are built in. No hand-written `useStickToBottom` or `ResizeObserver` hook.
- **Attachments use `Attachment`; system notes and dividers use `Marker`** — not `Item` cards or a `Separator` with a label.
- **Assistant activity uses `Trace`.** Reasoning, tool calls, sources, and steps are `TraceLine`s inside a `Trace`, one `Trace` per run of message parts, with behaviour wrapping the line: `TraceCollapsible`, a sheet trigger, or a link. Not a hand-rolled `Collapsible` or a `Marker`.

### CLI discipline

- **Preset codes are never decoded by hand, and preset URLs never built manually.** Use `npx shadcn@latest preset decode <code>`, `preset url <code>`, or `preset open <code>`; project-aware detection is `npx shadcn@latest preset resolve`.
- **Preset codes apply through the CLI:** `npx shadcn@latest apply <code>` for existing projects, `npx shadcn@latest init --preset <code>` when initialising.

## Key patterns

The patterns that most distinguish correct shadcn/ui code; edge cases live in the linked rule files.

```tsx
// Form layout: FieldGroup + Field, not div + Label.
<FieldGroup>
  <Field>
    <FieldLabel htmlFor="email">Email</FieldLabel>
    <Input id="email" />
  </Field>
</FieldGroup>

// Validation: data-invalid on Field, aria-invalid on the control.
<Field data-invalid>
  <FieldLabel>Email</FieldLabel>
  <Input aria-invalid />
  <FieldDescription>Invalid email.</FieldDescription>
</Field>

// Icons in buttons: data-icon, no sizing classes.
<Button>
  <SearchIcon data-icon="inline-start" />
  Search
</Button>

// Spacing: gap-*, not space-y-*.
<div className="flex flex-col gap-4">  // correct
<div className="space-y-4">           // wrong

// Equal dimensions: size-*, not w-* h-*.
<Avatar className="size-10">   // correct
<Avatar className="w-10 h-10"> // wrong

// Status colours: Badge variants or semantic tokens, not raw colours.
<Badge variant="secondary">+20.1%</Badge>    // correct
<span className="text-emerald-600">+20.1%</span> // wrong
```

## Choosing components

| Need | Reach for |
| --- | --- |
| Button or action | `Button` in the appropriate variant |
| Form inputs | `Input`, `Select`, `Combobox`, `Switch`, `Checkbox`, `RadioGroup`, `Textarea`, `InputOTP`, `Slider` |
| Toggling between 2–5 options | `ToggleGroup` with `ToggleGroupItem` |
| Data display | `Table`, `Card`, `Badge`, `Avatar` |
| Navigation | `Sidebar`, `NavigationMenu`, `Breadcrumb`, `Tabs`, `Pagination` |
| Overlays | `Dialog` (modal), `Sheet` (side panel), `Drawer` (bottom sheet), `AlertDialog` (confirmation) |
| Feedback | `toast` (Base UI), `sonner` (Radix/Aria), `Alert`, `Progress`, `Skeleton`, `Spinner` |
| Command palette | `Command` inside `Dialog` |
| Charts | `Chart`, wrapping Recharts |
| Layout | `Card`, `Separator`, `Resizable`, `ScrollArea`, `Accordion`, `Collapsible` |
| Empty states | `Empty` |
| Menus | `DropdownMenu`, `ContextMenu`, `Menubar` |
| Tooltips and info | `Tooltip`, `HoverCard`, `Popover` |
| Chat and conversation UI | `MessageScroller`, `Message`, `Bubble`, `Attachment`, `Marker`, `Trace` |

## Key context fields

The injected project context carries these fields, and each one steers decisions:

- **`aliases`** — the real alias prefix for imports (`@/`, `~/`, …); never hardcode one.
- **`isRSC`** — when `true`, components using `useState`, `useEffect`, event handlers, or browser APIs need `"use client"` at the top of the file. Always reference this field when advising on the directive.
- **`tailwindVersion`** — `"v4"` uses `@theme inline` blocks; `"v3"` uses `tailwind.config.js`.
- **`tailwindCssFile`** — the global CSS file holding custom CSS variables. Always edit this file; never create a new one.
- **`style`** — the components' visual treatment, such as `nova` or `vega`.
- **`base`** — the primitive library, `radix` or `base`, which shapes component APIs and available props.
- **`iconLibrary`** — determines icon imports: `lucide-react` for `lucide`, `@tabler/icons-react` for `tabler`, and so on. Never assume `lucide-react`.
- **`resolvedPaths`** — the exact file-system destinations for components, utils, hooks, and the rest.
- **`framework`** — routing and file conventions, such as Next.js App Router versus a Vite SPA.
- **`packageManager`** — used for non-shadcn dependency installs (`pnpm add date-fns` versus `npm install date-fns`).
- **`preset`** — the resolved preset code and values for the project; `npx shadcn@latest preset resolve --json` fetches preset information alone.

The full field reference is the `info` command in [cli.md](./cli.md).

## Docs, examples, and usage

`npx shadcn@latest docs <component>` returns the URLs for a component's documentation, examples, and API reference; fetch those URLs for the actual content.

```bash
npx shadcn@latest docs button dialog select
```

**Before creating, fixing, debugging, or using a component, always run `npx shadcn@latest docs` and fetch the URLs.** That keeps the work on the correct API and usage patterns instead of guesses.

## Workflow

1. **Project context** is already injected above; rerun `npx shadcn@latest info` to refresh it.
2. **Check what is installed before adding.** Consult the `components` list in the project context or list the `resolvedPaths.ui` directory. Components not yet added are not imported, and installed ones are not re-added.
3. **Find components** with `npx shadcn@latest search`.
4. **Get docs and examples:** `npx shadcn@latest docs <component>` for URLs, then fetch them. `npx shadcn@latest view` browses registry items not yet installed, and `npx shadcn@latest add --diff` previews changes to installed components.
5. **Install or update** with `npx shadcn@latest add`. Updates preview first with `--dry-run` and `--diff` (see Updating components below).
6. **Fix imports in third-party components.** After adding from community registries (`@bundui`, `@magicui`, …), inspect the added non-UI files for hardcoded paths like `@/components/ui/...`, which will not match the project's aliases. Take the correct `ui` alias from `npx shadcn@latest info` (for example `@workspace/ui/components`) and rewrite the imports. The CLI rewrites imports in its own UI files, but third-party registry components may carry default paths that do not fit the project.
7. **Review what was added.** After adding a component or block from any registry, always read the added files and verify them: missing sub-components (`SelectItem` without `SelectGroup`), missing imports, incorrect composition, violations of the critical rules. Replace icon imports with the project's `iconLibrary` — a registry item using `lucide-react` in a `hugeicons` project gets its imports and icon names swapped. Fix everything before moving on.
8. **The registry must be explicit.** When the user asks for a block or component without naming a registry — "add a login block" with no `@shadcn`, `@tailark`, `owner/repo`, and so on — ask which registry to use. Never default to one on the user's behalf.
9. **Switching presets:** ask the user first — **overwrite**, **partial**, **merge**, or **skip**?
   - **Inspect the current preset** with `npx shadcn@latest preset resolve`, adding `--json` for structured values.
   - **Inspect the incoming preset** with `npx shadcn@latest preset decode <code>`; `preset url <code>` or `preset open <code>` shares or opens the preset builder.
   - **Overwrite:** `npx shadcn@latest apply <code>`, replacing detected components, fonts, and CSS variables.
   - **Partial:** `npx shadcn@latest apply <code> --only theme,font` updates only the selected parts without reinstalling UI components. Supported values are `theme` and `font`, combinable with commas; `icon` is deliberately unsupported, since icon changes can require full component reinstall and transforms.
   - **Merge:** `npx shadcn@latest init --preset <code> --force --no-reinstall`, then `npx shadcn@latest info` to list installed components, then smart-merge each one individually with `--dry-run` and `--diff`.
   - **Skip:** `npx shadcn@latest init --preset <code> --force --no-reinstall` updates only config and CSS, leaving components as they are.
   - **Always run preset commands inside the user's project directory.** `apply` works only in an existing project with a `components.json`, and the CLI preserves the current base (`base` versus `radix`) from that file automatically. In a scratch or temp directory — for `--dry-run` comparisons, say — pass `--base <current-base>` explicitly, because preset codes do not encode the base.

## Design systems from a DESIGN.md

A design system requested from a `DESIGN.md` or brand spec, with or without a preset, follows [design-system.md](./design-system.md) end to end:

1. `init --preset <code> --template <vite|next> --name <app> --no-monorepo -y`. With no preset code, pick the closest style and pass `--base base --preset <style>`. Then `add --all -y`.
2. Read the DESIGN.md frontmatter, its Do's and Don'ts, and its Known Gaps before editing.
3. Map its tokens onto the shadcn variables in `tailwindCssFile`, pinning the radius scale, shadows, fonts, and `type-*` utilities.
4. Restyle components by editing their `cva` variants, changing control heights together.
5. Build the design-system page per [design-system-page.md](./design-system-page.md): contrast-checked colour roles, type specimens, pinned state matrices, edge cases, do/don't pairs, recipes. Check coverage with `scripts/showcase-coverage.mjs`.
6. Verify in a browser: typecheck passes, no console errors, loads at the top, no horizontal overflow, dark mode works.

## Updating components

Updating a component from upstream while keeping local changes means merging intelligently with `--dry-run` and `--diff`. **Raw files are never fetched from GitHub by hand; the CLI does it.**

1. `npx shadcn@latest add <component> --dry-run` lists every file that would be affected.
2. For each file, `npx shadcn@latest add <component> --diff <file>` shows upstream against local.
3. Decide per file from the diff: no local changes means safe to overwrite; local changes mean reading the local file, analysing the diff, and applying upstream updates while preserving local modifications; "just update everything" from the user means `--overwrite`, confirmed first.
4. **`--overwrite` never runs without the user's explicit approval.**

## Quick reference

```bash
# Create a new project.
npx shadcn@latest init --name my-app --preset base-nova
npx shadcn@latest init --name my-app --preset a2r6bw --template vite

# Create a design system app (then follow design-system.md).
npx shadcn@latest init --name my-ds --preset b0 --template vite --no-monorepo -y
npx shadcn@latest init --name my-ds --base base --preset maia --template vite --no-monorepo -y
npx shadcn@latest add --all -y

# Create a monorepo project.
npx shadcn@latest init --name my-app --preset base-nova --monorepo
npx shadcn@latest init --name my-app --preset base-nova --template next --monorepo

# Initialize existing project.
npx shadcn@latest init --preset base-nova
npx shadcn@latest init --defaults  # shortcut: --template=next --preset=nova (base style implied)

# Apply a preset to an existing project.
npx shadcn@latest apply a2r6bw
npx shadcn@latest apply a2r6bw --only theme
npx shadcn@latest apply a2r6bw --only font
npx shadcn@latest apply a2r6bw --only theme,font

# Inspect preset codes and project preset state.
npx shadcn@latest preset decode a2r6bw
npx shadcn@latest preset url a2r6bw
npx shadcn@latest preset open a2r6bw
npx shadcn@latest preset resolve
npx shadcn@latest preset resolve --json

# Add components.
npx shadcn@latest add button card dialog
npx shadcn@latest add @magicui/shimmer-button
npx shadcn@latest add owner/repo/item
npx shadcn@latest add --all

# Preview changes before adding/updating.
npx shadcn@latest add button --dry-run
npx shadcn@latest add button --diff button.tsx
npx shadcn@latest add @acme/form --view button.tsx
npx shadcn@latest add owner/repo/item --dry-run

# Search registries.
npx shadcn@latest search @shadcn -q "sidebar"
npx shadcn@latest search @tailark -q "stats"
npx shadcn@latest search owner/repo -q "login"
npx shadcn@latest search                          # all configured registries
npx shadcn@latest search @shadcn -q "menu" -t ui  # filter by item type

# Get component docs and example URLs.
npx shadcn@latest docs button dialog select

# View registry item details (for items not yet installed).
npx shadcn@latest view @shadcn/button
npx shadcn@latest view owner/repo/item
```

**Named presets:** `nova`, `vega`, `maia`, `lyra`, `mira`, `luma`
**Templates:** `next`, `vite`, `start`, `react-router`, `astro` (all supporting `--monorepo`) and `laravel` (no monorepo support)
**Preset codes:** version-prefixed base62 strings such as `a2r6bw` or `b0`, from [ui.shadcn.com](https://ui.shadcn.com).

## Detailed references

- [rules/forms.md](./rules/forms.md) — FieldGroup, Field, InputGroup, ToggleGroup, FieldSet, validation states
- [rules/composition.md](./rules/composition.md) — groups, overlays, Card, Tabs, Avatar, Alert, Empty, Toast, Separator, Skeleton, Badge, Button loading
- [rules/chat.md](./rules/chat.md) — MessageScroller, Message, Bubble, Attachment, Marker, Trace; streaming, anchoring, jump-to-latest, assistant activity rows
- [rules/icons.md](./rules/icons.md) — data-icon, icon sizing, passing icons as objects
- [rules/styling.md](./rules/styling.md) — semantic colours, variants, className, spacing, size, truncate, dark mode, cn(), z-index
- [rules/base-vs-radix.md](./rules/base-vs-radix.md) — asChild versus render, Select, ToggleGroup, Slider, Accordion
- [cli.md](./cli.md) — commands, flags, presets, templates
- [registry.md](./registry.md) — authoring source registries, `include`, item definitions, dependencies, GitHub registry rules
- [customization.md](./customization.md) — theming, CSS variables, extending components
- [design-system.md](./design-system.md) — DESIGN.md, with or without a preset, to a themed app: style picking, token mapping, radius, fonts, type scale, control heights, showcase traps, verification
- [design-system-page.md](./design-system-page.md) — what goes on a design-system page and how: foundations, component tiers, pinned state matrices, contrast pairs, edge cases, do/don't, recipes
