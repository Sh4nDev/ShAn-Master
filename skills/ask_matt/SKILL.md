---
name: ask-matt
description: A router across the skills in this repo — ask it which skill or flow matches the situation you are in.
disable-model-invocation: true
---

# Ask Matt

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Nobody holds every skill in memory, so this file answers "which one do I reach for?" The summaries below are orientation only: before describing what a skill does, or suggesting a step can be skipped, read that skill's own SKILL.md.

Vocabulary for the map: a **flow** is a route through several skills. Most work travels one **main flow**; three **on-ramps** feed into it; the rest is standalone, apart from a vocabulary layer running underneath everything.

## The main flow: idea → ship

This is the road most work takes — you have an idea and want it built.

1. **`/grill-with-docs`** sharpens the idea through an interview. Whenever you are **working in a working directory**, start here: it is stateful and keeps what it learns in `GLOSSARY.md` and ADRs. With no working directory, `/grill-me` (under Standalone) is the equivalent. Both drive the same `/grilling` primitive; `grill-with-docs` additionally leaves a paper trail, which makes it the better choice whenever a repo exists to leave one in.
2. **Branch: can conversation settle every question?** A question that needs a runnable answer — state, business logic, a UI you have to see — detours through a prototype, with **`/handoff`** bridging in both directions, because a prototype lives in its own directory and that is exactly what `/handoff` exists for (see Phase boundaries):
   - **`/handoff`** out, then a fresh session opened against that file,
   - **`/prototype`** to answer the question with throwaway code,
   - **`/handoff`** back with what was learned, referenced from the original idea thread.
3. **Branch: is this a multi-session build?**
   - **Yes** → **`/to-spec`** turns the thread into a spec, then **`/to-tickets`** splits it into tracer-bullet tickets, each declaring its **blocking edges**. The tickets are then worked one of two ways:
     - **`/implement`** per ticket, **`/clear`ing context between each one**. On a local tracker that is one file per ticket under `.scratch/<feature>/issues/`, worked blockers-first by hand; on a real tracker the edges become native blocking links, so any ticket whose blockers are done can be picked up. A run needs only its ticket and the spec, making the previous run's context disposable.
     - **`/implement-spec`** takes the whole spec in a single run. It reads the tickets as a **task graph**, runs implementer subagents across the ready **frontier** in parallel, and lands everything on one **integration branch**. Choose it when you would rather orchestrate the build than drive each ticket yourself.
   - **No** → **`/implement`** right here, in the same context window.

   Either way, building means driving **`/tdd`** (one red-green slice at a time) and closing with **`/code-review`**, a two-axis review (Standards + Spec) of the diff. `/implement` runs both per ticket; `/implement-spec`'s implementers each drive `/tdd`, and it runs one `/code-review` over the integration branch. `/tdd` also stands alone when you want one concrete behaviour built test-first without a full spec, and `/code-review` stands alone whenever a branch or PR needs reviewing against a fixed point.

   When the work becomes a pull request, **`/pr`** shapes the body: the smallest visual that shows the change, before/after evidence that it works, and a one-way or two-way door call. It is model-invoked, so the agent reaches for it whenever it writes a PR.

4. **`/retro`** closes the loop. After a build — especially one that went sideways — it reviews the session and proposes changes to the agent's **environment**, not the code: navigation pointers, automated checks, the coding standards `/code-review` enforces, steering files, tooling. Mechanical mistakes become deterministic checks; judgement calls become coding standards. The next build starts from a better environment.

### Context hygiene

Steps 1–3 stay in **one unbroken context window** — no compacting or clearing until after `/to-tickets` — so grilling, spec, and tickets all build on the same thinking. Each `/implement` then starts fresh from its ticket and spec. `/retro` runs in the session it looks back on, before any clear; afterwards, point it at that session's log.

