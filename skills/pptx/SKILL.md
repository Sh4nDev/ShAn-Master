---
name: pptx
description: "Use whenever a .pptx or .potx file is involved in any capacity, as input, output, or both: creating slide decks, pitch decks, or presentations; reading, parsing, or extracting text from any .pptx or .potx (even when the extracted content is headed elsewhere, such as an email or summary); editing or updating existing presentations; combining or splitting slide files; working with templates (.potx), layouts, speaker notes, or comments. Trigger on any mention of \"deck,\" \"slides,\" or \"presentation,\" or any .pptx/.potx filename, whatever the user plans to do with the content afterwards. If such a file needs opening, creating, or touching, this skill applies."
---

# Creating, Editing, and Analysing PPTX Files

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Underneath, a `.pptx` is a ZIP archive of XML files. Let the task choose the approach:

| Task | Approach |
|---|---|
| **Create** a new deck | Write a `pptxgenjs` script — mind the gotchas below |
| **Edit** an existing deck, or build from a template | unzip → edit `ppt/slides/slideN.xml` → zip |
| **Read** content | `markitdown deck.pptx` (one block per slide under `<!-- Slide number: N -->` markers); for a visual grid, `python scripts/thumbnail.py deck.pptx` |

## The bundled scripts

Paths are relative to this skill's directory; everything else is plain Python, `node`, or shell.

| Script | Purpose |
|---|---|
| `scripts/thumbnail.py deck.pptx [prefix]` | A labelled grid of every slide, for choosing template layouts. `.pptx` only. Always pass `prefix`: it defaults to `thumbnails`, which overwrites the grids of any other deck processed in the same directory |
| `scripts/add_slide.py unpacked/ slide2.xml [--after slideN.xml]` | Duplicates a slide (or a `slideLayoutN.xml`) with all package bookkeeping handled. Also accepts a `.pptx` directly, with `-o out.pptx` |
| `scripts/clean.py unpacked/` | Deletes slides, media, and rels that are no longer referenced. Run it **after** `<p:sldIdLst>` is final |
| `scripts/office/validate.py deck.pptx [--original src.pptx]` | Schema, relationship, content-type, chart, and slide checks, each failure naming its fix. Pass `--original` for any template-derived deck: it baselines the schema checks against the template, so the template's own XSD errors are not mistaken for yours |
| `scripts/office/soffice.py --headless --convert-to pdf deck.pptx` | A LibreOffice wrapper — bare `soffice` hangs in this sandbox |

## Creating with pptxgenjs — the footguns

`pptxgenjs` comes preinstalled. Do not run `npm install` first; write the script and `require('pptxgenjs')` directly, installing (`npm install pptxgenjs`) only if that require fails. The API itself is familiar territory; these are the traps:

