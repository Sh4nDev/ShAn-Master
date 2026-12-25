---
name: pr
description: "Use when composing the body of a pull request."
---

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Shape every PR body with this template:

```markdown
## Summary

<diagram, diff-sketch, or tree>

## Evidence

- **Before:** <screenshot/output/failing test run>
  **After:** <screenshot/output/passing test run>

## Merge Danger

**Door:** <one-way or two-way>

<optional: description>

**Blast Radius:** <one-word description>

<optional: potential ramifications of merge>
```

## Writing the sections

No preambles. Keep the prose tight, and speak in the user's domain language from `GLOSSARY.md`.

### Summary

Choose the smallest visual that carries the main point.

Logic or an algorithm reads best as pseudocode:

```text
on(save)
  if content is unchanged
    return cached result
  write new content
  return fresh result
```

Runtime control flow reads best as a call tree:

```text
submitForm
  createSession
    persistPrompt
    launchAgent
  navigateToSession
```

UI structure reads best as a component tree, with the state and module boundaries that matter:

```text
<SessionPage> (apps/example/src/routes/session.tsx)
  useSessionEvents()
  <SessionToolbar>
    <RunSkillButton> (packages/ui)
```

File responsibilities, or a broad refactor, read best as a shallow file tree:

```text
src/
├── commands/       # parses user actions
├── sessions/       # owns session state
└── transport/      # sends API requests
```

Interaction between components, control flow, or data flow suits Mermaid:

```mermaid
sequenceDiagram
    participant User
    participant UI
    participant Daemon
    User->>UI: choose command
    UI->>Daemon: send expanded prompt
    Daemon-->>UI: stream result
```

Reach for `diff` when the point is what changes inside a shape that already exists, and match the diff's shape to the topic.

A component change:

```diff
 <SessionPage>
   useSessionEvents()
   <SessionToolbar>
+    <RunSkillButton />
   <SessionTimeline>
+    <SkillResultCard />
```

A file-layout change:

```diff
 src/
 ├── commands/
+│   └── show-me.ts       # expands the slash command
 ├── sessions/
-└── transport.ts
+└── transport/
+    ├── client.ts
+    └── stream.ts
```

A call-tree or call-stack change:

```diff
 submitForm
   createSession
     persistPrompt
+    expandSkillMention
     launchAgent
-  navigateToSession
+  navigateToSession
+    subscribeToEvents
```

A state or control-flow change:

```diff
 on(save)
-  write content
+  if content is unchanged
+    return cached result
+  write new content
+  invalidate cache
```

Show a block whole when most of it is new, when trimming context would hide ownership or ordering, or when the reader needs a shape they can copy:

```ts
function expandSkill(command: string): string {
  const skillName = command.slice(1);
  return `use the ${skillName} skill`;
}
```

#### Placing the visuals

Set each visual beside the short passage it supports. Keep only the calls, files, props, states, and boundaries needed to answer the question currently on the table, or to lay out the options for the decision at hand.

One visual may be enough; several may be warranted; all of them almost never are. Use judgement and do not overwhelm the reader.

### Evidence

Prove the change works, concretely, with a before and an after.

Screenshots are S-tier when the environment supports them and the change is visual. Execution-based evidence is A-tier: test results and console output. Show the exact test that failed before and passes now, in pseudocode.

### Merge Danger

State whether the door is one-way or two-way. A two-way door can be walked back through; a one-way door cannot. A PR that rolls back cheaply is low risk, while destructive actions and hard-to-reverse decisions make a one-way door.

Then give the blast radius: the potential impact and scope of everything this PR touches. Think through all of it — layout shift, breakage for consumers, mobile responsiveness, and whatever else applies.