The ceiling on this is the **[smart zone](https://www.aihero.dev/ai-coding-dictionary/smart-zone)**: the window (~150k tokens on state-of-the-art models) inside which the model still reasons sharply. A session approaching it before `/to-tickets` should not push on degraded; `/compact` at the nearest phase boundary and carry on (see Phase boundaries).

## On-ramps

Starting situations that generate work and then merge onto the main flow.

- **Bugs and requests piling up** → **`/triage`**, which moves issues through triage roles and produces agent-ready issues for **`/implement`** to pick up later.

  Triage covers only issues **you didn't create**: bug reports, incoming feature requests, anything arriving raw. Tickets from `/to-tickets` are already agent-ready, so **don't triage them**.

- **Something's broken** → **`/diagnosing-bugs`**, for the hard cases: the bug that resists a first glance, the intermittent flake, the regression that crept in between two known-good states. It refuses to theorise until it holds a **tight feedback loop** — one command that already goes red on *this* bug — then fixes with a regression test. With the fix in, run **`/retro`** in the same session to ask what would have prevented the bug; where the real finding is that no good seam exists to lock it down, that is a job for **`/improve-codebase-architecture`**.

- **A huge, foggy effort — a greenfield project or a huge feature build, too big for one session** → **`/wayfinder`**, the most cognitively demanding flow here. When the route from here to the destination isn't visible yet, it charts a **shared map** of **decision tickets** on the issue tracker and resolves them one at a time, producing **decisions, not deliverables**, until the fog is pushed back and the way is clear. `/grill-with-docs` sharpens an idea you can hold in one session; wayfinder is for the idea you can't. It is slower and denser, so reserve it for exactly that, never a well-scoped feature.

  When the map clears, **it hands off; it doesn't build**: merge onto the main flow at **`/to-spec`**, which collapses the map's linked decisions into a buildable plan, then `/to-tickets` and `/implement` as usual. Looping the map straight into `/implement` skips that collapse and throws the linked detail away, so go directly to `/implement` only when the effort turned out genuinely small.

## Codebase health

Upkeep rather than feature work.

- **`/improve-codebase-architecture`** runs whenever a spare moment appears, to keep the codebase good for agents to operate in. It surfaces **deepening opportunities**; choosing one _generates an idea_ that enters the main flow at `/grill-with-docs`. It is the survey that finds candidates; **`/codebase-design`** (below) is the bench the chosen one is designed on.

## Vocabulary underneath

Two model-invoked references run *beneath* the other skills, each the single source of truth for its vocabulary. Reach for them directly when the **words**, not the process, are the problem — or let the skills above pull them in.

- **`/domain-modeling`**: sharpening the project's *domain* language — challenging a fuzzy term, resolving an overloaded word ("account" doing three jobs), recording a hard-to-reverse decision as an ADR. This is the active discipline `/grill-with-docs` drives to keep `GLOSSARY.md` a clean glossary.
- **`/codebase-design`** holds the deep-module vocabulary (module, interface, depth, seam, adapter, leverage, locality) for designing a module's *shape*: much behaviour behind a small interface at a clean seam. Both `/tdd` and `/improve-codebase-architecture` speak it.

## Phase boundaries

A **phase** is a chunk of work inside a session: the grilling, the implementation, the QA. At the **boundary** between two phases there are five options, and choosing among them is the fuzziest decision in this whole map:

- **Continue**: stay put. Costs nothing, loses nothing.
- **`/clear`**: empty the window, when nothing here matters to what comes next.
- **`/handoff`** writes a portable markdown file. It is narrow: only for a **new harness**, a **new directory**, a **colleague**, or forking a side task **mid-phase**. Portability is what it buys.
- **Subagent**: a tightly-scoped task goes to its own window and returns a report.
- **`/compact`** compresses this context and seeds a fresh session with it. This is the **default**, at the bottom of the tree rather than the first reach.

[PHASE-BOUNDARIES.md](PHASE-BOUNDARIES.md) holds the ordered tree: the five questions, the reasoning behind each branch, and why the primary-source cost makes **Continue** the one to rule out first. Decide **at** a boundary; mid-phase, continue or split the rest into subagents.

## Standalone

Off the main flow entirely.

- **`/grill-me`**: the same relentless interview as `/grill-with-docs`, but **stateless** — nothing saved locally, no `GLOSSARY.md` built. Use it when you are **not working in a working directory**: sharpening a plan, a design, a piece of writing, anything with no repo under it. Inside a working directory, `/grill-with-docs` runs the same interview and leaves a paper trail, so it is strictly better.
- **`/grilling`** is the interview primitive itself: rounds, the frontier, facts are the agent's job and decisions are yours. `/grill-me` and `/grill-with-docs` are its two named entrances, and `/triage`, `/wayfinder`, and `/improve-codebase-architecture` all run it internally. Reach for it directly only when you want the interview with no wrapper.
- **`/prototype`** is a small, throwaway program answering one design question: does this state model feel right, or what should this UI look like. Throwaway constrains how the code is written, not a promise to destroy it: the answer folds into the real code, and the prototype is kept as a **primary source** on a `prototype/<name>` branch out of main, pointed at from the implementation issue. It is the detour in step 2 of the main flow, but worth reaching for whenever a design question is hard to settle on paper.
- **`/research`** delegates reading legwork to a **background agent**, which investigates a question against **primary sources** and leaves a cited Markdown file in the repo. Keep working while it reads. Its file is material to take *into* the main flow at `/grill-with-docs` — research feeds the thinking rather than replacing it.
- **`/to-questionnaire`** applies when the blocker sits in **someone else's** head rather than yours or the codebase, and writes them a questionnaire to fill in. It inverts `/grill-me`: instead of interviewing you about the subject, it interviews you about the **send** — who it goes to, what you need back — and aims the questions at the gap. What returns is material for `/grill-with-docs` or `/to-spec`.
- **`/wizard`** covers steps only a **human** can take: provisioning infrastructure, setting up credentials or CI secrets, clicking through an unfamiliar third-party dashboard, running a one-off migration or cutover. It generates an interactive bash script that opens each URL, captures each value, and writes it into `.env` and GitHub secrets, so the procedure stops being something re-explained to an agent every time. Model-invoked: the agent reaches for it the moment it hits a wall only you can pass. If the agent could do it itself, it should; this is for where a human is genuinely in the loop.
- **`/wait-what`** corrects a message that didn't land. Used mid-conversation, inside any other skill, the agent re-pitches what it just said with the missing context, in plain English, using the `GLOSSARY.md` vocabulary. It works after the fact; `/grill-with-docs` is the upfront cure, because a shared language agreed early stops the jargon arriving at all.
- **`/teach`**: learn a concept across multiple sessions, with the current directory as a stateful workspace.
- **`/writing-for-agents`** is the reference for documents agents consume: skills, AGENTS.md, pointed-at docs.

## Precondition

**`/setup-matt-pocock-skills`** runs before your first engineering flow, configuring the issue tracker, triage labels, and doc layout the other skills assume. Custom issue trackers also work.
