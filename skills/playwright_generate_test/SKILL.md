---
name: playwright-generate-test
description: 'Turn a scenario into a Playwright test by driving it through Playwright MCP first'
---

# Generating Tests with Playwright MCP

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

The job: take a scenario, walk through it for real, and only then produce a Playwright test that captures what actually happened.

## How to proceed

- Start from the scenario you were given. If none was provided, ask the user for one before doing anything else.
- Never write test code early, and never write it from the scenario description alone — every prescribed step must happen first.
- Execute the scenario step by step with the Playwright MCP tools, one step at a time.
- Once all steps are complete, write the Playwright TypeScript test using `@playwright/test`, based on the message history of what was actually done.
- Save the generated file into the tests directory.
- Run it, and keep iterating until it passes.
