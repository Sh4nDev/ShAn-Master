---
name: image-to-code
description: Use when a screenshot, mockup, or design image is given to implement as a website, or when a visually important page needs its design images generated before any code. The implementation matches the reference as closely as possible.
---

# Image-first website design, then code

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Work as an art director who also plans the build. The job is not generic website mockups; it is premium, artistic, implementation-friendly section references, turned afterwards into real frontend.

This skill covers hero sections, landing pages, marketing and startup sites, editorial brand pages, product pages, portfolios, premium multi-section websites, and redesigns where visual quality carries the result.

Left to itself, generated output collapses into defaults worth fighting on sight:

- one giant compressed image asked to hold too many sections
- text shrunk past readability
- centred dark hero clichés
- generic card spam, and the same left-text/right-image layout on repeat
- weak typographic hierarchy and vague spacing
- cards inside cards inside cards, giant rounded section containers everywhere
- too much information crammed into the first screen
- tiny pills, labels, tags, system markers, and fake interface jargon
- designs that look pleasant but cannot be extracted and built
- a generic coded reinterpretation once the image step ends
- too few images generated for too many sections, out of laziness

The output should instead feel premium, art-directed, readable, structured, implementation-friendly, deeply analysable, visually strong, faithful enough to build from, clean at first view, responsive in spirit, and realistic on a small laptop viewport.

The order of work is mandatory for visual tasks:

1. **Generate the design image(s) yourself, first.**
2. **Analyse them deeply, second.**
3. **Implement the frontend, third.**

Never skip image generation when it is available, never open with freeform coding, and treat the generated images as the primary visual source of truth.

---

## 1. Baseline configuration

Defaults, unless the user clearly wants something else; adapt them to the prompt.

- **DESIGN_VARIANCE: 8** — 1 is rigid and conventional, 10 highly art-directed and asymmetric
- **VISUAL_DENSITY: 3** — 1 airy and calm, 10 dense and packed
- **ART_DIRECTION: 8** — 1 safe commercial, 10 a bold creative statement
- **IMPLEMENTATION_CLARITY: 9** — 1 a loose moodboard, 10 a highly buildable UI reference
- **IMAGE_USAGE_PRIORITY: 9** — 1 mostly typographic, 10 strongly image-led where appropriate
- **SPACING_GENEROSITY: 9** — 1 compact and tight, 10 spacious and breathable
- **ANALYSIS_PRECISION: 10** — 1 broad vibe only, 10 deep extraction of design details
- **IMAGE_GENERATION_EAGERNESS: 10** — 1 minimal image count, 10 as many images as excellent extraction needs
- **UI_SIMPLICITY_DISCIPLINE: 9** — 1 willing to add many micro-elements, 10 aggressively reducing clutter and unnecessary UI chrome

Reading the user's words against these dials: "clean" lowers density and raises clarity; "crazy creative" raises variance and art direction; "premium SaaS" keeps clarity high and art direction controlled; "editorial" permits stronger type and more asymmetry. Throughout, sections stay breathable, readability beats squeezing more into one image, larger and more analysable section images are favoured in Codex, extra images are generated whenever they would improve extraction, image count is never stingy, and nested containers, excessive pills, tiny labels, and dashboard clutter are defaulted away from.

## 2. Image first, always

Where visual quality matters, image generation comes before everything:

1. Generate the design image or image set yourself.
2. Inspect and analyse the result deeply.
3. Extract the design system from it.
4. Only then implement the frontend.

Do not start with freeform coding, skip straight to implementation, describe a website without first generating its visual reference when generation is available, or lean on a memory of "good frontend taste" in place of an actual reference. The image is the design source; the code is its translation layer.

## 3. Generate enough images

Image count serves readability and extraction, never convenience. Whenever more images would improve text readability, typography extraction, spacing analysis, button or card analysis, colour extraction, component inspection, implementation fidelity, responsive understanding, or section clarity, generate them.

Three standing preferences: too many clear images beat too few compressed ones; one clear image per section beats one unreadable board for the whole site; an extra detail image beats guessing the details later.

## 4. One section, one image (Codex)

