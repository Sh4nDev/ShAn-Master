---
name: domain-modeling
description: Build and sharpen a project's domain model — use when discussing codebase terminology, writing or editing a GLOSSARY.md, or recording or editing an ADR.
---

# Domain Modeling

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

This is the *active* discipline of building a domain model while you design: challenging terms as they're used, inventing edge-case scenarios to stress them, and writing the glossary and decisions down the moment they crystallise. Merely *reading* `GLOSSARY.md` for vocabulary isn't this skill — that's a one-line habit any skill can adopt. This one is for when the model itself is changing, not just being consumed.

## Where the files live

Most repos hold a single [bounded context](https://martinfowler.com/bliki/BoundedContext.html), in the DDD sense:

```
/
├── GLOSSARY.md
├── docs/
│   └── adr/
│       ├── 0001-event-sourced-orders.md
│       └── 0002-postgres-for-write-model.md
└── src/
```

A `GLOSSARY-MAP.md` at the root signals multiple contexts; the map points to where each lives:

```
/
├── GLOSSARY-MAP.md
├── docs/
│   └── adr/                          ← system-wide decisions
├── src/
│   ├── ordering/
│   │   ├── GLOSSARY.md
│   │   └── docs/adr/                 ← context-specific decisions
│   └── billing/
│       ├── GLOSSARY.md
│       └── docs/adr/
```

Create files lazily, only when there's something to write: `GLOSSARY.md` appears when the first term is resolved, `docs/adr/` when the first ADR is needed.

## During the session

**Challenge terms against the glossary.** When the user uses a word that conflicts with the language already in `GLOSSARY.md`, call it out on the spot: "Your glossary defines 'cancellation' as X, but you seem to mean Y — which is it?"

**Sharpen fuzzy language.** Vague or overloaded terms get a precise canonical replacement proposed: "You're saying 'account' — the Customer or the User? Those are different things."

**Qualify generic nouns.** When a generic noun (action, event, status, type) would mean two things inside one context, qualify it with the concept that owns it: **Message Action**, not **Action**. Across contexts, leave it bare — the context already qualifies it.

**Test with concrete scenarios.** When domain relationships are under discussion, invent specific scenarios that probe edge cases and force precision about where one concept ends and another begins.

**Cross-check against the code.** When the user describes how something works, verify the code agrees. Contradiction found? Surface it: "Your code cancels entire Orders, but you just said partial cancellation is possible. Which is right?"

**Update `GLOSSARY.md` inline.** The moment a term resolves, write it in — don't batch these up for later. Follow the format in [GLOSSARY-FORMAT.md](./GLOSSARY-FORMAT.md). Keep the glossary free of implementation details: it is not a spec, not a scratch pad, and not a repository for implementation decisions. A glossary, nothing else.

**Offer ADRs sparingly.** Propose one only when all three hold:

1. **Hard to reverse** — changing your mind later carries a meaningful cost.
2. **Surprising without context** — a future reader will wonder "why did they do it this way?"
3. **A real trade-off** — genuine alternatives existed, and one was picked for specific reasons.

Any of the three missing? Skip the ADR. When one is warranted, use the format in [ADR-FORMAT.md](./ADR-FORMAT.md).
