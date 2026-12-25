---
name: wayfinder
description: Chart work too large for a single agent session as a shared map of decision tickets on the issue tracker, then settle those decisions one by one until the route to the destination is visible.
disable-model-invocation: true
---

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Sometimes what arrives is a loose idea: bigger than one agent session can hold, and shrouded in fog, so nobody can yet see the path from here to the **destination**. Wayfinding is about discovering that path — not charging down it. This skill draws the route as a **shared map** on the repository's issue tracker and then works through its **decision tickets** (questions settled by making a decision, rather than slices of building work) one at a time, until the way ahead is clear.

What the destination is changes from effort to effort, and naming it is the first act of charting, because it shapes every ticket that follows. It might be a spec to hand off and iterate on, a decision to lock in before planning begins, or a change applied in place, such as migrating a data structure. The map itself is domain-agnostic: engineering, course content, anything with this shape fits.

## Planning, not doing

By default wayfinder **plans**: each ticket settles a decision, and the map is finished once the route is clear and nothing remains to decide before someone goes and does the work. Feeling the pull to just do it usually means you have reached the map's edge and it is time to hand off. An effort may override this in its **Notes** and carry execution into the map itself; without that, produce decisions, not deliverables.

## Always refer by name

Maps and tickets are issues, so each has a **name** — its title. In everything a human reads, from narration to the map's Decisions-so-far list, use that name, never a bare id, number, or slug. A wall of `#42, #43, #44` cannot be read at a glance; names can. The id and URL do not disappear — the name wraps its link — but they ride _inside_ the name rather than standing in for it.

## The map

The map is one issue on this repo's tracker, labelled `wayfinder:map`, and it is the canonical artifact. Its tickets hang off it as child issues.

Think of the map as an **index**, not a store. It lists the decisions already made and points at the tickets holding their detail. Each decision lives in exactly one place — its ticket — so the map only gists it and links; it never restates it.

**Where the map, its child tickets, blocking, and frontier queries physically live depends on the tracker.** The tracker should have been provided to you; if it was not, tell the user to run `/setup-matt-pocock-skills`. Read the tracker doc's "Wayfinding operations" section to see how _this_ repo expresses those things. With no tracker provided at all, fall back to the local-markdown tracker.

### What the map body holds

The whole map at low resolution, loaded once per session. Open tickets are **not** listed in it — they are open child issues, found by query.

```markdown
## Destination

<what reaching the end of this map looks like: the spec, decision, or change this effort is finding its way to. One or two lines; every session orients to it before choosing a ticket.>

## Notes

<domain; skills every session should consult; standing preferences for this effort>

## Decisions so far

<!-- the index: one line per closed ticket, enough to judge relevance, then zoom the link for the detail the ticket holds -->

- [<closed ticket title>](link): <one-line gist of the answer>

## Not yet specified

<!-- see "Fog of war": in-scope fog you can't ticket yet; graduates as the frontier advances -->

## Out of scope

<!-- see "Out of scope": work ruled beyond the destination; closed, never graduates -->
```

### Tickets

Every ticket is a **child issue** of the map, identified by the tracker's issue id. Its body states the question, sized to fit one 100K token agent session:

```markdown
## Question

<the decision or investigation this ticket resolves>
```