- **Set `pres.layout` before adding slides.** The default canvas, `LAYOUT_16x9`, measures **10" × 5.625"** — not 13.3" wide. Coordinates beyond the edge are written as-is, never clamped; the shape simply is not on the slide. (`LAYOUT_WIDE` is 13.3" × 7.5".)
- **Hex colours: no `#`, never 8 digits.** Write `color: "FF0000"`. Both `"#FF0000"` and alpha baked into the hex (`"00000020"`) **corrupt the file**. For translucency use `transparency: 0-100` on fills and images and `opacity: 0.0-1.0` on shadows — each is silently ignored on the other.
- **Option objects are mutated in place** (values converted to EMU on first use). Never share one `shadow` or options object across two `add*` calls; construct a fresh object every time.
- **Shadow `offset` must be ≥ 0.** A negative offset corrupts the file. To cast a shadow upward, use `angle: 270` with a positive offset.
- **`letterSpacing` does nothing** — the real option is `charSpacing`.
- **Lists:** `bullet: true` on each item, never a literal `•`, which renders double bullets. Set `breakLine: true` on every array item except the last, and space bulleted paragraphs with `paraSpaceAfter`, not `lineSpacing` (which leaves huge gaps).
- **One `new pptxgen()` per output file.** Never reuse an instance.
- **`rectRadius` works only on `ROUNDED_RECTANGLE`**, not `RECTANGLE`.
- **Gradient fills are unsupported** — put a gradient image behind the content instead.
- **Text boxes carry internal padding.** Set `margin: 0` whenever text must align with a shape, line, or icon at the same x.
- **Speaker notes belong in `slide.addNotes("...")`** — plain text, once per slide — never in a text box sitting on the slide.
- **Keep charts native.** `addChart()` covers everything PowerPoint can chart; pass an array of `{type, data, options}` for combinations. Where PowerPoint has native features the library does not expose (trendlines, error bars), compute the extra series yourself or post-process the generated OOXML rather than falling back to a rendered image. Images are only for chart types with no native form — Sankey, network, chord.
- **Default charts render bare**: no title, no data labels, a dated palette. Set `showTitle` with `title`, `showValue: true` with `dataLabelPosition`, `chartColors: [...]` from your palette, and quieten the frame (`catAxisLabelColor`/`valAxisLabelColor`, `valGridLine: { color, size }`, `catGridLine: { style: "none" }`, `showLegend: false` for a single series).
- **On stacked bar or column charts, `dataLabelPosition` must be `ctr`, `inEnd`, or `inBase`.** `outEnd` **corrupts the file**.
- **A combo series using `secondaryValAxis`/`secondaryCatAxis` needs both `valAxes` and `catAxes` in the chart options, two entries each.** Without them, pptxgenjs writes axis *ids* it never declares; PowerPoint **discards that chart** and calls the file corrupt. Supplying only `valAxes` is not enough.
- **After `writeFile()`, run `python scripts/office/validate.py deck.pptx`.** It catches the two chart faults above plus the slide-XML defects PowerPoint refuses, naming the fix for each. Fix them in the generator, not by hand-editing packed XML.
- **Never reorder the children of `<p:presentation>`.** pptxgenjs writes `<p:notesMasterIdLst>` immediately after `<p:sldIdLst>` and points both masters at a single theme part. PowerPoint accepts that happily; move the element and the same deck becomes unopenable.
- **Icons:** render `react-icons` to SVG via `ReactDOMServer.renderToStaticMarkup`, rasterise with `sharp` at ≥256px, and insert with `addImage({ data: "image/png;base64," + buf.toString("base64") })`. The `image/png;base64,` prefix is required. (`react-icons`, `react`, `react-dom`, and `sharp` are preinstalled; `npm install react-icons react react-dom sharp` only if a require fails.)

## Editing existing decks and templates

Choose layouts first. `python scripts/thumbnail.py template.pptx template-thumbs` writes a labelled grid of every slide and prints the files it created — `template-thumbs.jpg`, splitting into `template-thumbs-N.jpg` beyond 12 slides. **Always pass that second argument, named after the deck.** The default, `thumbnails`, means two decks thumbnailed in one directory silently overwrite each other's grids and the first deck's are simply gone. (This is template analysis only; visual QA needs the full-resolution renders described under Converting to Images. The script accepts `.pptx` only, so copy a `.potx` to a `.pptx` name first.) Combine it with `markitdown` to map each content section onto a template slide, and vary the layouts — do not put every section on the same title-and-bullets slide.

```bash
python3 -c "import sys,zipfile; zipfile.ZipFile(sys.argv[1]).extractall('unpacked')" deck.pptx
python scripts/add_slide.py unpacked/ slide2.xml --after slide2.xml   # duplicate a slide (or slideLayoutN.xml); prints the new slide's path
# reorder / delete slides = edit <p:sldIdLst> in ppt/presentation.xml
python scripts/clean.py unpacked/                                     # after deletions: removes orphaned slides, media, rels
# edit slide content in ppt/slides/slideN.xml
(cd unpacked && rm -f ../out.pptx && zip -Xr ../out.pptx .)           # zip from INSIDE the dir; rm first or deleted parts survive
python scripts/office/validate.py out.pptx --original deck.pptx
```

