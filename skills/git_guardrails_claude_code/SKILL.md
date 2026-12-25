---
name: git-guardrails-claude-code
description: Set up Claude Code hooks that block dangerous git commands (push, reset --hard, clean, branch -D, and similar) before they execute. Use when the user wants destructive git operations prevented, git safety hooks added, or git push/reset blocked in Claude Code.
---

# Setting Up Git Guardrails

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

This installs a PreToolUse hook that intercepts dangerous git commands and blocks them before Claude can run them.

## What gets blocked

- `git push` — every variant, `--force` included
- `git reset --hard`
- `git clean -f` / `git clean -fd`
- `git branch -D`
- `git checkout .` / `git restore .`

When a command is blocked, Claude sees a message stating it doesn't have authority to use these commands.

## Steps

### 1. Ask the scope

This project only (`.claude/settings.json`), or all projects (`~/.claude/settings.json`)?

### 2. Copy the hook script

The bundled script lives at [scripts/block-dangerous-git.sh](scripts/block-dangerous-git.sh). Copy it to the location matching the scope:

- **Project:** `.claude/hooks/block-dangerous-git.sh`
- **Global:** `~/.claude/hooks/block-dangerous-git.sh`

Then make it executable with `chmod +x`.

### 3. Register the hook in settings

**Project** (`.claude/settings.json`):

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/block-dangerous-git.sh"
          }
        ]
      }
    ]
  }
}
```

**Global** (`~/.claude/settings.json`):

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "~/.claude/hooks/block-dangerous-git.sh"
          }
        ]
      }
    ]
  }
}
```

Settings file already exists? Merge the hook into the existing `hooks.PreToolUse` array — never overwrite other settings.

### 4. Offer customization

Ask whether the user wants patterns added to or removed from the blocked list, and edit the copied script accordingly.

### 5. Verify it works

```bash
echo '{"tool_input":{"command":"git push origin main"}}' | <path-to-script>
```

Expected: exit code 2, with a BLOCKED message on stderr.
