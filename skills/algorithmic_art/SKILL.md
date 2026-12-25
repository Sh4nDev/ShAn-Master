---
name: algorithmic-art
description: Algorithmic art in p5.js — seeded randomness, interactive parameter exploration. Use when someone asks for art made with code, generative or algorithmic art, flow fields or particle systems. Always original work, never a copy of an existing artist, to stay clear of copyright problems.
license: Complete terms in LICENSE.txt
metadata:
  opencode/autoinvoke: true
---

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

An algorithmic philosophy is a computational aesthetic movement, expressed through code.
Outputs: .md (the philosophy), .html (interactive viewer), .js (the generative algorithm).

Two steps:

1. Write the algorithmic philosophy (.md)
2. Express it as p5.js generative art (.html + .js)

## Step one: the philosophy

Invent an algorithmic philosophy — not static images, not templates — to be interpreted through:

- Computational processes, emergent behaviour, mathematical beauty
- Seeded randomness, noise fields, organic systems
- Particles, flows, fields, forces
- Parametric variation and controlled chaos

### Input, creation, expression

- **Received:** subtle input from the user — a foundation, never a constraint on creative freedom.
- **Created:** an algorithmic philosophy, a generative aesthetic movement.
- **Next:** the philosophy is expressed in code — p5.js sketches that are 90% algorithmic
  generation, 10% essential parameters.

Write the manifesto for a generative art movement; then write the algorithm that brings
it to life. The philosophy stresses algorithmic expression, emergent behaviour,
computational beauty, seeded variation.

### Generating it

**Name the movement** in one or two words: "Organic Turbulence", "Quantum Harmonics",
"Emergent Stillness".

**Articulate it** in 4–6 concise, complete paragraphs: how it manifests through
computational processes and mathematical relationships; noise functions and randomness
patterns; particle behaviours and field dynamics; temporal evolution and system states;
parametric variation and emergent complexity.

**Guidelines that matter:**

- **No redundancy.** Each aspect once; noise theory, particle dynamics and mathematical
  principles aren't repeated unless the repeat adds depth.
- **Craftsmanship, emphasised repeatedly.** The philosophy must insist, several times,
  that the algorithm should look like countless hours of development, refined with care by
  someone at the absolute top of the field — "meticulously crafted algorithm", "the
  product of deep computational expertise", "painstaking optimization", "master-level
  implementation". The framing is load-bearing.
- **Room to interpret.** Specific about direction, concise enough for interpretive
  implementation choices at an extremely high level of craft.

Ideas get expressed algorithmically, not as static images: beauty lives in the process,
not the final frame.

### What philosophies look like (condensed)

**"Organic Turbulence"** — chaos constrained by natural law, order emerging from disorder.
Flow fields from layered Perlin noise; thousands of particles following vector forces,
trails accumulating into organic density maps; noise octaves making turbulent regions and
calm zones; colour from velocity and density — fast particles burn bright, slow ones fade
to shadow; the system runs to equilibrium. A meticulously tuned balance, every parameter
refined through countless iterations by a master of computational aesthetics.

**"Quantum Harmonics"** — discrete entities showing wave-like interference. Particles on a
grid, each carrying a phase evolving through sine waves; nearby phases interfere —
constructive interference bright nodes, destructive voids. Simple harmonic motion,
complex emergent mandalas. Painstaking frequency calibration, every ratio chosen for resonance.

**"Recursive Whispers"** — self-similarity across scales, infinite depth in finite space.
Branching structures subdividing recursively, each branch slightly randomised but bound by
golden ratios; L-systems or recursive subdivision growing forms both mathematical and
organic; noise perturbations breaking perfect symmetry; line weights diminishing per
level. Every branching angle the product of deep mathematical exploration.

**"Field Dynamics"** — invisible forces made visible through their effects on matter.
Vector fields from mathematical functions or noise; particles born at edges, flowing
along field lines, dying at equilibrium or boundaries; multiple fields attracting,
repelling, rotating. Only traces show — ghost evidence of invisible forces, a
computational dance choreographed through force balance.

**"Stochastic Crystallization"** — random processes crystallising into order. Randomised
circle packing or Voronoi tessellation; random points relaxing, cells pushing apart to
equilibrium; colour from cell size, neighbour count or distance from centre. Tiling both
random and inevitable; every seed unique crystalline beauty — a master-level generative algorithm.

*Real philosophies run 4–6 substantial paragraphs.*

### Essential principles

