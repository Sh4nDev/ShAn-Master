---
name: docx
description: "Use whenever the user wants to create, read, edit, or manipulate Word documents (.docx) or Word templates (.dotx): any mention of 'Word doc', 'word document', '.docx', or '.dotx', or requests for professional documents with tables of contents, headings, page numbers, or letterheads. Also for extracting or reorganizing content from .docx/.dotx files, inserting or replacing images, find-and-replace in Word files, tracked changes or comments, and converting content into a polished Word document. A 'report', 'memo', 'letter', or 'template' requested as a Word/.docx deliverable belongs here. Do NOT use for PDFs, spreadsheets, Google Docs, or general coding unrelated to document generation."
license: Proprietary. LICENSE.txt has complete terms
---

# Working with DOCX Files

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

Under the hood, a `.docx` is just a ZIP archive of XML files. Pick the approach by task:

| Task | Approach |
|---|---|
| **Create** a new document | Write a `docx` (npm) script — gotchas below |
| **Edit** an existing document | `unzip` → edit `word/document.xml` → `zip` (docx-js cannot open existing files) |
| **Read** content | `pandoc -t markdown file.docx` |

Script paths below are relative to this skill's directory.

## Creating with docx-js: the footguns

`docx` comes preinstalled, so don't run `npm install` first — write the script and `require('docx')` directly. Only if that require fails: `npm install docx`. The API itself is well known; these are the traps:

- **Page size defaults to A4.** US Letter needs `page: { size: { width: 12240, height: 15840 } }` (DXA units; 1440 = 1″).
- **Landscape:** pass portrait dimensions plus `orientation: PageOrientation.LANDSCAPE`; docx-js swaps width/height internally.
- **Tables need widths in two places:** `columnWidths` on the table *and* `width` on every cell, both `WidthType.DXA` — PERCENTAGE breaks in Google Docs. Column widths must sum to the table width.
- **Table shading:** `ShadingType.CLEAR`, never `SOLID` (which renders black).
- **Lists:** never type `•` literally; configure `numbering` with `LevelFormat.BULLET`.
- **`ImageRun` requires `type:`** (`"png"`, `"jpg"`, …).
- **`PageBreak` must sit inside a `Paragraph`.**
- **Never use `\n`** — separate `Paragraph` elements instead.
- **Table of contents:** headings must use built-in `HeadingLevel.*`; custom heading styles need `outlineLevel` set or they won't appear in the TOC.
- **No table-as-horizontal-rule** — use a paragraph bottom border.
- **Dot leaders / right-aligned text on the same line:** a `PositionalTab` (`alignment: PositionalTabAlignment.RIGHT`, `leader: PositionalTabLeader.DOT`) inside a `TextRun`, not literal dots or space padding.

## Look at what you produced

After writing a `.docx`, render it and actually inspect the pages:

```bash
python scripts/office/soffice.py --headless --convert-to pdf output.docx
pdftoppm -jpeg -r 100 output.pdf page
ls page-*.jpg   # then Read the images
```

`pdftoppm` zero-pads page numbers to the width of the page count (`page-01.jpg` … `page-12.jpg`).

## Editing existing documents

Legacy `.doc` files convert first: `python scripts/office/soffice.py --headless --convert-to docx file.doc`.

```bash
unzip -q doc.docx -d unpacked/
find unpacked -type l -delete   # strip symlinks — a docx from outside is untrusted input
python scripts/merge_runs.py unpacked/   # coalesce fragmented runs so text is findable
# edit unpacked/word/document.xml in place — do NOT reformat or pretty-print it
(cd unpacked && rm -f ../out.docx && zip -Xr ../out.docx .)
python scripts/office/validate.py out.docx --original doc.docx   # XSD checks; --auto-repair fixes common issues
# redlining? add --author "<the name you redlined under>" to verify every edit is tracked
```

Word fragments text across many `<w:r>` runs (revision ids, spell-check markers), so a phrase plainly visible in the document often doesn't exist as one contiguous string in the XML. `merge_runs.py` merges adjacent identically-formatted runs in `word/document.xml` without changing content or rendering, and it also accepts a `.docx` directly: `python scripts/merge_runs.py doc.docx -o merged.docx`.

**Tracked changes:** when redlining, validate with `--author "<the name you redlined under>"` (which needs `--original`) — it reports any text changed without a `<w:ins>`/`<w:del>` wrapper, an easy accident that's invisible in the accepted view. Wrap runs in `<w:ins>`/`<w:del>` carrying `w:id`, `w:author`, and `w:date` attributes. Inside `<w:del>` the text element is `<w:delText>`, not `<w:t>`. A deleted paragraph mark (`<w:pPr><w:rPr><w:del w:id=".." w:author=".." w:date=".."/></w:rPr></w:pPr>`) means "merge this paragraph into the next", so deleting a paragraph outright takes that plus a `<w:del>` around every run. The `<w:del/>` must precede the rPr's other children; their order is schema-enforced.

For a clean copy with all tracked changes accepted: `python scripts/accept_changes.py in.docx out.docx`.

Accepting a deleted paragraph mark should join that paragraph to the one below, making a paragraph whose runs are *all* deleted vanish entirely. Word does this; `accept_changes.py` and `pandoc --track-changes=accept` don't always. Both fail identically — deleted text stripped, emptied paragraph left behind, reading as a stray empty bullet if it was auto-numbered:

- `pandoc --track-changes=accept` never joins the paragraphs.
- `accept_changes.py` (LibreOffice) joins correctly, except when the deleted paragraph is followed by an empty spacer paragraph.

An empty bullet in either view is an artifact of that view, not a document defect. Check paragraph deletions in the XML.

## Comments

Comments span six cross-linked files, so use the helper — directory mode when you'll also be editing `document.xml` (saving an unzip/rezip cycle), `.docx`-direct mode otherwise:

```bash
# Against an already-unpacked directory (preferred when also placing markers)
python scripts/comment.py unpacked/ "Fees & expenses cap is too low"
python scripts/comment.py unpacked/ "Agreed" --parent 0

# Against a .docx directly
python scripts/comment.py contract.docx "This cap is too low" -o annotated.docx
```

The script writes `comments.xml`, `commentsExtended.xml`, `commentsIds.xml`, `commentsExtensible.xml`, the relationships, and the content-type overrides, auto-assigning comment IDs. It then prints the `<w:commentRangeStart>`/`<w:commentRangeEnd>`/`<w:commentReference>` snippet to insert into `word/document.xml` so the comment anchors to specific text — until those markers are placed, the comment exists but isn't visible.

## Dependencies

`docx` (npm, preinstalled — install only if `require('docx')` fails) · `pandoc` · LibreOffice (`soffice`) · `pdftoppm` (Poppler)