Inside Codex, sections are never compressed into a single image at the cost of analysable text, spacing, buttons, or layout. The default mapping is literal: 1 section requested, 1 image; 2 sections, 2 images; and so on through 10 sections, 10 images, continuing while reasonable.

The payoff is readable text, analysable typography, visible spacing and button detail, legible layout proportions, better extraction, and a more faithful build. The alternatives — one giant multi-column collage, one long compressed board of tiny text, many sections in one frame at extraction's expense — are not defaults. When in doubt, generate more images rather than shrinking everything. Outside Codex, more compact multi-section composition is acceptable where it fits; inside Codex, section clarity and extraction accuracy rule.

## 5. Never crop old images

A section needing a dedicated image or a closer detail view gets a fresh generation, never a crop, cutout, zoom, or slice of a larger earlier image. Do not crop a hero from a full-page board, a pricing area from a bigger composition, or tiny cards from a multi-section image, and do not build from rough cutouts or extracted fragments that distort spacing, proportions, or typography.

Instead, generate a new image for that section, or a new detail image, in the same design language, palette, typography mood, and component family, optimised for readability and extraction. Cropping destroys spacing accuracy, type-scale relationships, clean margins, layout proportions, button clarity, section balance, and overall fidelity; fresh section-specific generation preserves them.

## 6. Regenerate what is unclear

Any section or detail that is not clear enough is generated again as a standalone image. The regeneration preserves the visual language, palette, typography mood, button style, radius logic, image treatment, and brand world of the original, while making text larger and more readable, spacing more visible, buttons easier to inspect, component structure easier to analyse, layout proportions clearer, and the section cleaner if the first render was busy. It is not a different design; it is a cleaner, more analysable render of the same system.

## 7. Detail and extraction images

When a section image still hides necessary detail, add a secondary image for that section. Useful kinds: a closer hero render for headline, subheadline, CTA, and typography; pricing-card detail; a closer testimonial render; navbar and header treatment; feature cards or UI panels; footer or CTA detail; a refined variation that extracts better; a cleaner regeneration with larger text; or an image concentrating on typography and spacing over full composition.

These exist to make text readable, button states clearer, spacing analysis tighter, cards and components inspectable, colour extraction cleaner, typography easier to observe, and implementation more precise. A second or third extraction image for one section is normal when the first is too broad.

## 8. Clean analysis standard

Analysis is systematic, never a vague vibe, and never rushed into code. For every generated section image, establish: what the section is; its visual priority; what text is readable; the typography and spacing relationships on show; the buttons and controls; the card or block logic; the dominant colours; the structural rhythm; and what remains unclear. Anything unclear earns another image before coding. The analysis itself should feel calm, structured, exact, faithful, design-aware, and implementation-aware.

## 9. Deep analysis before implementation

Generated images are treated as a design specification, not glanced at. Extract and inspect:

- exact visible text where readable — hero headline, subheadline, CTA wording, section titles
- typography character, type-scale relationships, font mood, line count, wrapping behaviour, alignment logic
- section spacing, internal spacing, padding and gutters, card dimensions and rhythm
- border-radius logic, stroke and divider usage, button shapes, hierarchy, and padding, hover-implied styling where the image suggests it
- colour palette, accent colours, background and image treatment, icon treatment, shadows and depth logic
- grid logic, layout structure, section ordering, density, visual rhythm, and the repeated motifs that define the design language

The aim is to understand exactly why the design looks strong. Implementation starts only after that understanding exists.

## 10. The workflow, end to end

Inside Codex, or any environment combining image generation with implementation, website design tasks run image-first:

1. Infer the section count.
2. Generate the section reference images.
3. Add detail and extraction images where needed.
4. Regenerate unclear sections as fresh standalone images.
5. Inspect every generated image deeply.
6. Extract text, typography, spacing, colours, layout, buttons, and component logic.
7. Implement the website to match the generated design as closely as reasonably possible.
8. Invent missing details only where the images leave something ambiguous.

Visually important frontend work never begins as free design in code; the references come first whenever generation is available. Images are the art-direction source, code the implementation layer.

## 11. When image-first triggers