- **Structural work first.** Add, delete, and reorder before editing any slide's content: `add_slide.py` copies a slide file verbatim, so duplicating after editing clones the edited content, and `clean.py` deletes any slide missing from `<p:sldIdLst>`, including one you just wrote.
- **Never copy a slide file by hand.** `add_slide.py` performs every registration a new slide needs and reports what it made (`Created ppt/slides/slide17.xml from slide2.xml`). It also works directly on a file — `add_slide.py deck.pptx slide2.xml -o out.pptx` — and there you must **pass `-o`, or it rewrites the input deck in place**. Note that a duplicated slide still *references* its source's chart, SmartArt, and embedded-object parts rather than cloning them, so editing one slide's chart changes the other's.
- **With `python-pptx`**, three things it will not do: duplicate a slide (its only entry point is `add_slide(layout)`); preserve formatting through `text_frame.text = "..."`, which collapses the paragraph to a single unstyled run — assign `run.text` instead; or read the SVG/EMF most template art uses, where `add_picture` raises `UnidentifiedImageError`.
- Legacy `.ppt` files must be converted first: `python scripts/office/soffice.py --headless --convert-to pptx file.ppt`. `.potx` templates unpack and pack identically; keep the `.potx` extension on the output.
- To reuse a template icon or image, duplicate a slide or layout that already contains it.

When filling a template in:

- Scripting an XML transform means parsing with `defusedxml.minidom`. Round-tripping OOXML through `xml.etree.ElementTree` rewrites namespace prefixes and corrupts the deck.
- **Template slots are not source items.** If the template shows 4 team members and you have 3, delete the fourth member's entire group — image and text boxes — not just its text, then check QA for orphaned visuals.
- One `<a:p>` per list item; never concatenate items into a single paragraph. Copy the sibling `<a:pPr>` to preserve spacing, and put `b="1"` on the `<a:rPr>` of titles, section headers, and inline labels such as `Status:` and `Owner:`.
- Let bullets inherit from the layout. Add `<a:buChar>`, `<a:buAutoNum>` (numbered), or `<a:buNone>` only to override — never a literal `•` in the text.
- Text with leading or trailing spaces needs `xml:space="preserve"` on its `<a:t>`.

## Designing slides that are not boring

Plain bullets on white impress nobody. Weigh these ideas for every slide.

### Before starting

- **Choose a bold palette informed by the content.** It should feel designed for *this* topic. If the colours would still "work" transplanted into a completely different presentation, the choices are not specific enough.
- **Dominance over equality.** One colour carries 60–70% of the visual weight, supported by one or two tones and a single sharp accent. Never weight all colours equally.
- **Dark/light contrast.** Dark backgrounds for title and conclusion slides, light for content — a "sandwich" structure — or commit to dark throughout for a premium feel.
- **One visual motif, repeated.** Pick a single distinctive element — rounded image frames, icons in coloured circles — and carry it across every slide. **A colour bar or accent stripe is not a motif** (see the Avoid list).

### Palettes to start from

Match colours to the topic rather than defaulting to generic blue:

| Theme | Primary | Secondary | Accent |
|-------|---------|-----------|--------|
| **Midnight Executive** | `1E2761` (navy) | `CADCFC` (ice blue) | `FFFFFF` (white) |
| **Forest & Moss** | `2C5F2D` (forest) | `97BC62` (moss) | `F5F5F5` (cream) |
| **Coral Energy** | `F96167` (coral) | `F9E795` (gold) | `2F3C7E` (navy) |
| **Warm Terracotta** | `B85042` (terracotta) | `E7E8D1` (sand) | `A7BEAE` (sage) |
| **Ocean Gradient** | `065A82` (deep blue) | `1C7293` (teal) | `21295C` (midnight) |
| **Charcoal Minimal** | `36454F` (charcoal) | `F2F2F2` (off-white) | `212121` (black) |
| **Teal Trust** | `028090` (teal) | `00A896` (seafoam) | `02C39A` (mint) |
| **Berry & Cream** | `6D2E46` (berry) | `A26769` (dusty rose) | `ECE2D0` (cream) |
| **Sage Calm** | `84B59F` (sage) | `69A297` (eucalyptus) | `50808E` (slate) |
| **Cherry Bold** | `990011` (cherry) | `FCF6F5` (off-white) | `2F3C7E` (navy) |

