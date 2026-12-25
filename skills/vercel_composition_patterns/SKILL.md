---
name: vercel-composition-patterns
description:
  React composition approaches that stay manageable as a codebase grows.
  Apply them when boolean props are multiplying, when building a flexible
  component library, or when shaping reusable APIs — compound components,
  render props, context providers, and component architecture generally.
  Covers the React 19 API shifts too.
license: MIT
metadata:
  opencode/autoinvoke: true
  author: vercel
  version: '1.0.0'
---

# Composing React components well

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

The core idea: instead of piling boolean props onto a component to switch its behaviour, let callers assemble the pieces they need. Compound components, state lifted into providers, and composed internals keep APIs flexible, and the resulting code stays easier for people and AI agents alike to navigate as it grows.

## When this applies

- A component has accumulated many boolean props and needs refactoring
- You are building a reusable component library
- You are designing a flexible component API from scratch
- Component architecture is under review
- The work involves compound components or context providers

## The rule groups, in priority order

| Priority | Group                   | Impact | Prefix          |
| -------- | ----------------------- | ------ | --------------- |
| 1        | Component Architecture  | HIGH   | `architecture-` |
| 2        | State Management        | MEDIUM | `state-`        |
| 3        | Implementation Patterns | MEDIUM | `patterns-`     |
| 4        | React 19 APIs           | MEDIUM | `react19-`      |

## Rules at a glance

### 1. Component Architecture (HIGH)

- `architecture-avoid-boolean-props` — behaviour differences belong in composition, not in new boolean flags.
- `architecture-compound-components` — complex components share state through context across their sub-parts.

### 2. State Management (MEDIUM)

- `state-decouple-implementation` — only the provider knows how state is actually stored and updated.
- `state-context-interface` — expose a generic interface of state, actions, and meta so implementations can be swapped by injection.
- `state-lift-state` — state siblings both need belongs in a provider above them.

### 3. Implementation Patterns (MEDIUM)

- `patterns-explicit-variants` — separate named variant components beat boolean mode switches.
- `patterns-children-over-render-props` — pass content as children rather than through `renderX` props.

### 4. React 19 APIs (MEDIUM)

> **React 19 and later only.** On React 18 or earlier, ignore this group.

- `react19-no-forwardref` — drop `forwardRef`, and read context with `use()` instead of `useContext()`.

## Reading the details

Each rule has its own file with the reasoning and worked examples:

```
rules/architecture-avoid-boolean-props.md
rules/state-context-interface.md
```

A rule file explains why the pattern matters, shows the incorrect version and what is wrong with it, then the correct version, with extra context and references at the end.

For everything expanded into a single document, see `AGENTS.md`.