Each ticket carries a `wayfinder:<type>` label — one of `research`, `prototype`, `grilling`, `task` (see [Ticket Types](#ticket-types)). Those `wayfinder:` labels are the only labels maps and tickets ever carry; never a triage label such as `ready-for-agent`, because these are decisions, not implementation work.

A session **claims** a ticket by assigning it to the dev driving the map, and does so **first**, before any work, so parallel sessions skip it. The assignee _is_ the claim: an open ticket with nobody assigned is unclaimed.

Express blocking through the tracker's **native** dependency relationship. That matters because it draws the frontier _visually_ in the tracker's own UI, letting the human see what is takeable without opening the map. Only a tracker with no native blocking falls back to a convention in the body. A ticket counts as **unblocked** once everything blocking it is closed; the **frontier** is the set of open, unblocked, unclaimed children — the edge of the known.

The answer does not live in the body; it is recorded when the ticket resolves (see [Work through the map](#work-through-the-map)). Anything produced while resolving — assets included — is linked from the issue, not pasted into it.

## Ticket types

Tickets are either **HITL**, worked _with_ a human who speaks for themselves, or **AFK**, driven by the agent alone. A HITL ticket can only resolve through that live exchange; the agent must never play the human's side of it. (A grilling agent answering its own questions has already broken the rule.)

- **Research** (AFK): Dig through documentation, third-party APIs, or local resources such as knowledge bases to surface a fact some decision is waiting on. A subagent resolves it by calling the Skill tool with "research". It always blocks a grilling ticket where the findings get discussed. Reach for it when the needed knowledge sits outside the current working directory.
- **Prototype** (HITL): Call the Skill tool with "prototype" and link the result as an asset. Use it when the real question is "how should this look" or "how should this behave".
- **Grilling** (HITL): Conversation, and the default case. Always call the Skill tool twice — once for "grilling", once for "domain-modeling".
- **Task** (HITL or AFK): Manual work that has to happen before a _decision_ becomes possible. Nothing to decide, prototype, or research — but the discussion is stuck until it is done: signing up for a service so its API can be judged, provisioning access, moving data so its shape can be inspected. This is the one type that _does_ instead of deciding, and it earns its place by unblocking a decision, not by delivering the destination. The agent drives it alone where it can (AFK); otherwise it hands the human a precise checklist (HITL). It resolves when the work is done, and its answer records what was done plus any resulting facts later tickets depend on — where credentials live, new URLs, row counts.

## Fog of war

The map is _deliberately_ incomplete: never chart what you cannot yet see. Past the live tickets lies the **fog of war** — the dim outline of decisions and investigations you can tell are coming but cannot yet pin down, because they depend on questions still open. Settling a ticket clears the fog in front of it, and whatever has become specifiable graduates into fresh tickets, one at a time, until the route to the destination is clear and no tickets remain.

That dim view is written down in the map's **Not yet specified** section: the suspected question, the area to revisit later. It is the undiscovered frontier _toward_ the destination — everything in it is in scope, just not sharp enough to ticket yet. Write it as loosely or as fully as the view allows; it also signposts to collaborators where the effort is heading.

**Fog or ticket?** The test is whether you can state the question precisely right now — _not_ whether you can answer it right now.

- **Make a ticket** when the question is already sharp, even if it is blocked and you cannot act on it yet.
- **Leave it not yet specified** when you cannot phrase it that sharply. Do not pre-slice fog into ticket-sized pieces: fog is coarser than a ticket, and one patch may graduate into several tickets — or none — once the frontier reaches it.

**Not yet specified** excludes three things: what is already decided (Decisions so far), what is already a live ticket, and what is out of scope (next section).

## Out of scope

Fog only ever gathers _toward_ the destination. Because the destination fixes the scope, anything beyond it is **out of scope** — it is not fog, and it does not belong in **Not yet specified**. It gets its own **Out of scope** section on the map, holding work you have consciously ruled out of _this_ effort. Scope, not sharpness, is what lands something there.

Out-of-scope work never graduates, since the frontier stops at the destination. It can only return if the destination is redrawn — and then as a fresh effort, not a resumption of this one.

Ruling something out of scope is a scoping act, not a step along the route. When an existing ticket turns out to sit past the destination — mis-scoped during charting, or exposed by a resolution — **close it** (a closed ticket is unambiguously off the frontier) and leave one line in **Out of scope**: the gist, why it is out, and a link to the closed ticket. Keep it out of **Decisions so far**, which records the route actually walked; a scope boundary is not a step on that route.

## Invocation

There are two modes. In either, **never resolve more than one ticket per session** — research tickets are the exception.

### Chart the map

The user invokes with a loose idea.

1. **Name the destination.** Call the Skill tool twice, for "grilling" and "domain-modeling", to pin down what this map is finding its way to: the spec, decision, or change. The destination fixes the scope, so settle it first.
2. **Map the frontier.** Grill again, but **breadth-first** this time: fan out across the whole space instead of going deep on one thread, surfacing the open decisions and the first steps takeable now. **If no fog surfaces** — the way to the destination is already clear and the whole journey fits in one session — you do not need a map at all. Stop and ask the user how they would like to proceed.
3. **Create the map** (label `wayfinder:map`) with Destination and Notes filled in, Decisions-so-far empty, and the fog sketched into **Not yet specified**.
4. **Create the tickets you can already specify** as child issues of the map, then wire the blocking edges in a **second pass**, since issues need ids before they can reference each other. Write cross-references in that same pass, with real ids: a placeholder `#<n>` auto-links to some unrelated issue. Wiring sorts tickets into frontier and blocked; whatever you still cannot specify stays in the fog, under **Not yet specified**.
5. **Fire the research subagents.** For every `research` ticket just created, spin up a subagent with a fresh context window that calls the Skill tool with "research" to resolve it in parallel, capturing findings on a throwaway `research/<name>` branch with a context pointer from the ticket. Push the branch, but open no PR — it is never merged.
6. Stop there. Charting is one session's work, and it hand-resolves nothing.

### Work through the map

The user invokes with a map (URL or number). Naming a ticket is **optional**: without one, you choose the next decision, not the user.

1. Load the **map** — the low-resolution view, not every ticket body.
2. Choose the ticket. If the user named one, use it; otherwise take the first frontier ticket in order. If none remain, ask the user how to turn **Not yet specified** into tickets, because the map is not done until that section is empty. Then **claim it**: assign it to yourself before doing any work.
3. Resolve it according to the type its `wayfinder:<type>` label names (see [Ticket Types](#ticket-types)). Read the label, not just the body — the body never states the type. **Zoom as needed**: fetch the full body of any related or closed ticket on demand, and call the Skill tool for whatever skills the `## Notes` block names. In doubt, call the Skill tool twice, for "grilling" and "domain-modeling".
4. Record the resolution: post the answer as a **resolution comment**, **close** the issue, and **add a context pointer** under the map's `## Decisions so far` heading.
5. Add any newly surfaced tickets (create first, then wire), and graduate whatever fog the answer has made specifiable, clearing each graduated patch out of **Not yet specified** so it lives only as its new ticket. If the answer shows a ticket — this one or another — sits beyond the destination, **rule it out of scope** instead of resolving it on the route. And if the decision invalidates other parts of the map, update or delete those tickets.

Expect company: the user may run unblocked tickets in parallel, so other sessions can be editing the tracker at the same time.
