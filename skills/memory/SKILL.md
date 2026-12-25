---
name: memory
description: Memory that persists across sessions, global and per-project. Use it whenever the user says "yaad rakh", "remember this", "note kar le", "save this", or "tumhe yaad hai?", or asks not to have something explained twice. Also use it at the start of any new conversation in a project that has a memory file, and whenever a durable fact emerges — preferences, corrections, project decisions, environment facts, workflow habits. Secrets, passwords, and API keys are never stored, only where they live.
---

# Memory

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Every session starts fresh; this skill is what gives it a permanent memory. Two files carry it:

1. **Global**: `~/.config/opencode/memory.md` — user-level facts that apply in every project (preferences, workflow, PC facts).
2. **Project**: `<project>/.opencode/memory.md` — facts about that project only.

## Reading: when to load it

- A new conversation has started and a memory file exists: read it in the first turn (or when the task asks for old context).
- The user asks "yaad hai kya / remember": go straight to that fact.

## Writing: when, and how

A durable fact gets appended or updated in the same turn it appears:

- A user preference or correction ("aise mat kar, mujhe wo acha lagta hai").
- A project decision ("auth Firebase use karta hai", "deploy Vercel par").
- An environment fact ("ffmpeg installed hai", "D: drive par space hai").
- An instruction that keeps needing to be repeated.

Format: dated bullets, latest wins, deduplicated.

```markdown
## Global memory (user-level)
- 2026-10-21: User Hinglish me baat karta hai; raat ko autonomous
  overnight runs chalta hai; free-only models; no GPU PC.

## Project memory
- 2026-10-21: Stack = Node + Postgres. Auth = custom JWT. Deploy = Vercel.
```

Rules:

- **Secrets are never written** (keys, passwords, tokens) — only their location: "API key `.env` me hai".
- Dedupe: an older bullet with the same meaning is deleted or updated, with its date refreshed.
- Cap: roughly 100 lines per file; beyond that, prune the stale and irrelevant.
- The project file holds only that project's matters; user-level things belong in the global file.
- The project file stays out of git: when first creating it in a git repo, add `.opencode/memory.md` to `.gitignore`.
