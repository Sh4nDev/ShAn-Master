---
name: codebase-design
description: A shared vocabulary for designing deep modules. Use when someone wants to design or improve a module's interface, find opportunities to deepen it, decide where a seam belongs, make code easier to test or for an AI to navigate, or when another skill needs this deep-module language.
---

# Designing deep modules

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Aim for **deep modules**: substantial behaviour behind a small
interface, sitting at a clean seam, testable through that interface.
Use this language and these principles wherever code is being designed
or restructured. The payoff is leverage for callers, locality for
maintainers, and testability for everyone.

## Glossary

Use these terms exactly; do not substitute "component", "service",
"API" or "boundary". Consistent language is the whole point.

**Module**: anything with an interface and an implementation,
deliberately scale-agnostic — a function, a class, a package, a slice
spanning tiers. _Avoid_: unit, component, service.

**Interface**: everything a caller must know to use the module
correctly — the type signature, but also invariants, ordering
constraints, error modes, required configuration and performance
characteristics. _Avoid_: API, signature (both too narrow; they name
only the type-level surface).

**Implementation**: what lives inside a module, its body of code.
Distinct from **Adapter**: something can be a small adapter with a
large implementation (a Postgres repo) or a large adapter with a small
implementation (an in-memory fake). Say "adapter" when the seam is the
topic, "implementation" otherwise.

**Depth**: leverage at the interface — how much behaviour a caller, or a
test, can exercise per unit of interface they must learn. A module is
**deep** when much behaviour sits behind a small interface, **shallow**
when the interface is nearly as complex as the implementation.

**Seam** _(Michael Feathers)_: a place where behaviour can change
without editing in that place; the *location* where a module's
interface lives. Where the seam goes is its own design decision,
separate from what sits behind it. _Avoid_: boundary (overloaded with
DDD's bounded context).

**Adapter**: a concrete thing satisfying an interface at a seam. It
describes *role* — what slot it fills — not substance, what is inside.

**Leverage**: what callers gain from depth. More capability per unit of
interface learned; one implementation paying back across N call sites
and M tests.

**Locality**: what maintainers gain from depth. Change, bugs, knowledge
and verification concentrate in one place instead of spreading across
callers. Fix once, fixed everywhere.

## Deep versus shallow

**Deep module** — small interface, lots of implementation:

```
┌─────────────────────┐
│   Small Interface   │  ← few methods, simple params
├─────────────────────┤
│                     │
│  Deep Implementation│  ← complex logic hidden
│                     │
└─────────────────────┘
```

**Shallow module** — large interface, little implementation (avoid):

```
┌─────────────────────────────────┐
│       Large Interface           │  ← many methods, complex params
├─────────────────────────────────┤
│  Thin Implementation            │  ← just passes through
└─────────────────────────────────┘
```

Designing an interface, ask:

- Can the method count come down?
- Can the parameters get simpler?
- Can more complexity hide inside?

## Principles

- **Depth belongs to the interface, not the implementation.** Inside, a
  deep module may be composed of small, mockable, swappable parts; they
  simply are not part of the interface. A module can hold **internal
  seams** (private to its implementation, used by its own tests)
  alongside the **external seam** at its interface.
- **The deletion test.** Imagine deleting the module. Complexity
  vanishing means it was a pass-through; complexity reappearing across
  N callers means it was earning its keep.
- **The interface is the test surface.** Callers and tests cross the
  same seam. Wanting to test *past* the interface suggests the module
  is the wrong shape.
- **One adapter, hypothetical seam; two adapters, real seam.** Do not
  introduce a seam unless something actually varies across it.

## Designing so testing is natural

1. **Accept dependencies; do not create them.**

   ```typescript
   // Testable
   function processOrder(order, paymentGateway) {}

   // Hard to test
   function processOrder(order) {
     const gateway = new StripeGateway();
   }
   ```

2. **Return results; do not produce side effects.**

   ```typescript
   // Testable
   function calculateDiscount(cart): Discount {}

   // Hard to test
   function applyDiscount(cart): void {
     cart.total -= discount;
   }
   ```

3. **Keep the surface small.** Fewer methods mean fewer tests; fewer
   parameters mean simpler test setup.

## How the terms relate

- A **Module** has exactly one **Interface** — the surface presented to
  callers and tests.
- **Depth** is a property of a **Module**, measured against its
  **Interface**.
- A **Seam** is where a **Module**'s **Interface** lives.
- An **Adapter** sits at a **Seam** and satisfies the **Interface**.
- **Depth** yields **Leverage** for callers and **Locality** for
  maintainers.

## Framings rejected here

- **Depth as implementation-lines over interface-lines** (Ousterhout):
  it rewards padding the implementation. Depth-as-leverage is the
  measure instead.
- **"Interface" as the TypeScript keyword or a class's public
  methods**: too narrow — interface here covers every fact a caller
  must know.
- **"Boundary"**: overloaded with DDD's bounded context. Say **seam** or
  **interface**.

## Going deeper

- **Deepening a cluster given its dependencies**:
  [DEEPENING.md](DEEPENING.md) — dependency categories, seam discipline,
  replace-don't-layer testing.
- **Exploring alternative interfaces**:
  [DESIGN-IT-TWICE.md](DESIGN-IT-TWICE.md) — parallel sub-agents design
  the interface several radically different ways, then compare on
  depth, locality and seam placement.
