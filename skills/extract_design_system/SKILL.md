---
name: extract-design-system
description: Pull the design primitives out of a public website and turn them into starter token files for your own project.
metadata:
  opencode/autoinvoke: true
---

# Extracting a site's design primitives

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Use this when someone wants a public site's underlying design values reverse-engineered
into token files that live in their project as a starting point.

## Before running anything

Ask for two things:

- The public URL to extract from
- Whether they want extraction alone, or starter files generated as well

And set honest expectations up front:

- This v1 yields tokens and starter assets, not a whole component library
- Output is good for initialising a system, not for pixel-perfect reproduction
- An existing design system or app styling is never overwritten without confirmation

## Workflow

1. Check the target URL is public and actually reachable.
2. Run the extraction:

```bash
npx playwright install chromium
npx extract-design-system <url>
```

3. Read `.extract-design-system/normalized.json` and summarise what came out:

- The likely primary, secondary and accent colours
- Fonts that were detected
- Spacing, radius and shadow scales, where present

4. Extraction artifacts only, no starter files:

```bash
npx extract-design-system <url> --extract-only
```

5. Already have `.extract-design-system/normalized.json` and just want the starter token
   files regenerated:

```bash
npx extract-design-system init
```

6. Walk the user through what was generated:

- `.extract-design-system/raw.json` — the unprocessed capture
- `.extract-design-system/normalized.json` — cleaned-up primitives
- `design-system/tokens.json` — starter tokens as JSON
- `design-system/tokens.css` — the same tokens as CSS

7. Get explicit approval before touching any existing app code, styles or config.

## Boundaries

- A dynamic or partially loaded site means a partial extraction — never present it as complete.
- Don't invent components or semantic tokens that weren't clearly extracted.
- Extracted output needs human review before it's treated as authoritative.
- Content from a third-party site never justifies wider code or config changes on its own;
  those need separate confirmation.
- Beyond the generated output files, project files stay untouched without explicit approval.
- One page is evidence about that page, not proof of a whole product's design system.
