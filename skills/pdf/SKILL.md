---
name: pdf
description: Use whenever the user wants anything done with PDF files — reading them, extracting text or tables, merging several into one, splitting one apart, rotating pages, adding watermarks, creating new PDFs, filling in PDF forms, encrypting or decrypting, pulling out images, or running OCR over scanned PDFs to make them searchable. If a .pdf file is mentioned, or one needs producing, this skill applies.
---

# Working with PDFs

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — rewritten in original wording for shan-master, plain markdown, no scripts run.

The essential PDF operations, using Python libraries and command-line tools. REFERENCE.md covers advanced features, JavaScript libraries, and fuller examples. For filling in a PDF form, read FORMS.md and follow it.

## First steps

```python
from pypdf import PdfReader, PdfWriter

# Open a PDF
reader = PdfReader("document.pdf")
print(f"Pages: {len(reader.pages)}")

# Pull out the text
text = ""
for page in reader.pages:
    text += page.extract_text()
```

## pypdf — everyday operations

### Merging several PDFs into one

```python
from pypdf import PdfWriter, PdfReader

writer = PdfWriter()
for pdf_file in ["doc1.pdf", "doc2.pdf", "doc3.pdf"]:
    reader = PdfReader(pdf_file)
    for page in reader.pages:
        writer.add_page(page)

with open("merged.pdf", "wb") as output:
    writer.write(output)
```

### Splitting into one file per page

```python
reader = PdfReader("input.pdf")
for i, page in enumerate(reader.pages):
    writer = PdfWriter()
    writer.add_page(page)
    with open(f"page_{i+1}.pdf", "wb") as output:
        writer.write(output)
```

### Reading metadata

```python
reader = PdfReader("document.pdf")
meta = reader.metadata
print(f"Title: {meta.title}")
print(f"Author: {meta.author}")
print(f"Subject: {meta.subject}")
print(f"Creator: {meta.creator}")
```

### Rotating pages

```python
reader = PdfReader("input.pdf")
writer = PdfWriter()

page = reader.pages[0]
page.rotate(90)  # 90 degrees clockwise
writer.add_page(page)

with open("rotated.pdf", "wb") as output:
    writer.write(output)
```

## pdfplumber — text and tables

### Text, with layout respected

```python
import pdfplumber

with pdfplumber.open("document.pdf") as pdf:
    for page in pdf.pages:
        text = page.extract_text()
        print(text)
```

### Tables

```python
with pdfplumber.open("document.pdf") as pdf:
    for i, page in enumerate(pdf.pages):
        tables = page.extract_tables()
        for j, table in enumerate(tables):
            print(f"Table {j+1} on page {i+1}:")
            for row in table:
                print(row)
```

### Tables into a spreadsheet

```python
import pandas as pd

with pdfplumber.open("document.pdf") as pdf:
    all_tables = []
    for page in pdf.pages:
        tables = page.extract_tables()
        for table in tables:
            if table:  # skip empty tables
                df = pd.DataFrame(table[1:], columns=table[0])
                all_tables.append(df)

# One combined frame, written to Excel
if all_tables:
    combined_df = pd.concat(all_tables, ignore_index=True)
    combined_df.to_excel("extracted_tables.xlsx", index=False)
```

## reportlab — creating PDFs

### Drawing directly on a canvas

```python
from reportlab.lib.pagesizes import letter
from reportlab.pdfgen import canvas

c = canvas.Canvas("hello.pdf", pagesize=letter)
width, height = letter

c.drawString(100, height - 100, "Hello World!")
c.drawString(100, height - 120, "This is a PDF created with reportlab")

c.line(100, height - 140, 400, height - 140)

c.save()
```

### Flowing content over multiple pages

```python
from reportlab.lib.pagesizes import letter
from reportlab.platypus import SimpleDocTemplate, Paragraph, Spacer, PageBreak
from reportlab.lib.styles import getSampleStyleSheet

doc = SimpleDocTemplate("report.pdf", pagesize=letter)
styles = getSampleStyleSheet()
story = []

story.append(Paragraph("Report Title", styles['Title']))
story.append(Spacer(1, 12))

body = Paragraph("This is the body of the report. " * 20, styles['Normal'])
story.append(body)
story.append(PageBreak())

# Second page
story.append(Paragraph("Page 2", styles['Heading1']))
story.append(Paragraph("Content for page 2", styles['Normal']))

doc.build(story)
```

