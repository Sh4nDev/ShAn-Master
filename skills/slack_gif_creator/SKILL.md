---
name: slack-gif-creator
description: Make small animated GIFs sized and tuned for Slack, whether as custom emoji or message attachments, using Pillow drawing and frame assembly.
license: Complete terms in LICENSE.txt
metadata:
  opencode/autoinvoke: true
---

# Creating GIFs for Slack

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Slack GIFs live or die on file size and legibility at tiny dimensions. This skill covers the size targets, a frame-building workflow with Pillow, drawing techniques that stay readable at 128px, motion recipes, and the levers to pull when a file comes out too heavy.

## Targets to design against

| Use | Canvas | Notes |
|---|---|---|
| Custom emoji | 128×128 | Keep the loop under roughly 3 seconds |
| Message attachment | 480×480 | More room for detail, still keep it short |

Frame rate usually lands between 10 and 30 fps; the lower end shrinks files fast. A palette of 48–128 colours is the other big dial — fewer colours, smaller file. For emoji, start at 10 fps and 48 colours and only spend more if the motion looks choppy.

## Basic build loop

The pattern is always the same: create a builder, draw each frame as a Pillow image, hand frames over, then save with optimisation flags.

```python
from core.gif_builder import GIFBuilder
from PIL import Image, ImageDraw

builder = GIFBuilder(width=128, height=128, fps=10)

for i in range(12):
    frame = Image.new('RGB', (128, 128), (240, 248, 255))
    draw = ImageDraw.Draw(frame)
    # draw this frame's shapes here
    builder.add_frame(frame)

builder.save('output.gif', num_colors=48, optimize_for_emoji=True)
```

Twelve frames at 10 fps gives a 1.2-second loop — a sensible default for an emoji reaction.

## Where the artwork comes from

First decide what an uploaded image means. Sometimes the person wants that exact picture animated or sliced into frames; sometimes it is only a mood reference for colours and style. The wording usually tells you: "animate this" versus "something like this". Either way, load it with Pillow and work from there:

```python
from PIL import Image
uploaded = Image.open('file.png')
```

When drawing from nothing, Pillow's `ImageDraw` primitives are the toolbox — ellipses, polygons (stars and triangles are just point lists), lines, and rectangles, each taking fill, outline, and width:

```python
draw.ellipse([x1, y1, x2, y2], fill=(r, g, b), outline=(r, g, b), width=3)
draw.polygon([(x1, y1), (x2, y2), (x3, y3)], fill=(r, g, b), outline=(r, g, b), width=3)
draw.line([(x1, y1), (x2, y2)], fill=(r, g, b), width=5)
draw.rectangle([x1, y1, x2, y2], fill=(r, g, b), outline=(r, g, b), width=3)
```

Two things to avoid: emoji fonts, which render inconsistently across platforms, and assuming any ready-made artwork ships with this skill. It does not.

## Making small graphics look deliberate

At emoji size, thin strokes disappear and flat shapes look unfinished. Habits that fix both:

- **Stroke weight:** outlines and lines at `width=2` minimum. Hairlines alias into mush.
- **Depth:** gradient backgrounds (`create_gradient_background`), and shapes nested inside shapes — a small star inside a bigger one reads as detail, not clutter.
- **Interest:** a plain circle gains a highlight, a ring, or a pattern. Stars can sit on a larger, softer copy of themselves to fake a glow. Mixing families (stars with sparkles, circles with rings) beats one repeated shape.
- **Colour:** saturated, complementary pairings with real contrast — dark outlines around pale shapes, pale outlines around dark ones. Check the whole composition, not each shape alone.
- **Complex silhouettes:** hearts and snowflakes are assembled from polygons plus ellipses. Compute points symmetrically, then add one telling detail: a highlight curve on the heart, branching arms on the snowflake.

The bar is "polished reaction", not "placeholder diagram".

## Helper utilities

**GIFBuilder** (`core.gif_builder`) collects frames and writes the optimised file. `add_frame` takes one image, `add_frames` a list, and `save` accepts `num_colors`, `optimize_for_emoji`, and `remove_duplicates`.

**Validators** (`core.validators`) check a finished file against Slack's limits. `validate_gif('my.gif', is_emoji=True, verbose=True)` returns a pass flag plus detail; `is_slack_ready('my.gif')` is the quick yes/no.

**Easing** (`core.easing`) replaces linear motion. Normalise progress as `t = i / (num_frames - 1)`, then `interpolate(start, end, t, easing=...)` with one of `linear`, `ease_in`, `ease_out`, `ease_in_out`, `bounce_out`, `elastic_out`, or `back_out`.

**Frame helpers** (`core.frame_composer`) cover recurring chores: `create_blank_frame`, `create_gradient_background`, `draw_circle`, `draw_text`, and `draw_star`.

## Motion recipes

- **Shake:** offset x and/or y by `math.sin()`/`math.cos()` of the frame index; a touch of randomness keeps it from feeling mechanical.
- **Pulse:** scale with `math.sin(t * frequency * 2 * math.pi)`, roughly 0.8× to 1.2× of base size. A heartbeat is two quick beats, then a rest — shape the sine accordingly.
- **Bounce:** `ease_in` while falling (gravity: grow the y-velocity each frame), `bounce_out` for the landing.
- **Spin:** `image.rotate(angle, resample=Image.BICUBIC)`; drive the angle with a sine instead of a ramp for a wobble.
- **Fade:** work in RGBA and walk the alpha channel, or `Image.blend(a, b, alpha)` with alpha going 0→1 (in) or 1→0 (out).
- **Slide:** start outside the canvas, `ease_out` into place; `back_out` if a slight overshoot suits the mood.
- **Zoom:** scale 0.1→2.0 and crop the centre to push in, 2.0→1.0 to pull back; a Pillow blur filter can sell speed.
- **Particle burst:** spawn particles with random angles and velocities, integrate `x += vx`, `y += vy`, add gravity to `vy`, and fade alpha as they age.

Recipes combine well — a pulsing shape that also slides, a spinning star that bursts at the end.

## Shrinking an oversized file

Only optimise hard when size is actually a problem. In rough order of impact: fewer frames (drop fps or shorten the loop), fewer colours (`num_colors=48` rather than 128), smaller canvas (128 rather than 480), `remove_duplicates=True`, and `optimize_for_emoji=True`, which bundles sensible defaults:

```python
builder.save('emoji.gif', num_colors=48, optimize_for_emoji=True, remove_duplicates=True)
```

## What this skill is and is not

It provides the constraints, the builder/validator/easing utilities, and the motion vocabulary. It deliberately does not provide rigid templates, emoji-font rendering, or a stock graphics library — the drawing logic is yours to write with Pillow primitives, and uploaded images are handled by loading them yourself.

## Dependencies

```bash
pip install pillow imageio numpy
```
