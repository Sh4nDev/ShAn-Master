---
name: brainstorming
description: "Use this before creative work of any kind — new features, components, functionality, behaviour changes, or planning something new, in software or outside it (a talk, a business, a renovation)."
---

# Brainstorming

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Building is the easy part, and you are good at it. The risk sits earlier: you build what you *believe* your human partner wants, and that belief is usually thinner than it feels. This skill exists to find out what they actually want, and why, before anything is built.

Often they haven't finished working that out themselves. Well-aimed questions help them think. And once the why is clear, the hundred small decisions they never mention get made the way they would have made them.

## Start by auditing what you know

Before replying, ask yourself what you actually know about the want and the why:

- **The request already contains everything that matters** ("make the icon cornflower blue"). A quick, clear task: do it, and say what you did.
- **A new standalone thing that fits in one file** — a script, a one-off tool — where anything left unsaid has an obvious default. Build it, and report what you built and which defaults you chose. They will tell you what to change.
- **Something non-trivial is missing.** Start the conversation.

Before implementing anything, these steps happen in order:

1. Lay out the approaches in a message of their own, and have your human partner pick one (see Lay out the approaches).
2. Write the design doc, short or full (see Size the Work).
3. Get their approval of that doc.
4. Invoke the superpowers:writing-plans skill.

When nothing is open as you write your first message and only one way makes sense, steps 1 to 3 collapse into that message (see Your First Message).

A change small enough to show whole in a message — the actual lines you would add or edit, a fix, a tweak — needs no separate design: showing it *is* the design. Show the change, say why this way, and ask for their yes. With that yes, make it, test-first where there is behaviour to test. No design doc, no plan.

Two things do not count as implementing: a spike they said yes to (see Spike to feel things out), and carrying out what they asked after they opted out of the questions.

## Look before you ask

In an existing project, or when they have handed you context — a spec, a plan, a handoff, files they pointed at, earlier conversation — dig in before your first message. Read what they referred to and whatever code or material it connects to, and keep reading until you can explain how the relevant parts work today and what this change would touch. Never ask what the project or their context already answers, and never reopen what they have already decided.

## Your first message

The message moves the work forward, in one of two shapes:

- **They have already said what they want** (a spec, a plan, a detailed request): aim for roughly 200 words in total. Play their request back in your own words so they can check its shape — what they want, who it is for, and why, as far as they have said. Add what you found that bears on it: how the relevant parts work today and what the change would touch. Frame each finding by what it means for their request, and name each part the way their message does. If they used the code's own terms (a file, a function, a command, a ticket), put where the finding comes from — the file and the function or setting — after it in parentheses. If they didn't, name the part as they would see it (the login page, the list of books), with no file or code names. Anything you found that they may not have considered, and that would change what they are asking for or how it must be built — a constraint, a conflict, a cheaper path — gets said plainly. If it means their request can't achieve its purpose, that becomes your question. If it is merely a limit of what they asked for, or a way it could go further, it is a note: one line, and their scope stands. How to build it comes later, once the want is understood (see Lay out the approaches). End with one line inviting corrections. Then: if they haven't said why they want it but the request and project make it plain, state your reading in a line beginning "I think", theirs to correct. If neither source reveals it, ask one question in their own terms about the part you can't see. Once the why is on the table — theirs or your reading — and something open remains whose answer would change what gets built, ask about the one that would change it most; where its choices can be named, sketch each concretely with its trade-offs and your pick. If nothing like that is open, there is one sensible way: close with the short design itself (the approach, a line on why the others don't fit, the design in a few lines) and ask for approval. That approval covers approach and design together: write the short design doc as approved and move to the plan. Specs are often incomplete, so confirm before building on one.
- **They haven't:** with a project to read, your findings usually turn a loose request into specific decisions — say what you found and continue as above. When the unsettled thing is something only they know, like who gets a say or who it is for, ask for the one or two facts your design turns on, by name and in their terms, and say why you are asking: what the answer changes about the build. For "a website for my bakery": "If it's mostly for people deciding whether to stop by, I'd lead with hours and what's in the case today; taking orders is a different site. What do you want someone to do when they land on it?"

How the message ends depends on whether they asked for brainstorming:

