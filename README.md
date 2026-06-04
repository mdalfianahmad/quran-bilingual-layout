# Quran Bilingual Layout

A Claude Code skill that converts a spreadsheet of Quranic verses into a print-ready bilingual document — a `.docx` (and verification `.pdf`) where each spread has an English + transliteration page facing a matching Arabic page.

Built and maintained by [@mdalfianahmad](https://github.com/mdalfianahmad).

---

## What it produces

For each spread of verses the document contains:

- **Left page** — a 5-column table: ayah number, verse number, Arabic in-line, transliteration, and English translation.
- **Right page** — the Arabic text rendered in full, typeset in **Scheherazade New**, with:
  - End-of-ayah ornaments (U+06DD ۝) in green.
  - Arabic-Indic verse numerals.
  - Sacred words (الله / ربّ) highlighted in green.

The Arabic text is rendered **verbatim** — the skill never alters, re-vocalizes, or "corrects" the source text. Whatever vocalization is in the spreadsheet is exactly what ships.

---

## Input format

A CSV or Excel file with one row per ayah and these columns (header names are matched case-insensitively):

| Column | Accepted names |
|---|---|
| Verse number | `ayah_number`, `ayah`, `verse` |
| Arabic text | `arabic_uthmani`, `arabic` |
| Transliteration | `transliteration`, `translit` |
| English | `translation`, `english` |

A `surah_number` column is ignored if present.

---

## Requirements

| Tool | Purpose |
|---|---|
| Python 3 + `python-docx` + `Pillow` | Build script and image ops |
| LibreOffice | Headless PDF render and font embedding check |
| `poppler-utils` (`pdftotext`, `pdftoppm`, `pdffonts`) | PDF text extraction and rasterisation |
| `curl` | Font download in `setup_fonts.sh` |
| **Scheherazade New** font | Arabic typesetting (installed by `setup_fonts.sh`) |

Install Pillow in a fresh environment:

```bash
pip install Pillow --break-system-packages
```

---

## Quickstart

```bash
# 1. Install the Scheherazade New font (idempotent)
bash scripts/setup_fonts.sh

# 2. Build the docx with an initial verse grouping
python scripts/build_docx.py my_surah.csv \
  -o my_surah.docx \
  --spreads '[[1,7],[8,14],[15,20]]'

# 3. Render to PDF and verify font embedding
bash scripts/render.sh my_surah.docx output/

# 4. Measure page fill and flag layout defects
python scripts/measure_fill.py output/my_surah.pdf
```

Repeat steps 2–4, adjusting `--spreads`, until `measure_fill.py` reports **CLEAN** (no blank pages, no split Arabic spreads).

---

## Scripts

| Script | What it does |
|---|---|
| `scripts/setup_fonts.sh` | Downloads and installs Scheherazade New; idempotent. |
| `scripts/build_docx.py` | Main build: CSV + `--spreads` → `.docx`. Owns all Arabic encoding and sacred-word colouring. |
| `scripts/render.sh` | Converts `.docx` → PDF via LibreOffice headless; rasterises pages to JPEG; fails loudly if the font did not embed. |
| `scripts/measure_fill.py` | Classifies every page as English, Arabic, or blank; measures fill percentage; flags the two actionable defects — BLANK pages and SPLIT ARABIC runs. |

---

## Reference docs

| File | Contents |
|---|---|
| `SKILL.md` | Claude Code skill definition — trigger conditions and full workflow. |
| `references/encoding-spec.md` | Exact OOXML spec the build produces (fonts, colours, sizes, page layout). Read before editing `build_docx.py`. |
| `references/sacred-words.md` | How the Allah/Rabb matcher works, why it's shadda-anchored, and known limits on non-Kahf surahs. |
| `references/layout-loop.md` | The build → render → measure → regroup loop in detail: grouping judgment, the fill band, blank-page root cause, and the regroup fix. |
| `references/word-deltas.md` | Log of confirmed Word-vs-LibreOffice layout differences; grows from user feedback. |
| `references/troubleshooting.md` | Render, font, and environment failure modes and how the scripts handle them. |

---

## The layout loop

The core workflow is iterative:

1. Pick an initial verse grouping (5–7 short verses per spread, 3–4 for long ones).
2. Build → render → measure.
3. `measure_fill.py` flags **BLANK** pages and **SPLIT ARABIC** (two Arabic pages in a row — the spread overflowed). Fill percentage alone is not a defect; the legitimate range is 59–94%.
4. For each flagged spread, move its last verse into the next spread and repeat from step 2.
5. Cascading adjustments converge in ~3–4 iterations for a typical surah (Al-Kahf: 110 verses).

See `references/layout-loop.md` for the full reasoning.

---

## A note on the sacred text

The Arabic is rendered exactly as supplied in the spreadsheet. If a different vocalization is needed, update the source file — the build will never generate, infer, or alter harakat. The human operator should always confirm the list of green sacred words on the rendered PDF before delivery.

---

## License

Proprietary — © Muhammad Alfian bin Ahmad. All rights reserved.
