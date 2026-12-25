---
name: tailwind-design-system
description: Build design systems that scale on Tailwind CSS v4 — design tokens, component libraries, and responsive patterns. Use when creating a component library, implementing a design system, or standardising UI patterns across a codebase.
metadata:
  opencode/autoinvoke: true
---

# A design system on Tailwind v4

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Production-grade design systems built the v4 way: configuration in CSS rather than JavaScript, tokens for every decision, component variants, responsive patterns, and accessibility baked in.

> **Scope:** this targets Tailwind CSS v4 (2024 and later). Projects still on v3 should follow the [upgrade guide](https://tailwindcss.com/docs/upgrade-guide).

## When to use it

- Standing up a component library on Tailwind v4
- Implementing design tokens and theming with CSS-first configuration
- Building components that are responsive and accessible
- Standardising UI patterns across a codebase
- Migrating a project from Tailwind v3 to v4
- Setting up dark mode with native CSS features

## What changed from v3

| v3 habit                              | v4 replacement                                                        |
| ------------------------------------- | --------------------------------------------------------------------- |
| `tailwind.config.ts`                  | `@theme` declared in CSS                                              |
| `@tailwind base/components/utilities` | `@import "tailwindcss"`                                               |
| `darkMode: "class"`                   | `@custom-variant dark (&:where(.dark, .dark *))`                      |
| `theme.extend.colors`                 | `@theme { --color-*: value }`                                         |
| `require("tailwindcss-animate")`      | CSS `@keyframes` inside `@theme`, plus `@starting-style` for entries  |

## A working starting point

Semantic tokens in OKLCH keep perceived lightness even across hues. Radius and animation tokens live beside the colours, keyframes declared inside `@theme` are emitted when an `--animate-*` variable references them, and dark mode is a class-driven variant that simply re-points the same tokens.

```css
/* app.css — CSS-first configuration for Tailwind v4 */
@import "tailwindcss";

@theme {
  /* Semantic colours in OKLCH for even perceived lightness */
  --color-background: oklch(100% 0 0);
  --color-foreground: oklch(14.5% 0.025 264);

  --color-primary: oklch(14.5% 0.025 264);
  --color-primary-foreground: oklch(98% 0.01 264);

  --color-secondary: oklch(96% 0.01 264);
  --color-secondary-foreground: oklch(14.5% 0.025 264);

  --color-muted: oklch(96% 0.01 264);
  --color-muted-foreground: oklch(46% 0.02 264);

  --color-accent: oklch(96% 0.01 264);
  --color-accent-foreground: oklch(14.5% 0.025 264);

  --color-destructive: oklch(53% 0.22 27);
  --color-destructive-foreground: oklch(98% 0.01 264);

  --color-border: oklch(91% 0.01 264);
  --color-ring: oklch(14.5% 0.025 264);

  --color-card: oklch(100% 0 0);
  --color-card-foreground: oklch(14.5% 0.025 264);

  /* Offset colour behind focus rings */
  --color-ring-offset: oklch(100% 0 0);

  /* Corner radii */
  --radius-sm: 0.25rem;
  --radius-md: 0.375rem;
  --radius-lg: 0.5rem;
  --radius-xl: 0.75rem;

  /* Animation tokens; keyframes in @theme emit when referenced */
  --animate-fade-in: fade-in 0.2s ease-out;
  --animate-fade-out: fade-out 0.2s ease-in;
  --animate-slide-in: slide-in 0.3s ease-out;
  --animate-slide-out: slide-out 0.3s ease-in;

  @keyframes fade-in {
    from { opacity: 0; }
    to { opacity: 1; }
  }

  @keyframes fade-out {
    from { opacity: 1; }
    to { opacity: 0; }
  }

  @keyframes slide-in {
    from {
      transform: translateY(-0.5rem);
      opacity: 0;
    }
    to {
      transform: translateY(0);
      opacity: 1;
    }
  }

  @keyframes slide-out {
    from {
      transform: translateY(0);
      opacity: 1;
    }
    to {
      transform: translateY(-0.5rem);
      opacity: 0;
    }
  }
}

/* Class-based dark mode via a custom variant */
@custom-variant dark (&:where(.dark, .dark *));

/* Dark theme: same token names, darker values */
.dark {
  --color-background: oklch(14.5% 0.025 264);
  --color-foreground: oklch(98% 0.01 264);

  --color-primary: oklch(98% 0.01 264);
  --color-primary-foreground: oklch(14.5% 0.025 264);

  --color-secondary: oklch(22% 0.02 264);
  --color-secondary-foreground: oklch(98% 0.01 264);

  --color-muted: oklch(22% 0.02 264);
  --color-muted-foreground: oklch(65% 0.02 264);

  --color-accent: oklch(22% 0.02 264);
  --color-accent-foreground: oklch(98% 0.01 264);

  --color-destructive: oklch(42% 0.15 27);
  --color-destructive-foreground: oklch(98% 0.01 264);

  --color-border: oklch(22% 0.02 264);
  --color-ring: oklch(83% 0.02 264);

  --color-card: oklch(14.5% 0.025 264);
  --color-card-foreground: oklch(98% 0.01 264);

  --color-ring-offset: oklch(14.5% 0.025 264);
}

/* Base layer: borders and body take the tokens by default */
@layer base {
  * {
    @apply border-border;
  }

  body {
    @apply bg-background text-foreground antialiased;
  }
}
```

## Core ideas

### Tokens form a hierarchy

Abstract brand values feed semantic tokens named for their purpose, which in turn feed component-specific tokens:

```
Brand Tokens (abstract)
    └── Semantic Tokens (purpose)
        └── Component Tokens (specific)

Example:
    oklch(45% 0.2 260) → --color-primary → bg-primary
```

Components consume the semantic layer, so a rebrand touches token values rather than every class list.

### Components layer the same way

```
Base styles → Variants → Sizes → States → Overrides
```

Each layer adds only what it owns: the base sets structure, variants set character, sizes set scale, states respond to interaction, and overrides are the last resort rather than the first tool.

## Going deeper

Worked patterns and fuller examples live in `references/details.md`; read it when this overview is not enough to decide.
