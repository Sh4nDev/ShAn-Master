---
name: webapp-testing
description: Test or debug a local web app with Playwright — verify frontend behaviour, reproduce UI bugs, take screenshots, read browser console logs.
license: Complete terms in LICENSE.txt
---

# Testing local web apps with Playwright

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Write native Python Playwright scripts. The helper `scripts/with_server.py` manages server lifecycle, including several servers at once.

Treat helper scripts as black boxes: always run `--help` first to learn usage, and do not read the source unless running it shows a custom solution is truly necessary. They can be large enough to pollute the context window; they exist to be invoked, not ingested.

## Choosing an approach

```
Static HTML?
├─ Yes → read the file to find selectors
│        ├─ selectors found → Playwright script using them
│        └─ missing/incomplete → treat as dynamic
└─ No (dynamic app) → server already running?
         ├─ No → python scripts/with_server.py --help, then helper + script
         └─ Yes → reconnaissance, then action:
                  1. navigate, wait for networkidle
                  2. screenshot or inspect the DOM
                  3. pick selectors from the rendered state
                  4. act using those selectors
```

## Using with_server.py

`--help` first, then:

```bash
# One server
python scripts/with_server.py --server "npm run dev" --port 5173 -- python your_automation.py

# Backend plus frontend
python scripts/with_server.py \
  --server "cd backend && python server.py" --port 3000 \
  --server "cd frontend && npm run dev" --port 5173 \
  -- python your_automation.py
```

The automation script contains Playwright logic only; servers are managed for you:

```python
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.launch(headless=True)  # chromium, always headless
    page = browser.new_page()
    page.goto('http://localhost:5173')          # server already up and ready
    page.wait_for_load_state('networkidle')     # let the JS run — critical
    # ... automation logic
    browser.close()
```

## Reconnaissance, then action

Inspect the rendered DOM first:

```python
page.screenshot(path='/tmp/inspect.png', full_page=True)
content = page.content()
page.locator('button').all()
```

Identify selectors from what inspection returns, then execute with them.

The classic pitfall: inspecting a dynamic app before `networkidle`. Always `page.wait_for_load_state('networkidle')` before looking at the DOM.

## Habits

- Prefer the bundled scripts in `scripts/`; they handle common, complex workflows reliably without filling the context window. `--help`, then invoke.
- Synchronous scripts use `sync_playwright()`.
- Close the browser when done, every time.
- Descriptive selectors: `text=`, `role=`, CSS selectors, IDs.
- Wait properly: `page.wait_for_selector()` or `page.wait_for_timeout()`.

## Examples

Under `examples/`: `element_discovery.py` (finding buttons, links, inputs), `static_html_automation.py` (file:// URLs for local HTML), `console_logging.py` (capturing console logs during automation).
