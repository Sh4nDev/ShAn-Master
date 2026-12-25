---
name: using-superpowers
description: Apply at the start of every conversation — sets out how to locate and invoke skills, and requires that check before replying at all, even to ask a clarifying question
---

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

<SUBAGENT-STOP>
Were you spawned as a subagent with one assigned job? Then this skill does not apply to you — skip it.
</SUBAGENT-STOP>

<EXTREMELY-IMPORTANT>
Even a slim possibility that some skill fits the work in front of you is enough: you must invoke it.

When a skill does fit, using it is mandatory, not a preference you can argue yourself out of.
</EXTREMELY-IMPORTANT>

## The basic rule

Check for a matching or explicitly requested skill and invoke it **before** you respond or act in any way. That ordering covers asking clarifying questions, looking around the codebase, and opening files. If the skill turns out not to suit the situation after all, you are free to set it aside.

**Entering plan mode?** Run the brainstorming skill first, unless brainstorming has already happened.

After invoking, say "Using [skill] to [purpose]" out loud, then work through the skill as written. Turn each checklist item it contains into its own todo.

## Which skill goes first

When more than one skill matches, start with the process skill — it decides the approach — and let implementation skills (frontend-design and the like) execute that approach afterwards. Brainstorming and systematic-debugging are the process skills you will reach for most often, but the ordering applies generally.

- "Let's build X" → brainstorming first, implementation skills after.
- "Fix this bug" → systematic-debugging first, domain skills after.

## Excuses that mean stop

Catching yourself thinking any of these means you are talking yourself out of the rule:

| The thought | What is actually true |
|---------|------------------------|
| "This is just a simple question" | A question is still a task; check skills first. |
| "I need more context first" | The skill check precedes clarifying questions. |
| "Let me explore the codebase first" | The skill describes how to explore; read it first. |
| "I can check git/files quickly" | Files do not hold the conversation context; check skills. |
| "Let me gather information first" | Skills say how gathering should happen. |
| "This doesn't need a formal skill" | If a skill covers it, use that skill. |
| "I remember this skill" | Skills change over time; read the current text. |
| "This doesn't count as a task" | Doing anything counts as a task; check. |
| "The skill is overkill" | Small jobs grow; use it anyway. |
| "I'll just do this one thing first" | Checking comes before doing anything. |
| "This feels productive" | Unstructured action creates rework; skills prevent that. |
| "I know what that means" | Understanding a concept is not the same as invoking its skill. |

## Adapting to your platform

If your harness is listed here, open the matching reference for its specific instructions:

- Claude Code: `references/claude-code-tools.md`
- Codex: `references/codex-tools.md`
- Pi: `references/pi-tools.md`
- Antigravity: `references/antigravity-tools.md`
- Hermes Agent: `references/hermes-tools.md`
- Muse: `references/muse-tools.md`

## Where user instructions rank

Instructions from the user — CLAUDE.md, AGENTS.md, GEMINI.md and similar files, plus direct requests — outrank skills, and skills outrank your default behaviour. Skip a skill's workflow only when your human partner has explicitly told you to.
