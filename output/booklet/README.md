# Bilingual liturgy booklet: Nghi Thức Sám Hối (Vietnamese | English)

A half-letter (5.5 × 8.5 in) booklet of the Đại Đăng / Trúc Lâm liturgy *Nghi Thức Sám Hối* (*Bài tụng Tam Quy Ngũ Giới*). The Vietnamese is on each left page and the English on the facing right page.

**Total: 52 pages.** That is the cover, 24 spreads (48 text pages) and 3 blank pages at the end, which bring the count to a multiple of 4 for saddle-stitching. The blanks can hold a back cover or a colophon.

## Contents (spreads)

| Pages | Section |
|---|---|
| 1 | Cover |
| 2–3 | Kệ Nguyện Hương · Tán Phật (with the triple homage) |
| 4–5 | Tán Pháp |
| 6–9 | Tâm Kinh (Heart Sutra), 2 spreads |
| 10–11 | Lễ Phật Tổ |
| 12–17 | Văn Sám Hối, 3 spreads (the last ends with the celebrant's *Tánh tội vốn không* and the homage) |
| 18–19 | Tam Quy |
| 20–23 | Ngũ Giới, 2 spreads |
| 24–25 | Chí Tâm Phát Nguyện (the twelve vows) |
| 26–27 | Chí Tâm Hồi Hướng · Phục Nguyện |
| 28–29 | Ba Tự Quy Y |
| 30–33 | Phụ Lục: Văn Phát Nguyện, 2 spreads |
| 34–49 | Phương Pháp Tọa Thiền, 8 spreads |
| 50–52 | Blank |

## Files

| File | What it is |
|---|---|
| `pages/pNN-<section>-vi.txt` / `-en.txt` | **One text file per page** for copying into InDesign (NN = page number) |
| `nghi-thuc-sam-hoi-all-pages.txt` | Every page (cover + pages 2–49) in one text file, each headed `===== Page N — Vietnamese/English — section =====` |
| `nghi-thuc-sam-hoi-booklet-spreads.pdf` | Proof for reading: each spread on one landscape letter sheet |
| `nghi-thuc-sam-hoi-booklet-pages.pdf` | All 52 pages as single half-letter pages in order (Acrobat *Print → Booklet* imposes it) |
| `nghi-thuc-sam-hoi-datamerge-utf8.csv` / `-utf16.csv` | One row per spread for InDesign Data Merge; **¶** marks each line break (Find/Change `¶` → `^p` after merging) |

The source of everything is `build/booklet/content.py`. Edit it and run `python3 build/booklet/build_booklet.py` to re-check the fit and regenerate all files.

## Specifications

- Noto Serif, 11.5 pt body on 16.3 pt leading.
- Headings 13 pt bold; subheadings 12 pt bold; rubrics 9.5 pt italic grey.
- Margins 0.7 in.
- The fullest page uses 92 % of the text area (Incense Offering / Praise of the Buddha, English).
- Every verse line fits on one line, except the last line of Lễ Phật Tổ and the Tán Pháp homage, which wrap on both sides.

## Editorial choices

### Vietnamese

- Corrected from the OCR per `output/nghi-thuc-sam-hoi-OCR-corrections.md`.
- Verse lines from the scans' run-on paragraphs are restored one per line.
- **Check against the print:**
  - *Sân si tật đố **tánh** tà mê* (the scan has *hạnh*).
  - *Thềm thang Thập Địa* (from the cleaner re-scan; the other scan has *Thêm*).
  - *chân trái để lên **đùi** mặt*: in the half-lotus line, the scan has only *lên mặt*.
  - *đừng thô ồn*, at the end of the sitting manual.
- Kept as printed: *chơn*, *rún*, *giựt*, *Qui kính*, *quản lý đại chúng*.

### English

- A new **chanting/reading version**, line for line with the Vietnamese, with no glosses.
- Every verse line is short enough to sit opposite its Vietnamese line.
- **The Heart Sutra** uses the Trúc Lâm community's own English, without the chanting hyphens. Its paragraphs are matched to the Vietnamese, and its wording follows the Chinese text, so it differs slightly from the Vietnamese in places.
- **Units in the sitting manual**: *tấc* is converted (1 tấc = 10 cm ≈ 4 in).

## InDesign notes

- Prose sections (Heart Sutra, Tam Quy, Ngũ Giới, the sitting manual) line up paragraph by paragraph, not line by line. Add space before paragraphs where you want them level across the spread.
- In the txt files, rubrics are the lines in parentheses, subheadings stand alone between blank lines, and bullets begin with "•".

*Supersedes the pilot (`output/booklet-pilot/`, moved to `_to_delete/`).*
