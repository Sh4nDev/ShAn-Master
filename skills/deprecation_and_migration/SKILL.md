---
name: deprecation-and-migration
description: Retiring old systems, APIs, and features, and moving people onto replacements safely — including production schema changes like renaming or dropping a column with expand/contract, and deciding whether legacy code should be kept or sunset.
---

# Deprecation and Migration

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## The mindset

Treat code as a running cost, not a possession. Every line drags along bug fixes, dependency bumps, security patches, and onboarding explanations for the next engineer. What has value is the behaviour the code provides; when the same behaviour can come from less code or a cleaner shape, the old implementation has stopped paying rent.

Teams are usually good at adding systems and bad at removing them. Deprecation is the removal discipline; migration is how users get from the old thing to the new one without breaking.

Reach for this when:

- a system, API, or library is being swapped for a replacement
- a feature nobody needs anymore should be sunset
- two implementations do the same job and one should go
- dead code has no owner yet everything still depends on it
- a brand-new system is being designed (its eventual removal is part of the design)
- you're weighing "keep maintaining this" against "pay to migrate off it"

## Three principles that shape the work

**Removal is hard because of Hyrum's Law.** Given enough consumers, every observable behaviour — bugs, timing quirks, undocumented side effects — becomes something someone relies on. That is why a deprecation announcement alone never suffices; people need an actual migration path, because they may depend on behaviour the replacement doesn't reproduce.

**Plan the exit at design time.** For anything new, ask how it would be removed in three years. Clean interfaces, feature flags, and a small surface area make that future removal cheap; leaked implementation details make it painful.

**Less code, same function, wins.** If the functionality survives with less complexity, the older, heavier version should be deleted rather than kept alongside.

## Decide before you deprecate

Work through these in order:

1. **Unique value left?** If the system still does something nothing else does, maintain it. If not, continue.
2. **Who depends on it, and how many?** That count is the real size of the migration.
3. **Does a replacement exist?** If not, build it first — never deprecate into a vacuum.
4. **What does migrating cost each consumer?** Cheap and automatable: just do it. Expensive and manual: weigh it against the maintenance bill.
5. **What does *not* deprecating cost?** Security exposure, engineer time, and the opportunity cost of carrying the complexity.

## Advisory vs compulsory

| Mode | Fits when | How it works |
|------|-----------|--------------|
| **Advisory** | Moving is optional; the old system is stable | Warnings, docs, gentle nudges; consumers move on their own schedule |
| **Compulsory** | Security problems, blocked progress, or unsustainable upkeep | A hard removal date, plus migration tooling to get people there |

Advisory is the default. Compulsory is justified only when risk or cost forces it — and then you owe consumers tooling, documentation, and support, not just a deadline announcement.

## Running a migration

### 1. Build the replacement first

No deprecation without a working alternative. The replacement must cover the old system's critical use cases, come with docs and a migration guide, and be proven in production — "theoretically better" doesn't count.

### 2. Announce it in writing

```markdown
## Deprecation Notice: OldService

**Status:** Deprecated as of 2025-03-01
**Replacement:** NewService (migration guide below)
**Removal date:** Advisory — no hard deadline yet
**Reason:** OldService needs manual scaling and has no observability;
            NewService handles both automatically.

### Migration Guide
1. Swap `import { client } from 'old-service'` for `import { client } from 'new-service'`
2. Update configuration (examples below)
3. Run the verification script: `<your migration check command>`
```

### 3. Move consumers one at a time

For each consumer: find every touchpoint with the old system, switch them to the replacement, verify behaviour matches (tests, integration checks), delete the old references, and confirm nothing regressed. All-at-once cutovers turn small problems into outages.

**The churn rule:** whoever owns the thing being deprecated owns the migration. Either move your users yourself or ship backward-compatible updates that need no migration from them. Announcing and walking away is not an option.

### 4. Delete the old system — last

Only once every consumer has moved: confirm zero active usage from metrics, logs, and dependency analysis; remove the code; remove its tests, docs, and config; remove the deprecation notices themselves. Deleting code is an achievement — treat it like one.

## Patterns that make migration safer

### Strangler

Run old and new side by side and shift traffic gradually: 0% → 10% canary → 50% → 100% with the old system idle → remove the old system.

### Adapter

Keep the old interface but back it with the new implementation, so consumers don't change while you swap the engine:

```typescript
class LegacyTaskService implements OldTaskAPI {
  constructor(private newService: NewTaskService) {}

  getTask(id: number): OldTask {
    const task = this.newService.findById(String(id));
    return this.toOldFormat(task);
  }

  private toOldFormat(task: Task): OldTask {
    return { id: Number(task.id), title: task.title, done: task.status === 'done' };
  }
}
```

### Feature flag

Route consumers individually with a flag check:

```typescript
function getTaskService(userId: string): TaskService {
  if (featureFlags.isEnabled('new-task-service', { userId })) {
    return new NewTaskService();
  }
  return new OldTaskService();
}
```

