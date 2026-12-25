---
name: dispatching-parallel-agents
description: For two or more independent tasks that share no state and have no sequential dependencies — run them side by side instead of one after another.
---

# Dispatching Parallel Agents

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## The idea

Delegation works because each specialised agent gets isolated context that you construct for it. Precisely crafted instructions keep it focused and set it up to succeed; it never inherits your session's context or history, and your own context stays free for coordination.

Several unrelated failures at once — different test files, different subsystems, different bugs — are the classic case. Investigating them one by one wastes time when each investigation stands alone.

**Core principle:** one agent per independent problem domain, all working concurrently.

## When it fits

```dot
digraph when_to_use {
    "Multiple failures?" [shape=diamond];
    "Are they independent?" [shape=diamond];
    "Single agent investigates all" [shape=box];
    "One agent per problem domain" [shape=box];
    "Can they work in parallel?" [shape=diamond];
    "Sequential agents" [shape=box];
    "Parallel dispatch" [shape=box];

    "Multiple failures?" -> "Are they independent?" [label="yes"];
    "Are they independent?" -> "Single agent investigates all" [label="no - related"];
    "Are they independent?" -> "Can they work in parallel?" [label="yes"];
    "Can they work in parallel?" -> "Parallel dispatch" [label="yes"];
    "Can they work in parallel?" -> "Sequential agents" [label="no - shared state"];
}
```

**Use it when:**
- 3+ test files are failing for different root causes.
- Several subsystems are broken independently.
- Each problem can be understood without context from the others.
- No shared state links the investigations.

**Skip it when:**
- The failures are related, and fixing one might fix others.
- The full system state has to be understood first.
- The agents would interfere with each other.

## The pattern

### 1. Split into independent domains

Group failures by what is broken:
- File A tests: tool approval flow.
- File B tests: batch completion behaviour.
- File C tests: abort functionality.

Each domain stands alone — fixing tool approval does nothing to the abort tests.

### 2. Write focused agent tasks

Every agent receives:
- **Specific scope:** one test file or subsystem.
- **Clear goal:** make these tests pass.
- **Constraints:** don't change other code.
- **Expected output:** a summary of what was found and fixed.

### 3. Dispatch in parallel

All three dispatches go out in the same response, so they run concurrently:

```text
Subagent (general-purpose): "Fix agent-tool-abort.test.ts failures"
Subagent (general-purpose): "Fix batch-completion-behavior.test.ts failures"
Subagent (general-purpose): "Fix tool-approval-race-conditions.test.ts failures"
# All three run concurrently.
```

Several dispatch calls in one response means parallel execution; one per response means sequential.

### 4. Review and integrate

As agents return:
- Read each summary.
- Verify the fixes don't conflict.
- Run the full test suite.
- Integrate all changes.

## Shaping the prompt

A good agent prompt is:
1. **Focused** — one clear problem domain.
2. **Self-contained** — all context needed to understand the problem.
3. **Specific about output** — what the agent should return.

```markdown
Fix the 3 failing tests in src/agents/agent-tool-abort.test.ts:

1. "should abort tool with partial output capture" - expects 'interrupted at' in message
2. "should handle mixed completed and aborted tools" - fast tool aborted instead of completed
3. "should properly track pendingToolCount" - expects 3 results but gets 0

These are timing/race condition issues. Your task:

1. Read the test file and understand what each test verifies
2. Identify root cause - timing issues or actual bugs?
3. Fix by:
   - Replacing arbitrary timeouts with event-based waiting
   - Fixing bugs in abort implementation if found
   - Adjusting test expectations if testing changed behavior

Do NOT just increase timeouts - find the real issue.

Return: Summary of what you found and what you fixed.
```

## Mistakes that recur

**❌ Too broad:** "Fix all the tests" — the agent gets lost.
**✅ Specific:** "Fix agent-tool-abort.test.ts" — focused scope.

**❌ No context:** "Fix the race condition" — the agent doesn't know where.
**✅ Context:** paste the error messages and test names.

**❌ No constraints:** the agent might refactor everything.
**✅ Constraints:** "Do NOT change production code", or "Fix tests only".

**❌ Vague output:** "Fix it" — you don't know what changed.
**✅ Specific:** "Return summary of root cause and changes".

## When parallel dispatch is wrong

**Related failures:** fixing one might fix the rest — investigate together first.
**Full context needed:** understanding requires seeing the entire system.
**Exploratory debugging:** you don't yet know what is broken.
**Shared state:** agents would interfere, editing the same files or using the same resources.

## A real session, as an example

**Scenario:** 6 test failures across 3 files after a major refactoring.

**Failures:**
- agent-tool-abort.test.ts: 3 failures (timing issues)
- batch-completion-behavior.test.ts: 2 failures (tools not executing)
- tool-approval-race-conditions.test.ts: 1 failure (execution count = 0)

**Decision:** independent domains — abort logic separate from batch completion, separate from race conditions.

**Dispatch:**
```
Agent 1 → Fix agent-tool-abort.test.ts
Agent 2 → Fix batch-completion-behavior.test.ts
Agent 3 → Fix tool-approval-race-conditions.test.ts
```

**Results:**
- Agent 1: replaced timeouts with event-based waiting.
- Agent 2: fixed an event structure bug (threadId in the wrong place).
- Agent 3: added a wait for async tool execution to complete.

**Integration:** all fixes independent, no conflicts, full suite green.

## Verification

Once the agents are back:
1. **Review each summary** — understand what changed.
2. **Check for conflicts** — did agents edit the same code?
3. **Run the full suite** — verify all fixes work together.
4. **Spot check** — agents can make systematic errors.
