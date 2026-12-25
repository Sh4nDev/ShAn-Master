---
name: vercel-composition-patterns
description:
  React composition patterns that hold up as a codebase grows. Use when boolean props are
  multiplying, when building a flexible component library, or when designing reusable APIs.
  Applies to compound components, render props, context providers and component
  architecture generally, including the React 19 API changes.
license: MIT
---

# Composing React components

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

The core move: instead of piling boolean props onto a component to switch its behaviour,
compose it from pieces — compound components, state lifted into providers, internals that
slot together. Code shaped this way stays flexible as it scales, and both people and AI
agents find it easier to work in.

## Reach for this when

- A component has grown a thicket of boolean props and needs refactoring
- You're building a reusable component library
- An API needs to stay flexible for consumers you haven't met yet
- Reviewing how components are architected
- Working with compound components or context providers

## Rule groups, in priority order

| Priority | Group                   | Impact | Prefix          |
| -------- | ----------------------- | ------ | --------------- |
| 1        | Component Architecture  | HIGH   | `architecture-` |
| 2        | State Management        | MEDIUM | `state-`        |
| 3        | Implementation Patterns | MEDIUM | `patterns-`     |
| 4        | React 19 APIs           | MEDIUM | `react19-`      |

## The rules at a glance

### 1. Component Architecture (HIGH)

- `architecture-avoid-boolean-props` — behaviour changes come from composition, not new booleans
- `architecture-compound-components` — complex components share state through context

### 2. State Management (MEDIUM)

- `state-decouple-implementation` — only the provider knows how state is actually stored
- `state-context-interface` — expose a generic state/actions/meta interface so implementations can be swapped
- `state-lift-state` — state lives in a provider so siblings can both reach it

### 3. Implementation Patterns (MEDIUM)

- `patterns-explicit-variants` — named variant components instead of boolean modes
- `patterns-children-over-render-props` — compose with children rather than `renderX` props

### 4. React 19 APIs (MEDIUM)

> **React 19+ only.** On React 18 or earlier, skip this group.

- `react19-no-forwardref` — drop `forwardRef`; prefer `use()` over `useContext()`

## Using the rule files

Each rule has its own file with the full reasoning and code:

```
rules/architecture-avoid-boolean-props.md
rules/state-context-interface.md
```

Inside you'll find why the rule matters, a wrong example with what's wrong about it, a
right example with why it works, and pointers for going deeper.

## Everything in one document

`REFERENCE.md` holds the complete guide with every rule expanded.