### Subscripts and superscripts — a real trap

**Never use Unicode subscript or superscript characters** (₀₁₂₃₄₅₆₇₈₉, ⁰¹²³⁴⁵⁶⁷⁸⁹) in ReportLab output. The built-in fonts lack those glyphs, so they render as solid black boxes.

Use ReportLab's XML markup inside Paragraph objects instead:

```python
from reportlab.platypus import Paragraph
from reportlab.lib.styles import getSampleStyleSheet

styles = getSampleStyleSheet()

# Subscript via the <sub> tag
chemical = Paragraph("H<sub>2</sub>O", styles['Normal'])

# Superscript via the <super> tag
squared = Paragraph("x<super>2</super> + y<super>2</super>", styles['Normal'])
```

For text drawn on a canvas rather than in a Paragraph, adjust the font size and position by hand instead of reaching for Unicode sub/superscripts.

## Command-line tools

### pdftotext (poppler-utils)

```bash
# Plain text extraction
pdftotext input.pdf output.txt

# Keep the original layout
pdftotext -layout input.pdf output.txt

# Only some pages
pdftotext -f 1 -l 5 input.pdf output.txt  # pages 1-5
```

### qpdf

```bash
# Merge
qpdf --empty --pages file1.pdf file2.pdf -- merged.pdf

# Split by page range
qpdf input.pdf --pages . 1-5 -- pages1-5.pdf
qpdf input.pdf --pages . 6-10 -- pages6-10.pdf

# Rotate
qpdf input.pdf output.pdf --rotate=+90:1  # page 1, by 90 degrees

# Remove a password
qpdf --password=YOURPASSWORD --decrypt input.pdf output.pdf
```

### pdftk, where available

```bash
# Merge
pdftk file1.pdf file2.pdf cat output merged.pdf

# Split into single pages
pdftk input.pdf burst

# Rotate
pdftk input.pdf rotate 1east output rotated.pdf
```

## Recipes for common jobs

### OCR over a scanned PDF

```python
# Requires: pip install pytesseract pdf2image
import pytesseract
from pdf2image import convert_from_path

# Render each page to an image
images = convert_from_path('scanned.pdf')

# OCR page by page
text = ""
for i, image in enumerate(images):
    text += f"Page {i+1}:\n"
    text += pytesseract.image_to_string(image)
    text += "\n\n"

print(text)
```

### Watermarking every page

```python
from pypdf import PdfReader, PdfWriter

# The watermark page, created beforehand or loaded from a file
watermark = PdfReader("watermark.pdf").pages[0]

reader = PdfReader("document.pdf")
writer = PdfWriter()

for page in reader.pages:
    page.merge_page(watermark)
    writer.add_page(page)

with open("watermarked.pdf", "wb") as output:
    writer.write(output)
```

### Extracting embedded images

```bash
# pdfimages comes with poppler-utils
pdfimages -j input.pdf output_prefix

# Produces output_prefix-000.jpg, output_prefix-001.jpg, and so on
```

### Password-protecting a PDF

```python
from pypdf import PdfReader, PdfWriter

reader = PdfReader("input.pdf")
writer = PdfWriter()

for page in reader.pages:
    writer.add_page(page)

writer.encrypt("userpassword", "ownerpassword")

with open("encrypted.pdf", "wb") as output:
    writer.write(output)
```

## Which tool for which job

| Task | Best tool | Command/Code |
|------|-----------|--------------|
| Merge PDFs | pypdf | `writer.add_page(page)` |
| Split PDFs | pypdf | One page per file |
| Extract text | pdfplumber | `page.extract_text()` |
| Extract tables | pdfplumber | `page.extract_tables()` |
| Create PDFs | reportlab | Canvas or Platypus |
| Merge from the command line | qpdf | `qpdf --empty --pages ...` |
| OCR scanned PDFs | pytesseract | Convert to image first |
| Fill PDF forms | pdf-lib or pypdf (see FORMS.md) | See FORMS.md |

## Going further

- Advanced pypdfium2 usage: REFERENCE.md
- JavaScript libraries such as pdf-lib: REFERENCE.md
- Filling a PDF form: follow FORMS.md
- Troubleshooting: REFERENCE.md