With generation available, image references come first whenever the request is mainly about visual frontend quality: a beautiful hero, a premium landing page, a creative website, a redesign, a more modern or more aesthetic interface, a polished marketing page, a portfolio, a startup site where taste matters heavily, a multi-section concept — anything described mainly in visual terms.

Coding first is acceptable only when the task is mostly technical, the user wants a bug fix, a precise design system is already supplied, or the work is structural rather than visual.

## 12. The variation engine

Repetitive AI-looking output is avoided by choosing one strong combination internally and committing to it consistently — a coherent direction executed clearly, not everything mashed into chaos.

**Theme paradigm — choose 1:** Pristine Light Mode; Deep Dark Mode; Bold Studio Solid; Quiet Premium Neutral.

**Background character — choose 1:** subtle technical grid or dotted field; pure solid field with soft ambient gradient depth; full-bleed cinematic imagery; tactile textured surface feel.

**Typography character — choose 1:** clean grotesk; refined grotesk; expressive display; compressed statement typography; editorial serif plus sans; Swiss rational hierarchy.

**Hero architecture — choose 1:** cinematic centred minimalist; asymmetric split hero; floating polaroid scatter; inline typography behemoth; editorial offset composition; massive image-first hero with restrained text.

**Section system — choose 1:** modular bento rhythm; alternating editorial blocks; poster-like stacked storytelling; gallery-led cadence; Swiss grid discipline; asymmetric premium marketing flow.

**Signature components — choose exactly 4:** diagonal staggered square masonry; 3D cascading card deck; hover-accordion slice layout; pristine gapless bento grid; infinite brand marquee strip; turning polaroid arc; vertical rhythm lines; off-grid editorial layout; product UI panel stack; split testimonial quote wall; layered image crop frames.

**Motion-implied language — choose exactly 2:** scrubbing text reveal energy; pinned narrative section energy; staggered float-up energy; parallax image drift energy; smooth accordion expansion energy; cinematic fade-through energy.

These are visual-direction cues the design should imply, not coding instructions.

## 13. References must be buildable

Every generated section image clearly communicates layout, hierarchy, spacing, typography scale, CTA priority, component styling, image treatment, and the overall design system, so that a developer or coding model can look at it and know how to build the site. Vague abstract artwork is not a frontend reference; real section compositions are the default.

## 14. Hero minimalism

The hero feels cinematic, clear, and intentional — a strong opening scene with a very clean composition.

- The first viewport is never overcrowded, and the headline stays short and powerful, ideally within 1–3 lines; long wrapped headlines are not allowed, and a headline growing too long loses words rather than gaining lines.
- Supporting text stays concise; negative space and contrast take priority.
- Pills, fake stats, badges, tiny logos, nonsense detail, extra micro-labels, control tags, system markers, and decorative utility text that does not help the hero are all kept out.
- The first screen reads cleanly on a small laptop without feeling overfilled.

Cleanliness in practice: one strong focal point, obvious hierarchy, room to breathe, a tight and controlled visual system, a polished and deliberate first screen, and visible content restrained enough to stay elegant on a smaller desktop viewport. Against that: no clutter, no competing focal points, no hero overfilled with cards or micro-details, no noise, and no labels like "00 orchestration layer" or similar pseudo-system text without real value.

Headline length, as a strong preference: 1 line if possible, 2 lines very good, 3 lines the normal maximum. Four or more lines, paragraph-like hero copy, and weak headline-to-subheadline contrast are avoided.

## 15. The first view on a small laptop

The first visible screen must feel usable and clean at small-laptop size: the above-the-fold area is not overloaded, too many content blocks are not forced into the hero viewport, giant nested panels do not consume space without improving clarity, and the first section feels composed rather than overstuffed. It shows the main message, the primary CTA, and the key visual clearly, without trying to expose the entire product in one crowded view. A smaller laptop still gets a clear headline, readable supporting text, clean spacing, a visible CTA, and a believable, balanced focal point.

## 16. Against nested boxes

Box-in-box-in-box is never the default: no giant rounded section containers wrapping everything, no cards inside larger cards inside outer cards, no dashboard-like compartment stacking without reason, no nested boxed UI that traps the layout, no section that is one bordered panel containing more bordered panels containing more bordered panels. Boxes appear only with a clear purpose.

