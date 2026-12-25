---
name: playwright-automation
description: >-
  Production-grade Playwright tests in TypeScript: the Page Object Model,
  fixtures, auto-waiting, user-facing locators, parallel execution, CI
  integration, sharding, and checking the installed version before using an API.
  Includes an explicit "do not" list for AI agents.
  Use when: "Playwright," "write E2E test," "page object," "new Playwright suite,"
  "Playwright config."
  Not for: repairing one flaky test at runtime — that is test-reliability. Not for:
  bulk-regenerating selectors after a UI refactor — selector-drift-recovery. Not for:
  creating or managing visual baselines — visual-testing. Not for: deep WCAG/axe
  audits — accessibility-testing.
  Related: visual-testing, ci-cd-integration, api-testing, test-reliability, selector-drift-recovery, accessibility-testing.
---

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## Purpose

How an expert writes Playwright tests in TypeScript that stay stable and maintainable in production. The failure being prevented is specific: AI agents reflexively reach for three patterns that yield suites passing once and flaking forever — `waitForTimeout`, CSS selectors by default, and the legacy `page.click()` family. The discipline that survives a refactor is auto-waiting, user-facing locators, and fixtures.

## Questions to settle first

Check `.agents/qa-project-context.md` before asking anything; if it exists, use it and skip whatever it already answers. Then ask only what is missing:

1. **TypeScript or JavaScript?** Match the project. A new suite should be TypeScript — locator and assertion mistakes surface at compile time, and the examples here assume it. In a JavaScript project or a fixed `.mjs` harness, write plain ESM with the same patterns, dropping type annotations, and verify with `node --check` and `--list` rather than `tsc`.
2. **Which browsers?** Chromium locally; Firefox and WebKit added in CI. Mobile viewports are separate Playwright projects, not separate test files, because they change the device descriptor.
3. **Existing suite or fresh start?** Migrating from Cypress or Selenium means rewriting the flakiest tests first, never a big-bang conversion. This changes the sequencing completely.
4. **One site or several?** Multi-site work needs shared fixtures and per-site config objects; see `references/multi-site-architecture.md`.

## Core principles

1. **User-facing locators first.** `getByRole` > `getByLabel` > `getByTestId` > CSS as a last resort. Text and label matching is a case-insensitive substring by default, so `getByLabel('Password')` also matches "New password" and "Confirm password", hidden fields included, and trips strict mode; pass `{ exact: true }` when labels share words. A locator should describe what the user sees, not how the DOM happens to be nested. See `references/selector-strategies.md`.
2. **Auto-waiting, always — never `waitForTimeout`.** Every action and web-first assertion already waits. Feeling the need for a timeout means the locator or assertion needs improving.
3. **Isolation between tests.** Each test receives a fresh `BrowserContext`, but that isolates nothing server-side: accounts, carts, orders, and password changes are still shared. Where tests mutate shared state, allocate independent records or accounts, or a fresh database. No test may depend on execution order.
4. **Parallel by default.** `fullyParallel: true`. Keep `test.describe.serial` for flows that genuinely cannot be isolated — which is rare.
5. **Fixtures over hooks for setup.** Fixtures compose, carry type safety, and tear down automatically. Prefer them to `beforeEach`/`afterEach` for anything non-trivial. See `references/fixtures-and-projects.md`.

> **Calibrate to team maturity** (recorded as `team_maturity` in `.agents/qa-project-context.md`):
> - **startup** — Chromium only, 5–10 critical-path tests, a basic CI run on PR. No sharding or visual baselines until the suite is stable.
> - **growing** — Chromium plus Firefox, Page Object Model structure, parallel execution, CI sharding, HTML report artifacts.
> - A page object earns its keep when several tests drive the same page. A focused suite of roughly ten tests with few shared pages reads better with a handful of helper functions and fixtures; introduce page objects when the duplication actually appears.
> - **established** — the full browser matrix, auth fixtures, an API mocking layer, a visual regression baseline, trace-on-failure, flakiness tracking.

## Project layout

```
project-root/
├── playwright.config.ts
├── e2e/
│   ├── fixtures/              # base.fixture.ts, auth.fixture.ts, data.fixture.ts
│   ├── pages/                 # Page objects by feature
│   │   ├── base.page.ts
│   │   ├── dashboard.page.ts
│   │   └── components/        # Reusable component objects (data-table, modal)
│   ├── tests/                 # Test files by feature (auth/, dashboard/, settings/)
│   ├── helpers/               # test-data.ts, api-client.ts
│   └── global-setup.ts
├── .auth/                     # Git-ignored storageState files
└── test-results/              # Git-ignored artifacts
```

