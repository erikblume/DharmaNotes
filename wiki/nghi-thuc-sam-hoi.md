# Nghi Thức Sám Hối — The Repentance Ceremony (Bài tụng Tam Quy Ngũ Giới)

**Summary**: The complete Trúc Lâm liturgy booklet **Nghi Thức Sám Hối** ("The Repentance Ceremony"), subtitle **Bài tụng Tam Quy Ngũ Giới** ("Recitation of the Three Refuges and Five Precepts") — a 24-page devotional handbook of the [[thich-thanh-tu|Thích Thanh Từ]] [[truc-lam-yen-tu|Trúc Lâm]] revival, used for daily practice and at the opening of meditation sessions. This page is the master index to the whole booklet: its order of service, the doctrinal throughline, and links to every section, translation, and source. Each section has its own wiki page (see the table).

**Sources**: `raw/Nghi Thuc Sam Hoi.rtf` (curator's full-booklet OCR, the authoritative running order) and the per-section transcriptions in `raw/nghi-thuc-sam-hoi/` (listed below, with a manifest in `_source.md`). Full English translations live in `output/`. Known OCR issues are catalogued in `output/nghi-thuc-sam-hoi-OCR-corrections.md`.

**Last updated**: 2026-11-13 (per-section transcriptions moved to raw/nghi-thuc-sam-hoi/) — earlier 2026-08-15

---

## What it is

*Nghi Thức Sám Hối* is a compact statement of what the Trúc Lâm revival treats as essential lay-and-monastic practice, gathered into one recitation booklet. Its **primary title names it a repentance service**: refuge, precepts, sitting, vows, and dedication are all elements *within* a Nghi Thức Sám Hối whose spine is the repentance verse ([[van-sam-hoi]]). The subtitle, *Bài tụng Tam Quy Ngũ Giới*, foregrounds the lay-ordination core — the [[tam-quy|Three Refuges]] and [[ngu-gioi|Five Precepts]] — by which one formally becomes a Buddhist.

The register throughout is the reform-era, vernacular, rationalist one characteristic of [[thich-thanh-tu|Thích Thanh Từ]]: refuge and precepts are *explained as they are taken*, the Buddha is framed as awakened teacher, and the practice endpoint is [[thanh-tinh-phap-than|seeing one's own nature (kiến tánh)]] via [[tri-vong|Tri Vọng]] / [[term-biet-vong-khong-theo|biết vọng không theo]].

## Order of service

| Page(s) | Section (Vietnamese) | English | Wiki page |
|---|---|---|---|
| 2–3 | Kệ Nguyện Hương · Tán Phật · Tán Pháp | Incense-offering, Praise of the Buddha (+ triple homage to the Three Jewels), Praise of the Dharma | [[session-opening]] |
| 4–5 | Tâm Kinh (Bát-Nhã Tâm Kinh) | The Heart Sutra | [[tam-kinh]] |
| 6 | Lễ Phật Tổ | Homage to the Buddhas and Patriarchs | [[le-phat-to]] |
| 7–9 | Văn Sám Hối (+ celebrant's *Tánh tội vốn không* close) | Verse of Repentance | [[van-sam-hoi]] |
| 10 | Tam Quy | The Three Refuges | [[tam-quy]] |
| 11–12 | Ngũ Giới | The Five Precepts | [[ngu-gioi]] |
| 13 | Chí Tâm Phát Nguyện | The Twelve Vows | [[chi-tam-phat-nguyen]] |
| 14 | Chí Tâm Hồi Hướng · Phục Nguyện | Dedication of merit · Celebrant's closing aspiration | [[chi-tam-phat-nguyen]] |
| 15 | Ba Tự Quy Y | The Three Self-Refuges | [[tam-quy]] (section) |
| 16–17 | Phụ Lục: Văn Phát Nguyện | Appendix: Verse of Aspiration | [[van-phat-nguyen]] |
| 18–24 | Phương Pháp Tọa Thiền | The Method of Sitting Meditation | [[phuong-phap-toa-thien]] |

The **sitting manual** (pp. 18–24) breaks out further into the three-stage structure [[toa-thien-nhap-tru-xuat|Nhập–Trụ–Xuất]] and the three breath methods [[so-tuc|Sổ Tức]] → [[tuy-tuc|Tùy Tức]] → [[tri-vong|Tri Vọng]].

## Bilingual booklet

A 52-page half-letter edition with Vietnamese and English on facing pages is in `output/booklet/`. It contains one txt file per page for InDesign, proof PDFs and a README. Its source is `build/booklet/content.py`.

## The shape of the whole

Read in order, the booklet is a single arc — **reverence → repentance → commitment → practice → dedication**:

1. **Opening reverence (pp. 2–6).** Incense and praise, the [[tam-kinh|Heart Sutra]]'s emptiness-view, and the [[le-phat-to|patriarch homage]] that locates the practitioner in the lineage (three Buddhas → Indian and Chinese patriarchs → the three Trúc Lâm founders).
2. **Repentance (pp. 7–9).** The [[van-sam-hoi|Văn Sám Hối]] discloses faults and turns, at its close, into the emptiness-based [[term-sam-hoi|lý sám]]: "the nature of offense is fundamentally empty." This is the booklet's namesake and spine.
3. **Refuge and precepts (pp. 10–12).** [[tam-quy|Tam Quy]] and [[ngu-gioi|Ngũ Giới]] — the lay-ordination core that gives the subtitle.
4. **Vows, dedication, aspiration (pp. 13–17).** The [[chi-tam-phat-nguyen|Twelve Vows, Dedication, and Phục Nguyện]], then the appendix [[van-phat-nguyen|Verse of Aspiration]] — turning the merit outward to all beings.
5. **Sitting (pp. 18–24).** The [[phuong-phap-toa-thien|method of tọa thiền]], the practice everything else supports, ending at [[tri-vong|Tri Vọng]].

The **doctrinal through-line** is emptiness-of-mind leading to kiến tánh: the Heart Sutra's "form is emptiness" (p. 4), the repentance's "karmic consciousness is fundamentally empty" (p. 8), and the sitting's "know the false and it dissolves" (p. 21) are three statements of one point (see [[thanh-tinh-phap-than]], [[nhu-lai-thien]]).

## Sources and translations

| Section | Source file(s) in `raw/` | Translation in `output/` |
|---|---|---|
| Whole booklet | `Nghi Thuc Sam Hoi.rtf` | — |
| Session opening | (in the RTF, pp. 2–6) | `session-opening-english.md` |
| Repentance | `nghi-thuc-sam-hoi/VAN-SAM-HOI.txt` | `van-sam-hoi-english.md` |
| Three Refuges / Self-Refuges | `nghi-thuc-sam-hoi/TAM-QUY.txt`, `nghi-thuc-sam-hoi/BA-TU-QUY-Y.txt` | `tam-quy-english.md` |
| Five Precepts | `nghi-thuc-sam-hoi/NGU-GIOI.txt` | `ngu-gioi-english.md` |
| Twelve Vows / close | `nghi-thuc-sam-hoi/CHI-TAM-PHAT-NGUYEN.txt` | `chi-tam-phat-nguyen-english.md` |
| Verse of Aspiration | `nghi-thuc-sam-hoi/VAN-PHAT-NGUYEN.txt` | `van-phat-nguyen-english.md` |
| Sitting manual | `PHƯƠNG PHÁP TỌA THIỀN.pdf` | `phuong-phap-toa-thien-english.md` |

**On the text:** the source is a phone OCR and contains errors; corrections are tracked in `output/nghi-thuc-sam-hoi-OCR-corrections.md`. The `raw/` files preserve the OCR verbatim (immutable source); translations silently normalize obvious slips.

## Related pages

- [[session-opening]] · [[tam-kinh]] · [[le-phat-to]]
- [[van-sam-hoi]] · [[term-sam-hoi]]
- [[tam-quy]] · [[ngu-gioi]]
- [[chi-tam-phat-nguyen]] · [[van-phat-nguyen]]
- [[phuong-phap-toa-thien]] · [[toa-thien-nhap-tru-xuat]] · [[so-tuc]] · [[tuy-tuc]] · [[tri-vong]]
- [[thich-thanh-tu]] · [[truc-lam-yen-tu]] · [[eight-precepts]]
