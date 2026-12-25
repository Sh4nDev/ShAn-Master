---
name: figma-design-to-code
description: "**Required first step** — load this skill BEFORE any `get_design_context` call to the Figma MCP. It applies whenever someone wants a Figma design implemented, built, ported or coded up: 'implement this Figma design', 'build this screen from Figma', 'turn this Figma into code', 'design to code', and similar. The instructions here govern how Figma designs become code and are not optional."
disable-model-invocation: false
metadata:
  opencode/autoinvoke: true
---

# Turning a Figma design into code

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

## Gathering context

- **Every `get_design_context` call carries `figma-design-to-code` in its comma-separated
  `skillNames` parameter.** Loaded this skill through an MCP resource? Prefix it:
  `resource:figma-design-to-code`. The parameter only logs skill usage; it changes nothing
  about execution.
- **Ask for a screenshot in that first `get_design_context` call.** The render is the
  visual target the finished implementation has to match.
- **No screenshot came back?** Call `get_screenshot` directly, before editing anything.
- **A response flagged as sparse is not implementable as-is.** Match its hierarchical
  child node IDs against the screenshot, then fetch the visible child nodes in one
  parallel batch of `get_design_context` calls to get high-fidelity detail.
- **Build only from those high-fidelity responses.** The screenshot is a target to match,
  never an asset to drop into the code.

## Building it

- **Adapt, don't paste.** Returned code is a high-fidelity but non-interactive prototype.
  Before editing, look at the likely project paths, then translate it into the project's
  own stack and conventions: raw absolute positioning becomes project-native layout
  unless fixed positioning is genuinely the only way to express the design, and the parts
  meant to be interactive get built as interactive code.
- **Reuse before recreating.** Inspect the project and its installed design libraries for
  components, assets and tokens that already match the design. Compose from those rather
  than rebuilding with raw markup, inline styles or hardcoded values; only modify or
  extend them when they truly cannot express what's designed.
- **Code Connect mappings are exact.** At a mapped node, use the connected component
  directly. The only escape is when it cannot be configured or extended to express the
  design — styling or wiring effort is not a reason.
- **Static assets go in exactly as designed.** Every visible image or SVG appears in the
  same position(s) as the design, swapped only for an exact match already in the codebase
  or design library. Never omit, edit, redraw, extract paths from, inline or substitute
  an asset, and never use one in the wrong slot — while imagery supplied through APIs,
  props or data stays dynamic. Provided SVGs carry root width and height attributes: do
  not override them when adjusting wrapper styles, and avoid blanket 100% × 100% sizing.
- **Assets must end up local.** Download every static asset the way the
  `get_design_context` response describes, leaving no temporary Figma asset URLs in the
  code. Don't reach for other download tools unless explicitly told to. Inspect metadata
  or root dimensions when needed; don't read asset byte sequences unless the task
  specifically requires it.

## Checking the result

- Verify only the screen or component that was asked for. Pre-existing mismatches outside
  that scope get noted, not fixed.
- For every visible static asset, confirm four things: the local file exists and is
  non-empty, it sits in the right design slot and layer, the callsite is correct, and its
  effective rendered geometry matches. Fix every in-scope mismatch before finishing — one
  substituted, mismatched or misproportioned asset means the job failed.
