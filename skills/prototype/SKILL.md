---
name: prototype
description: Build a disposable prototype that settles a design question. Use it when someone wants to sanity-check a state model or a piece of logic, or to see what an interface might look like before committing.
---

# Prototyping to Answer a Question

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Treat a prototype as **code you intend to throw away once it has answered its question**. The question, not habit, decides what form it takes.

## Decide which question you are answering

Work out from the request, the surrounding code, or by asking the user directly:

- **"Does this logic / state model feel right?"** → follow [LOGIC.md](LOGIC.md).
- **"What should this look like?"** → follow [UI.md](UI.md).

The two paths lead to very different artefacts, so picking the wrong one wastes the whole exercise. When the question is genuinely unclear and nobody is around to ask, default to whichever branch the neighbouring code suggests — a backend module points to logic, a page or component points to UI — and write that assumption at the top of the prototype.

## Ground rules for either branch

1. **Disposable from the start, and labelled that way.** Keep the prototype near the module or page it is exploring so its context is obvious, but name it so any casual reader can tell it is not production code. Throwaway UI routes should follow the routing convention the project already has; do not invent a new top-level structure for them.
2. **Effortless to launch.** A UI prototype should start with a single command from the project's task runner — `pnpm <name>`, `python <path>`, `bun <path>`, and so on. A logic demo is one HTML file the user can double-click. Either way, starting it should require no thought.
3. **Nothing persisted by default.** Keep state in memory. Persistence is usually the very thing under examination, so the prototype must not depend on it. If the question is explicitly about a database, use a scratch database or a local file clearly named "PROTOTYPE, wipe me".
4. **No polish.** Skip tests, skip error handling beyond whatever keeps it runnable, skip abstractions. Speed of learning is the whole point.
5. **Show the state.** After each action in a logic prototype, or whenever the variant changes in a UI one, print or render the full relevant state so the user can see exactly what moved.
6. **Capture the result when you finish.** Fold any validated decision into the real code. Then preserve the prototype itself as a **primary source**: commit it to a throwaway branch away from main, and leave a pointer to that branch on the implementation issue. Record the answer as well — the verdict and the question it settled — in the issue or a commit. Main keeps only the decision that was validated.
