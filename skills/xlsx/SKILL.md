---
name: xlsx
description: "Any task where a spreadsheet file is the main input or output: opening, reading, editing or fixing .xlsx/.xlsm/.xltx/.csv/.tsv (adding columns, formulas, formatting, charts, cleaning messy data), creating a spreadsheet from scratch or other sources, converting between tabular formats, or restructuring malformed tabular data into a proper spreadsheet. Trigger especially when a spreadsheet file is named or pathed, even casually (\"the xlsx in my downloads\"). The deliverable must be a spreadsheet file — do not trigger for Word documents, HTML reports, standalone Python scripts, database pipelines or Google Sheets API work, however tabular the data."
license: Proprietary. LICENSE.txt has complete terms
---

# Creating, editing and analysing spreadsheets

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

| Task | Tool |
|---|---|
| Create or edit with formulas/formatting | `openpyxl` (gotchas below) |
| Bulk data in or out | `pandas` (`read_excel`, `to_excel`) |
| Quick look at a sheet | `markitdown file.xlsx` — `## SheetName` per sheet, reads `.xlsm` too; no cell coordinates, so never plan edits from it |
| Read a model: formulas and values | Two `load_workbook` passes (gotchas below) |

`openpyxl`, `pandas` and `markitdown` are preinstalled: write the script and import directly, no `pip install` first. Install only the missing package, and only if an import fails or the `markitdown` command is absent. Script paths below are relative to this skill's directory.

## Every output, no exceptions

- Professional font throughout (Arial, Times New Roman) unless the user says otherwise.
- Zero formula errors. Never ship while `recalc.py` reports `errors_found`. Suspecting an error predates you requires proof: load the original with `data_only=True` and inspect that cell. An introduced error and an inherited one look identical.
- Formulas, never hardcoded results: `sheet['B10'] = '=SUM(B2:B9)'`, not the Python-computed total. The sheet must recalculate when inputs change.
- The user's spec is literal: exact tab names, exact column headers, the formula they spelled out. An elegant redesign computing something else still fails.
- Assumptions and hardcoded numbers are documented where the reader will see them — a cell comment, or an adjacent cell at a table's end — citing a real source when one exists (`Source: Company 10-K, FY2024, Page 45, Revenue Note, [SEC EDGAR URL]`), or stating plainly that the number came from the user.
- A workbook you create for someone to fill in carries a short legend naming the editable cells plus one example row of realistic values showing the expected format. Such a row is never added to a file you were asked to edit.
- Editing an existing file means matching its conventions exactly; they override everything here. Find its designated input cells first (distinct font colour, fill or shading marks them), write only there, leave every existing formula untouched.

## Recalculation is mandatory when formulas exist

openpyxl writes formulas as strings with no cached values, so until recalculation every formula cell reads back as `None` to anything reading cached values — `pandas`, `load_workbook(data_only=True)`, most previewers.

```bash
python scripts/recalc.py output.xlsx [timeout_seconds]   # default 30
```

LibreOffice computes every formula, the file is rewritten in place, and JSON comes back: `status` (`success` | `errors_found`), `total_formulas`, `total_errors`, and an `error_summary` naming up to 100 cells per error type (`locations_truncated` reports how many were withheld — trust `total_errors`, not list length). Fix what it names; run it again. JSON carrying an `error` key instead of `status` means nothing was recalculated, and only that case exits non-zero — `errors_found` exits 0, so a clean exit is never a clean workbook.

A green recalc proves formulas evaluate, not that they are right: an off-by-one range or wrong-row reference yields an error-free file with wrong numbers. Write 2–3 formulas, check they pull the expected values, then build out the grid.

External links are the sharp edge. A workbook linking to another file loses those links if re-saved with openpyxl and recalculated: `='[1]Returns Analysis'!$B$2` uses `[1]` as an index into the external-reference list, naming a separate file on disk, not a sheet. That file is rarely present here, so the cached value is all that holds the data; openpyxl strips it on save, LibreOffice then fails to resolve the reference, writes `#NAME?` and deletes every link. `recalc.py` refuses to run in that state — copy those cells' values out of the original before saving over them (`--force` overrides, accepting the loss).

## Formulas that survive verification

LibreOffice implements fewer functions than Excel, and one it cannot evaluate becomes a literal `#NAME?` baked into the delivered file.

- Prefer Excel-2007-era functions — `SUMIFS`, `INDEX`, `MATCH`, `IFERROR`, `SUMPRODUCT` — needing no prefix.
- Six post-2007 functions work only with an `_xlfn.` prefix, because openpyxl writes formulas into the XML verbatim and Excel stores post-2007 names prefixed (its UI hides the prefix): `_xlfn.TEXTJOIN`, `_xlfn.CONCAT`, `_xlfn.IFS`, `_xlfn.SWITCH`, `_xlfn.MAXIFS`, `_xlfn.MINIFS`. Bare, each yields `#NAME?`.
- Never use `XLOOKUP`, `XMATCH`, `SORT`, `FILTER`, `UNIQUE` or `SEQUENCE`. This runtime's LibreOffice cannot evaluate them under any prefix; newer builds can, but they are spilling array functions and an openpyxl-written file has no spill metadata, so only the range's top-left cell gets a value while `recalc.py` reports `total_errors: 0` on the truncated result. Lookups use `INDEX`/`MATCH`; sorting, filtering and de-duplication happen in Python before cells are written.
- A formula LibreOffice could not parse is written back lowercased — a quick tell beside a `#NAME?`.

## openpyxl gotchas

- Reading a model takes two loads: `data_only=True` gives cached values with formulas gone; the default gives formula strings with no values. One pass cannot give both.
- Saving a `data_only=True` workbook is destructive: no formulas remain, so every one becomes a literal, permanently.
- `data_only=True` on a file openpyxl just wrote returns `None` everywhere until `recalc.py` runs. (A formula resulting in `""` also reads back as `None`.)
- Merged cells: write the top-left anchor only; every other cell in the range is a `MergedCell` with read-only `.value`.
- `.xlsm` loses macros unless `load_workbook` gets `keep_vba=True`.
- Sheet names containing a space are quoted in cross-sheet references: `='Assumptions Inputs'!$B$5`. Unquoted evaluates to `#VALUE!`.

## Financial models

Unless the user says otherwise, or the existing file already does something else:

**Colour:** blue text (`0,0,255`) for hardcoded inputs and scenario levers; black for formulas; green (`0,128,0`) for links to another sheet; red (`255,0,0`) for links to another file; yellow fill (`255,255,0`) for key assumptions and cells the user should fill in.

**Numbers:** currency `$#,##0` with the unit named in the header (`Revenue ($mm)`); zeros render as `-`, percentages included (`$#,##0;($#,##0);-`); negatives in parentheses; percentages `0.0%` stored as fractions (`0.15` renders `15.0%`; storing `15` renders `1500.0%`); valuation multiples `0.0x`; years as text (`"2024"`, never `2,024`).

**Structure:** every assumption in its own labelled cell, referenced by the formulas using it (`=B5*(1+$B$6)`, never `=B5*1.05`); formulas consistent across every projection period, since a lone edited cell mid-row is the commonest silent error; denominators that can be zero are guarded.

## Dependencies

`openpyxl`, `pandas`, `markitdown` (pip, preinstalled — install only on import failure or a missing command) and LibreOffice (`soffice`, auto-configured for sandboxed environments via `scripts/office/soffice.py`).