### On each slide

**Every slide needs a visual element** — an image, chart, icon, or shape. Text-only slides are forgettable.

Layouts worth rotating:

- Two columns: text on the left, illustration on the right
- Icon-and-text rows: icon in a coloured circle, bold header, description beneath
- A 2x2 or 2x3 grid, or an image on one side with a grid of content blocks on the other
- A half-bleed image filling the left or right side, content overlaid

Presenting data:

- Large stat callouts — big numbers at 60–72pt with small labels beneath
- Comparison columns: before/after, pros/cons, side-by-side options
- Timelines and process flows: numbered steps, arrows

Finishing touches:

- Icons in small coloured circles beside section headers
- Italic accent text for key stats or taglines

### Typography, and why QA can mislead

**Font names written into the .pptx are rendered by the user's PowerPoint, not by this environment.** Visual QA renders through LibreOffice, which substitutes fonts it does not have — and some substitutes have different widths, so a QA preview can show overflow, or a comfortable fit, that the real deck will not have. Keeping QA trustworthy means:

- **Safe fonts** render true-to-width in QA *and* ship with Office: **Arial, Calibri, Cambria, Times New Roman, Courier New, Bookman Old Style, Century Schoolbook**. Use them for body text and anywhere fit matters.
- **Headers with personality at zero QA risk:** pair a safe-list serif header (Cambria, Bookman Old Style, Century Schoolbook) with a safe-list sans body (Calibri or Arial) for visual contrast without sacrificing reliable overflow checks.
- **A user-requested font outside the safe list** (Georgia, Trebuchet MS) should be used where asked — but size those containers with roughly 10% extra slack and distrust QA text-fit on those elements, since the preview is approximate. With no user preference, default body text to the safe list.
- **QA-unreliable fonts** — Georgia, Trebuchet MS, Impact, Arial Black, Garamond, Consolas, Palatino Linotype — have substitutes of different widths, so overflow checks on them can be wrong. Calibri Light substitution varies by environment; treat it as QA-unreliable too. All are fine for titles and accents with slack; never trust QA fit on them.
- **Never default to Aptos.** Office's post-2023 default has no metric-compatible substitute here *and* is missing from older Office installs, making it unreliable at both ends.

| Element | Size |
|---------|------|
| Slide title | 36-44pt bold |
| Section header | 20-24pt bold |
| Body text | 14-16pt |
| Captions | 10-12pt muted |

### Spacing

- Margins of 0.5" at minimum
- 0.3–0.5" between content blocks
- Breathing room throughout — do not fill every inch

### Mistakes to avoid

- **Repeating one layout** — vary columns, cards, and callouts across slides.
- **Centring body text** — left-align paragraphs and lists; centre titles only.
- **Skimping on size contrast** — titles need 36pt or more to stand clear of 14–16pt body text.
- **Defaulting to blue** — colours should reflect the specific topic.
- **Mixing spacing randomly** — settle on 0.3" or 0.5" gaps and apply them consistently.
- **Styling one slide and leaving the rest plain** — commit fully, or keep it simple throughout.
- **Text-only slides** — add images, icons, charts, or other visual elements; avoid plain title-plus-bullets.
- **Forgetting text-box padding** — aligning lines or shapes with text edges means `margin: 0` on the text box, or offsetting the shape to compensate.
- **Low-contrast elements** — icons *and* text need strong contrast against the background; no light text on light backgrounds, no dark on dark.
- **Accent lines under titles — never.** They are a hallmark of AI-generated slides; whitespace or background colour does the job instead.
- **Decorative colour bars or accent stripes — never.** That covers header/footer bars spanning the slide width, vertical sidebar stripes down one edge, thin accent stripes along a card's edge, and "single-side borders" on rectangles. All read as AI-generated filler. To set a card apart, use a subtle background tint, a drop shadow, or an icon.
- **Cream or beige backgrounds by default** — with no background specified, use white (`FFFFFF`) or the user's brand palette, avoiding warm-neutral defaults such as `F5F5DC`, `FAF0E6`, `FAEBD7`, and `FFF8E1`.
- **Shipping overflowing text** — if text does not fit, shrink the font, split across slides, or enlarge the container. Content is never left cut off or spilling past its bounds.