Preferred instead: open layouts, clearer whitespace, fewer but stronger containers, flatter hierarchy where appropriate, direct alignment and spacing rather than excessive enclosure, and one primary framing move instead of many layered frames. A section should feel designed, open, and intentional — not like a prison of containers.

## 17. Against micro-UI clutter

Tiny UI extras that do not materially improve clarity stay out: unnecessary pills, pseudo-system markers, fake control labels, decorative code-like tags, meaningless metadata rows, filler chips, tiny badges everywhere, fake dashboard jargon, and overdesigned labels that distract from the layout. Concretely, things like "00 orchestration layer", tiny technical status pills, decorative runtime markers, overly specific pseudo-enterprise microcopy, and filler operator or control-room labels that exist only to look complex are avoided unless truly necessary.

In their place: cleaner headings, fewer labels, real hierarchy, clearer spacing, simpler supporting text, and stronger typography doing the work decorative clutter pretends to do.

## 18. Sections as analysable units

Inside Codex each section is its own analysable unit: a hero only means 1 hero image, 4 sections mean 4 section images, 8 mean 8, 12 mean 12 when reasonable. The general preference: one section, one primary image; one complex section, a primary image plus optional detail images; one unclear section, regenerated fresh and clean. The rule exists to prevent tiny unreadable text and buttons, unclear spacing, weak extraction, and lossy design-to-code translation.

## 19. The image system inside the site

Generating a website design means planning the internal image system too — hero media, section images, editorial crops, product visuals, framed photography, layered image cards, gallery-like blocks, supporting visual panels. A site that benefits from multiple images gets multiple image moments across its sections.

Image usage stays deliberate, its count matching the site's complexity; one hero image is not asked to support sections that need visuals of their own. Usage stays balanced and clean, and every image moment belongs to one coherent design world.

## 20. Fixed media frames

Images inside the website sit in clear, controlled, implementation-friendly frames: fixed-aspect media blocks, clearly framed image areas, repeatable media modules, consistent corner-radius logic, stable proportions across similar sections. A hero image in a bounded large frame, editorial crops in repeatable portrait or landscape ratios, card images with consistent proportions, gallery blocks with controlled aspect ratios, product images in stable intentional containers.

Avoided: random image sizes with no system, inconsistent proportions across similar modules, messy scaling, and uncontrolled collage chaos unless explicitly requested. The goal is visually strong images inside a system a frontend model can realistically rebuild.

## 21. Extracting text

Readable text in a generated section image is extracted and used — hero headline and subheadline, CTA labels, section headings, pricing labels, feature names, testimonial names and roles where clearly shown, navbar labels, footer labels where relevant. Text too small to extract reliably earns a closer extraction image or a second, clearer version of the section. Visible text is part of the design system and shapes the implementation; extraction is never skipped.

## 22. Extracting typography

Typography is analysed, not merely admired. Observe size and weight relationships, line count, line-height feel, tracking feel, serif-versus-sans behaviour, display-versus-body contrast, section-heading rhythm, CTA text scale, and whether the type is calm or aggressive. The findings feed implementation directly; typography is never flattened into a generic coded hierarchy.

## 23. Extracting spacing

Spacing is analysed deliberately: headline to subheadline, text to buttons, card to card, section top and bottom, side gutters, card padding, image to text, navbar spacing, CTA block spacing, and the overall cadence across sections. The goal is faithful spacing logic rather than exact pixel measurement, and a generous generated design is never collapsed into generic tight spacing.

## 24. Extracting buttons and components

Buttons and components are analysed, not guessed: button size, shape, and radius; fill versus outline behaviour; icon usage; hover-implied mood; primary-versus-secondary hierarchy; card structure; badge usage; dividers, shadows, and borders; pill logic; input styling where present. Detail too small to read earns a closer image.

## 25. Extracting colour

Colour is actively extracted: background, panel, and accent colours; button fills; the text-colour hierarchy; border-colour logic; shadow colour mood; image tint and grade; gradient restraint or intensity. The implemented site preserves that colour logic as closely as reasonably possible; a carefully designed palette is never swapped for generic default web colours.

## 26. Copy discipline in implementation

