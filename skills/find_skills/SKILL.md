---
name: find-skills
description: Help users discover and install agent skills — for "how do I do X", "find a skill for X", "is there a skill that can...", or any sign they want to extend what the agent can do. Use it whenever the functionality they need might already exist as an installable skill.
---

# Find Skills

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

This skill is about discovering and installing skills from the open agent skills ecosystem.

## When it applies

The user:

- asks "how do I do X", where X might be a common task with an existing skill;
- says "find a skill for X" or "is there a skill for X";
- asks "can you do X", where X is a specialised capability;
- shows interest in extending the agent's capabilities;
- wants to search for tools, templates, or workflows;
- mentions wishing for help in a specific domain (design, testing, deployment, and so on).

## The Skills CLI

`npx skills` is the package manager for the open agent skills ecosystem. Skills are modular packages that add specialised knowledge, workflows, and tools to an agent.

**Key commands:**

- `npx skills find [query] [--owner <owner>]` — search interactively or by keyword, optionally scoped to a GitHub owner.
- `npx skills add <package>` — install a skill from GitHub or other sources.
- `npx skills update` — update all installed skills.

**Browse at:** https://skills.sh/

## Helping someone find a skill

### Step 1: understand the need

Pin down:

1. the domain (React, testing, design, deployment…);
2. the specific task (writing tests, creating animations, reviewing PRs…);
3. whether the task is common enough that a skill probably exists.

### Step 2: leaderboard before search

Check the [skills.sh leaderboard](https://skills.sh/) before running a CLI search: a well-known skill for the domain may already be there. Ranking is by total installs, so the most popular, battle-tested options surface first.

Top web-development skills, for example:
- `vercel-labs/agent-skills` — React, Next.js, web design (100K+ installs each)
- `anthropics/skills` — frontend design, document processing (100K+ installs)

### Step 3: search

Where the leaderboard doesn't cover the need, run find:

```bash
npx skills find [query] [--owner <owner>]
```

For example:

- "how do I make my React app faster?" → `npx skills find react performance`
- "can you help me with PR reviews?" → `npx skills find pr review`
- "I need to create a changelog" → `npx skills find changelog`

### Step 4: verify quality before recommending

**Search results alone never justify a recommendation.** Always check:

1. **Install count** — prefer 1K+ installs; treat anything under 100 cautiously.
2. **Source reputation** — official sources (`vercel-labs`, `anthropics`, `microsoft`) outrank unknown authors.
3. **GitHub stars** — look at the source repository; a skill from a repo with <100 stars deserves scepticism.

### Step 5: present the options

Each candidate is presented with:

1. the skill's name and what it does;
2. its install count and source;
3. the install command;
4. a skills.sh link for more detail.

Example:

```
I found a skill that might help! The "react-best-practices" skill provides
React and Next.js performance optimization guidelines from Vercel Engineering.
(185K installs)

To install it:
npx skills add vercel-labs/agent-skills@react-best-practices

Learn more: https://skills.sh/vercel-labs/agent-skills/react-best-practices
```

### Step 6: offer to install

If the user wants to proceed, install it for them:

```bash
npx skills add <owner/repo@skill> -g -y
```

`-g` installs globally (user-level); `-y` skips confirmation prompts.

## Categories worth searching

| Category        | Example Queries                          |
| --------------- | ---------------------------------------- |
| Web Development | react, nextjs, typescript, css, tailwind |
| Testing         | testing, jest, playwright, e2e           |
| DevOps          | deploy, docker, kubernetes, ci-cd        |
| Documentation   | docs, readme, changelog, api-docs        |
| Code Quality    | review, lint, refactor, best-practices   |
| Design          | ui, ux, design-system, accessibility     |
| Productivity    | workflow, automation, git                |

## Searching well

1. **Be specific**: "react testing" beats "testing".
2. **Try other terms**: if "deploy" fails, "deployment" or "ci-cd" may not.
3. **Check popular sources**: many skills come from `vercel-labs/agent-skills` or `ComposioHQ/awesome-claude-skills`.

## When nothing turns up

1. Say plainly that no existing skill was found.
2. Offer to do the task directly with general capabilities.
3. Suggest creating their own skill with `npx skills init`.

Example:

```
I searched for skills related to "xyz" but didn't find any matches.
I can still help you with this task directly! Would you like me to proceed?

If this is something you do often, you could create your own skill:
npx skills init my-xyz-skill
```
