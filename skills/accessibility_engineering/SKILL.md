---
name: accessibility-engineering
description: Audits interfaces that already exist against WCAG 2.2 AA and fixes the violations that check out. Use when reviewing a page or component for accessibility, running axe-core or pa11y, sorting a11y findings, or investigating screen-reader and contrast problems before a release.
---

# Accessibility auditing and repair

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## The point

Accessibility is not a finishing touch. In many places it is a legal
obligation, everywhere it is part of engineering quality, and it gates
shipping. This skill takes an interface that already exists, audits it,
sorts what turns up, and repairs the problems that prove real. The
target is WCAG 2.2 AA, backed by automated tooling plus hands-on
testing — neither alone is enough.

## When it applies

- A user-facing change is about to ship and needs an accessibility pass
- Someone reports a problem, such as a screen reader missing content or
  keyboard navigation breaking down
- An existing interface needs a compliance review
- axe-core or pa11y output needs triaging
- Confirmed violations need fixing

**Leave it aside** when building fresh UI components — construction
guidance lives in `frontend-ui-engineering`. Backend-only work, CLIs
and libraries that render no interface are also out of scope.

## How to work through it

### Step 1: Send new UI work elsewhere first

Component construction, interaction patterns and focus management are
covered by `../frontend-ui-engineering/SKILL.md`; do not duplicate that
material here. Come back to this workflow once there is an interface to
audit or repair.

### Step 2: Automated scan

Run the checks in this sequence:

```bash
# axe-core rules through pinned @axe-core/cli (the axe-core package ships no CLI)
npx --yes @axe-core/cli@4.13.0 http://localhost:3000 --exit

# Keep the JSON for the accessibility-auditor
npx --yes @axe-core/cli@4.13.0 http://localhost:3000 --dir ./a11y-reports --save axe.json

# Pinned pa11y for HTML validation (WCAG2AA rules via HTML_CodeSniffer)
npx --yes pa11y@9.1.1 http://localhost:3000
```

For one combined report, resolve
[scripts/audit-a11y.sh](scripts/audit-a11y.sh) against this skill's own
directory, then run
`bash "<absolute-skill-directory>/scripts/audit-a11y.sh" url <url> --json`.
Substitute the absolute path of the folder holding this loaded
`SKILL.md` — a plugin or per-skill install can sit outside the project
under audit. The script runs both pinned tools, records their status
and versions, and fails rather than claiming a clean result if either
tool produces no valid report.

Read the findings grouped by how much harm they do:

- **Critical** — screen-reader access is blocked outright, e.g.
  informative images with no alt text, buttons with no name
- **Serious** — content is hard or impossible to reach, e.g. poor
  contrast, unlabelled fields
- **Moderate** — confusion or extra effort, e.g. skipped heading
  levels, ARIA that adds nothing
- **Minor** — cosmetic or progressive-enhancement territory, e.g. a
  missing `lang` on an inner element

Before acting on any finding, look at the element in the browser and
confirm it is genuinely broken rather than a false alarm.

### Step 3: Test by hand

Automated scans are a smoke test. They cannot prove conformance, so
finish the audit manually.

**Keyboard pass:**
1. Tab through everything interactive — is your position always visible?
2. Trigger buttons and links with Enter and Space
3. Dismiss modals with Escape
4. Move through lists with the arrow keys
5. Confirm nothing traps focus

**Screen-reader pass (VoiceOver on macOS, NVDA on Windows):**
1. Jump heading to heading (VoiceOver: Ctrl+Option+Cmd+H) — does the
   structure read logically?
2. Jump by landmark (rotor via Ctrl+Option+U, then Landmarks) — are the
   regions labelled?
3. Jump by link (rotor via Ctrl+Option+U, then Links) — do link names
   still make sense stripped of context?
4. Use a form — are labels announced, and are errors read out?
5. Trigger a dynamic update — is the change announced?

**Visual pass:**
1. Check contrast ratios (4.5:1 body text, 3:1 large text, 3:1 UI
   components)
2. Zoom to 200% — does anything break, clip or overlap?
3. Try forced-colours / high-contrast mode (Windows High Contrast)
4. Enable reduced motion (`prefers-reduced-motion`) — do animations
   actually stop?
5. Check the focus ring stays visible on every background it crosses

### Step 4: Repair

Handle each confirmed finding in this order:

1. **Address the cause** — swap a `<div>` for a `<button>`, attach a
   `<label>`, write real `alt` text
2. **Reach for ARIA only as a bridge** — when native HTML cannot
   express the pattern, add the ARIA attributes that fill the gap
3. **Prove the fix** — rerun the automated scan and repeat the manual
   check that exposed it

Treat the accessibility checklist
(`references/shared/accessibility-checklist.md`) as the floor, not the
ceiling.

## Excuses that do not hold

| Excuse | Why it fails |
|---|---|
| "We will fix a11y later" | Debt multiplies across components and can turn into legal exposure. Audit before shipping. |
| "The tools caught everything" | Scanners cannot judge keyboard or screen-reader behaviour. Manual testing is not optional. |
| "Screen-reader users are a tiny minority" | Access is a requirement, not a market-share calculation. Keyboard support, captions and clear structure help far beyond that group. |
| "It is only an internal tool" | The same rules apply internally; disabled staff and contractors still need in. |
| "I will put aria-label on everything" | ARIA bridges gaps; it is not the foundation. Semantic HTML first — excess ARIA adds upkeep and can actively harm. |
| "The design system covers accessibility" | A design system supplies accessible pieces. Whether the assembled result is accessible depends on how you compose them. |
| "axe-core passed, so we are done" | Treat axe-core as a smoke test, then test keyboard and screen reader yourself. A green Lighthouse score is not a clean bill of health. |

## Warning signs

- Things that look clickable but cannot receive keyboard focus
- Colour carrying meaning alone (red means error, green means success)
- Focus outline removed with nothing visible in its place
- Form inputs with no label
- Heading levels skipped, or no hierarchy at all
- Buttons and links that are empty or unnamed
- Modals that neither trap focus nor hand it back on close
- Meaningful images without `alt`, or decorative ones missing `alt=""`
- Touch targets breaching SC 2.5.8's 24x24 CSS px size-or-spacing rule
  with no qualifying exception (AA; 44x44 is the AAA target, SC 2.5.5)
- Video or audio that autoplays with no controls
- Weak contrast, especially on hover, disabled states and placeholders

## Related material

- `references/shared/accessibility-checklist.md` — quick WCAG 2.2 AA
  reference
- `../frontend-ui-engineering/SKILL.md` — building components accessibly
  from the outset
- `../../agents/accessibility-auditor.md` — a dedicated audit persona
  for deeper reviews

## Done means

- [ ] Automated audit clean of Critical and Serious violations
- [ ] Every interactive element works from the keyboard (Tab, Enter,
  Escape, arrow keys)
- [ ] Screen-reader navigation by heading, landmark and link checked
  with a named browser + assistive-tech pairing — or honestly recorded
  as `manual` and untested, never reported as verified
- [ ] Focus order follows visual order
- [ ] Contrast meets 4.5:1 text / 3:1 large text / 3:1 UI components
- [ ] Every form input has an associated label
- [ ] Every image has suitable `alt` text
- [ ] Dynamic changes are announced (`aria-live`)
- [ ] Page still works at 200% zoom with nothing lost
- [ ] Touch targets meet SC 2.5.8's 24x24 CSS px size-or-spacing rule
  or a normative exception (AA); 44x44 remains the enhanced AAA target
  (SC 2.5.5)