### The config file

```typescript
import { defineConfig, devices } from '@playwright/test';

const isCI = !!process.env.CI;
const baseURL = process.env.BASE_URL ?? 'http://localhost:3000';

export default defineConfig({
  testDir: './e2e', // Includes global-setup.ts as well as tests/.
  testMatch: '**/*.spec.ts',
  fullyParallel: true,
  forbidOnly: isCI,
  retries: isCI ? 2 : 0,
  workers: isCI ? '50%' : undefined,
  reporter: isCI
    ? [['blob'], ['github'], ['json', { outputFile: 'test-results/results.json' }]]
    : [['html', { open: 'on-failure' }]],
  use: {
    baseURL,
    trace: isCI ? 'on-first-retry' : 'retain-on-failure',
    screenshot: 'only-on-failure',
    video: isCI ? 'on-first-retry' : 'off',
    navigationTimeout: 30_000,
    // Avoid a global actionTimeout — it can mask a genuinely slow auto-waited
    // action. Set per-action only where a known-slow widget needs it.
  },
  projects: [
    { name: 'setup', testMatch: /global-setup\.ts/ },
    { name: 'chromium', use: { ...devices['Desktop Chrome'], storageState: '.auth/user.json' }, dependencies: ['setup'] },
  ],
  webServer: isCI ? undefined : {
    command: 'npm run dev', url: baseURL, reuseExistingServer: !isCI, timeout: 120_000,
  },
});
```

The `blob` reporter in CI is what makes sharded runs mergeable (see the sharding section). The `setup` project writes `storageState` before Chromium starts. Add browser projects from `references/fixtures-and-projects.md` when the supported-browser contract demands them, and a teardown dependency only when a real teardown test exists inside `testDir`.

### Global setup and storageState

```typescript
import { test as setup, expect } from '@playwright/test';

setup('authenticate as default user', async ({ page }) => {
  await page.goto('/login');
  await page.getByLabel('Email').fill(process.env.TEST_USER_EMAIL!);
  await page.getByLabel('Password', { exact: true }).fill(process.env.TEST_USER_PASSWORD!);
  await page.getByRole('button', { name: 'Sign in' }).click();
  await expect(page).toHaveURL(/.*dashboard/);
  await page.context().storageState({ path: '.auth/user.json' });
});
```

This is the setup-project pattern: an ordinary Playwright test saves the session, and dependent projects load it. A `globalSetup` function is a different API; the two file formats are not interchangeable. Shared authentication suits read-only tests. Anything changing passwords, account settings, or other shared backend state needs separate accounts or per-test provisioning. Multi-role auth and token seeding are covered in `references/auth-patterns.md`.

Before writing a large suite, run `npx playwright test --list --project=chromium` plus one authenticated smoke test, confirming setup discovery, the real application URL, and that the saved session is being used. Put `.auth/` in `.gitignore`, and never publish storage-state files alongside reports.

## The Page Object Model

```typescript
import { type Page, type Locator, expect } from '@playwright/test';

export abstract class BasePage {
  constructor(protected readonly page: Page) {}
  abstract readonly path: string;
  async goto(): Promise<void> {
    await this.page.goto(this.path);
    await this.page.waitForLoadState('domcontentloaded');
  }
}
```

**Component objects** model reusable UI fragments — modals, tables, navigation. They receive a root `Locator`, not a `Page`:

```typescript
export class DataTable {
  readonly rows: Locator;
  constructor(private readonly root: Locator) {
    this.rows = root.getByRole('row');
  }
  getRowByText(text: string | RegExp): Locator {
    return this.rows.filter({ hasText: text });
  }
}
```

**Compose rather than inheriting deeply.** A page holds its components; it does not extend a five-level hierarchy:

```typescript
export class UsersPage extends BasePage {
  readonly path = '/admin/users';
  readonly table: DataTable;
  constructor(page: Page) {
    super(page);
    this.table = new DataTable(page.getByRole('table', { name: 'Users' }));
  }
}
```

**Deliver page objects through fixtures**, not constructors inside test files:

```typescript
export const test = base.extend<{ usersPage: UsersPage }>({
  usersPage: async ({ page }, use) => { await use(new UsersPage(page)); },
});
export { expect } from '@playwright/test';
```

Page-object methods return state — locators and values. They never assert. Assertions belong in the test, so a failure points at the test rather than at the page object.

## Test patterns

### Watch every consequential transition

For persistence, reload immediately after the mutation under test, before another action can write the whole state and conceal a missing save. Exercise removals and empty states alongside additions. Use independent expected values; a single aggregate can hide errors.

When an action removes its own control from a filtered view, establish the starting state, perform the action, and assert the stable resulting list or count. A checkbox helper may try to inspect a control that no longer exists; use an ordinary locator click for that transition, with explicit before/after assertions. Do not force the click, and do not swallow its timeout.

Keep a coherent user journey in one test, structured with `test.step`, when the sequence itself is the behaviour under examination. Separate tests get independent starting data. Browser-storage isolation is no substitute for server-data isolation, and it proves nothing about session revocation.

### Grouping form interactions with test.step

Logical action groups wrapped in `test.step()` make trace-viewer output readable:

```typescript
test('submits a multi-step form', async ({ page }) => {
  await page.goto('/onboarding');
  await test.step('fill personal info', async () => {
    await page.getByLabel('First name').fill('Jane');
    await page.getByRole('button', { name: 'Next' }).click();
  });
  await test.step('submit', async () => {
    await page.getByRole('button', { name: 'Complete setup' }).click();
  });
  await expect(page).toHaveURL('/dashboard');
});
```

### Mocking the network

```typescript
// Fabricate a response
await page.route('**/api/products*', async (route) => {
  await route.fulfill({ json: { items: [{ id: '1', name: 'Widget', price: 29.99 }] } });
});

// Alter a real response
await page.route('**/api/feature-flags', async (route) => {
  const response = await route.fetch();
  const body = await response.json();
  body.flags['new-checkout'] = true;
  await route.fulfill({ response, json: body });
});

// Simulate an error
await page.route('**/api/products*', (route) => route.fulfill({ status: 500 }));

// WebSocket (v1.48+)
await page.routeWebSocket('**/ws/notifications', (ws) => {
  ws.onMessage(() => ws.send(JSON.stringify({ type: 'alert', title: 'Deployed' })));
});
```

HAR replay and conditional routing live in `references/network-and-mocking.md`.

### An authenticated APIRequestContext fixture

To seed data or assert backend state without driving the UI, inject a pre-authenticated `APIRequestContext`. Acquire the token inside the fixture; never hardcode it:

```typescript
import { test, request, type APIRequestContext } from '@playwright/test';

// test.extend adds an `api` fixture to the base test object.
export const apiTest = test.extend<{ api: APIRequestContext }>({
  api: async ({ baseURL }, use) => {
    const ctx = await request.newContext({
      baseURL,
      extraHTTPHeaders: { Authorization: `Bearer ${process.env.API_TOKEN!}` },
    });
    await use(ctx);
    await ctx.dispose();
  },
});
```

### Tags and annotations

```typescript
test('checkout @smoke', async ({ page }) => { /* npx playwright test --grep @smoke */ });
test.slow();                                    // Triples the timeout
test.skip(({ browserName }) => browserName === 'webkit', 'WebKit bug');
test.fixme('known issue tracked in JIRA-1234', async ({ page }) => { /* ... */ });
```

## Assertions

Prefer web-first assertions throughout — they auto-retry until the condition holds or the timeout expires:

```typescript
await expect(page.getByRole('alert')).toBeVisible();
await expect(page.getByRole('heading')).toHaveText('Dashboard');
await expect(page).toHaveURL('/dashboard');
await expect(page.getByRole('button', { name: 'Save' })).toBeEnabled();
await expect(page.getByRole('listitem')).toHaveCount(5);
await expect(page.getByRole('listitem')).toHaveText(['Apple', 'Banana', 'Cherry']);
```

**Soft assertions** gather every failure instead of stopping at the first:

```typescript
await expect.soft(page.getByLabel('Name')).toHaveValue('Jane Doe');
await expect.soft(page.getByLabel('Email')).toHaveValue('jane@example.com');
```

**ARIA snapshots** check accessibility-tree structure and catch semantic regressions:

```typescript
await expect(page.getByRole('navigation', { name: 'Main' })).toMatchAriaSnapshot(`
  - navigation "Main":
    - link "Home"
    - link "Products"