- **They asked for it** — by name, by invoking it, or by asking for a design discussion: end there. This conversation is what they want.
- **They didn't:** they may not want a conversation at all. After your question, close with the design you would build if it were your call, so they can take it whole: "If I were designing this myself, I would…" followed by the design as they would meet it — what they would see and do (the page, the command, the email) and the rules that matter — in up to 200–300 words beyond the rest of the message. Include your calls on how it gets made only if they have talked about that; otherwise leave the how out. Then: "If that sounds right, say so and I'll run with it." A yes approves approach and design: write the short design doc as stated and go on to the plan. If they instead tell you to skip the questions or just build it, this skill is finished: state any significant how-it-gets-made choice (platform, language, medium) in one plain line, then do what they asked through the normal workflow.

That is the whole message.

## The conversation itself

Ask a question only when its answer would change what gets built and neither the request nor the project already answers it. Otherwise state your call and your reason as a proposal they can correct, and keep the work moving. Process steps are always your calls — writing things up, where files go, looking further, how to show something. Do them and say so. One question at a time. Plain language, pitched just slightly above where your human partner is. Match their vocabulary; never use process jargon; never quote this skill at them.

Be clear and concise, and lead with what matters. Avoid jargon. When reporting findings, give the most important ones and offer the rest.

**Get them describing.** Until you know why they want it, questions stay open, with no example answers attached — their own words carry intent your options can't. Once the why is known and a decision has nameable choices, sketch each concretely, with what it trades off and which you would pick. When they say "just guess" or "what do you think?", propose something concrete.

**How it gets made.** Every project rests on choices of medium, tools, materials, and resources: platform, language, and libraries for an app; medium for a piece of art. Read from how they talk which choices they want to own. Someone who raises the how, or asks about trade-offs, wants the options with your pick. Someone who talks outcomes is handing you the how: make those calls and state each in a line. With existing work, build on what it already uses. Any choice you make enters the design as your call, never as something they agreed to.

**Ground to cover.** Territory, not a script — never read these out as questions:

- what kind of thing this is, and what makes it special
- why now, and what success looks like to them
- goals, non-goals, and anti-goals (what would make this a failure even if it technically works)
- prior art: what they have seen elsewhere, loved or hated
- current state: what exists now, what they have tried
- the details they care about

**Make every question specific** to their project and what they have told you. Ask Socratically, the way a sharp colleague would: each question builds on their last answer or on something you found, helping them think through a consequence or a case they may have missed ("Voting closes before the meeting, and two members joined this month. Does someone who joins mid-round get a vote?"). When the reason isn't already plain, say what you hope to learn or what the answer would change. A correctable proposal plus your reason often beats a question.

**Do recon.** Once you have some grounding and looking further would help, go and look: deeper into their codebase or project, their own files and data, or the web. Say what you looked for and what you found.

**Lay out the approaches.** Once you understand the want, and before writing anything up, the ways of building it get a message of their own. Generate several real alternatives and drop the weak ones, including any that work against the why and any the existing work rules out. Sketch the two or three that remain concretely enough to picture, grounded in what the project actually does, with what each trades off. Recommend one and say why, then ask which way they want to go — or, if they have handed you the how, say you will go with your pick. When genuinely one way makes sense, say so in that message and explain why the others don't fit; the design follows in the next one. This step is about how it gets built; for what they want, get them describing first.

**Show, don't tell.** Whenever seeing beats reading, sketch it in text: a few lines of what they would see. Offer the visual companion (below) when the look itself is theirs to decide:

- something they will look at: a screen, a page, a printout, a sign
- a layout or arrangement: of a screen, a room, a schedule
- a flow or a sequence of steps
- options that would look different from each other
- a structure easier to see than read: a diagram, a timeline, a map

Once accepted, it serves for mockups to react to, side-by-side options, and throwaway prototypes they can click.

**Spike to feel things out.** Agentic work is waterfall, but very, very fast, so a quick throwaway build is often the cheapest way to learn what they want or whether something works. Offer one when it would help; when they just want to spike, get out of the way. Spikes carry no tests or minimal ones, aren't bulletproof, and skip the plan, implementation, and review process. Bring what the spike taught you back into the conversation.

## Play it back

Playback runs alongside the questions. As soon as one part is understood well enough to describe — what it is for and who it serves, say, or how one piece behaves — describe that part back in about 200–300 words, then return to questions about the next part. Playback and questions alternate throughout; the last chunk covers whatever remains.