### Schema changes: expand, then contract

Database migrations are the riskiest kind because data can't be rolled back by reverting a deploy. The classic failure is coupling the schema edit to the code edit: rename a column in the same release that starts using the new name, and during rollout — when old and new code run together — one of them queries a column that doesn't exist. The fix is to **never mutate a column in place**; move in additive phases where old and new code are both valid at every step:

```
EXPAND ──────────────→ MIGRATE ──────────────→ CONTRACT
add the new column,    backfill existing rows,  once nothing reads the
nullable, beside       dual-write old+new       old column, drop it in
the old one            from the app             a later, separate deploy
```

Renaming `name` to `full_name`, step by step:

1. **Expand** — add `full_name` as nullable and deploy; old code ignores it.
2. **Dual-write** — the app writes both columns on every insert/update; deploy.
3. **Backfill** — copy `name → full_name` for existing rows in batches so the table isn't locked.
4. **Switch reads** — read from `full_name`, keep writing both; deploy and let it bake.
5. **Contract** — stop writing `name`, then drop it in a *separate, later* deploy. If `name` is `NOT NULL`, make it nullable before the app stops writing it, or every insert fails until the drop lands.

Steps 1–4 are each independently deployable and reversible — if step 4 misbehaves, roll the code back and `full_name` is still being populated. Step 5 is not reversible: rows written after dual-writing stops have no `name` value, and the drop destroys the rest. Treat each phase as a thin vertical slice (see the `incremental-implementation` skill).

Rules for schema work:

- **Additive first; destructive last and alone.** New nullable columns, tables, and indexes are safe in any deploy. Drops and renames get their own deploy, after nothing references the old shape.
- **Every migration needs a tested down path.** If you can't reverse it, you can't roll back the deploy. Write and actually run the `down` before merging — remembering a `down` restores shape, not data: after a drop it re-adds an empty column, so back up what the drop deletes and test restoring it.
- **Backfill in throttled batches, off the hot path.** One giant `UPDATE` over millions of rows locks the table.
- **Build big indexes without blocking writes** (Postgres: `CREATE INDEX CONCURRENTLY`).
- **Gate risky cutovers behind a feature flag**, as in the pattern above.

## Zombie code

Zombie code has no owner but plenty of dependents: unmaintained, accumulating vulnerabilities and compatibility rot. Tell-tale signs: no commits in 6+ months despite active consumers, no assigned maintainer, failing tests nobody fixes, dependencies with known vulnerabilities nobody updates, docs pointing at systems that no longer exist.

There are only two honest responses: assign an owner and maintain it properly, or deprecate it with a concrete migration plan. Limbo is not a third option.

## Excuses you'll hear, and why they fail

| Excuse | Why it doesn't hold |
|---|---|
| "It still works — why remove it?" | Unmaintained working code quietly accumulates security debt and complexity. |
| "Someone might need it later" | Rebuilding later is cheaper than carrying unused code "just in case". |
| "Migration is too expensive" | Compare against 2–3 years of maintenance; migration usually wins. |
| "We'll deprecate after the new system ships" | Exit planning starts at design time; afterwards, new priorities will crowd it out. |
| "Users will migrate on their own" | They won't. Provide tooling and incentives, or migrate them yourself (the churn rule). |
| "We can run both forever" | Two systems doing one job doubles maintenance, testing, docs, and onboarding. |
| "Renaming the column is one line" | Old and new code run together during rollout; one will query a missing column. Expand/contract instead. |
| "Add and drop in the same migration" | That welds a safe add to a destructive drop. Drops ship alone, after references are gone. |
| "We'll write the rollback if needed" | No down path = no reversible deploy. Write and run it before merging. |

## Red flags

- A deprecation with no replacement available
- Announcements with no migration tooling or documentation
- "Soft" advisory deprecation dragging on for years
- Ownerless zombie code with active consumers
- New features landing in a deprecated system instead of its replacement
- Deprecating without measuring current usage
- Removing code without verifying zero active consumers
- Schema change and its dependent code shipped in the same deploy
- A column renamed or dropped in place instead of via expand/contract
- A migration merged with no tested down path, or a backfill that locks the table

## Verification checklist

After a deprecation completes:

- [ ] Replacement is production-proven and covers all critical use cases
- [ ] Migration guide exists with concrete steps and examples
- [ ] Every active consumer migrated, confirmed via metrics/logs
- [ ] Old code, tests, documentation, and configuration fully removed
- [ ] No references to the deprecated system remain anywhere in the codebase
- [ ] Deprecation notices removed — they served their purpose

After a schema migration:

- [ ] Shipped in additive phases (expand → backfill → contract), not one in-place edit
- [ ] Old and new code both valid against the schema at every deploy step
- [ ] Tested down path for each migration; backfills ran in throttled batches
- [ ] Destructive steps (drop/rename) shipped in their own deploy, after no code referenced the old shape