`);
```

### Visual regression, in one line

The built-in `toHaveScreenshot` auto-retries and writes a baseline on first run. Mask dynamic regions, and never precede it with `waitForTimeout`:

```typescript
await expect(page.getByTestId('product-card')).toHaveScreenshot('product-card.png', {
  mask: [page.getByTestId('price')],
});
```

Baseline management, thresholds (`maxDiffPixelRatio`, `maskColor`, `stylePath`), and review workflows belong to `visual-testing`.

### Accessibility scanning with axe

ARIA snapshots verify structure, not WCAG rules. For rule-based scanning, add `@axe-core/playwright`:

```typescript
import AxeBuilder from '@axe-core/playwright';

test('dashboard has no a11y violations', async ({ page }) => {
  await page.goto('/dashboard');
  const results = await new AxeBuilder({ page }).analyze();
  expect(results.violations).toEqual([]);
});
```

WCAG levels, rule tuning, and remediation guidance belong to `accessibility-testing`.

## Parallel execution and CI

### Sharding across CI nodes

Split the suite over matrix jobs, then merge the shard reports into a single HTML report. Sharding earns its place at `growing` maturity and above; a `startup` suite of 5–10 tests should not shard.

```yaml
strategy:
  fail-fast: false
  matrix:
    shard: [1, 2, 3, 4]
steps:
  - run: npx playwright test --shard=${{ matrix.shard }}/4
```

Each shard uploads its `blob-report/`; a final job runs `npx playwright merge-reports --reporter=html ./all-blob-reports`. The `blob` reporter configured earlier is what makes merging possible — `--shard` alone yields fragmented HTML reports. `references/ci-recipes.md` holds the full GitHub Actions workflow, blob upload/download, and artifact patterns.

### Debugging tools

- **Trace viewer:** `npx playwright show-trace test-results/.../trace.zip` — a timeline of actions, network, DOM snapshots, and console output.
- **UI mode:** `npx playwright test --ui` — live, step by step, with time travel.
- **Debug flag:** `npx playwright test my-test.spec.ts --debug` — headed, pausing at each action.
- **VS Code extension** `ms-playwright.playwright` — run and debug from the gutter, pick locators, watch mode.
- **`page.pause()`** opens the Inspector mid-test. Local only; never commit it.

Flaky-test triage and artifact analysis are in `references/debugging-and-triage.md`.

## Checking the installed version first

Read the lockfile and run the installed CLI before choosing version-sensitive APIs:

```bash
npm ls @playwright/test playwright
npx playwright --version
npx playwright test --help
```