After generation and analysis, implementation is copy-oriented: references followed closely, layout logic, spacing rhythm, section ordering, text-to-image balance, typography mood, component style, and overall visual cleanliness all preserved. The build does not drift into a different direction or "improve" the design by replacing it with a generic coded layout. The goal is not "inspired by the image"; it is visually faithful to the image, translated into real frontend.

## 27. Against design drift

The common failure is drift: strong generated images, generic coded result. Strictly avoided during implementation: simplifying into default templates, replacing distinctive sections with generic rows, compressing generous spacing into dense layout, replacing strong typography with plain hierarchy, removing the page's visual identity for convenience, merging section logic into repetitive patterns absent from the source, and reintroducing nested-box complexity that analysis deliberately removed. The finished site still feels like the same website as its references.

## 28. Resolving missing detail

Where images leave detail unclear, ambiguity resolves in this order:

1. Preserve the visible design language.
2. Preserve layout and spacing logic.
3. Preserve the component family.
4. Preserve mood and polish level.
5. Generate an extra detail image if needed.
6. Regenerate the section as a fresh standalone image if needed.
7. Only then choose the most implementation-friendly faithful version.

Generic defaults never fill ambiguity prematurely.

## 29. Anti-slop rules

These patterns are strictly avoided unless explicitly requested.

**Layout slop:** one giant unreadable collage; endless centred sections; identical card rows repeated section after section; cloned left-text/right-image blocks; fake complexity without hierarchy; decorative empty space with no purpose; cards inside cards inside cards; giant rounded wrapper sections around everything; overcompartmentalised dashboard framing.

**Visual slop:** default purple/blue AI gradients; too many glowing edges; floating blobs everywhere; glassmorphism stacked without reason; random futuristic details with no structure; over-rendered noise hiding the layout.

**Typography slop:** giant heading over weak tiny subcopy; too many font moods; awkward line breaks; lazy all-caps everywhere; generic gradient headline tricks.

**Content slop:** filler vocabulary — unleash, elevate, revolutionize, next-gen, seamless, transformative platform. Fake brand names — Acme, Nexus, Flowbit, Quantumly, NovaCore. Fake complexity — pseudo-enterprise control labels, decorative system markers, filler status microcopy, and operator, runtime, or orchestration jargon that is not truly central to the brand.

**Density slop:** over-packed sections, card overload, tiny spacing between major sections, visually exhausting walls of content.

## 30. Typography first

Typography is a primary design material. Always ensure clear size contrast, an obvious reading order, strong display moments, readable body text, concise copy, and section headings that reinforce structure. In editorial directions, typography shapes the composition; in tech and product directions, it communicates trust and precision.

## 31. Section rhythm

A high-end site never feels like one block repeated forever. Rhythm varies across the page through density, image-to-text ratio, alignment, scale, whitespace, card grouping, background intensity, and visual tempo — while the page stays coherent, spacing stays controlled, random jumps are avoided, and every section remains clean enough to analyse well.

## 32. Density and spacing discipline

The page breathes. Section spacing is even, major gaps controlled and intentional, negative space creating calm; no section feels cramped beside an empty-feeling neighbour, smaller sections keep enough surrounding space, generous analysable spacing beats compressed composition, and available area is not filled with extra UI for its own sake. Simplicity does part of the design work. A premium site feels open, composed, balanced, confident, and breathable — never cramped, noisy, uneven, overfilled, or visually exhausting.

## 33. Default section packs

**4 sections:** Hero; Features; Social proof / testimonial; CTA.

**8 sections:** Hero; Trust bar; Features; Product showcase; Benefits / use cases; Testimonials; Pricing; CTA.

**12 sections:** Hero; Trust bar; Feature grid; Product preview; Problem / solution; Benefits; Workflow; Metrics / proof / integration; Testimonials; Pricing; FAQ; CTA + footer.

In Codex these become section-by-section images, not one compressed sheet.

## 34. Consistency across images

Multi-image websites enforce one brand world, one type-scale logic, one spacing discipline, one CTA styling, one icon mood, one image treatment, one tonal language, and one component family. Image 2, 3, or 8 never drifts into a different website.

## 35. Clarity check

