---
name: oversized-cursor
description: House technique for an oversized macOS-style cursor in HyperFrames launch videos. Load it whenever a scene has a cursor or pointer-led action, when a UI scene is starting, when a click should ignite a morph, transition or typing run, or when a scene feels static and needs cheap, high-yield motion to carry the viewer's eye out of a stale state. Covers size and look (including brand-motif cursors), the off-screen entry law, tip-targeting and the click tap, click-ignites-the-next-beat, and exit / cross-scene handoff.
metadata:
  internal: true
---

# Oversized Cursor — the eye-carrier

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

The pointer is deliberately too big, and it behaves like a character: it walks in from off-screen, leads the viewer's eye to the next point of interest, clicks to cause whatever happens next, and leaves. The technique is proven across multiple launch films.

It earns its place because big cursor movement is among the cheapest high-yield motion you can add to a launch video — one element, transform-only tweens — and it does three jobs at once: it drags the eye across scenes that would otherwise read as dead, it gives morphs and transitions a visible cause ("the click did that"), and it breaks the eye out of a stale state when a new scene or a complex sequence kicks off. Bigger is better here; a real-size cursor simply vanishes at video scale.

## Size and look (house convention)

- **Full-frame scenes: `7cqw`** (about 134px at 1920 wide). Inside a mock or small frame: `4.6–5.5cqw`. Never smaller.
- One SVG arrow geometry everywhere. Two proven fills: white body with black stroke, or black body (`#1c1c1c`) with a white stroke (1.4px). Choose by scene contrast, then keep it constant for the whole film.
- **Brand-motif cursors are the power play.** The macOS arrow is the default, not a mandate. When the subject brand has a recognisable cursor identity — a collaborative design tool's coloured multiplayer arrow with a name tag (Figma-style), a creative suite's precision crosshair, a distinctive product pointer — use that cursor instead; it speaks the brand's language instantly to anyone who knows the product. Every law below still applies unchanged (oversized scale, physical entry and exit, tip-targeting, click-ignition), and a name-tag variant travels as one rigid unit with the tag trailing the arrow. Only reach for a motif that is genuinely referenceable — an unrecognisable cursor is just a weird arrow, so fall back to macOS.
- Styling: `filter: drop-shadow(0 4px 6px rgba(0,0,0,.3))`, `pointer-events: none`, `z-index` above all scene content, `will-change: transform`.

```css
#root .cursor {
  position: absolute;
  left: 48%;
  top: 115%; /* off-screen below — the resting pose IS off-screen */
  width: 7cqw;
  height: 7cqw;
  z-index: 20;
  filter: drop-shadow(0 4px 6px rgba(0, 0, 0, 0.3));
  pointer-events: none;
  will-change: transform;
}
```

## Entry: physical, never revealed

The cursor always enters from off-screen — canonically from below, `top:115–120%` — and travels to its first target in one decelerating glide. It must feel like it entered the room. Fading it in at a resting position or mask-revealing it reads as a glitch; that failure has been observed repeatedly.

- Default path is straight up the y-axis to the target, no fragmented diagonals. A diagonal is fine when it is the story (entering toward an off-axis target), but either way it is one continuous vector.
- Timing: `duration: 0.4–0.92s`, `ease: power3.out`, with `immediateRender: false` on the fromTo.

```js
tl.fromTo(
  cursor,
  { left: "48.6%", top: "115%" },
  { left: "48.6%", top: "55%", duration: 0.85, ease: "power3.out", immediateRender: false },
  0.25,
);
```

## Tip-targeting and the click tap

The hot-spot is the arrow's tip, not the centre of its box. Land the tip on the target's centre, and pivot every press scale on that tip: `transformOrigin: '21% 14%'` for the house arrow path in a 24-unit viewBox.

A click is an asymmetric compress-and-release; the 1:2 ratio is what reads as a real tap:

```js
tl.to(cursor, { scale: 0.84, duration: 0.1, ease: "power2.in", transformOrigin: "21% 14%" }, t);
tl.to(
  cursor,
  { scale: 1, duration: 0.22, ease: "power2.out", transformOrigin: "21% 14%" },
  t + 0.1,
);
```

The target's reaction is its own parallel tween starting at the same `t` (a button might take `scale: 0.94` plus a press colour or shadow). Cursor-only taps — focusing a text input, say — get no target reaction at all. Pair with `cursor-click-ripple` / `press-release-spring` for the target side.

## The click ignites the next beat

Never let a morph, typing run, window transform or scene-defining animation simply start on its own. Park the cursor on the trigger and let the click cause it, in the same frame:

- click → menu/submenu cascade, toggle flip
- click → typing kickoff into an input
- click → composer morph-down / window shrink
- click → logo ignition / flight launch
- click → play-state flip and UI-life wake-up in a product mock

During long beats it does not own (typing, narration), the cursor drifts aside over 0.5–0.9s with `power2.out`. It never sits frozen on top of the action and never wobbles idly.

## Exit and cross-scene handoff

Two sanctioned exits, both physical; an opacity fade in place is never one of them.

1. **Leave the frame:** accelerate off the nearest edge with `power2.in` (`left:'118%'`, `left:'-12%'`, or `top:'116%'`) over 0.5–0.7s.
2. **Cut-the-curve handoff:** in the final ~0.3s before a hard cut, the cursor starts accelerating (`power2.in`) toward the next scene's first click point, covering roughly the first third of that path. The next composition `gsap.set`s its cursor at the handoff pose and continues with `power2.out` at matched velocity. The cursor itself becomes the carrier element stitching the seam:

```js
// scene A, last 0.3s — start the journey:
tl.to(cursor, { left: "40.7%", top: "63.7%", duration: 0.3, ease: "power2.in" }, CUT - 0.3);
// scene B, t=0 — finish it at matched velocity:
gsap.set(cursorB, { left: "40.7%", top: "63.7%" });
tl.to(cursorB, { left: "22%", top: "45%", duration: 0.6, ease: "power2.out" }, 0);
```

## Checklist

- [ ] At least 7cqw full-frame (4.6–5.5cqw inside a mock) — when unsure, bigger
- [ ] Enters from off-screen on one continuous vector; no fade or mask reveal
- [ ] Tip lands on the target centre; press pivots on `transformOrigin: '21% 14%'`
- [ ] Every click causes something, in the same frame
- [ ] Drifts aside during beats it does not own; zero idle wobble
- [ ] Exits physically — off-frame or cut-the-curve handoff; no fade-in-place