## QA — required, not optional

A first render usually contains a few real problems: overlaps, overflow, misalignment. Find them, fix them, re-render only the slides that changed, and stop.

### Content QA

```bash
markitdown output.pptx
```

Look for missing content, typos, and wrong ordering.

With templates, hunt leftover placeholder text:

```bash
markitdown output.pptx | grep -iE "\bx{3,}\b|lorem|ipsum|\bTODO|\[insert|this.*(page|slide).*layout"
```

Anything grep returns gets fixed before success is declared.

### File QA — also required

```bash
python scripts/office/validate.py output.pptx                      # built from scratch
python scripts/office/validate.py output.pptx --original src.pptx  # built from a template
```

**A template-derived deck always gets `--original`.** The template itself may contain parts the XSD rejects, so a bare run can report failures you never caused — with a genuine regression hiding among them. `--original` baselines the schema and slide checks against the template, suppressing errors it already had. The structural checks — relationships, content types, charts — ignore `--original` and report template-inherited problems either way, so judge those on their own merits.

pptxgenjs emits chart XML that PowerPoint refuses to open while every other tool accepts it: python-pptx opens those decks, LibreOffice renders them, the XSD passes them. Every validator failure names its fix. Apply it in the generator and rebuild.

### Visual QA

Convert the slides to images (see Converting to Images below) and inspect every one. After staring at the generating code you see what you expect rather than what rendered, so approach the images fresh — a subagent serves well here if one is available. User-visible defects to hunt:

- **Text overflow, or text cut off at a box or slide boundary — check this first.** It is the most common defect and always user-visible. (For a font the previewer renders unreliably, per Typography, the preview is approximate: trust the ~10% slack you left, not its apparent fit.)
- Overlapping elements — text through shapes, lines through words, stacked elements
- Source citations or footers colliding with the content above them
- Elements too close together (gaps under 0.3"), or cards and sections nearly touching
- Uneven gaps: a large empty area in one place, cramped in another
- Insufficient margin from the slide edges (under 0.5")
- Columns or similar elements aligned inconsistently
- Low-contrast text, such as light grey on a cream background
- Template decoration mispositioned after text replacement — a title underline placed for one line when the new title wraps to two, for instance
- Low-contrast icons, such as dark icons on dark backgrounds with no contrasting circle
- Text boxes too narrow, forcing excessive wrapping
- Leftover placeholder content

## Converting slides to images

```bash
python scripts/office/soffice.py --headless --convert-to pdf output.pptx
rm -f slide-*.jpg
pdftoppm -jpeg -r 150 output.pdf slide
ls -1 "$PWD"/slide-*.jpg
```

**Pass the absolute paths printed above directly to the view tool.** The `rm` clears stale images from earlier runs. `pdftoppm` zero-pads according to page count: `slide-1.jpg` under 10 pages, `slide-01.jpg` for 10–99, `slide-001.jpg` for 100 and beyond.

**After fixes, rerun all four commands.** The PDF must be regenerated from the edited `.pptx` before `pdftoppm` can reflect the changes.

## Dependencies

`pptxgenjs` (npm, preinstalled — install only if `require('pptxgenjs')` fails) · `markitdown[pptx]`, `Pillow`, `defusedxml`, `lxml` (pip — text dump, thumbnail, clean, validate) · LibreOffice (`soffice`, auto-configured for sandboxed environments through `scripts/office/soffice.py`) · `pdftoppm` (Poppler)