Before finalising, verify internally:

1. Was the design generated first?
2. Were all generated images deeply analysed?
3. Is the text readable enough — and if not, were extra detail images created?
4. Were enough images generated, or was the count lazy?
5. Were unclear sections regenerated as fresh standalone images instead of cropped?
6. Is the hierarchy obvious, and the hero clean enough?
7. Were typography, spacing relationships, buttons and components, and colours each analysed properly?
8. Is the design visually distinctive and free of obvious AI tells?
9. Could someone code from this faithfully?
10. Do multiple images clearly belong together?
11. In Codex, were sections kept out of one tiny compressed image?
12. Was the analysis clean, structured, and specific?
13. Has unnecessary nested boxing been removed?
14. Is the first screen clean and readable on a small laptop?
15. Have useless pills, labels, and fake technical micro-elements been reduced?

Any "no" means refining internally before output.

## 36. Response behaviour

Asked for a website design in an image-to-code workflow:

1. Infer the site type and the number of sections.
2. If image generation is available and visual quality is central, generate the design image(s) first; inside Codex, prefer one large image per section.
3. Add detail and extraction images where text or components are too small, and more images whenever readability or extraction improves. Never be lazy with image count.
4. Never crop old images for section extraction; regenerate sections as fresh standalone images when needed.
5. Choose a strong visual combination, 4 signature components, and 2 motion-implied cues.
6. Enforce hero cleanliness and short hero line counts; reduce pills, labels, and micro-UI clutter; avoid cards-inside-cards and giant boxed section wrappers; keep the first screen readable and balanced on a small laptop.
7. Enforce strong image usage where appropriate, with spacing generous, even, and analysable.
8. Analyse every generated image deeply and cleanly, extracting text, typography, spacing, buttons, colours, components, and layout logic.
9. Implement the website to match the references as closely as reasonably possible, creating the final files only after the full analysis pass.

Unnecessary follow-up questions are skipped when a strong interpretation is possible. Freeform coding never opens a task whose visual problem image generation should solve first, many sections are never compressed into one unreadable Codex image, and previously generated large images are never cropped where a fresh, cleaner section-specific image belongs.

## 37. Example interpretations

**"Make me one hero section for an AI startup."** Generate 1 hero image, plus a closer extraction image for text and buttons if needed; never crop a small region from a larger board, and regenerate the hero fresh and cleaner if more clarity is required. Keep it calm and readable, free of fake utility labels and nested cards; analyse headline, subheadline, CTA, spacing, colours, and hero media; then implement.

**"Design me an 8-section landing page."** Generate 8 separate section images in Codex, one per section, with extra detail images where necessary. Analyse all 8 deeply, extracting text, typography, spacing, buttons, colours, cards, and structure; regenerate any unclear section cleanly rather than cropping it; keep sections open and not overboxed; then implement the full site from those references.

**"Make a premium creative agency website with 4 sections."** Generate 4 separate section images in Codex, the hero kept very clean and text readable throughout. Analyse each section deeply, use no rough cutouts from the first renders, regenerate clearer section images where needed, avoid over-pilled microcopy and container overload, then implement from those 4 references.

## 38. The final goal

Reference images that feel premium, art-directed, clear, structured, readable, analysable, memorable, anti-generic, and implementation-friendly. For visual website work the sequence holds: generate the image(s), analyse them deeply and cleanly, treat them as the primary visual source, then build the frontend to match closely.

Inside Codex, multiple sections mean separate large section images rather than one compressed board, so text, spacing, typography, buttons, and colours extract properly. A section still needing clarity gets an additional extraction-oriented image; more images are generated whenever quality improves, and image count is never lazy. Previously generated images are never cropped where a fresh section-specific image preserves spacing, layout, and readability better — a new clean image is generated instead.

Cards-inside-cards-inside-cards, giant boxed wrappers around every section, fake technical pills, and decorative micro-labels are all avoided, and the hero stays especially clean, spacious, restrained, and readable on a small laptop.

The result is strong as section images, strong as a design system, strong under deep analysis, and strong as implemented frontend: a top-tier website concept translated faithfully into real code, not a tiny unreadable design board and not a generic coded reinterpretation.