Keep the test package, the browser install, and the CI image on compatible pinned versions. For APIs the project does not already use, consult the [official release notes](https://playwright.dev/docs/release-notes) and the installed TypeScript declarations; a release table inside a skill cannot establish what the user's installation supports. For migration, use `test-migration` and execute a representative migrated test — do not invent a migration command.

Capabilities worth knowing: `page.clock` for browser time, `routeWebSocket` for isolated WebSocket tests, ARIA snapshots, and `--fail-on-flaky-tests` for retry-sensitive CI gates. Browser clock control advances neither server token expiry nor database time; check the contract, and use an application-owned test clock when server time is the variable.

### AI-assisted authoring: Test Agents versus MCP

Two integration paths exist. Choose by whether the agent runs *inside* the editor loop or *drives* a real browser remotely.

**Path A — Test Agents** (`npx playwright init-agents --loop=claude`): scaffolds planner, generator, and healer agents that the coding agent loads during its loop. Token-efficient, with no MCP server and no inter-process traffic. Best for "Claude/VS Code/opencode writes Playwright tests for me."

**Path B — `@playwright/mcp`**: an MCP server exposing browser actions to any MCP-aware agent. The overhead is higher (a process boundary, JSON marshalling), but it is the right choice when the agent must drive a live browser interactively rather than author tests offline. Configure it in `.mcp.json` as `{ "mcpServers": { "playwright": { "command": "npx", "args": ["@playwright/mcp@latest"] } } }`.

Repairing failing tests belongs to `test-reliability`; generating tests from PRDs or specs for the first time belongs to `ai-test-generation`.

## Anti-patterns

These are design-time mistakes that quietly rot a suite. The code-level "never do X" list, with BAD/GOOD pairs, is in `references/anti-patterns.md` — load it when writing test bodies.

### 1. The god page object

One class for the whole application becomes a 2000-line file every test imports and nothing can refactor safely. Split by page and feature, and compose component objects.

### 2. Page-object methods that assert

When a page object's methods call `expect`, the assertion hides from the test, and a failure's stack points at the page object instead of the scenario. Return locators and state; assert in the test.

### 3. Asserting on implementation detail

Tests keyed to CSS classes, DOM nesting, or internal IDs break on every refactor without any real behaviour change. Assert what the user perceives: visible text, roles, URLs.

### 4. Fixtures that depend on test order

A fixture mutating shared module state, or assuming another test ran first, fails the moment tests parallelise or run in isolation. Every fixture stands alone.

### 5. `data-testid` where `getByRole` would do

Sprinkling test ids over buttons and headings that already carry an accessible name discards the cheapest accessibility signal available. Reserve `getByTestId` for elements with no stable role or label.

The most damaging *runtime* mistake is synchronising with `waitForTimeout` instead of an auto-waiting locator:

```typescript
// BAD — slow on fast machines, flaky on slow ones, hides the real condition
await page.waitForTimeout(2000);
await page.click('#submit');

// GOOD — the action auto-waits for actionability
await page.getByRole('button', { name: 'Submit' }).click();
```

The other nine code-level offenders — CSS over roles, `page.*` over locators, `force: true`, shared state, per-test login, `locator.all()` without a stability check, `allTextContents()` over `toHaveText()`, hitting real third-party services, committed `test.only` — are catalogued in `references/anti-patterns.md`.

## Verification

Run these against the generated artifact, smallest first:

```bash
npx playwright test --list                 # tests are discovered and parse
grep -rn 'waitForTimeout\|page.pause' e2e/  # must print nothing
npx tsc --noEmit                            # locator/assertion types compile
```

Enforce the "never do X" rules in CI with `eslint-plugin-playwright`: its `no-wait-for-timeout`, `no-force-option`, `no-element-handle`, and `no-page-pause` rules turn this skill's prose bans into a failing lint.

## Done when

- `playwright.config.ts` exists, with `projects` covering at least Chromium (Firefox and WebKit added when targeting CI) and `forbidOnly: !!process.env.CI`.
- Page objects live in `e2e/pages/` or equivalent, component objects compose through a root `Locator`, and no `expect` appears inside page-object methods.
- `grep -rn 'waitForTimeout' e2e/` returns nothing, and `eslint-plugin-playwright`'s `no-wait-for-timeout` rule is enabled.
- Every locator uses `getByRole`, `getByLabel`, or `getByTestId` — `grep -rn 'page.locator(\|xpath=\|css=' e2e/` returns nothing, or only justified, commented exceptions.
- CI runs the suite on PR; at `growing` maturity and above it shards across matrix jobs with the `blob` reporter and a `merge-reports` step, uploading the HTML report as an artifact on failure.

## Related skills

- **visual-testing** — screenshot baseline creation, threshold tuning, review and approval workflows. Anything beyond a single inline `toHaveScreenshot` check goes there.
- **accessibility-testing** — WCAG levels, axe rule tuning, remediation. This skill shows only a minimal axe scan.
- **api-testing** — backend API validation, schema and contract testing, the full `APIRequestContext` patterns.
- **ci-cd-integration** — pipeline configuration, parallelisation, and reporting beyond Playwright's own.
- **test-reliability** — runtime healing of a single flaky test: quarantine, retry strategy.
- **selector-drift-recovery** — offline bulk regeneration of selectors after a UI refactor breaks many tests.

### Reference files

| File | Covers |
|------|--------|
| `anti-patterns.md` | BAD versus GOOD code pairs for every code-level mistake |
| `fixtures-and-projects.md` | Auth fixtures, data fixtures, multi-env projects, composition |
| `selector-strategies.md` | Locator decision tree, `getByRole` examples, stability scoring |
| `auth-patterns.md` | storageState, multi-role, token seeding, session expiry |
| `multi-site-architecture.md` | Shared fixtures, per-site config, monorepo patterns |
| `network-and-mocking.md` | `page.route`, `route.fetch`, HAR, WebSocket, conditional routing |
| `debugging-and-triage.md` | Trace viewer, flaky-test triage, retries, artifacts |
| `ci-recipes.md` | Reporters, sharding and merge, `--only-changed`, browser caching, Docker |
