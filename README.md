# scriptocr

**Multi-script OCR that keeps its coordinates.** One detector finds the text, the
script of each region is detected automatically, and every region is read by the
recogniser trained for that script. Output is structured — text, bounding boxes,
reading order, tables, and key/value fields — never a flat blob.

CPU-first: **no GPU required, no large language model, no network calls, and no
per-document language selection.**

> Source code is private. See **Install** below. Source: `codraven/scriptocr-source` (private).

---

## Why

Most OCR either handles one script well, or flattens everything into unordered
text that loses the layout a document is made of. `scriptocr`:

- **Auto-detects script per region** — a page can mix English, Hindi, Tamil,
  Arabic, … and each block is read by the right model. No language dropdown.
- **Keeps geometry** — every line carries its box, so tables and forms can be
  reconstructed, not guessed.
- **Runs on a CPU** — suitable for servers and offline/air-gapped use.

## Supported languages (printed)

Detected automatically; a page may contain several at once.

| Language   | Character accuracy\* |
|------------|----------------------|
| English    | 100%                 |
| Tamil      | 99.4%                |
| Hindi      | 98.7%                |
| Telugu     | 96.8%                |
| Malayalam  | 95.7%                |
| Kannada    | 94.3%                |

Also: Marathi (Devanagari), Arabic (right-to-left). More scripts in progress.

<sub>\*Exact-match character accuracy on a controlled, same-document
multi-language benchmark (clean scans). Real-world scans vary with quality.</sub>

## Handwriting (beta)

Real handwriting is supported by dedicated handwriting models (separate from the
printed recognisers):

| Language | Handwriting accuracy |
|----------|----------------------|
| Hindi    | 92.6% word / 98.1% character (real handwritten documents) |
| English  | in progress |

## Features

- Automatic per-region **script detection** (mixed-script pages)
- Structured **JSON** output: text, boxes, reading order, confidences
- Geometry-based **table** recovery — rows, columns, cells, numeric parsing
- **Key/value** field extraction — form fields paired by layout, even when the
  value sits to the left of its label
- **Right-to-left** ordering (Arabic)
- **CPU-only** inference — no GPU, no VLM, no external services

## Install

The library installs and is called like any standard OCR package:

```bash
pip install scriptocr        # from the provided distribution / wheel
```

Access to the package or the private source is available on request.

## Usage

```python
from scriptocr import OCR

ocr  = OCR()                     # every script available on the machine
page = ocr.read("document.png")

page.text            # reading-order text (RTL-aware)
page.tables          # rows / columns / cells, each with its box
page.pairs           # key/value fields
page.kv_map()        # {"Policy No": "12345", ...}
page.to_dict()       # full structured JSON
```

## License

Built on open-source components; attribution is included in the distribution's
`THIRD_PARTY_LICENSES`.