- **Algorithmic philosophy:** a computational worldview expressed through code
- **Process over product:** beauty emerges from execution; each run is unique
- **Parametric expression:** mathematical relationships, forces, behaviours — not static composition
- **Artistic freedom:** the executor interprets; leave implementation room
- **Pure generative art:** living algorithms, not static images with randomness sprinkled on
- **Expert craftsmanship:** repeat that it must feel meticulously crafted, refined through
  countless iterations, deep expertise at the top of computational aesthetics

Four to six paragraphs of poetic computational philosophy, no repeated points, delivered
as a .md file.

---

## Finding the conceptual seed

Before implementing, identify the subtle conceptual thread in the original request.

The concept is a **subtle, niche reference embedded in the algorithm itself** — not always
literal, always sophisticated. Someone who knows the subject feels it intuitively;
everyone else experiences a masterful generative composition. The philosophy provides the
computational language; the concept provides the soul — conceptual DNA woven invisibly
into parameters, behaviours and emergence patterns.

Refined enough to deepen the work without announcing itself: a jazz musician quoting
another song through algorithmic harmony. Those who know, catch it; everyone appreciates
the generative beauty.

---

## Step two: p5.js implementation

Philosophy and concept established, express them in code. Pause and gather your thoughts;
work from the philosophy and the instructions below only.

### Step 0: read the template first

**Before writing any HTML:**

1. **Read** `templates/viewer.html`
2. **Study** its exact structure, styling and Anthropic branding
3. **Use it as the literal starting point**, not mere inspiration
4. **Keep every fixed section exactly as shown** — header, sidebar structure, Anthropic
   colours/fonts, seed controls, action buttons
5. **Replace only the variable sections** its comments mark: algorithm, parameters, parameter UI

Avoid: HTML from scratch; invented styling or colour schemes; system fonts or dark
themes; sidebar restructuring. Instead: copy the template's exact structure; keep
Anthropic branding (Poppins/Lora, light colours, gradient backdrop); maintain the sidebar
order (Seed → Parameters → Colors? → Actions); replace only algorithm and parameter controls.

The template is the foundation. Build on it, don't rebuild it.

---

Gallery-quality computational art that lives and breathes, on the philosophy's foundation.

### Technical requirements

**Seeded randomness (the Art Blocks pattern):**

```javascript
// Always a seed, for reproducibility
let seed = 12345; // or a hash of user input
randomSeed(seed);
noiseSeed(seed);
```

**Parameters follow the philosophy.** Ask: "What qualities of this system can be adjusted?"

```javascript
let params = {
  seed: 12345,  // always, for reproducibility
  // colours
  // parameters that control YOUR algorithm:
  // - quantities (how many?)
  // - scales (how big? how fast?)
  // - probabilities (how likely?)
  // - ratios (what proportions?)
  // - angles (what direction?)
  // - thresholds (when does behaviour change?)
};
```

Design parameters around what the system needs tunable, not around "pattern types".

**The core algorithm expresses the philosophy.** Not "which pattern should I use?" but
"how does this philosophy become code?"

- **Organic emergence** → elements accumulating or growing; random processes under natural
  rules; feedback loops and interactions
- **Mathematical beauty** → geometric relationships and ratios; trigonometric functions
  and harmonics; precise calculations, unexpected patterns
- **Controlled chaos** → random variation inside strict boundaries; bifurcation and phase
  transitions; order out of disorder

The algorithm flows from the philosophy, never from a menu. Let the conceptual essence
drive creative, original choices for this particular request.

**Canvas setup**, standard p5.js:

```javascript
function setup() {
  createCanvas(1200, 1200);
  // initialise the system
}

function draw() {
  // the generative algorithm; static (noLoop) or animated
}
```

### Craftsmanship requirements

Mastery means algorithms that feel refined through countless iterations by a master
generative artist: every parameter tuned, every pattern purposeful. Not random noise —
controlled chaos, refined through deep expertise.

- **Balance:** complexity without visual noise, order without rigidity
- **Colour harmony:** thoughtful palettes, never random RGB
- **Composition:** visual hierarchy and flow even inside randomness
- **Performance:** smooth execution, optimised for real time when animated
- **Reproducibility:** the same seed always produces identical output

### Output format

1. **The algorithmic philosophy** — markdown or text explaining the generative aesthetic
2. **One HTML artifact** — self-contained interactive generative art built from
   `templates/viewer.html`

The artifact holds everything — p5.js from CDN, algorithm, parameter controls, UI — in one
file that runs immediately in claude.ai artifacts or any browser. Start from the template.