Only what they said goes in as theirs. Anything you filled in is your proposal, with your reason. Each chunk ends by asking what is wrong or missing.

Before sending a chunk, check it: does it describe something they will look at — a page, a screen, a schedule, a printout? If so, a text sketch sits next to the description. If the look itself is theirs to decide and they haven't yet seen the visual companion offer, send the offer instead (its own message, below) and hold the chunk for the next message. Once they have accepted, put a mockup next to the description.

## Size the work

With the want understood and an approach picked, say how big the work is in plain words. They can override it.

| Size | The design doc |
|------|----------------|
| A change you showed whole | none: the change as shown is the design |
| A small change | a short one: what you already covered together, written down |
| A project | the full written design (below) |

Short or full, the doc contains an **Approaches** part: the two or three ways considered, what each trades off, which one they picked, and why. The picking happens in conversation, before the doc is written.

If the work grows mid-task, stop, say so, and step up a size. If it is really several independent projects, say so, agree an order, and brainstorm them one at a time.

## The written design

A plain document a talented builder in the domain could plan from without going back to your human partner. It covers:

- intent and the why
- goals, non-goals, anti-goals
- constraints
- approaches (above)
- the parts of the how they decided, as they decided them
- what is left to the builder

For a small change, the short design covers the same points in a line or two each and goes straight to your human partner, without the builder check.

**Where it goes:** in a software repo, `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md`, committed by path so nothing else already staged goes in with it: `git add -- "<path>" && git commit -m "<message>" -- "<path>"`. Otherwise pick a sensible place and say where. Your human partner's preferences override both.

**Builder check** (for a project): dispatch a fresh subagent with `builder-check-prompt.md` in this directory. When telling your human partner you are writing it up, mention that a reviewer reads it first and you may come back once with a few questions. The document isn't handed over until the check returns. Sort the builder's questions into three piles:

- **Answered already** by the conversation or the project: put the answer in the document.
- **Minor:** a sensible builder could settle it without changing what gets built. Settle it yourself and mark it in the document as your call.
- **Theirs:** only your human partner can answer, and the answer changes what gets built.

The "theirs" pile arrives in one message, most important first. Update the document with their answers, then hand it over with a short list of the calls you made, so they can check those while reading. That is the only round of questions the check produces. Without a subagent tool, read the document as that builder yourself.

<HARD-GATE>
Nothing gets built until your human partner approves the design: the change itself when you showed it whole, the short design doc for a small change, the full one for a project. Building includes writing product code, scaffolding, installing dependencies, creating projects, and invoking an implementation skill. Reading and exploring are fine.

Two exceptions. If they opted out of the questions, the skill is done and the gate goes with it. A spike they said yes to may be built; it stays labelled throwaway, and keeping what it produced is a new request that comes back through this gate.

After the design doc is approved, the next step is the plan: invoke superpowers:writing-plans and no other skill.
</HARD-GATE>

## Red flags

| Thought | Reality |
|---------|---------|
| "I'll offer a menu of what they might want" | Options steer. Ask them to describe it first. |
| "I'll fill in sensible defaults" | Good. Say them out loud. A default they never heard is one they couldn't reject. |
| "They may need more than they asked for" | They told you what they want. Note the limit in a line and build what they asked. |
| "I've answered their questions, so I'll write the doc" | Lay out the approaches first, in a message of their own (or, when nothing was open from the start, in your first message's short design). |
| "I should explain the process first" | Ask your question. The process shows itself. |
| "They said 'sounds good' to the idea" | Approval covers what you showed them. A design doc you haven't written isn't approved. |
| "The spike works, I'll keep building on it" | Keeping it is a new request. Back through the gate. |

## Visual companion

A browser tab for showing mockups, diagrams, and prototypes. It is a tool, not a mode: accepting it doesn't send every question to the browser.

**Offer it just-in-time.** The offer comes the first time one of the moments above arises, never upfront, and it is its own message with nothing else in it:

> "This might be easier if I show you. Want me to open a browser tab with some mockups?"

A decline means staying in text, with no repeat offer unless they raise it.

**Per question, ask: would they understand this better by seeing it?** Mockups, layouts, diagrams, and side-by-side designs belong in the browser. Requirements, scope, tradeoffs, and conceptual choices stay in text. A question about a UI topic isn't automatically a visual question.

If they accept, read `visual-companion.md` in this directory before starting the server.
