---
name: prisma-postgres
description: Legacy alias kept for compatibility with prisma-postgres-setup. Reach for it only if someone or an existing integration names prisma-postgres directly; in every other case choose prisma-postgres-setup.
license: MIT
metadata:
  opencode/autoinvoke: true
  author: prisma
  version: "8.0.0"
---

# prisma-postgres (deprecated alias)

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

This entry exists only so older callers keep working. Hand the actual work to `prisma-postgres-setup`: load it through the host's skill loader, or open its installed `SKILL.md` directly. When neither is available, install it first from [prisma/skills](https://github.com/prisma/skills/tree/main/prisma-postgres-setup), then carry on.

No setup recipes are duplicated here. Retire this alias only once everything that referenced it has moved to the replacement name.