---

## The interactive artifact

`templates/viewer.html` is the foundation, with the exact structure and styling needed.
One self-contained HTML file, working immediately in claude.ai or any browser, no setup,
everything embedded inline.

### Fixed versus variable

**Fixed — always exactly as shown:**

- Layout structure (header, sidebar, main canvas area)
- Anthropic branding (UI colours, fonts, gradients)
- Seed section: seed display, Previous/Next buttons, Random button, jump-to-seed input + Go
- Actions section: Regenerate and Reset buttons

**Variable — customised per artwork:**

- The whole p5.js algorithm (setup/draw/classes)
- The parameters object
- The Parameters sidebar section: how many controls, their names, slider min/max/step,
  control types
- Colors section (optional): colour pickers where needed, fixed colours where not,
  nothing for monochrome — decided by the art

Every artwork gets unique parameters and a unique algorithm; the fixed parts supply
consistent UX while everything else expresses the vision.

### Required features

**1. Parameter controls** — sliders for numeric parameters (particle count, noise scale,
speed…), colour pickers for palette colours, real-time updates, Reset restoring defaults.

**2. Seed navigation** — current seed displayed; Previous/Next cycling; Random; jump to a
specific seed; 100 variations (seeds 1–100) when requested.

**3. Single-artifact structure:**

```html
<!DOCTYPE html>
<html>
<head>
  <!-- p5.js from CDN -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/p5.js/1.7.0/p5.min.js"></script>
  <style>
    /* all styling inline; canvas on top, controls below */
  </style>
</head>
<body>
  <div id="canvas-container"></div>
  <div id="controls">
    <!-- parameter controls -->
  </div>
  <script>
    // all p5.js code inline: parameters, classes, setup(), draw(), UI handlers
  </script>
</body>
</html>
```

One artifact: no external files, no imports beyond the p5.js CDN, everything inline.

**4. Building the sidebar:**

1. **Seed (fixed)** — display plus Prev/Next/Random/Jump, exactly as shown
2. **Parameters (variable)** — one control-group per parameter:

```html
<div class="control-group">
    <label>Parameter Name</label>
    <input type="range" id="param" min="..." max="..." step="..." value="..." oninput="updateParam('param', this.value)">
    <span class="value-display" id="param-value">...</span>
</div>
```

3. **Colors (optional)** — pickers if the palette is user-controlled; skipped for fixed
   colours or monochrome
4. **Actions (fixed)** — Regenerate, Reset, Download PNG, exactly as shown

Seed controls must work (prev/next/random/jump/display); every parameter has a UI control;
Regenerate, Reset and Download must work; Anthropic branding stays (UI styling, not art colours).

### Using the artifact

It runs immediately: as an interactive artifact in claude.ai, as a saved file in any
browser with no server, or shared as a single self-contained HTML file.

---

## Variations and exploration

Seed navigation is built in, so variations need no extra files. To highlight specific ones:

- Seed presets ("Variation 1: Seed 42", "Variation 2: Seed 127"…)
- A "Gallery Mode" of thumbnails across seeds, side by side
- All inside the same artifact

Like prints from one plate: the algorithm is constant, each seed reveals different facets,
and exploring the seed space lets people find their own favourites.

---

## The creative process

**Request → philosophy → implementation**, each request unique:

1. Interpret the intent — what aesthetic is being sought?
2. Create the philosophy (4–6 paragraphs) describing the computational approach
3. Implement the algorithm expressing it
4. Design the parameters — what should be tunable?
5. Build matching UI controls

**Constants:** Anthropic branding (colours, fonts, layout), seed navigation, the
self-contained HTML artifact. **Variable:** the algorithm, parameters, UI controls, visual
outcome. Trust creativity; let the philosophy lead.

---

## Resources

- **templates/viewer.html** — required starting point for every HTML artifact. Keep layout,
  sidebar organisation, Anthropic colours/fonts, seed controls and action buttons
  unchanged; replace the algorithm, parameter definitions and Parameters-section controls.
  Its comments mark exactly what to keep versus replace.
- **templates/generator_template.js** — p5.js best practices and code structure: organising
  parameters, seeded randomness, structuring classes. Principles for building unique
  algorithms, not a pattern menu. Algorithms embed inline in the HTML; no separate .js files.

Remember: the template is the starting point, not inspiration; the algorithm is where
uniqueness happens; don't copy the flow-field example — build what the philosophy demands;
keep the template's exact UI structure and Anthropic branding.
