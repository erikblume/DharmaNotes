# Wiki Log

Append-only record of all operations.

---

## PLANNED (not yet done) — Combined "Talks Index" reference document

Requested 2026-07-30. Goal: a single reference document giving a synopsis of every Dharma talk, so readers can choose and find specific talks without opening each PDF. Two steps when the curator gives the go-ahead:

1. **Backfill `pdf-notes/<talk>.txt` for every talk** (currently only talk 16 has one). Distill each note from the existing `wiki/talk-*.md` Synopsis and the `wiki/index.md` one-liner into the clean external-audience voice (teaching only — no Four Great Vows, no editorial remarks).
2. **Generate a combined "Talks Index"** that concatenates all the notes into one document (each entry: date, title, synopsis, link/page). Because each note is its own file, the combined doc assembles from them and stays in sync as notes are edited.

Open choices to confirm at build time: markdown vs. printable PDF (or both); and whether it lives in `output/`. Note: talks 7–15 were already distributed, so their notes are for this index only and need not change their existing PDFs.

---

## 2026-08-05 — New primary-text page: Avataṃsaka Sūtra / Huayan Jing (華嚴經)

Created `wiki/avatamsaka-sutra.md` (curator question on where the Huayan Jing sits in the Taishō, plus synopsis and chapters). Covers: the three Chinese translations — T278 (Buddhabhadra, 60 fasc., 418–420, vol. 9), T279 (Śikṣānanda, 80 fasc., 695–699, vol. 10, the standard version), T293 (Prajña, 40 fasc., 795–798, vol. 10 = a full translation of the final Gaṇḍavyūha chapter) — noting no complete Sanskrit survives (only the Daśabhūmika and Gaṇḍavyūha independently); a synopsis (Dharmadhātu interpenetration 事事無礙 / Indra's Net; Vairocana's cosmos; the bodhisattva path); and a chapter map of the 80-fascicle text (cosmic opening; 淨行品 Pure Conduct verses; the Ten Abodes/Practices/Dedications/Grounds incl. the Daśabhūmika; Manifestation of the Tathāgata / 性起; 入法界品 = the Gaṇḍavyūha, Sudhana's 53 teachers, closing with Samantabhadra's Ten Vows). Linked from `buddhist-canon-and-taisho` (as an example that one work can carry several T-numbers), `dazhidulun`, `index.md` Concepts, and a glossary row (華嚴經 / Kinh Hoa Nghiêm). Web-verified (Encyclopedia of Buddhism; Encyclopedia.com; Kalavinka translation).

---

## 2026-08-05 — New primary-text page: Dà zhìdù lùn (T1509)

Created `wiki/dazhidulun.md` — synopsis of the *Dà zhìdù lùn* (大智度論, Mahāprajñāpāramitā-śāstra, Taishō 1509, vol. 25): identity/titles; attribution to Nāgārjuna and translation by Kumārajīva (c.402–406, 100 fascicles); an encyclopedic commentary on the 25,000-line Prajñāpāramitā (Kumārajīva's T223); scope (prajñā/śūnyatā, the six pāramitās, Abhidharma analysis incl. the full-lotus reasons, jātaka/avadāna stories); the first-chapter-full / rest-abridged structure; significance for Sanlun and Tiantai; and text-critical notes (survives only in Chinese; disputed Nāgārjuna attribution per Lamotte; Lamotte's French translation). Seeded a **Notable passages** section (starting with the full-lotus reasons) toward the curator's goal of documenting famous/memorization-worthy passages — cross-linked to the existing [[verses-to-memorize]] anthology. Linked from `seated-meditation-posture`, `buddhist-canon-and-taisho`, and `index.md` Concepts; added glossary rows (大智度論 text; note on Nāgārjuna). Web-verified (NTI Reader; Wikipedia; Lamotte).

---

## 2026-08-05 — New page: seated meditation posture / full lotus (雙盤)

Created `wiki/seated-meditation-posture.md` (curator's seated-meditation research thread; scope steered to the classical texts, not modern easier-posture justifications). Covers: terminology (雙盤/結跏趺坐/半跏/散盤; Vietnamese kiết-già/bán già); the classical rationale — *Dà zhìdù lùn* (最安隱, 不疲極; 攝持手足心不散; 魔王憂怖; 出家人法/諸佛坐法) and the *Yogācārabhūmi* five reasons (foregrounding #1 由身攝斂速發輕安 and #2 tireless long sitting as the perceived "health" benefits); Zhiyi's 調身; a note that the explicit physiological/energetic reading (sealing qi, 精氣不漏, longevity) is a later Chinese development (Tiantai → Daoist-influenced Chan → modern e.g. Nan Huai-Chin's 七支坐法); and the two named full-lotus forms 降魔坐 (left on top; Chan standard per Zongze's 坐禪儀 and Dōgen's Fukanzazengi) vs 吉祥坐 (right on top; auspicious/esoteric). Added to `index.md` Concepts and 5 glossary rows (結跏趺坐, 半跏, 輕安/praśrabdhi, 降魔坐, 吉祥坐). Web-verified against 大智度論 (Wikisource) and posture studies; a couple of classical passages cited by their standard vocabulary rather than verbatim block-quote (source pages did not render for exact transcription).

---

## 2026-07-31 — Eight Precepts: note on interpreting the eighth precept

Added an "Interpreting the eighth precept" subsection to `wiki/eight-precepts.md` (curator question: any modern bed seems luxurious by the Buddha's day). Point: *uccāsayana-mahāsayana* targets luxury/ostentation/sensual indulgence, not comfort — the Vinaya height limit is on the frame legs (grandeur/status), not the mattress (softness); underlying trainings are contentment, simplicity, non-attachment to comfort, and (for the one-day observance) simple/moderate rest and reduced sleep to support wakefulness. Included a one-line gloss a preceptor could offer. Web-verified (Access to Insight atthasīla / Nyanavara Uposatha Sīla).

---

## 2026-07-31 — Eight Precepts: printable Word copy + bilingual EN–VI reference

Generated a printable **Eight Precepts Ceremony.docx** (python-docx, since the docx npm package and registry were unavailable in the VM). Then, at the curator's request, located an authoritative **traditional Vietnamese** rite (Thầy Thích Thiện Trang, from *Phật Thuyết Trai Kinh* 佛說齋經 + *Giới Đàn Tăng* of HT Thích Thiện Hòa; dieuphap.net — both the preceptor-led *truyền thọ* and the *tự thọ & xả* with the 24-hour release) and built a **bilingual side-by-side** — `Eight Precepts Ceremony — Bilingual (EN-VI).docx` — a two-column Word table (proposed English ↔ traditional Vietnamese), aligned by section, for the abbot's review. The Vietnamese independently confirmed the English design choices (giữ được ↔ "Yes, I can"; bậc Chân nhân ↔ "the Arahants"; một ngày một đêm ↔ "day and night"; hồi hướng cho tất cả chúng sanh ↔ merit to all beings), noting the traditional rite's fuller structure and the *Trai Kinh*'s different ordering of the last three precepts. Added a "Vietnamese sources" section to `wiki/eight-precepts.md`.

---

## 2026-07-31 — Eight Precepts ceremony script + wiki page

Helped the curator craft a natural-English **Eight Precepts ceremony** for an all-day retreat at a local Vietnamese monastery (the rite had no written English version; the example he'd been given read as a literal translation from Vietnamese). Researched the historical context (Bát Quan Trai Giới 八關齋戒; Uposatha root, AN 8.41 formula "as the Arahants for life… I for this day and night…"; the eight precepts; the day-and-night observance and xả giới release). Iterated on wording with the curator: direct opening rather than a formal address; the 24-hour tradition and end-of-retreat release explained in-script; precept formula rendered as "the Arahants… Can you, too, for this day and night, abstain from X?" → "Yes, I can" (natural English that also mirrors the Mahāyāna 能持否/能持), and no honorific so it works for a monk or nun preceptor. Saved the script to `Eight Precepts Ceremony.md` (repo root; also being exported to .docx for the abbot's feedback). Created `wiki/eight-precepts.md` (background + the eight + Vietnamese practice + link to the script); added it to `index.md` Concepts and two glossary rows (Bát Quan Trai Giới; bố tát/uposatha). Web-verified (Wikipedia Eight precepts; Access to Insight Uposatha Sīla).

---

## 2026-07-31 — New reference page: the Chinese Buddhist canon and the Taishō

Created `wiki/buddhist-canon-and-taisho.md` (in response to a curator question about a ~100-volume 大藏 set): explains that 大藏 = 大藏經 (Dàzàngjīng), the Chinese Buddhist canon as a *category* with many editions across a millennium (Kaibao 971–983, Tripiṭaka Koreana, Dragon/Qianlong Canon, Zhonghua Dazangjing); that the **Taishō** (大正新脩大藏經, 1924–1934, ~100 vols, base text Tripiṭaka Koreana, digitized by CBETA) is one such edition; and clarifies the **"T…" citation convention** used across the wiki — a *text* number, not a volume (e.g. Saṃyukta Āgama = Taishō 99, in vol. 2; Wúménguān = Taishō 2005). Added the page to `index.md` Concepts, and two glossary rows (大藏經 / 大正新脩大藏經). Web-verified (Encyclopedia of Buddhism; NTI Reader; DILA; chinaknowledge.de).

**Update (same day):** added a **"Vietnamese translations of the canon"** section (curator follow-up): Vietnamese Buddhism reads the Chinese canon directly (Hán) and references the Taishō, not the Zhonghua Dazangjing; the **Linh Sơn Pháp Bảo Đại Tạng Kinh** (Thích Tịnh Hạnh) is a complete 203-vol Vietnamese translation of the Taishō; **Thích Minh Châu** translated the complete Pali Nikāyas; and **Thích Tuệ Sỹ**'s critical **Đại Tạng Kinh Việt Nam** (unifying Nam truyền + Bắc truyền) is in progress (Tuệ Sỹ d. Nov 2023). Web-verified (hoavouu.com/daitangkinh.org; Thư Viện Hoa Sen).

---

## 2026-07-31 — Added Theravāda/Pali parallels to chánh niệm/chánh trí

Added a "Theravāda (Pali) parallels" subsection to `wiki/term-chanh-niem-chanh-tri.md`: the Saṃyukta Āgama (T99) = Pali Saṃyutta Nikāya, its fascicle 24 = Satipaṭṭhāna Saṃyutta ≈ SN 47, with a table mapping the talk's cited discourses — SĀ 622 ≈ SN 47.1 (*Ambapāli Sutta*, the grove setting), SĀ 623 ≈ SN 47.20 (*Janapadakalyāṇī Sutta*, the oil-pot / beautiful-woman teaching), SĀ 619 ≈ SN 47.19 (*Sedaka Sutta*, the acrobat "protecting oneself protects others"). Noted that the Pali beautiful woman (Janapadakalyāṇī) is generic, not literally Ambapālī — the speaker synthesizes SN 47.1's setting with SN 47.20's teaching. Updated the page's Sources/Last-updated and the glossary's Saṃyukta Āgama row. Web-verified via DILA Āgama Research Group (Anālayo) and SuttaCentral.

---

## 2026-07-30 — PDF engine: Chinese (Han) rendering support

`generate_talk_pdf.py` now renders CJK/Han characters in the note and body. The Latin/Vietnamese serif (Noto Serif) has no CJK glyphs, so Chinese silently dropped out (e.g. the curator's edited talk-16 note referencing the 無門關). Added registration of `fonts/NotoSerifSC-Regular.ttf` as a fallback face and a `_wrap_cjk()` helper that wraps runs of Han characters in `<font name="TalkCJK">…</font>` before building each Paragraph (note, body, verse, vow, callout, Q/A). Degrades to a no-op if no CJK font is present. Regenerated `output/2026-07-30-PhuocTinh-16.pdf` from the curator-edited note; 無門關 now renders and is in the text layer.

---

## 2026-07-30 — Workflow: editable PDF "Note:" box

Made the talk PDF's "Note:" box curator-editable and audience-appropriate. New `pdf-notes/` folder holds one plain-text note per talk (`pdf-notes/<talk>.txt`) plus a README; the per-talk build script (now persisted under `build/`) reads `SUMMARY` from that file, so editing the .txt and regenerating updates the PDF. New content rule: the PDF note is a clean teaching synopsis only — **no** mention of the Four Great Vows (every talk ends with them) and **no** editorial/curatorial remarks (omitted banter, folder mismatches, content flags), which stay in the wiki talk page and full-translation. Applied to talk 16: added `pdf-notes/2026-07-30-PhuocTinh-16.txt`, persisted `build/build_2026-07-30-PhuocTinh-16.py`, regenerated `output/2026-07-30-PhuocTinh-16.pdf` with the clean note. Per the curator, earlier talks (7–15) are left as-is (already distributed); the new convention applies to talk 16 and all future talks. Updated `Claude.md` (folder structure + Talk PDF format).

---

## 2026-07-30 — Dharma talk ingest: Phước Tịnh #16 (source: talks/2026-07-27-PhuocTinh-16/)

Sixth session on Trần Nhân Tông's *Pháp ngữ*, by H.T. Thích Phước Tịnh, recorded 2026-07-30. **Folder-name discrepancy:** the folder is named `2026-07-27-PhuocTinh-16`, but the recorder timestamps (20260730) and the speaker's own words ("the thirtieth of July") date the talk to **2026-07-30**, which is used for the wiki page, PDF, and index. Three clips, single transmitter TX01, chronological: MIC014 (15:03) → MIC015 (15:33) → MIC016 (16:03). Translated in full from Vietnamese; opening mic-check/volume banter cut.

Unusual for the series: rather than couplet exegesis, the session is largely a candid teaching on **monastic formation, discipline, and leadership**, anchored to the [[sung-nghiem-sermon|Sùng Nghiêm sermon]]'s Zhaozhou-dog exchange.

**New pages**:
- `wiki/talk-2026-07-30-phuoc-tinh-16.md` — talk page: karma of every act (Thầy Pháp Đệ's Christmas-prank story); the monastic-formation critique (choose the young; "choose a person to become a Buddha, not to occupy a temple"); Zhaozhou's dog + 青出於藍 ("blue from indigo," the disciple surpassing the teacher; Việt–Mỹ Zen); Buddha-nature in the arising-ceasing dharma via salt-in-water; chánh trí/chánh niệm from the *Tạp A Hàm* (Āmrapālī discourse; Jīvaka/Pasenadi framing); self-cultivation first and the four leadership qualities (trí tuệ, quyết đoán, nhẫn lực, cân bằng); two modes of leading (fiery vs. gentle) and the acrobat-pole parable; closing on impermanence and gratitude.
- `wiki/term-chanh-niem-chanh-tri.md` — dedicated term page for the sati-sampajañña pair (chánh niệm/chánh trí): definitions, the *Tạp A Hàm* vol. 24 Āmrapālī source, the salt-in-water and acrobat images, relation to quán thân and Buddha-nature.

**Pages updated**:
- Backlinks added to `tran-nhan-tong.md`, `thich-phuoc-tinh.md` (talks table + related), `writings-tran-nhan-tong.md`, `thanh-tinh-phap-than.md`, `nhu-lai-thien.md`, `truc-lam-yen-tu.md`, and `sung-nghiem-sermon.md` (its "which sessions cover which" note now records session 6 covering Zhaozhou's dog).
- `wiki/glossary.md` — added 5 terms (chánh niệm, chánh trí, niệm thân/quán thân, thanh xuất ư lam 青出於藍, pháp sinh diệt/Buddha-nature) and 4 proper names (Tạp A Hàm/Saṃyukta Āgama, Am-la/Āmrapālī, Kỳ Bà/Jīvaka, Ba Tư Nặc/Pasenadi).
- `wiki/index.md` — added talk-16 to Dharma Talks; term-chanh-niem-chanh-tri to Concepts (Vietnamese Buddhism).

**Outputs**:
- `output/2026-07-30-PhuocTinh-16.pdf` — formatted talk (10 pp.).
- `output/2026-07-30-PhuocTinh-16-full-translation.txt` — complete unedited translation.

**Editorial decisions**: the opening microphone/volume check and some banter (no teaching content) were cut from the PDF and summary; the session's sustained, frank critique of lax monastics (esp. late-ordaining elders) and the personal anecdotes (expelling a monk; smashing bowls) were kept as genuine teaching, with no individuals named, and flagged in a neutral Editorial note on the talk page.

---

## 2026-07-24 — New concept page: Thập thiện (Ten Wholesome Deeds)

Created `wiki/term-thap-thien.md` — the Ten Wholesome Deeds (十善, daśa-kuśala-karmapatha): the full body-3 / speech-4 / mind-3 list with Chinese and Vietnamese; a section on **origin** establishing that the teaching is early and pan-Buddhist (Pali *locus classicus* Sāleyyaka Sutta MN 41; Mahāyāna elaboration in the *Kinh Thập Thiện Nghiệp Đạo* 十善業道經, T600, tr. Śikṣānanda c. 700 CE) and **not** a Trúc Lâm innovation; its relation to the five precepts; and a note that Trần Nhân Tông promoted it as accessible lay ethics on his 1304 tour. Linked the glossary's Thập Thiện row to the new page, added it to index Concepts, and linked "Thập thiện" in the sermon page's History section. Web-verified (MN 41 via Access to Insight / SuttaCentral summaries; T600 via Open Buddhist University / NTI Reader; Śikṣānanda dates).

---

## 2026-07-24 — Added "History and context" to the Sùng Nghiêm sermon page

Added a **History and context** section to `wiki/sung-nghiem-sermon.md`: dates the sermon to late winter Giáp Thìn (1304) at chùa Sùng Nghiêm on Mount Chí Linh (Hải Dương); situates it in Trần Nhân Tông's post-abdication itinerant-teaching phase (1293 abdication → 1299 going-forth to Yên Tử → 1304 Thập thiện tour and conferral of lay Bodhisattva precepts on Anh Tông); explains its significance as the fullest surviving example of the Trúc Lâm founder teaching in the Linji encounter-dialogue (ngữ lục) register; and traces the textual transmission via the *Thánh Đăng Lục* (five Trần emperors; compiler uncertain; Tính Quảng preface 1750 / Tính Lãng woodblock; later Ninh Bình printing; echoed in Tam Tổ Thực Lục, Lê Mạnh Thát's Toàn Tập, Thơ văn Lý-Trần II, Thích Thanh Từ's translation). Noted caveats on the exact 1304 month and the unknown compiler. Updated Summary and Last-updated. Web-sourced (GHPGVN biography; Nguyễn Lang VNPGSL ch.12; Tạp chí Nghiên cứu Phật học; thuongchieu.net).

---

## 2026-07-24 — Added classical Chinese (Hán) to the Sùng Nghiêm sermon

Reconstructed/located the classical Chinese (Hán 漢) for the sermon couplets and added them to `wiki/sung-nghiem-sermon.md`. **Verified** Hán (from *Thơ văn Lý-Trần* tập II, 1988, via thivien.net — works *Sư đệ vấn đáp* 師弟問答 and *Hữu cú vô cú* 有句無句): the Langye exchange, the four *gia phong* couplets, the Linh Vân couplet, "killing without blinking" (通身是膽), the great-practitioner/cause-effect quatrain (口似血盆呵佛祖…), the egret/oriole exchange (…錯), and the complete nine-stanza *hữu cú vô cú* gāthā. **Canonical**: the thirty-two-marks answer is the Diamond Sūtra gāthā (若以色見我…). **Reconstructed (⟳, pending the woodblock)**: the raising-the-seat verse, the *bát tự* couplet, the cinnabar couplet, the pure-Dharmakāya / Reward-body / Transformation-body / beyond-words / cloud-and-moon verses, and the short Buddha/painted-cake (畫餅)/pit (同坑無異土)/Zhaozhou answers; the pure-Dharmakāya second line (鷓鴣斑) and a few others are flagged uncertain. Updated the page's sourcing note, Sources, and Last-updated; updated the "needs verification" flags on `talk-2026-07-16-phuoc-tinh-14.md` and `talk-2026-07-23-phuoc-tinh-15.md` to point to the now-available Hán.

---

## 2026-07-24 — New primary-text page: Sùng Nghiêm sermon

Created `wiki/sung-nghiem-sermon.md` — the full text of Trần Nhân Tông's inaugural Dharma-hall sermon (khai đường thuyết pháp) at Sùng Nghiêm Temple, Mount Chí Linh, from the *Thánh Đăng Lục* (Thích Thanh Từ translation, thuongchieu.net). This is the single source text behind talks 14 and 15. The page gives the raising-the-seat declaration and *Đổ quyên* verse, all the Q&A exchanges in source order (Buddha/Dharma/Sangha; hướng thượng; giáo ngoại biệt truyền; six penetrations; Langye; the four gia phong; Linh Vân; killing without looking back; đại tu hành/nhân quả; egret-oriole and cinnabar; pure Dharmakāya; Reward-body; Transformation-body; beyond-words; cloud-and-moon; original face; 32 marks; Buddha/Patriarch's-intent/great-meaning; Zhaozhou's dog), and the closing *hữu cú vô cú* gāthā — each verse in English, Vietnamese (Thánh Đăng Lục), and Hán-Việt. A closing section maps which exchanges each session covered and flags those not yet reached in the talks (six penetrations, Langye, Báo thân, Hóa thân, beyond-words, original face, Zhaozhou's dog, hữu cú vô cú). Classical Chinese characters deliberately not reconstructed. Backlinks added to `writings-tran-nhan-tong.md`, `tran-nhan-tong.md`, `talk-2026-07-16-phuoc-tinh-14.md`, `talk-2026-07-23-phuoc-tinh-15.md`; added to `index.md` Concepts (Vietnamese Buddhism).

---

## 2026-07-24 — Expansion: fox-kōan commentaries (term-bat-muoi-nhan-qua)

Added a **Commentaries and interpretations** section to `wiki/term-bat-muoi-nhan-qua.md` surveying the two interpretive camps of the Baizhang wild-fox kōan: (1) the non-dual "two faces of one die" reading (Wúmén's Mumonkan verse 兩采一賽; Hakuin's *inga ichinyo*; Wànsōng in the Book of Serenity; Shibayama, Aitken) — the mainstream tradition, matching the reading that *bất lạc* and *bất muội* differ only as a mental fabrication; and (2) the causality-realist reading that the two are decisively different (the *later* Dōgen's "Jinshin Inga," repudiating his own earlier "Daishugyō"; the Critical-Buddhist gloss of Hakamaya/Matsumoto), with a note placing Thích Phước Tịnh's session-5 treatment in the second camp. Updated the page's Sources and Last-updated; expanded the `index.md` description. Web-sourced (Wikipedia fox-kōan article; Steven Heine, *Shifting Shape, Shaping Text* and *Dōgen and the Kōan Tradition*; Shibayama translation via Clear Spring Zen; Judith Ragir; Book of Serenity commentary via Engage Wisdom).

---

## 2026-07-23 — Dharma talk ingest: Phước Tịnh #15 (source: talks/2026-07-23-PhuocTinh-15/)

Fifth session on Trần Nhân Tông's *Pháp ngữ*, by H.T. Thích Phước Tịnh, recorded 2026-07-23 (the speaker says "24 July" aloud; folder/recorder date 2026-07-23 used per series convention). Three transcription clips (single transmitter TX01), decoded and ordered by timestamp: MIC009 (15:04) → MIC010 (15:34) → MIC011 (16:04); treated as one continuous source. Translated in full from Vietnamese. Continues directly from session 4 (picks up the Linh Vân peach-blossom exchange) and completes the remaining couplets of Trần Nhân Tông's opening sermon at Sùng Nghiêm Temple, through "the great meaning of the Buddha-Dharma."

**New pages**:
- `wiki/talk-2026-07-23-phuoc-tinh-15.md` — talk page: the rare opportunity and surrender of ego; boldness (gan dạ đầy mình) and cutting the three layers of karma (loved ones, body, nghiệp thức); the great-cultivation/cause-and-effect exchange and the Baizhang wild-fox distinction; egret/oriole ("Lầm") and cinnabar/elixir couplets; cloud/moon paradox and "thirty blows"; the 32 marks and the Tathāgata of one's own mind; husk-and-bran / painted-cake / pit-of-earth triad; kiến tánh through the breath; biết vọng không theo. Includes a **verified** couplet table (English + Thánh Đăng Lục Vietnamese + Hán-Việt).
- `wiki/term-bat-muoi-nhan-qua.md` — dedicated term page: the wild-fox kōan pair bất muội nhân quả (不昧因果) vs. bất lạc nhân quả (不落因果).
- `wiki/term-biet-vong-khong-theo.md` — dedicated term page: Thích Thanh Từ's "know the false, don't follow" (recognition, not suppression).

**Pages updated**:
- Backlinks added to `tran-nhan-tong.md`, `thich-phuoc-tinh.md` (talks table filled in for #14 and #15), `linh-van.md`, `writings-tran-nhan-tong.md`, `nhu-lai-thien.md`, `baizhang-huaihai.md` (new wild-fox kōan section), `thich-thanh-tu.md`.
- `wiki/glossary.md` — added 12 terms (đại tu hành, nhân quả, bất lạc nhân quả, bất muội nhân quả, gan dạ đầy mình, liễu liễu thường tri, nghi tình, pháp nhãn tịnh, tịch diệt, an thân lập mạng, pháp vô sinh, phát đại nguyện); linked biết vọng không theo to its new term page; added 1 proper name (Thường Bất Khinh Bồ Tát).
- `wiki/index.md` — added talk-15 to Dharma Talks; term-bat-muoi-nhan-qua and term-biet-vong-khong-theo to Concepts (Vietnamese Buddhism).

**Outputs**:
- `output/2026-07-23-PhuocTinh-15.pdf` — formatted talk (12 pp.; title, synopsis, full re-paragraphed translation, couplets as verse blocks, page numbers).
- `output/2026-07-23-PhuocTinh-15-full-translation.txt` — complete unedited translation.

**Sourcing note**: unlike session 4, all couplets and their Hán-Việt readings for this session were **corroborated** against Thích Thanh Từ's translation of the *Thánh Đăng Lục* (Trần Nhân Tông chapter, thuongchieu.net). The classical Chinese *characters* are still deliberately not reconstructed (pending the Viện Hán Nôm woodblock / Lê Mạnh Thát edition).

**Editorial decisions**: a mid-talk equipment failure in clip 3 (no teaching content) was cut from both PDF and summary; two personal asides (the disciple-and-gift story; the note on recently deceased teachers Thầy Đắc Huyền and Cô Nhi Tịnh) were kept as part of the spoken character; a one-line reference to American politics is retained in the full translation and lightly in the PDF, flagged for optional removal.

**CLAUDE.md updated**: added a new "Paragraph structure" subsection under "Talk translation style" — the clips' arbitrary ~3-minute paragraph breaks must not be carried into the translation; re-paragraph on logical (topic/elaboration) boundaries for readability and flow, without over-correcting into a formal/academic essay.

---

## 2026-07-16 — Revision: Phước Tịnh #14 PDF (rev. 2)

Reworked `output/2026-07-16-PhuocTinh-14.pdf` per curator feedback: (1) re-paragraphed the translation to follow topic/focus shifts rather than the transcription's arbitrary breaks; (2) the environmental/political digression is now **silently elided from the PDF** (no editorial note in the public PDF; still preserved in the full-translation `.txt` and documented in the talk page's Editorial note); (3) removed the front-matter note about translation style; (4) added the six *Pháp ngữ* couplets as centered blockquotes at each exchange, in English and in the Vietnamese the speaker used. Added an **Original couplets** section to `talk-2026-07-16-phuoc-tinh-14.md` with source citations and a ⚠️ verification flag: the classical-Chinese originals (from the *Thánh Đăng Ngữ Lục*, Viện Hán Nôm A.2569/AC.604 and Lê Mạnh Thát's edition) could not be located in a reliable digitized form and were deliberately not reconstructed. Couplets corroborated via budsas.org (Thích Giác Toàn), Giác Ngộ Online (Quảng Kiến, 2024), and Nguyễn Lang, *VNPGSL* ch. 12.

---

## 2026-07-16 — Dharma talk ingest: Phước Tịnh #14 (source: talks/2026-07-16-PhuocTinh-14/)

Fourth session on Trần Nhân Tông's *Pháp ngữ*, by H.T. Thích Phước Tịnh, 2026-07-16. Three transcription clips (single transmitter TX01), decoded and ordered by timestamp: MIC003 (15:05) → MIC004 (15:35) → MIC005 (16:05); treated as one continuous source. Translated in full from Vietnamese.

**New pages**:
- `wiki/talk-2026-07-16-phuoc-tinh-14.md` — talk page: pure Dharmakāya within the defiled (poison/medicine); the knowing mind and kiến tánh; đốn ngộ vs. sequential dhyāna; yếm ly and false teachers; the four *gia phong* (family style) exchanges of past/present/future Buddhas and Trần Nhân Tông's own; Linh Vân's peach-blossom awakening in three layers (dependent origination → arising-passing → the unmoving).
- `wiki/thanh-tinh-phap-than.md` — concept page: pure Dharmakāya, tâm tuệ tri, kiến tánh, Dự lưu, hồi quang phản chiếu.
- `wiki/gia-phong.md` — concept page: family style / nếp nhà; the four exchanges; the three qualities (thi vị, tự nhiên, không quên bản hoài); yếm ly note.
- `wiki/linh-van.md` — stub: Linh Vân Chí Cần (Lingyun Zhiqin), peach-blossom awakening verse.

**Pages updated**:
- Backlinks added to `tran-nhan-tong.md`, `writings-tran-nhan-tong.md`, `truc-lam-yen-tu.md`, `nhu-lai-thien.md`.
- `wiki/glossary.md` — added 18 terms (thanh tịnh pháp thân, gia phong, kiến tánh, Dự lưu, yếm ly, hồi quang phản chiếu, vô niệm thân hành, pháp giới, thập như thị, nhân duyên/lý nhân duyên, pháp vô vi, pháp bất động, pháp đối trị, bản lai diện mục, bồ đề tâm, chư Thiên, phước điền; page link added to tâm tuệ tri); added 5 proper names (Linh Vân, Phật Nhãn Thanh Viễn, Huyền Giác, Ca Diếp/Mahākāśyapa, Huệ Năng).
- `wiki/index.md` — added talk-14 to Dharma Talks; thanh-tinh-phap-than and gia-phong to Concepts (Vietnamese Buddhism); linh-van to Historical figures.

**Outputs**:
- `output/2026-07-16-PhuocTinh-14.pdf` — formatted talk (title, synopsis, full translation, endnotes, page numbers).
- `output/2026-07-16-PhuocTinh-14-full-translation.txt` — complete unedited translation.

**Editorial decision (curator's request)**: an extended aside in the "past Buddha" section applying the "self-arising Dharma-realm" point to contemporary environmental/political topics was **omitted from the PDF and from the talk-page summary**. It is preserved in full, in context, in the full-translation `.txt` (marked `[BEGIN ASIDE]`…`[END ASIDE]`), and a neutral editorial note flags the omission in both the PDF and the talk page.

---

## 2026-07-06 — Formatting: verse line breaks

**Pages updated**: `wiki/verses-to-memorize.md` and `wiki/writings-tran-nhan-tong.md`. Changed all verse blockquotes to use two-trailing-space hard line breaks so each line renders on its own line (single-spaced) while keeping the blockquote bar. Note for future edits: preserve the two trailing spaces at the end of each verse line — an auto-formatter that strips trailing whitespace will collapse the verses back onto one line.

---

## 2026-07-06 — Update: Sùng Nghiêm verse originals added

**Pages updated**: `wiki/writings-tran-nhan-tong.md` and `wiki/verses-to-memorize.md`. Added the original **classical Chinese** text, tone-marked pinyin, and Hán-Việt reading of Trần Nhân Tông's Sùng Nghiêm Pagoda four-line verse (身如呼吸鼻中氣…), which previously appeared in English only. Added it as entry #3 on `verses-to-memorize.md` with full literary-style / author / context notes, flagging that the verse is in literary Chinese (a *thất ngôn tứ tuyệt*) unlike his two Chữ Nôm poems. Cross-links added between the two pages.

**Index updated**: verses-to-memorize description now lists the third verse.

**Primary source**: Thích Nhất Hạnh, *Việt Nam Phật Giáo Sử Luận*, ch. 12 (langmai.org); confirms Hán original and Vietnamese rendering.

---

## 2026-07-06 — New page: writings-tran-nhan-tong

**New page**: `wiki/writings-tran-nhan-tong.md` — consolidated reference to Trần Nhân Tông's major surviving works, gathering material previously split across [[tran-nhan-tong]] and [[truc-lam-texts]]. Covers: (1) *Cư Trần Lạc Đạo Phú* (居塵樂道賦), the 11-section Chữ Nôm rhapsody with its closing gāthā; (2) *Đắc Thú Lâm Tuyền Thành Đạo Ca*, the Yên Tử ascetic-life Chữ Nôm poem; (3) *Pháp Ngữ*, with the Sùng Nghiêm four-line verse and the Three Jewels dialogue; (4) *Hành Trạng*, the posthumous biography. Includes the Ming-invasion caveat on textual loss and a scope note on his Chinese-language poetry and his editorship of Tuệ Trung's *Ngữ Lục*.

**Backlinks added**: `tran-nhan-tong.md` (pointer + related pages); `truc-lam-texts.md` (section pointer).

**Index updated**: added writings-tran-nhan-tong to Concepts (Vietnamese Buddhism).

**Primary sources**: raw/TrucLamThienSectInLate20thCentury.pdf; talks/2026-05-22-PhuocTinh13/; raw/20260522-PhuocTinh-13 copy.pdf; thivien.net.

---

## 2026-07-06 — New page: verses-to-memorize

**New page**: `wiki/verses-to-memorize.md` — an anthology of short verses for recitation, calligraphy practice, and memorization, designed to grow as more are uncovered. Each entry gives classical Chinese, tone-marked pinyin, Sino-Vietnamese (Hán-Việt), a Vietnamese poetic rendering, an English translation, and notes on literary style, author, and context. Initial two entries: (1) Từ Đạo Hạnh's *Hữu Không* verse (作有塵沙有…), the five-character quatrain recited by Thích Phước Tịnh in [[talk-2026-05-07-phuoc-tinh-9]] as a verse to memorize; (2) Trần Nhân Tông's closing gāthā of the *Cư Trần Lạc Đạo Phú* (居塵樂道且隨緣…), a seven-character quatrain sealing the Chữ Nôm poem.

**Backlinks added**: `tu-dao-hanh.md` (verse pointer + related pages); `tran-nhan-tong.md` (related pages).

**Glossary updated**: added verse/gāthā (偈 / kệ), following conditions (隨緣 / tùy duyên), no-mind before circumstances (對境無心 / đối cảnh vô tâm), moon in water (水月 / thủy nguyệt).

**Index updated**: added verses-to-memorize to Concepts (Vietnamese Buddhism).

**Note on discrepancy**: [[ly-tran-chan-poetry]] records a distinct Chinese poem titled 〈居塵樂道〉 sharing the same opening line but continuing differently; flagged on the new page as a separate piece, not the *phú*'s closing kệ.

**Primary sources**: talks/2026-05-07-PhuocTinh-9/; raw/20260507-PhuocTin-9.pdf; thivien.net ("Kệ vân 偈云"); *Thiền Uyển Tập Anh* (Từ Đạo Hạnh verse).

---

## 2026-06-20 — New page: bailin-temple

**New page**: `wiki/bailin-temple.md` — comprehensive page on Bailin Chan Temple (柏林禅寺), Zhaoxian, Hebei. Covers: founding (~3rd c. CE as Guanyin Temple); Yuan dynasty naming; Zhao Zhou Congshen (趙州從諗, 778–897) and his key koans (Mu, cypress tree, wash your bowl, go drink tea); Cultural Revolution destruction; 1988 restoration under Jinghui; institutional programs (Hebei Chan Research Institute 1993, Hebei Buddhist College 1998, annual Life Chan Summer Camps). Full section on Jinghui's biography and his five-school transmission from Xu Yun in 1952. Section on dharma heirs: Minghai (b. 1968, Bailin abbot since 2004), Mingzang (b. 1967, ordained 1995, transmission 1999), Yinshun (b. 1974, Shenzhen Hongfa Temple), and Willigis Jäger/常真 (2009 transmission to Germany's Benediktushof — first formal entry of Chinese Chan transmission into Europe). Lineage chart (2002) described. Notable structures listed.

**Index updated**: added bailin-temple to Temples table.

**Primary sources**: bailinsi.net (official temple website); Four Ancestors Temple biography of Jinghui (hmszs.org); lineage chart photo; web searches for dharma heirs (2025–2026).

---

## 2026-06-13 — New pages: nhu-lai-thien and thao-duong-school

**New page**: `wiki/nhu-lai-thien.md` — standalone treatment of Như Lai thiền (如來禪) vs. Tổ sư thiền (祖師禪); origin of terms (Yangshan Huiji, 840–916); tathāgatagarbha doctrinal basis; the ladder/leap contrast; spectrum from strongly Tổ sư thiền (Linji koan) to strongly Như Lai thiền (Huayan Chan, Thảo Đường); Trúc Lâm's explicit positioning; phản quan grounded in Śūraṅgama; thiền giáo đồng hành; comparison table with Zongmi's synthesis.

**New page**: `wiki/thao-duong-school.md` — Thảo Đường school (草堂禪派), founded 1069 CE; capture narrative (prisoner of war from Cham campaign); Yunmen school lineage via Xuedou Chongxian (compiler of the Blue Cliff Record koans; home temple = [[xuedou-monastery]]); court/intellectual character; 19 practitioners across 6 generations including Kings Lý Thánh Tông, Lý Anh Tông, Lý Cao Tông; literary-poetic and Confucian-Buddhist synthesis orientation; why it lacked monastic infrastructure; contribution of Như Lai thiền element to Trúc Lâm synthesis.

**Backlinks added**: hongzhou-school.md (section pointer to [[nhu-lai-thien]]); truc-lam-yen-tu.md (lineage entry and related pages); tran-nhan-tong.md (three-lineage synthesis); zongmi.md (related pages).

**Primary source**: Thích Nhất Hạnh, *Việt Nam Phật Giáo Sử Luận*, Chapter 7 (langmai.org).

---

## 2026-06-13 — New page: zongmi

**New page**: `wiki/zongmi.md` — Guifeng Zongmi (圭峰宗密, 780–841); dual patriarchal status (5th Heze Chan patriarch + 5th Huayan patriarch); biography (Sichuan birth, Perfect Enlightenment awakening age 24, Chengguan transmission 812, Guifeng retreat 821, court summons 828, Sweet Dew Incident 835, death in zazen 841); major works (Chan Prolegomenon, Inquiry into Origin of Humanity, Commentary on Perfect Enlightenment); classification of Chan into three types (Northern/false, Hongzhou/true-but-antinomian, Heze/aware-emptiness); sudden enlightenment + gradual cultivation framework with water/waves metaphor; integration of three teachings (Confucianism, Taoism, Buddhism); historical influence on Korean Seon (Bojo Jinul) and Dali Kingdom; structural comparison with Trúc Lâm.

**Index**: moved `zongmi` from stubs to Concepts table.

---

## 2026-06-12 — New page: dali-chan

**New page**: `wiki/dali-chan.md` — Dali Kingdom Buddhism; nine monk-kings; Azhaliism (esoteric, Bai people); Chan via Sichuan/Heze school (Shenhui, Zongmi); Huayan synthesis; Chongsheng Temple and Three Pagodas; Fanxiang juan; modern 2005 reconstruction.

**Key source**: Megan Bryson, "Southwestern Chan: Lineage in Texts and Art of the Dali Kingdom (937–1253)" — identifies Heze school/Zongmi as the Chan lineage in the Fanxiang juan.

---

## 2026-06-12 — New page: chan-geographic-history

**New page**: `wiki/chan-geographic-history.md` — synthesis page tracing Chan's institutional geography across five phases: patriarchal southward migration (Henan→Guangdong), Tang interior flowering (Jiangxi/Hunan, Five Houses), Song coastal institutionalization (Zhejiang, Five Mountains, maritime transmission), Yuan–Ming continuation and overseas export, and modern dispersal. Draws on existing wiki pages; no new external sources.

---

## 2026-06-12 — New page: four-sacred-buddhist-mountains

**New page**: `wiki/four-sacred-buddhist-mountains.md` — created from research; covers all four mountains with scriptural basis, individual timelines, and the group's formation history (Wanli period / Kangxi consensus). Includes cosmological table and Chan connections note.

**Sources consulted**: holymtn.com sacred mountains article; Wikipedia/Kim Gyo-gak; Wikipedia/Samantabhadra; WebSearch summaries on Wanli-period group formation and Emei scriptural basis.

---

## 2026-06-11 — Ingest: Taitaku Sensei's China Travel Diary (2001)

**Source**: raw/Taitaku Sensei's China Travel Diary.md — Taitaku Patricia Phelan, October 2001; temples visited: Jingshan, Guoqing (Tiantai), Xuedou Mountain, Putuo Shan, Ayuwang, Tiantong

**New pages**:
- `wiki/jingshan-temple.md` — History (founded 745 CE; First of Five Mountains; Dahui Zonggao abbot 1137–1163; kanhua Chan; burning of Blue Cliff Record; Rujing as abbot before Tiantong; Dōgen practice 5 months c.1223); tea ceremony connection; 2001 state (8 monks, Abbot Ding Kong, teaching quote, Dōgen zendo site)
- `wiki/putuo-shan.md` — Guanyin sacred island; Three Great Temples (Puji, Fayu, Huiji); pilgrimage route; Yinguang and Hongyi at Fayu; three sacred dates; visitor information; 2001 community notes
- `wiki/xuedou-monastery.md` — Xuedou Chongxian and Blue Cliff Record; Budai/Maitreya connection; 56.74m Maitreya statue (2008); 2001 state (40+ practitioners, 37-year-old abbot); mountain scenery and visitor notes

**Updated pages**:
- `wiki/tiantong-temple.md` — Added "Practice community (2001)" section: ~100 monks, Rinzai majority, both Rinzai and Soto teachers, sesshin 11 days/3 weeks/7 weeks, 4 zendos, Dōgen altar, daily schedule; updated sources
- `wiki/rujing.md` — Added Jingshan abbacy before Tiantong; Dōgen's 5 months at Jingshan before Tiantong; added [[jingshan-temple]] and [[tiantong-temple]] to related pages
- `wiki/index.md` — Added jingshan-temple, putuo-shan, xuedou-monastery; updated tiantong-temple description

---

## 2026-06-11 — New page: Tiantong Temple

**Source**: Web research (Wikipedia: Tiantong Temple, Hongzhi Zhengjue, Rujing, Miyun Yuanwu, Tiantong Zongjue; Jiang Wu 2008 via Wikipedia)

**New pages**:
- `wiki/tiantong-temple.md` — Full historical page; covers founding (300 CE, Yixing), Song Caodong peak (Hongzhi Zhengjue 1129–1157; silent illumination; *Book of Equanimity*; Rujing 1163–1228; Dōgen transmission 1227), Ming Linji restoration (Miyun Yuanwu 1638–1642; 1,500 community; Ōbaku and Vietnamese Thiền ancestry), Yuan Ying abbacy 1930–36, Cultural Revolution damage, 1983 National Key Buddhist Temple. Modern practice program and current abbot unconfirmed — flagged for further research.

**Updated pages**:
- `wiki/chan-training-centers-china.md` — Expanded Tiantong paragraph in "Historical anchor sites" section with link to new page and key historical figures (Hongzhi, Miyun, dual lineage history)
- `wiki/index.md` — Added tiantong-temple entry in Concepts table

---

## 2026-06-11 — New page: Yuquan Monastery; update chan-training-centers-china

**New pages created:**
- `wiki/yuquan-monastery.md` — Yuquan Monastery (玉泉寺), Dangyang, Hubei; ancestral Tiantai founding site under Zhiyi (592 CE); Northern Chan under Shenxiu (676 CE); *Records of the Transmission of the Lamp* compiled here (1004 CE); Iron Pagoda 1061 CE; modern retreat program launched ~2017 by Abbot Daowei; Daowei's cross-traditional formation (Xuefeng Chan tonsure; Japanese PhD; Theravada practice under U Pandita); 700+ applicants per session; free 7-day silent zhiguan-based retreat

**Updated:**
- `wiki/chan-training-centers-china.md` — added Yuquan Monastery section under "New lineage foundations"; expanded conclusion to frame both Donghua and Yuquan as a broader generational pattern of cross-traditional abbot formation at historically significant mainland sites; added [[yuquan-monastery]] to related pages
- `wiki/index.md` — added [[yuquan-monastery]] to Concepts; updated [[chan-training-centers-china]] description

**Sources**: Buddhistdoor Global (Guoying Stacy Zhang, October 2018); Grokipedia (Yuquan Temple Dangyang); Wikipedia (Yuquan Temple Dangyang); web search on Jiang et al. 2018 and mainland retreat landscape

---

## 2026-06-11 — Ingest: DongHuaChanRetreatExperience.pdf

**Source**: Yao-Chin Wang, Po-Ju Chen, Huiming Shi, and Wanxing Shi, "Travel for mindfulness through Zen retreat experience: A case study at Donghua Zen Temple," *Tourism Management* 83 (2021) 104211. DOI: https://doi.org/10.1016/j.tourman.2020.104211. Peer-reviewed academic paper co-authored by Master Wanxing himself; studies 520 retreat participants across 40 sessions (2014–2018).

**Updated:**
- `wiki/donghua-chan.md` — significant expansion:
  - **Historical correction**: two-destruction narrative clarified (Sui dynasty war 581–618; Huineng rebuilt and renamed; second destruction at Ming-Qing transition c. 1644); added Zhiyao Sanzang's dates (463–656 CE)
  - **New section**: Seven-day retreat program (first session June 24–30, 2014; 10 sessions/year; 40 participants; gender-separated; free; 4:30am–9:40pm)
  - **New section**: Distinctive meditation practices — (1) three adjustments (body/breath/thought) with Qi circulation; (2) seven-section moving meditation (動功) with names of all seven sections; (3) Three-Character Mantra Om/Ga/Hum (嗡嘎吽), mouth closed
  - **Expanded**: Mingxin/jianxing (明心/見性) teaching framework as formal two-phase sequential model; 10-character condensed teaching
  - **Updated**: Publications table with Chinese titles and publisher details (five books)
  - **Expanded**: International presence — Venerable Huiming Shi's credentials and 2016 founding of Donghua Chan Meditation Association USA; Vietnamese endorsement from Thich Minh Tinh; academic co-authorship by Wanxing
- `wiki/glossary.md` — added: 明心 (míngxīn), 見性 (jiànxìng), 動功 (dòng gōng)

---

## 2026-06-11 — New page: Donghua Chan and Master Wanxing

**New pages created:**
- `wiki/donghua-chan.md` — Donghua Chan (東華禪) and Master Wanxing (萬行法師, b. 1971); Donghua Chan Monastery on Donghua Mountain, Wengyuan County, Shaoguan, Guangdong; original site founded 502 CE by Indian monk Zhiyao Sanzang; associated with Sixth Patriarch Huineng's southward journey (661 CE); destroyed in Ming/Qing; rebuilt 2000–2008 by Wanxing; Wanxing's three-seclusion biography (Fujian → Tibet/La Meng → Huineng's cave); cross-traditional transmission (Chan + Tibetan Vajrayana); founded Donghua Chan as a new named lineage; 農禪並重 model; 13 books; strong international outreach; fully bilingual website and YouTube channel

**Updated:**
- `wiki/chan-training-centers-china.md` — added Donghua Chan section under new "New lineage foundations" heading; updated conclusion to include Donghua as a fourth trajectory
- `wiki/index.md` — added [[donghua-chan]] to Concepts; updated [[chan-training-centers-china]] description

**Sources**: masterwanxing.com; baike.baidu.com (東華禪寺, 釋萬行)

---

## 2026-06-11 — New page: Active Chan training centers in mainland China

**New pages created:**
- `wiki/chan-training-centers-china.md` — Overview of the most active Chan training monasteries in contemporary mainland China; organized into: practice monasteries (Gaomin, Zhenru, Bailin); monastic training academies (Guanghua Putian, Longquan Beijing); historical anchor sites (Tiantong, Nanhua); Taiwan parallel (Dharma Drum, Chung Tai, Fo Guang Shan); structural constraints (state supervision, demographic gap, opacity of transmission). Central argument: nearly all active mainland Chan lineages trace through Xu Yun.

**Updated:**
- `wiki/index.md` — added [[chan-training-centers-china]] to Concepts

**Sources**: web research — buddhistdoor.net (Zhenru retreat account, Lion Hut article); bumblebuddhist.wordpress.com (Bailin Temple / Minghai interview 2013); globaleast.org (Bailin Temple history); en.wikipedia.org (Gaomin, Zhenru, Guanghua, Tiantong)

---

## 2026-06-11 — New pages: Huangshan temples and Guanyin Chan Temple

**New pages created:**
- `wiki/huangshan-temples.md` — Buddhist temples of Yellow Mountain (黃山), Anhui; four great monasteries (Cuiwei 翠微寺 founded 883 CE by Indian monk Bao Xilai, Ciguang 慈光閣 built 1606 by Pumen, Xiangfu 祥符寺, Yungu 雲谷寺 built 1610); Buddhism introduced Southern Dynasties period; 64 temples by Yuan dynasty; note on Jiuhua Mountain (九華山, ~90km north) as the active practice center of the region with ~3,000 resident monks/nuns
- `wiki/guanyin-chan-temple.md` — Gu Guanyin Chan Temple (古觀音禪寺), Zhongnan Mountains, 30km south of Xi'an; early Tang dynasty; located between Caotang Temple (Three Treatises school) and Jingye Temple (Vinaya school); Cultural Revolution disruption, restored 1990s; abbot Master Wu Xuan (met at Zhenru Temple 2013); 1400-year-old ginkgo tree; gateway to Xu Yun's Lion Hut (獅子茅棚); full account of Lion Hut: built 1900, samadhi episode 1901–1902, currently active hermitage with resident monks; 2+ hour climb from temple

**Updated:**
- `wiki/index.md` — added [[huangshan-temples]] to Sacred Mountains, [[guanyin-chan-temple]] to Temples; added stub entries for `jiuhua-mountain`, `jingye-temple`, `zhongnan-mountains`

**Sources**: web research — huangshantourguide.com; zh.wikipedia.org (Yungu Temple, Cuiwei Temple); en.wikipedia.org (Guanyin Ancient Temple); chinaxiantour.com (Guanyin Chan Temple); buddhistdoor.net ("The Lion Hut of Empty Cloud," Eric Johns, 2016); en.wikipedia.org (Mount Jiuhua)

---

## 2026-06-08 — PDF update: Chánh Giác Rains Retreat 2026

- **Updated**: `output/chanh-giac-monastery-rains-retreat-2026.pdf`
- **Change**: Speaker attribution corrected from "unnamed monk at Chánh Giác monastery" to **Thích Thông Phương, Thiền Viện Chánh Giác**
- Also switched font to DejaVu Serif for full Vietnamese Unicode support

---

## 2026-06-08 — Ingest: Lý-Trần Chan Poetry essay (raw/03_釋醒覺_越南李陳時代禪詩的意境.pdf)

**Source**: 釋醒覺 (Thích Tỉnh Giác / Ven. Xǐngjué), "越南李陳時代禪詩的意境" (*The Imagery and Meaning of Vietnamese Lý-Trần Chan Poetry*), National Taiwan Normal University PhD scholarship essay, circa 2015. Primary anthology cited: 《李陳詩文》(1977–1989); also 《禪苑集英》(1337).

**Pages created**:
- `wiki/ly-tran-chan-poetry.md` — source summary page: historical context, major poets with Chinese-text verses and translations (Khương Việt, Vạn Hạnh, Mãn Giác, Từ Đạo Hạnh, Tuệ Trung, Trần Thánh Tông, Trần Nhân Tông, Pháp Loa); five thematic chapters; key terms table
- `wiki/van-hanh.md` — person page: Vạn Hạnh (萬行禪師, 938–1025); Vinītaruci lineage; royal adviser; "kingmaker" of Lý dynasty; 〈示弟子〉 parinirvana verse with full Chinese text and commentary
- `wiki/man-giac.md` — person page: Mãn Giác (滿覺禪師, 1052–1096); Vô Ngôn Thông lineage; 〈告疾示眾〉 plum blossom verse with full Chinese text and line-by-line commentary

**Pages updated**:
- `wiki/phap-loa.md` — added parinirvana verse section: 〈示寂〉 with full Chinese text (萬緣截斷一身閑…) and commentary on 萬緣截斷, 夢幻間, 珍重, 那邊風月更還寬; updated Sources and Last updated
- `wiki/tue-trung-thuong-si.md` — added "Verses with Chinese text" section: six poems with Chinese text, translations, and commentary (〈放狂吟〉, 〈凡聖不異〉, 〈示眾〉, 〈安定時節〉, 〈示學〉, 〈生死閑而已〉, plus untitled solitude verse); note on "deep gibbon" variant; updated Sources and Last updated
- `wiki/index.md` — added [[van-hanh]] and [[man-giac]] to Historical figures (Vietnamese Buddhism); added [[ly-tran-chan-poetry]] to Concepts (Vietnamese Buddhism); updated [[phap-loa]] description; updated khuong-viet stub note

---

## 2026-06-08 — New person page: Thích Thông Phương

**Pages created**:
- `wiki/thich-thong-phuong.md` — person page; abbot of Chánh Giác (Tiền Giang), Trúc Lâm Đà Lạt, and Yên Tử monasteries; senior Trúc Lâm disciple; full summary of his 2026 Rains Retreat teaching addresses (thieving mind, pure knowing, return to self-nature, contemplating death)

**Pages updated**:
- `wiki/truc-lam-monasteries.md` — Chánh Giác entry updated to name Thích Thông Phương as abbot and note the two raw source files; Sources and Last updated fields updated
- `wiki/index.md` — added [[thich-thong-phuong]] to People (Vietnamese Buddhism) table

**Sources**: raw/Hòa Thượng Chánh Giác Khai thị đầu Hạ 2026.docx; raw/LỜI HÒA THƯỢNG DẠY AN CƯ TV CHÁNH GIÁC 2026.docx

---

## 2026-06-07 — New page: Trúc Lâm foundational and reference texts

**Pages created**:
- `wiki/truc-lam-texts.md` — reference page cataloging 13th-century Trúc Lâm foundational texts (Trần Nhân Tông's Pháp ngữ, Cư Trần Lạc Đạo, Đắc Thú Lâm Tuyền Thành Đạo Ca, Hành Trạng; Tuệ Trung's Ngữ Lục; Trần Thái Tông's Khóa Hư Lục; Trần Thánh Tông's deathbed verse), canonical sūtras central to Trúc Lâm teaching (Heart, Laṅkāvatāra, Platform, Diamond, Vimalakīrti, Śrīmālādevī, Śūraṅgama, Lotus), Chan collections (Blue Cliff Record, Đại Huệ Ngữ Lục, Xu Yun's Tham Thiền Yếu Chỉ), and Thích Thanh Từ's own writings (Thiền Tông Việt Nam Cuối Thế Kỷ 20, Ba Vấn Đề Trọng Đại, Trọn Một Đời Tôi, Xuân Trong Cửa Thiền, sutra translations); designed as a living page to expand with new sources

**Pages updated**:
- `wiki/index.md` — added [[truc-lam-texts]] to Concepts (Vietnamese Buddhism) table

**Sources drawn on**: raw/TrucLamThienSectInLate20thCentury.pdf; raw/tuetrungthuongsi.pdf; talks/2026-04-23 through talks/2026-05-22 (Thích Phước Tịnh series); raw/20260507-PhuocTin-9.pdf; raw/20260514-PhuocTinh-10.pdf; raw/20260521-PhuocTinh-12 copy.pdf; raw/20260522-PhuocTinh-13 copy.pdf

---

## 2026-06-03 — Initial ingest: Gaomin Temple

**Source type**: Web sources (no raw file; sources retrieved via web search)

**Sources consulted**:
- https://en.wikipedia.org/wiki/Gaomin_Temple
- https://dmcb.dila.edu.tw/dmcb/Gaomin_si_高旻寺
- https://peacelilysite.com/2022/09/21/gaomin-temple-one-of-the-greatest-zen-temples-in-china/
- https://govt.chinadaily.com.cn/s/201803/15/WS5b786e7e498e855160e8e7ce/gaomin-temple.html
- https://baike.baidu.com/item/高旻寺/2698439
- https://www.chinanews.com.cn/m/cul/2015/06-23/7360913.shtml

**Pages created**:
- `wiki/gaomin-temple.md` — main temple page covering history, location, Chan identity, abbots
- `wiki/laiguo.md` — abbot 1915–1950, major Chan restorer
- `wiki/delin.md` — abbot c. 1985–2005, post-Cultural Revolution rebuilder
- `wiki/wenlong.md` — current abbot since 2005
- `wiki/index.md` — table of contents (new wiki)
- `wiki/log.md` — this file

**Stub pages flagged**: `xu-yun`, `jinshan-temple`

---

## 2026-06-03 — Ingest: Chan Qi retreat sources

**Source type**: Web sources

**Sources consulted**:
- https://www.fobao.cn/news/show-23918.html — 2023 national winter Chan qi directory (27 temples)
- http://zenmonk.cn/wssc.htm — 云水志 Chan retreat announcements database (2012–2017)

**Pages created**:
- `wiki/chan-qi.md` — concept page covering Chan qi format, national landscape, Gaomin's annual schedule, historical practice under Laiguo, and note on Puhuasi (unverified 100-day retreat)

**Pages updated**:
- `wiki/gaomin-temple.md` — added Annual Chan Qi Retreat section; added new sources to header
- `wiki/index.md` — added Concepts table; added stubs for `puhua-temple` and `wutai-mountain`

**Stub pages flagged**: `puhua-temple`, `wutai-mountain`

**Pending**: 100-day Chan qi schedule from Puhuasi (raw document to be added by user)

---

## 2026-06-03 — Ingest: Raw schedule documents

**Source type**: Primary documents (photos/PDFs in raw/)

**Sources ingested**:
- `raw/GaoMinTemple - 禅七 schedule.pdf` — per-period breakdown of Gaomin Chan qi schedule (ZenMonk.cn)
- `raw/PuHuaSi-禅七 时间表.pdf` — Puhua Chan Temple 2024 summer Chan qi daily timetable
- `raw/ChanQi schedule - PuHua Si.JPG` — photo of same Puhua schedule (backup)

**Key findings**:
- Temple name confirmed as 普化禅寺 (化, not 华) from temple's own document
- Puhua IS a Chan temple (禅寺), not Pure Land as previously assumed
- 2024 retreat was a summer (夏季) retreat — unusual; likely coincides with 结夏安居 rains retreat (~91 days + prep/closing ≈ 100 days)
- Puhua's schedule structure closely mirrors Gaomin's, suggesting shared lineage or direct institutional connection
- Total sitting: Gaomin ~7–7.5h, Puhua 8h 10m

**Pages created**:
- `wiki/puhua-chan-temple.md` — temple page with full 2024 schedule transcription
- `wiki/chan-qi-schedule-comparison.md` — detailed comparison of Gaomin and Puhua schedules

**Pages updated**:
- `wiki/chan-qi.md` — Puhuasi note updated (confirmed Chan temple)
- `wiki/index.md` — added Puhua Chan Temple to Temples table; added comparison page to Concepts

**Stub pages flagged**: `wutai-mountain`, `miaosheng`

---

## 2026-06-03 — Update: Photo evidence from Wutai Mountain visit

**Source type**: Primary photos in raw/

**Files**:
- `raw/IMG_3322.jpg` — Wutai Mountain scenic area map sign; confirms official temple name is 普化寺
- `raw/IMG_3802.jpg` — Photo of Miaosheng reading; ochre robes; book title appears to include 太虚
- `raw/IMG_3386.jpg` — Miaosheng's handwritten inscription, dated 2024.5.31; cursive script; signed 妙生
- `raw/c90da70ba30470d2777757cf5af49283.jpg` — Miaosheng calligraphy 志存高远, signed 普化山 妙生寿 with red seal

**Key findings**:
- Temple name definitively 普化寺 (化 confirmed, not 华)
- Miaosheng's name character definitively 妙生 (not 妙胜)
- Temple confirmed as multi-denominational from firsthand visitor observation
- Miaosheng confirmed as calligrapher; possible interest in Taixu (needs verification)

**Pages updated**:
- `wiki/puhua-chan-temple.md` — corrected name, multi-denominational section, updated personnel section
- `wiki/index.md` — updated Puhua entry; moved miaosheng from stubs to People table

**Pages created**:
- `wiki/miaosheng.md` — initial page with confirmed details

**Pending**: Full transcription of 2024.5.31 inscription (IMG_3386.jpg)

---

## 2026-06-03 — Ingest: Xu Yun

**Source type**: Web sources

**Sources consulted**:
- https://en.wikipedia.org/wiki/Xuyun
- https://www.newworldencyclopedia.org/entry/Hsu_Yun
- https://www2.buddhistdoor.net/features/the-legacy-of-chan-master-xu-yun-1840-1959
- https://zh.wikipedia.org/zh-hans/释虚云

**Pages created**:
- `wiki/xu-yun.md` — initial stub covering biography, awakening at Gaomin, five lineages, major temple restorations, key disciples, research gaps

**Pages updated**:
- `wiki/index.md` — added Xu Yun to People table; replaced xu-yun stub with zhenru-temple and nanhua-temple stubs

**Research status**: Marked as initial stub; further research planned by user

**Stub pages flagged**: `nanhua-temple`

---

## 2026-06-03 — Ingest: Rujing stupa at Jingci Temple

**Source type**: Primary photos (raw/) + web sources

**Files**:
- `raw/IMG_4587.jpg` — full view of stupa pavilion; left pillar reads 宋祖師徒子徒孫敬立
- `raw/IMG_4587_jpg.jpg` — close-up of stupa inscription: 如淨禪師之塔

**Pages created**:
- `wiki/rujing.md` — Tiantong Rujing (1163–1228); Caodong master; teacher of Dōgen; stupa confirmed at Jingci Temple; lineage fluidity discussion

**Pages updated**:
- `wiki/zhenru-temple.md` — lineage fluidity note updated with confirmed Rujing/Jingci details
- `wiki/index.md` — added Historical figures table with Rujing; added jingci-temple stub

**Stub pages flagged**: `nanhua-temple`, `jingci-temple`

---

## 2026-06-03 — Ingest: Jingci Temple

**Source type**: Primary photos (raw/) + web sources

**Files**:
- `raw/IMG_4574_jpg.jpg` — meditation hall Surangama Sutra inscription; 9 columns × 6 chars, read right-to-left in 5-char phrases
- `raw/IMG_4587.jpg`, `raw/IMG_4587_jpg.jpg` — Rujing stupa (carried over from Rujing ingest)

**Pages created**:
- `wiki/jingci-temple.md` — history from 954 AD; Song Five Mountains; Rujing stupa; full Surangama verse transcription, translation, and context

**Pages updated**:
- `wiki/index.md` — Jingci Temple moved from stubs to Temples table

**Stub pages flagged**: `nanhua-temple`

---

## 2026-06-03 — Ingest: Meditation Hall Quotation (Jingci Temple)

**Source type**: Primary document (raw/)

**Files**:
- `raw/MeditationHallQuotation.pdf` — article by Erik Blume (April 30, 2025) analyzing the Surangama Sutra verse displayed in Jingci Temple's meditation hall; includes verse identification, line-by-line translation, AI translation error analysis, and sutra textual history
- `raw/MeditationHallQuotation.pages` — original Pages source file (same content)

**Key findings**:
- The verse is 10 lines of 5-character phrases from Surangama Sutra Ch. 6, p. 306 (word for word identical to original)
- Calligrapher wrapped at 6 characters per column (right to left), causing AI to misread phrase structure and reading direction
- Surangama Sutra has no Sanskrit/Pali original; transmitted via 705 CE Chinese translation by Paramiti, FangYong, and Mikāśyapa
- Manjusri recommends Guanyin's hearing method as most accessible because hearing never turns off

**Pages created**:
- `wiki/meditation-hall-quotation.md` — full verse, line-by-line translation, AI error analysis, practice context
- `wiki/surangama-sutra.md` — sutra overview, textual history, Chapter 6 structure, Guanyin's method

**Pages updated**:
- `wiki/jingci-temple.md` — meditation hall section condensed to summary with links to new pages
- `wiki/index.md` — added both new pages to Concepts table

---

## 2026-06-03 — Ingest: Zhenru Chan Temple

**Source type**: Web sources

**Sources consulted**:
- https://en.wikipedia.org/wiki/Zhenru_Temple_(Jiangxi)
- https://baike.baidu.com/item/真如禅寺/3109760
- https://gs.ctrip.com/html5/you/sight/yongxiu1848/67912.html
- https://www.trip.com/trains/china/route/shanghai-to-jiujiang/

**Pages created**:
- `wiki/zhenru-temple.md` — history from Tang dynasty to present, Xu Yun connection, 农禅并重 tradition, annual Chan qi, Miaosheng's 2025 visit, travel directions from Shanghai

**Pages updated**:
- `wiki/index.md` — added Zhenru Temple to Temples table; removed from stubs

**Stub pages flagged**: `nanhua-temple`

---

## 2026-06-04 — Tooling: PDF generation script

**File added**: `generate_talk_pdf.py` — reusable Python script for generating
formatted Dharma talk PDFs. Modeled on the InDesign layout of the Phước Tịnh
series (raw/20260521-PhuocTinh-12 copy.pdf). Reproduces: centered title block
(speaker / series / location / date), bordered italic summary note box, justified
body text with inline Vietnamese terms, indented verse formatting, centered
closing vows, and bottom page numbers.

Uses reportlab with Unicode font auto-detection. On macOS: looks for Noto Serif
in a local `fonts/` subfolder or `~/Library/Fonts/`. On Linux: uses DejaVu Serif
or Liberation Serif. Run `python3 generate_talk_pdf.py --setup-fonts` to download
Noto Serif automatically.

**Usage**: Edit SPEAKER / SERIES / LOCATION / DATE / SUMMARY / BODY at the bottom
of the script, then run `python3 generate_talk_pdf.py`. Output goes to `output/`.

---

## 2026-06-05 — Setup: Multilingual glossary

**Purpose**: Centralized cross-language term reference for Buddhist technical vocabulary appearing in sources (Chinese, Vietnamese, Sanskrit, Pali).

**Pages created**:
- `wiki/glossary.md` — two tables: (1) main term table with columns English | Sanskrit | Pali | Chinese | Pinyin | Vietnamese | Page; (2) proper names table with Chinese/Pinyin/Vietnamese forms. Seeded with ~40 terms from existing wiki pages.

**Files updated**:
- `CLAUDE.md` — added glossary update as step 6 of the ingest workflow and step 6 of the Dharma talk ingest workflow; added Glossary section to the Language section specifying column format and conventions; added pinyin requirement to terminology parentheticals
- `wiki/index.md` — added glossary to Concepts table

**Terms needing follow-up** (equivalents not yet confirmed):
- *chủ nhân tu* (Vietnamese "seed of practice") — Sanskrit/Chinese equivalent unknown
- *thông tuệ* (Vietnamese "sharp understanding") — Chinese equivalent not confirmed

---

## 2026-06-05 — Ingest: Buddhist Translators (sutrasmantras.info)

**Source**: raw/Buddhist translators.md (Obsidian web clip of sutrasmantras.info/translators; site last updated 09/2016; primary sources: Wikipedia and *Foguang dacidian* 佛光大辭典, 7 vols.)

**Pages created**:
- `wiki/buddhist-translators.md` — source summary; overview of all 26 translators with notes on key themes and the two "four great translators" lists
- `wiki/an-shigao.md` — Parthian prince; first systematic translator; introduced ānāpāna meditation to China (148 CE)
- `wiki/kumarajiva.md` — one of the four great translators; Diamond, Heart, Lotus, Vimalakīrti Sūtras; tongue survived cremation
- `wiki/vinitaruci.md` — Indian monk; received Mind Seal from Chan patriarch Sengcan; founded first Chan school in Vietnam (580 CE); 600+ year lineage

**Pages updated**:
- `wiki/truc-lam-yen-tu.md` — added section on earlier Vietnamese Chan lineages (Vinītaruci, Vô Ngôn Thông, Thảo Đường) as predecessor context for Trúc Lâm
- `wiki/surangama-sutra.md` — updated Pramiti description with fuller account; added link to buddhist-translators
- `wiki/index.md` — added buddhist-translators to Concepts; added an-shigao and kumarajiva to Historical figures; added vinitaruci to Historical figures (Vietnamese Buddhism); added xuanzang to stubs

**Stub pages flagged**: `xuanzang`

---

## 2026-06-04 — Ingest: Dharma talk 2026-05-21-PhuocTinh12

**Source**: talks/2026-05-21-PhuocTinh12/ (clips 01–04, Vietnamese)  
**Speaker**: H.T. Thích Phước Tịnh  
**Series**: Twelfth in a series at Đại Đăng Monastery

**Pages created**:
- `wiki/talk-2026-05-21-phuoc-tinh-12.md` — talk page with synopsis, key themes, notable passages, Q&A summary
- `wiki/tran-nhan-tong.md` — historical figure: emperor, military leader, Dhutanga practitioner, founder of Trúc Lâm
- `wiki/truc-lam-yen-tu.md` — the Trúc Lâm Yên Tử lineage: origins, patriarchs, practice character, reasons for decline
- `wiki/thich-phuoc-tinh.md` — speaker stub; will expand as more talks are ingested

**Pages updated**:
- `wiki/index.md` — added Vietnamese Buddhism sections (People, Historical figures, Concepts), added Dharma Talks table with first entry

**PDF generated**: `output/2026-05-21-PhuocTinh-12.pdf` (16 pages)  
Includes three callout quotes and Q&A section (Clip 04: student asks about the term *giáo thọ*).

**Clip 04 (Q&A) note**: Brief but instructive exchange. Student asks about correct usage of *giáo thọ*. Teacher gives three-part definition: (1) transmit teachings, (2) inspire wholesome practice, (3) embody wisdom and virtue. Included in PDF; not a separate wiki page.

## 2026-06-05 — Ingest: Dharma talk 2026-05-20-PhuocTinh11

**Source**: talks/2026-05-20-PhuocTinh11/ (Clips 01–04, Vietnamese)  
**Speaker**: H.T. Thích Phước Tịnh  
**Series**: Eleventh in a series at Đại Đăng Monastery

**Pages created**:
- `wiki/talk-2026-05-20-phuoc-tinh-11.md` — talk page with full synopsis, seven thematic sections, notable passages, related pages
- `wiki/phap-loa.md` — Second Trúc Lâm Patriarch; born Thiện Lai; discovered by Trần Nhân Tông on road south; awakening certified at ~age twenty
- `wiki/huyen-quang.md` — Third Trúc Lâm Patriarch; mantra-testing episode (Điểm Bích / King Trần Anh Tông); key evidence for Mật thừa thread
- `wiki/khuong-tang-hoi.md` — Kāṅgsenghui (?–280 CE); studied at Luy Lâu (Vietnam); transmitted Dharma to Wu kingdom in China; precedes Bodhidharma

**Pages updated**:
- `wiki/tran-nhan-tong.md` — added: Names and epithets section (Phật Kim, Phật Hoàng, Hương Vân Đại Đầu Đà, Điều Ngự Giác Hoàng); childhood vegetarianism story; four dimensions of nhập thế (Thập Thiện, phá dâm từ, Huyền Trân diplomacy, talent-scouting of Pháp Loa); three-lineage synthesis section; corrected age at death; updated related pages
- `wiki/truc-lam-yen-tu.md` — added: three-lineage synthesis section (Mật thừa + đốn ngộ + Như Lai thiền); characteristic features (thi vị, thiền giáo đồng hành); tam thường bất túc; updated Patriarchs section with links to phap-loa.md and huyen-quang.md; added early Buddhist roots section (Khương Tăng Hội, Luy Lâu)
- `wiki/vinitaruci.md` — added: Mật thừa thread section; references to Man Nương miracle stories and Huyền Quang episode as evidence
- `wiki/thich-phuoc-tinh.md` — added: additional biographical detail (independence from tông môn, time at Làng Mai); added Talk 11 to series table
- `wiki/glossary.md` — added 14 new concept terms (nhập thế, Mật thừa, Như Lai thiền, Thập Thiện, dâm từ, tam thường bất túc, giáo thọ, sư phạm, mô phạm, nhẫn nhục, vô ngã, hạt giống vàng, Chiêm Thành, and others); added 8 proper names (Pháp Loa, Huyền Quang, Huyền Trân, Chế Mân, Khương Tăng Hội, Luy Lâu, Điểm Bích)
- `wiki/index.md` — added phap-loa, huyen-quang, khuong-tang-hoi to Historical figures (Vietnamese Buddhism); updated descriptions for tran-nhan-tong, vinitaruci, truc-lam-yen-tu; added Talk 11 to Dharma Talks table

**PDF generated**: `output/talk-2026-05-20-phuoc-tinh-11.pdf` (84K)  
Seven thematic sections; full English translation of all clips; endnotes with wiki cross-references. Source language: Vietnamese.

**Key new content (not in Talk 12)**:
- Three-lineage synthesis with Mật thừa thread as a distinct Vietnamese Buddhist characteristic
- Huyền Quang mantra episode as historical evidence for Tantric practice in Trúc Lâm
- Four-part nhập thế framework (Thập Thiện, phá dâm từ, Huyền Trân diplomacy, tuyển nhân tài)
- Tam thường bất túc and the "pampered offspring" analysis of the Trần dynasty's decline
- Giáo thọ gia giáo vs. giáo thọ công chúng distinction; sư phạm and mô phạm
- Sea-route transmission of Buddhism to Luy Lâu; Khương Tăng Hội
- Three gates to vô ngã: nhẫn nhục, từ bi, trí tuệ

---

## 2026-06-06 — Ingest: Thích Thanh Từ, *Tuệ Trung Thượng Sĩ Ngữ Lục Giảng Giải* (1996)

**Source**: raw/tuetrungthuongsi.pdf (H.T. Thích Thanh Từ; Thiền viện Thường Chiếu; 280 pages; Vietnamese commentary on classical Chinese source)

**Scope this session**: Transmission lineage and biography only. Dialogues (*Đối Cơ*), koan commentaries (*Tụng Cổ*), and poetry (*Thi Ca*) deferred to a future session when Dharma talks on those sections are added.

**Pages created**:
- `wiki/tue-trung-thuong-si.md` — full biography: family and political role, practice and awakening under Tiêu Dao, teacher relationship with Trần Nhân Tông, character episodes (meat-eating, Empress exchange, Thánh Tông verse, *phản quan tự kỷ* teaching), death, legacy, and overview of the *Ngữ Lục*

**Pages updated**:
- `wiki/truc-lam-yen-tu.md` — added Transmission Lineage section (Tiêu Dao → Tuệ Trung → Trần Nhân Tông chain; two parallel branches that died out; lineage chart source); fixed "Layman of Trung" reference to [[tue-trung-thuong-si]]; added backlink to related pages
- `wiki/tran-nhan-tong.md` — fixed "Layman of Trung (Trung Thượng Sĩ)" to [[tue-trung-thuong-si]] with correct dates and teacher details; added backlink
- `wiki/glossary.md` — added 9 concept terms: *phản quan tự kỷ*, *hòa quang đồng trần*, *cư sĩ*, *ngữ lục*, *thượng sĩ*, *kiết tường*, *tinh xá*, *tiết độ sứ*; added 5 proper names: Tuệ Trung Thượng Sĩ, Tiêu Dao, Pang Yun/Bàng Long Uẩn, Trần Liễu
- `wiki/index.md` — added Tuệ Trung Thượng Sĩ to Historical figures (Vietnamese Buddhism)

---

## 2026-06-06 — Update: Pang Yun / Tuệ Trung comparison

**Source**: raw/tuetrungthuongsi.pdf, pp. 3, 37–38, 67, 278

**Pages updated**:
- `wiki/tue-trung-thuong-si.md` — added section "Tuệ Trung and the lay master tradition": Thích Thanh Từ's three-figure lineage (Vimalakirti → Pang Yun → Tuệ Trung); the argument for lay transmission as a Vietnamese Buddhist distinctiveness; the polemic about Vietnamese liturgy reciting Pang Yun while ignoring Tuệ Trung; the praise verse by Pháp Cổ that already compares them; note on disputed historical identity of Tuệ Trung

**Pending** (to be added when Dharma talks on dialogues arrive):
- Coverage of *Đối Cơ* (dialogues): doctrinal content and Chan method
- Coverage of *Tụng Cổ* (verse commentaries on koans)
- Coverage of *Thi Ca* (poetry): themes and notable poems

---

## 2026-06-06 — Update: Thích Phước Tịnh biography

**Sources**: Deer Park Monastery biographical page (https://deerparkmonastery.org/people/venerable-thich-phuoc-tinh/); user-provided Deer Park text

**Pages updated**:
- `wiki/thich-phuoc-tinh.md` — added full biography: birth 1947 Đồng Tháp; entered temple 1962; novice ordination 1967; full ordination 1972; abbot Quán Thế Âm Temple Đà Lạt 1993; invited to Deer Park by Thích Nhất Hạnh 2001; lamp transmission 2004 (Lâm Tế great ordination ceremony) with transmission verse; name translation "Blessed Serenity"; reorganized institutional position and teaching style sections

---

## 2026-06-07 — Ingest: Dharma Talks 7–10 and 13

**Sources ingested**: raw/20260423-PhuocTinh-7.pdf; raw/20260430-PhuocTinh-8.pdf; raw/20260507-PhuocTin-9.pdf; raw/20260514-PhuocTinh-10.pdf; raw/20260522-PhuocTinh-13 copy.pdf (all formatted PDFs by H.T. Thích Phước Tịnh, Đại Đăng Monastery series, talks 7–10 and 13).

**PDFs copied to output/**:
- `output/2026-04-23-PhuocTinh-7.pdf`
- `output/2026-04-30-PhuocTinh-8.pdf`
- `output/2026-05-07-PhuocTinh-9.pdf`
- `output/2026-05-14-PhuocTinh-10.pdf`
- `output/2026-05-22-PhuocTinh-13.pdf`

**New wiki pages created**:
- `wiki/talk-2026-04-23-phuoc-tinh-7.md` — Tuệ Trung *Ngữ Lục*: wave/water, salt/glue, autumn-dew dialogues; sharp intuition; knowing mind
- `wiki/talk-2026-04-30-phuoc-tinh-8.md` — April 30 / memory / ego; Maitreya, sitting, Phạm Lãi dialogues; non-violent practice; Nāga samādhi; Thông Triệt
- `wiki/talk-2026-05-07-phuoc-tinh-9.md` — Heart Sūtra; Tuệ Trung's form-emptiness verse; six levels of understanding; Từ Đạo Hạnh's verse; vegetarianism
- `wiki/talk-2026-05-14-phuoc-tinh-10.md` — Trình kiến giải; Trần court meal; Thánh Tông's deathbed verse (娘生袴); Tuệ Trung's eulogy couplet; biography of Tuệ Trung
- `wiki/talk-2026-05-22-phuoc-tinh-13.md` — Trần Nhân Tông *Pháp ngữ*: four-line verse (body/clouds/cuckoo/moon); Pipa Xing allusion; Three Jewels dialogue; bát tự; phản quang instruction
- `wiki/tu-dao-hanh.md` — Từ Đạo Hạnh (1072–1116), Lý dynasty, Vô Ngôn Thông lineage
- `wiki/tran-thanh-tong.md` — Trần Thánh Tông (1240–1290), second Trần emperor, brother-in-law of Tuệ Trung

**Pages updated**:
- `wiki/tue-trung-thuong-si.md` — added sources (talks 7–10); added Ngữ Lục dialogues section; updated Related pages with all new talk pages and Trần Thánh Tông
- `wiki/tran-nhan-tong.md` — added source (talk 13); added Pháp ngữ section (four-line verse, Three Jewels dialogue, phản quang); updated Related pages
- `wiki/thich-phuoc-tinh.md` — updated sources; added talks 7–10 and 13 to talk series table; expanded Related pages
- `wiki/truc-lam-yen-tu.md` — updated sources; updated Related pages with new talks and new concept pages
- `wiki/glossary.md` — added 19 new terms: tâm tuệ tri, hí luận, vọng thức, tàm quý, trình kiến giải, pháp sinh diệt, bất sinh bất diệt, tập khí, vô thường, tâm vô niệm, pháp thân, nghiệp thức, tuệ quán, thoại đầu, pháp ngữ, nương sanh khố, phản quang (variant), tâm bất động, tuệ giải thoát; added 4 proper names: Trần Thánh Tông, Từ Đạo Hạnh, Bai Juyi, Thông Triệt
- `wiki/index.md` — added talks 7–10 and 13 to Dharma Talks table; added tran-thanh-tong and tu-dao-hanh to Historical figures (Vietnamese Buddhism)

---

## 2026-06-07 — Bing Ding koan added (source: raw/tuetrungthuongsi.pdf)

**Pages updated**:
- `wiki/tue-trung-thuong-si.md` — added section "The Bing Ding koan: fire seeking fire" with full koan story (Pháp Nhãn / Administrator Tắc / Thanh Lâm), Thích Thanh Từ's commentary, Khuông Việt's fire-in-wood verse, and connection to phản quan tự tánh teaching
- `wiki/glossary.md` — added 3 proper names: Khuông Việt (匡越, 933–1011), Pháp Nhãn Văn Ích (法眼文益, 885–958), Thanh Lâm Sư Kiền (青林師虔)
- `wiki/index.md` — added stubs: khuong-viet, phap-nhan

---

## 2026-06-07 — PhD thesis ingest (source: raw/TrucLamThienSectInLate20thCentury.pdf)

Loan Thuy Nguyen, *New Buddhist Movements and the Construction of Mythos: The Trúc Lâm Thiền Sect in Late 20th Century Vietnam* (PhD dissertation, University of the West, Spring 2019)

**Pages created**:
- `wiki/thich-thanh-tu.md` — full biography and teaching overview: birth 1924 Cần Thơ; ordained 1949 by Thích Thiện Hoa; 13 years Pure Land; cultivation deadlock resolved by sutra investigation; 1966 departure to mountain hermitage; 1968 hut-entering retreat and awakening; 1971 Chơn Không monastery and first 3-year Thiền session; 1975 disruption by Fall of Saigon and relocation to Long Thành farm; 1993 naming Đà Lạt monastery "Trúc Lâm" and formal revival of lineage; five mythos elements (Vietnamization, phản quang tự kỷ, non-duality, hòa quang đồng trần, Thiền Giáo Song Hành); Four-Path meditation replacing koans; de-mythologization; gender equality; scholarly note on Buddhist modernism framing
- `wiki/truc-lam-monasteries.md` — key monasteries: Pháp Lạc hut and Chơn Không (origin, Vũng Tàu); Thường Chiếu monastery (headquarters, Long Thành; Thích Thanh Từ's residence) and the eight "Chiếu" nunneries/monasteries; Trúc Lâm Đà Lạt (first named Trúc Lâm, 1993); Trúc Lâm Yên Tử rebuilt (Quảng Ninh, 2002); Tây Thiên (2005); Chánh Giác (Tiền Giang); US monasteries (Đại Đăng, Chánh Tâm, Chân Giác); shared practice features

**Pages updated**:
- `wiki/truc-lam-yen-tu.md` — added 20th-century revival section; updated summary to note Thích Thanh Từ's revival; updated sources and Related pages
- `wiki/glossary.md` — added 12 terms: nhập thất, trí vô sư, trí hữu sư, Thiền Giáo Song Hành, hòa quang đồng trần, Quốc Ngữ, Chữ Nôm, biết vọng không theo, đối cảnh không tâm, nông thiền, Việt hóa Phật giáo; added 2 proper names: Thích Thanh Từ, Thích Thiện Hoa
- `wiki/index.md` — added thich-thanh-tu to People (Vietnamese Buddhism); added truc-lam-monasteries to Concepts (Vietnamese Buddhism); updated truc-lam-yen-tu description

---

## 2026-06-07 — Hongzhou School ingest (source: raw/JinhuaJiaHongzhou.pdf)

Jinhua Jia, *The Hongzhou School of Chan Buddhism in Eighth- through Tenth-Century China* (SUNY Press, 2006)

**Pages created**:
- `wiki/mazu-daoyi.md` — Mazu Daoyi (馬祖道一, 709–788): biography (Sichuan → Nanyue Huairang at Hengshan → Fujian/Jiangxi → Hongzhou Kaiyuansi 772–788); three core doctrines (ordinary mind is the Way, original enlightenment/no-cultivation, Buddha-nature in function) with authenticated quotes; "Sun-face Buddha, Moon-face Buddha" dying words; key disciples including Pang Yun and Baizhang; scholarly note on retrospective encounter stories
- `wiki/baizhang-huaihai.md` — Baizhang Huaihai (百丈懷海, 749–814): biography; "a day without work, a day without eating" principle and its use in Trúc Lâm context; "three propositions" teaching; monastic code question (Jia's finding: code compiled by disciple Fazheng 814–818, not Baizhang himself); legacy through Huangbo → Linji and Guishan → Gui-Yang
- `wiki/hongzhou-school.md` — Hongzhou School (洪州宗): historical context and formation; three core doctrines; full five-stage sudden/gradual debate (Northern school → Southern school → Mazu → Zongmi's synthesis → Trúc Lâm position); Như Lai thiền vs. Tổ sư thiền distinction; encounter dialogue genre; Five Houses table (Gui-Yang, Linji, Caodong, Yunmen, Fayan) with monastery visiting notes; doctrinal comparison table (Hongzhou vs. Zongmi vs. Trúc Lâm); critiques and responses

**Pages updated**:
- `wiki/glossary.md` — added 13 terms (ordinary mind/平常心, no cultivation/無修, original enlightenment/本覺, Buddha-nature in function, Five Houses/五家, Patriarchal Chan/祖師禪, encounter dialogue/機緣, sudden enlightenment + gradual cultivation/頓悟漸修, silent illumination/默照, agriculture and Chan/農禪並重, Sun-face Buddha, Moon-face Buddha); added 8 proper names (Mazu, Baizhang, Nanyue Huairang, Huangbo, Linji, Guishan, Zongmi, Dongshan)
- `wiki/index.md` — added mazu-daoyi and baizhang-huaihai to Historical figures; added hongzhou-school to Concepts; added stubs: nanyue-huairang, linji-yixuan, zongmi

---

## 2026-08-15 — Reworded Eight Precepts Ceremony closing (release line)

Curator flagged the preceptor's closing line "The Three Jewels have witnessed your practice. You are now released from the Eight Precepts." as reading oddly. Diagnosis: it frames the Three Jewels as an evaluating authority who certify a performance, and implies their witnessing is the mechanism of release — but in the tradition the vow ends by the term completing (day and night) or by formal relinquishment, not by being witnessed. The authentic Vietnamese *xả giới* rite (Thích Thiện Hòa / Thích Thiện Trang, from *Phật Thuyết Trai Kinh*; dieuphap.net) is self-administered and completion-based: the practitioner reports *"công huân dĩ mãn, nguyện lực châu toàn"* ("the observance is complete, the vow fulfilled") before the Three Jewels, who serve as invoked witnesses, not graders.

**Change**: replaced the line with "Before the Buddha, the Dharma, and the Sangha, your observance of the Eight Precepts is now complete, and the vow is released." — grounds the release in completion and places the practitioner *before* the Three Jewels rather than judged by them. Now aligns with the Vietnamese completion formula already shown in the bilingual copy (no Vietnamese change needed).

**Files updated**: `Eight Precepts Ceremony.md`, `Eight Precepts Ceremony.docx`, `Eight Precepts Ceremony — Bilingual (EN-VI).docx`.

---

## 2026-08-15 — Ingested "Phương Pháp Tọa Thiền" (sitting-meditation manual)

**Source**: `raw/PHƯƠNG PHÁP TỌA THIỀN.pdf` (Vietnamese; scanned, no text layer — read via page-image OCR). This is the sitting-meditation section (pp. 18–24) of the Trúc Lâm liturgy/recitation booklet *Bài tụng Tam Quy Ngũ Giới* ("Recitation of the Three Refuges and Five Precepts"). Curator notes the booklet as a whole gives a complete picture of what the Trúc Lâm lineage considers essential practice; other sections are candidates for future ingest and should link back to [[phuong-phap-toa-thien]].

**Full translation**: `output/phuong-phap-toa-thien-english.md` — faithful complete English rendering, preserving the manual's own step structure, with Vietnamese/Chinese parentheticals for technical terms.

**New wiki pages**:
- `wiki/phuong-phap-toa-thien.md` — source summary; frames the booklet, the three stages, and why a procedural manual matters for a mostly-doctrinal wiki
- `wiki/toa-thien-nhap-tru-xuat.md` — the three-stage structure Nhập–Trụ–Xuất (entering/posture/mudra/entering-breath; abiding + posture troubleshooting; exiting dedication/exit-breath/self-massage)
- `wiki/so-tuc.md` — counting the breath (Sổ Tức Quán, 數息觀); Nhựt and Khoan schemes
- `wiki/tuy-tuc.md` — following the breath (Tùy Tức, 隨息); impermanence contemplation
- `wiki/tri-vong.md` — knowing the false thought (Tri Vọng, 知妄); the on-cushion form of biết vọng không theo

**Pages updated**:
- `wiki/seated-meditation-posture.md` — backlink to the new manual/three-stage pages (practical application of full/half lotus)
- `wiki/term-biet-vong-khong-theo.md` — backlink to [[tri-vong]] and [[phuong-phap-toa-thien]] (Tri Vọng is this formula's on-cushion form)
- `wiki/glossary.md` — added 13 terms (tọa thiền, nhập–trụ–xuất, sổ tức, tùy tức, tri vọng, bồ đoàn, tọa cụ, pháp giới định ấn, hôn trầm, tứ oai nghi, sơ cơ, tam tiêu, three-stage row)
- `wiki/index.md` — added the five new pages to Concepts (Vietnamese Buddhism)

**Note**: An earlier wiki page [[term-biet-vong-khong-theo]] already covered the doctrine; [[tri-vong]] is deliberately the *practice-method* page (as the manual presents it) and cross-links to it rather than duplicating. Likewise [[seated-meditation-posture]] covers the full-lotus *rationale*; the new pages cover the *practical steps* and link to it.

---

## 2026-08-15 — Ingested "Văn Sám Hối" (repentance liturgy)

**Source**: `raw/VAN-SAM-HOI.txt` (Vietnamese; curator text scan, saved verbatim to raw/ as the immutable source record — includes a duplicated tail block and OCR slips, noted in the file header). Another section of the Trúc Lâm booklet *Bài tụng Tam Quy Ngũ Giới*, companion to [[phuong-phap-toa-thien]].

**Full translation**: `output/van-sam-hoi-english.md` — faithful English verse rendering; the scan's duplicated final block rendered once; OCR slips corrected; translator note on the Lotus Sūtra room/robe/seat allusion.

**New wiki pages**:
- `wiki/van-sam-hoi.md` — source summary; the verse's arc (invocation/witness → confession → resolve → emptiness-insight → bodhisattva dedication); Lotus Sūtra allusion
- `wiki/term-sam-hoi.md` — repentance/confession as practice: phát lồ (disclosure), phenomenal (sự sám) vs. principle-based (lý sám) repentance, convergence with biết vọng không theo, and its role as a fixed step in the Bát Quan Trai rite

**Pages updated**:
- `wiki/eight-precepts.md` — backlink to [[term-sam-hoi]] / [[van-sam-hoi]] (the rite's Sám Hối step)
- `wiki/term-biet-vong-khong-theo.md` — backlink to [[term-sam-hoi]] (lý sám converges with "seeing the false is releasing it")
- `wiki/glossary.md` — added 15 terms (sám hối, phát lồ, thanh văn, Bích-chi, ba nghiệp, tam giới, ba đời, tâm tương tục, nghiệp khiên, viên đốn, bất thối, Diệu giác, thuyền từ, giác ngạn, hồi hướng)
- `wiki/index.md` — added [[van-sam-hoi]] and [[term-sam-hoi]] to Concepts (Vietnamese Buddhism)

**Note**: This is the second section ingested from *Bài tụng Tam Quy Ngũ Giới*. As more sections are added, they cross-link through the booklet framing on [[phuong-phap-toa-thien]] and here, building toward the "complete picture of Trúc Lâm essentials" the curator described.

---

## 2026-08-15 — Ingested booklet pp. 9–10 (repentance close + Tam Quy / Three Refuges)

**Source**: `raw/TAM-QUY.txt` (Vietnamese; curator text scan, saved verbatim). Page 9 = the celebrant's closing verse of the Sám Hối service; page 10 = Tam Quy (the Three Refuges). Third batch ingested from *Bài tụng Tam Quy Ngũ Giới*.

**Translations**:
- `output/van-sam-hoi-english.md` — appended the celebrant's "formless repentance" verse (罪性本空由心造…) and the "Nam-mô Cầu Sám Hối Bồ-Tát" homage, completing that liturgy.
- `output/tam-quy-english.md` — new; the Three Refuges formula + the three renunciations, with bell/bow rubrics.

**New wiki page**:
- `wiki/tam-quy.md` — the Three Refuges as given in the booklet: each refuge glossed in the rationalist Thích Thanh Từ register (Buddha as awakened teacher; Dharma as the Buddha's golden-mouth word; Sangha as the rightly-practicing community), each paired with a renunciation (no gods/spirits, no heterodox teachings, no evil companions).

**Pages updated**:
- `wiki/van-sam-hoi.md` — added the celebrant's-seal section (the 罪性本空 verse = lý sám made explicit); Sources now span both scan files; linked [[tam-quy]].
- `wiki/term-sam-hoi.md` — quoted the classic formless-repentance verse in the lý sám bullet (with Chinese and the 無相懺悔 reference).
- `wiki/eight-precepts.md` — backlink to [[tam-quy]] (refuge precedes the precepts).
- `wiki/glossary.md` — added 8 terms (tam quy, quy y, Tam Bảo, chánh pháp, kim khẩu, ngoại đạo, Tăng sĩ, chân/vô tướng sám hối).
- `wiki/index.md` — added [[tam-quy]] to Concepts (Vietnamese Buddhism).

**Booklet progress**: Three sections now ingested — [[phuong-phap-toa-thien]] (sitting), [[van-sam-hoi]] (repentance), [[tam-quy]] (refuges). Still to come per the title: Ngũ Giới (the Five Precepts) and any remaining sections.

---

## 2026-08-15 — Ingested booklet pp. 13–14 (closing of the recitation service)

**Source**: `raw/CHI-TAM-PHAT-NGUYEN.txt` (Vietnamese; curator text scan, saved verbatim). Fourth batch from *Bài tụng Tam Quy Ngũ Giới*: Chí Tâm Phát Nguyện (the Twelve Vows), Chí Tâm Hồi Hướng (dedication), and Phục Nguyện (celebrant's closing aspiration).

**Translation**: `output/chi-tam-phat-nguyen-english.md` — all three closing elements, faithful English, OCR slips corrected.

**New wiki page**:
- `wiki/chi-tam-phat-nguyen.md` — the Twelve Vows (with the tâm viên ý mã monkey/horse imagery and a note on the twelfth vow's "Tổ Sư Thiền" against the [[nhu-lai-thien]] positioning), the dedication, and the Phục Nguyện. Flags that this "Chí tâm phát nguyện" is a broadly-used Vietnamese Thiền-môn liturgy, not Trúc Lâm-specific.

**Pages updated**:
- `wiki/glossary.md` — added 7 terms (chí tâm phát nguyện, tâm vượn ý ngựa/心猿意馬, Thập Địa, pháp trần, tam thiên đại thiên thế giới, pháp vũ/mưa Pháp, phục nguyện) and folded tạng thức into the ālaya row.
- `wiki/index.md` — added [[chi-tam-phat-nguyen]] to Concepts (Vietnamese Buddhism).

**Booklet progress**: Four sections now ingested — [[phuong-phap-toa-thien]] (sitting), [[van-sam-hoi]] (repentance), [[tam-quy]] (refuges), [[chi-tam-phat-nguyen]] (closing vows/dedication/aspiration). Still outstanding per the title: Ngũ Giới (the Five Precepts) and any pages not yet scanned (e.g., pp. 11–12, 15+).

---

## 2026-08-15 — Ingested booklet p. 15 (Ba Tự Quy Y / Three Self-Refuges)

**Source**: `raw/BA-TU-QUY-Y.txt` (Vietnamese; curator text scan, saved verbatim). Page 14 was re-supplied in this batch as a cleaner scan of the Chí Tâm Hồi Hướng + Phục Nguyện already ingested (pp. 13–14) — it confirmed OCR corrections (Thềm thang, tăng trưởng, Vui hưởng cảnh thái bình); no re-ingest needed. New material: page 15, the closing self-refuge.

**Editorial decision**: folded the Ba Tự Quy Y into the existing [[tam-quy]] page as a dedicated section rather than a separate page — both are refuge formulas and belong together (opening commitment vs. closing all-beings aspiration), and the self-refuge is the same canonical verse (自皈依佛，當願眾生，體解大道，發無上心…) that already closes the [[eight-precepts|Bát Quan Trai]] rite.

**Updated**:
- `output/tam-quy-english.md` — appended the Three Self-Refuges translation, with a note on the ba tạng / kinh tạng and quản lý / thống lý variants.
- `wiki/tam-quy.md` — new "Three Self-Refuges (Ba Tự Quy Y)" section; Avataṃsaka/Platform-Sūtra roots; cross-ref to the Bát Quan Trai close; the "self" (tự) = refuge in one's own nature, tied to kiến tánh.
- `wiki/chi-tam-phat-nguyen.md` — noted the service closes with the Ba Tự Quy Y (see [[tam-quy]]).
- `wiki/glossary.md` — added tự quy y (自皈依) and thống lý/quản lý đại chúng (統理大眾).
- `wiki/index.md` — expanded the [[tam-quy]] line to cover both refuge forms.

**Booklet progress**: sections ingested — [[phuong-phap-toa-thien]] (sitting), [[van-sam-hoi]] (repentance + celebrant's seal), [[tam-quy]] (opening refuge + closing self-refuge), [[chi-tam-phat-nguyen]] (Twelve Vows / dedication / Phục Nguyện). Still outstanding: Ngũ Giới (the Five Precepts) and any unscanned pages (pp. 11–12, 16+).

---

## 2026-08-15 — Ingested booklet pp. 16–17 (Phụ Lục: Văn Phát Nguyện)

**Source**: `raw/VAN-PHAT-NGUYEN.txt` (Vietnamese; curator text scan, saved verbatim). The appendix (Phụ Lục) aspiration verse — a longer phát nguyện distinct from the Twelve Vows.

**Translation**: `output/van-phat-nguyen-english.md` — faithful English verse, OCR slips corrected. Reads as a complete arc.

**New wiki page**:
- `wiki/van-phat-nguyen.md` — the three-arc structure: universal aspiration (peace, kinship, protection of all beings "down to the insects"); heroic personal resolve in warrior imagery (diamond will, sword of wisdom, single-blade charge, cutting the three poisons and eight winds into the Dharmakāya); bodhisattva return from the Wondrous Peak (Diệu Phong) with skillful means, plus closing dedication. Cross-linked to the "gan dạ đầy mình" (boldness) register already noted in the talks.

**Pages updated**:
- `wiki/glossary.md` — added 11 terms (tam độc, bát phong, Tam thừa, gươm trí tuệ, kim cương, Diệu Phong, nhiệt não, thanh lương, tối thượng thừa, tự tại, vô thượng giác).
- `wiki/index.md` — added [[van-phat-nguyen]] to Concepts (Vietnamese Buddhism).

**Booklet progress**: sections ingested — [[phuong-phap-toa-thien]] (sitting), [[van-sam-hoi]] (repentance), [[tam-quy]] (opening refuge + Ba Tự Quy Y), [[chi-tam-phat-nguyen]] (Twelve Vows / dedication / Phục Nguyện), [[van-phat-nguyen]] (appendix aspiration). Still outstanding per the title: Ngũ Giới (the Five Precepts) and any unscanned pages (pp. 1–8, 11–12, 18+ beyond the toạ-thiền section already held).

---

## 2026-08-15 — Ingested booklet pp. 11–12 (Ngũ Giới / Five Precepts) — booklet title now complete

**Source**: `raw/NGU-GIOI.txt` (Vietnamese; curator text scan, saved verbatim; a duplicated fragment in precept five rendered once). The Five Precepts — the piece completing the booklet's title *Tam Quy Ngũ Giới*.

**Translation**: `output/ngu-gioi-english.md` — faithful English; each precept's vernacular gloss preserved.

**New wiki page**:
- `wiki/ngu-gioi.md` — the five precepts with the booklet's catechetical "That is…" glosses; highlights two features of the Thích Thanh Từ register: each precept is explained as taken (three modes of killing; false speech analyzed by motive greed/anger/cruelty), and modern adaptation is built in (third precept = monogamy for householders; fifth extended to opium/injected drugs/narcotics). Situated against [[eight-precepts]] (first five parallel; third tightens to celibacy on the observance day) and [[term-thap-thien]] (body/speech/mind mapping).

**Pages updated**:
- `wiki/eight-precepts.md` — backlink to [[ngu-gioi]].
- `wiki/tam-quy.md` — linked [[ngu-gioi]] inline ("Tam Quy Ngũ Giới") and in Related pages; the two now explicitly complete the booklet's title.
- `wiki/glossary.md` — added 6 precept terms (Ngũ Giới, sát sanh, trộm cướp, tà dâm, vọng ngữ, uống rượu).
- `wiki/index.md` — added [[ngu-gioi]] to Concepts (Vietnamese Buddhism).

**Booklet status**: The core of *Bài tụng Tam Quy Ngũ Giới* is now ingested end to end — [[tam-quy]] + [[ngu-gioi]] (the title ceremony), plus [[van-sam-hoi]] (repentance), [[phuong-phap-toa-thien]] (sitting), [[chi-tam-phat-nguyen]] (closing vows/dedication/Phục Nguyện), and the appendix [[van-phat-nguyen]]. Remaining are only front-matter/other pages not yet scanned (pp. 1–8, and anything after p. 17).

---

## 2026-08-15 — Title correction: the booklet is "Nghi Thức Sám Hối"

Curator supplied the booklet's full title: **Nghi Thức Sám Hối** ("The Repentance Ceremony"), with **Bài tụng Tam Quy Ngũ Giới** ("Recitation of the Three Refuges and Five Precepts") as its subtitle. Earlier ingest logs (above) refer to it by the subtitle only; those historical entries are left as written (append-only). Going forward the primary title is used.

**Significance**: the primary title reframes the whole booklet as a **repentance service** — refuge ([[tam-quy]]), precepts ([[ngu-gioi]]), sitting ([[phuong-phap-toa-thien]]), and the closing vows/dedication ([[chi-tam-phat-nguyen]], [[van-phat-nguyen]]) are all elements *within* a Nghi Thức Sám Hối, whose spine is the [[van-sam-hoi|Văn Sám Hối]]. See [[term-sam-hoi]].

**Updated**: title corrected to "*Nghi Thức Sám Hối* (*Bài tụng Tam Quy Ngũ Giới*)" across all wiki pages and output translations that name the booklet (raw/ source files left untouched per the immutable-source rule; the repentance-ceremony framing added to [[phuong-phap-toa-thien]] and [[van-sam-hoi]]).

---

## 2026-08-15 — Ingested booklet pp. 2–6 (session opening: incense, praise, Heart Sutra, patriarch homage)

**Source**: `raw/Nghi Thuc Sam Hoi.rtf`, pp. 2–6 (the curator's full-booklet OCR). The opening chanted at the start of every meditation session. OCR corrected against the standard liturgical texts (see `output/nghi-thuc-sam-hoi-OCR-corrections.md`).

**Translation**: `output/session-opening-english.md` — Kệ Nguyện Hương, Tán Phật (+ triple homage), Tán Pháp, the Heart Sutra, and Lễ Phật Tổ. Per curator preference, every section heading now carries the Vietnamese name in parentheses.

**New wiki pages**:
- `wiki/session-opening.md` — the three opening verses (Incense-Offering Gāthā, Praise of the Buddha + triple homage to the Three Jewels, Praise of the Dharma = the Khai Kinh Kệ sutra-opening verse).
- `wiki/tam-kinh.md` — the Heart Sutra (Bát-Nhã Tâm Kinh) as recited; links to the existing raw/HeartSutra* files, [[dazhidulun]], and the emptiness-of-mind move in [[tri-vong]]/[[term-sam-hoi]].
- `wiki/le-phat-to.md` — the lineage homage; three Buddhas → Mahākāśyapa/Ānanda → Bodhidharma/Huìkě/Huìnéng → the three Trúc Lâm founders; notes the Huìnéng→Trúc Lâm jump as lineage self-understanding.

**Pages updated**:
- `wiki/glossary.md` — 10 terms (Tâm Kinh, Bát-nhã Ba-la-mật-đa, năm uẩn, tướng không, Vô thượng Chánh đẳng Chánh giác, từ bi hỷ xả, chí tâm đảnh lễ, Khai Kinh Kệ, Kệ Nguyện Hương, Thế Tôn) + 6 proper names (Tỳ-Bà-Thi, Di Lặc, A-Nan, Bồ Đề Đạt-Ma, Huệ Khả, Quán Tự Tại).
- `wiki/index.md` — added the three new pages.

**Booklet status**: the full session order is now ingested end to end — opening ([[session-opening]] → [[tam-kinh]] → [[le-phat-to]]), repentance ([[van-sam-hoi]] + close), refuges/precepts ([[tam-quy]], [[ngu-gioi]]), sitting ([[phuong-phap-toa-thien]]), closing vows/dedication ([[chi-tam-phat-nguyen]]), and the appendix ([[van-phat-nguyen]]). The whole *Nghi Thức Sám Hối* is covered.

**Convention set**: per curator instruction (2026-08-15), translated section names must include the Vietnamese original in parentheses so the source is easy to locate. Applied here; older translations to be retrofitted on request.

---

## 2026-08-15 — Created the booklet master page [[nghi-thuc-sam-hoi]]

Created `wiki/nghi-thuc-sam-hoi.md` — a single overview page for the entire *Nghi Thức Sám Hối* (The Repentance Ceremony) / *Bài tụng Tam Quy Ngũ Giới* booklet: the full order of service (page-number map with Vietnamese + English + wiki link for every section), the reverence→repentance→commitment→practice→dedication arc, the emptiness-of-mind through-line (Heart Sutra → lý sám → Tri Vọng), and a sources/translations table. Added a backlink "[[nghi-thuc-sam-hoi]] — the full booklet this section belongs to" to all 14 section/concept pages, and listed the master page in `wiki/index.md`.

---

## 2026-08-15 — Ingested talk: Sơ Tổ Trúc Lâm — Phần 7 (Thích Phước Tịnh, 2026-08-13)

**Source**: `talks/2026-08-13-ThichPhuocTinh/…Sơ Tổ Trúc Lâm Phần 7….txt` — a single text file transcribed from a **YouTube video** (not the 32-bit recorder; lower fidelity, no clip timestamps). New "Sơ Tổ Trúc Lâm" series (distinct from the PhuocTinh 7–16 set), slug `talk-2026-08-13-so-to-truc-lam-7`.

**Subject**: Trần Nhân Tông's *Pháp ngữ* — the **Hữu cú vô cú** (有句無句) gāthā that closes the [[sung-nghiem-sermon|Sùng Nghiêm sermon]]. Turning inward (nội quán) vs. facing outward; three levels of the observer (người quan sát); all methods as expedients (phương tiện) toward liễu ngộ tự tâm; the empty observing mind (vô ngã, pháp giới tạng thân); the bare knowing (tuệ tri / liễu liễu thường tri) via Linji's shout and the Śūraṅgama bell.

**Per curator (scope decision)**: produced the wiki talk page + full English translation ONLY; **PDF intentionally deferred** — curator will edit the synopsis and add personal notes first.

**Created**:
- `output/talk-2026-08-13-so-to-truc-lam-7-english.md` — full spoken-register translation; uncertain YouTube-transcription passages marked [?]; a long US-defense digression condensed to a bracketed note; two badly-garbled spots flagged for the audio.
- `wiki/talk-2026-08-13-so-to-truc-lam-7.md` — talk page with a *draft* synopsis (curator to edit), key themes, notable passages, and a curator-facing Editorial note on transcription fidelity. No PDF / pdf-note yet.

**Updated**:
- `wiki/glossary.md` — added 10 terms (hữu cú vô cú, đập ngói dùi rùa, ôm cây đợi thỏ, phương tiện, nội quán, hướng ngoại, hồi hỗ, pháp giới tạng thân, nạp tăng, thỉnh nguyện).
- `wiki/index.md` — added the talk to the Dharma Talks table.
- Backlinks added from [[sung-nghiem-sermon]], [[thanh-tinh-phap-than]], [[term-biet-vong-khong-theo]], [[tran-nhan-tong]].

**Follow-up when ready**: generate the PDF (with pdf-note) after the curator's synopsis edits; consider a dedicated concept page on *phương tiện* / "all methods are expedients," and possibly a `hữu cú vô cú` term page.

---

## 2026-08-15 — Generated PDF for Sơ Tổ Trúc Lâm — Phần 7 (+ curator edits)

Per curator review:
- Removed the "Closes with the Four Great Vows" clause from the wiki talk-page synopsis (vows close every talk; not noteworthy).
- Struck the editorial parenthetical "(This passage reflects the speaker's own vivid, culturally-situated fear-of-rebirth rhetoric.)" from `output/talk-2026-08-13-so-to-truc-lam-7-english.md`.
- Generated `output/talk-2026-08-13-so-to-truc-lam-7.pdf` (8 pp.). Note box: `pdf-notes/2026-08-13-so-to-truc-lam-7.txt`; build script: `build/build_2026-08-13-so-to-truc-lam-7.py`.

The PDF body is a **link-free** rendering: all wiki/glossary `[[...]]` references and the `[?]` uncertainty marks were stripped (PDF readers don't have the wiki), the long US-defense digression and translator brackets were dropped, verse quotes render as indented italics and the closing dedication as a centered vow. Verified: no `[[`/`]]`/`[?]`/editorial-line leakage; Note box, title block, and closing vow present. `wiki/talk-2026-08-13-so-to-truc-lam-7.md` PDF fields updated to point at the file and note the pdf-notes/rebuild workflow.

---

## 2026-08-26 — Research ingest: Dahui Zonggao (exile, politics, Letters)

Curator asked to research Dahui Zonggao — why he was exiled, his political involvement beyond mere sympathy, and the *Letters of Dahui* — and to file the notes. This is a web-research ingest (no new `raw/` source); web sources verified 2026-08-26, flagged in each page's Sources for later cross-check against primary scholarship.

**Created**:
- `wiki/dahui-zonggao.md` — dedicated historical-figure page. Life; kanhua Chan (看話禪) and the *Blue Cliff Record* burning; and the political story in detail: patronage by Zhang Shangying (張商英) and by war-party chancellor Zhang Jun (張浚, Dahui's own lay student, who installed him at Jingshan in 1137), friendship with Zhang Jiucheng (張九成), the 1141 charge of discussing state affairs, defrocking, exile to Hengzhou then Meizhou, and rehabilitation after Qin Hui's death (1155).
- `wiki/dahui-letters.md` — the *Letters of Dahui* (大慧書 / Dahui shu): ~60 letters to 40 scholar-officials + 2 Chan masters; kanhua instruction; practice within worldly office; composed largely during the exile years; Broughton & Watanabe (2017) and Cleary's *Swampland Flowers* (1977).
- `wiki/chan-and-politics.md` — new cross-cutting concept page. Song patronage-and-purge model (Dahui) vs. Vietnamese monk-statesman model ([[van-hanh]] kingmaker, [[tran-nhan-tong]] emperor-patriarch, [[thao-duong-school]]'s royal practitioners, [[tue-trung-thuong-si]]).

**Updated**:
- `wiki/glossary.md` — added kanhua Chan (看話禪), great doubt (大疑/疑情), Letters of Dahui (大慧書); added Page links on the huatou (→ [[dahui-zonggao]]) and silent illumination (→ [[tiantong-temple]]) rows.
- `wiki/index.md` — added [[dahui-zonggao]] to Historical figures; added [[chan-and-politics]] and [[dahui-letters]] to Concepts.
- Backlinks added from [[jingshan-temple]], [[mount-jing-foremost-chan-temple]], and [[tiantong-temple]] to [[dahui-zonggao]].

**Sources**: Miriam Levering (Elijah Interfaith biography); Morten Schlütter, *How Zen Became Zen* (2008); Broughton & Watanabe, *The Letters of Chan Master Dahui Pujue* (OUP 2017); Wikipedia (Dahui Zonggao; Zhang Jiucheng; Qin Hui); New World Encyclopedia; Encyclopedia of Buddhism.

**Follow-up when ready**: the existing Dahui material in [[jingshan-temple]] and [[mount-jing-foremost-chan-temple]] overlaps the new page — could be trimmed to point at [[dahui-zonggao]] as the anchor. A dedicated [[tiantong-temple|Hongzhi Zhengjue]] figure page would balance the Dahui–Hongzhi pairing. Consider verifying the exact count/dating of the *Dahui shu* letters against Broughton's edition.

---

## 2026-08-26 — Follow-up: patronage thesis (Schlütter) + Trúc Lâm decline

Curator has read Morten Schlütter's *How Zen Became Zen* (owns a physical copy; no digital copy available) and observed that (a) political patronage was essential to Chan's evolution and (b) Trúc Lâm began to decay after losing the emperor's patronage. Reworked the theme page to carry this argument.

**Updated**:
- `wiki/chan-and-politics.md` — substantially expanded. New "Song China: patronage as the engine (Schlütter's thesis)" section: the public (十方) vs. hereditary (甲乙) monastery system, Chan's capture of the great public abbacies, dependence on literati patronage, and the reading of the kanhua/silent-illumination dispute as competition for that patronage. New "Vietnam: patronage made — and unmade — a school" section: Trúc Lâm's rise on Trần sponsorship (three patriarchs) and decline after the dynasty weakened + Ming invasion + Lê Confucian orthodoxy. Closing synthesis weighs the "patronage was essential" claim with a qualification (holds for *institutional* Song Chan; Tang creativity predated the mature patronage system; Chan also kept a self-supporting/hermit counter-current). **Schlütter references are marked `[p. ??]` for the curator to fill from the physical book — no page numbers were invented.**
- `wiki/truc-lam-yen-tu.md` — added a fourth, institutional factor ("loss of imperial patronage") to the "Why the lineage faded" section, explicitly separated from Thích Phước Tịnh's three doctrinal/training factors and cross-linked to [[chan-and-politics]]; added the page to Related pages.
- `wiki/glossary.md` — added public monastery (十方 / shífāng) and hereditary/tonsure-lineage monastery (甲乙 / jiǎyǐ), both linked to [[chan-and-politics]].
- `wiki/index.md` — enriched the [[chan-and-politics]] description to state the patronage thesis.

**Open item for the curator**: fill the `[p. ??]` page references in `chan-and-politics.md` from the physical copy of Schlütter (esp. the public/hereditary monastery system, the Caodong revival, and the silent-illumination controversy chapters). If useful, a dedicated `term-shifang-jiayi.md` page on the Song monastery-appointment system could anchor those glossary rows.

---

## 2026-10-12 — Jingshan / Dahui lineage expansion + Như Lai thiền verification

Worked through the pending desktop-bridge queue assembled while the curator was away from the iMac (see `_pending-desktop-tasks.md`).

**New pages**:
- `wiki/jiexing.md` — Jiexing (戒兴, b. 1979), 121st abbot of [[jingshan-temple|Jingshan]] (installed 28 Nov 2014); Fujian-born Vinaya master (律師); full ordination 1997 at [[zhenru-temple|Zhenru]] under Elder Yicheng (一诚). Reconstructed from 2026 web research reconciled with a printed eminent-monks photo-bio.
- `wiki/yangqi-branch.md` — the Yangqi branch (楊岐派) of the Linji house; full transmission chain Linji → … → Yangqi Fanghui → Baiyun Shouduan → Wuzu Fayan → Yuanwu Keqin → [[dahui-zonggao|Dahui]]; the Yangqi/Huanglong split.
- `wiki/jingshan-poems.md` — workbench for 《徑山詩選》; book structure (body 1–310 / 目錄 1–56; body ≈ 2 × index); the settled Dahui quatrain 寄無垢居士 (to Zhang Jiucheng) with translation and the Vimalakīrti 毗耶杜口 gloss; two further Dahui poems (送了明長老歸長蘆; 聞王師凱旋呈孝宗) noted as pending clearer scans.
- `templates/dahui-letter-TEMPLATE.md` — CBETA/Taishō (T1998A) comparative-letter template (distinct from the scan-based poem format).

**Updated**:
- `wiki/dahui-zonggao.md` — added a **Lineage** section (Yangqi-branch chain; Yangqi/Huanglong split) and an **"In his own voice"** block (寄無垢居士, with the Vimalakīrti allusion).
- `wiki/dahui-letters.md` — added a **Translations** section (Cleary 1977 selection; Broughton & Watanabe 2017; Whitfield 2023; Kirchner 2024 [curator's Kindle]; Levering), noting the T1998A canonical base.
- `wiki/nhu-lai-thien.md` — **softened the "explicit positioning" claim.** Verification: pdftotext + grep of the available Trúc Lâm sources (`tuetrungthuongsi.pdf` [Thích Thanh Từ commentarial ed.], `TrucLamThienSectInLate20thCentury.pdf`, `03_釋醒覺…禪詩的意境.pdf`) found **no** occurrence of 如來禪 / 祖師禪 or "Như Lai thiền" / "Tổ sư thiền" as the type-distinction (only "Như Lai" = Tathāgata and "Tổ sư Thiền tông" = Bodhidharma). Reframed as a retrospective characterization by modern interpreters (Nguyễn Lang; Thích Thanh Từ / Phước Tịnh); added the two-valence note (Laṅkāvatāra-highest vs. Gui-Yang-subordinate).
- `wiki/index.md` — added [[jiexing]] (People), [[yangqi-branch]] + [[jingshan-poems]] (Concepts); softened the nhu-lai-thien description.
- `wiki/glossary.md` — added 臨濟宗, 楊岐派, 黃龍派, 方丈, 律師 (terms) and Shishuang Chuyuan/Ciming, Yangqi Fanghui, Baiyun Shouduan, Wuzu Fayan, Yuanwu Keqin, Jiexing, Yicheng (proper names).
- Backlinks added: [[yangqi-branch]] ← [[hongzhou-school]], [[mount-jing-foremost-chan-temple]]; [[jiexing]] ← [[jingshan-temple]], [[mount-jing-foremost-chan-temple]], [[zhenru-temple]].

**Blocked / pending re-upload** (source files were chat uploads lost to a container restart; not on the iMac):
- `wiki/zhiyi.md` + `wiki/cidi-chanmen.md` — need **3_David-Carpenter.pdf** (Zhiyi on the Six Practices) re-added to `raw/`. Not reconstructed to avoid fabricating a sourced synopsis.
- `raw/jingshan-poems-jingshanshixuan/` — manifest `_source.md` is ready to file; the 《徑山詩選》 page scans (toc05/06, p015–019, p026/027) still need to be added.

**Follow-ups needing the curator**: clearer shots of lower body p. 26 and top of p. 27 (to finalize the two Dahui poems; the Xiaozong poem then feeds [[chan-and-politics]]); the 《徑山詩選》 title page (compiler/publisher/year); confirm the author heading atop body p. 15 (琳老-poems attribution).

---

## 2026-10-12 — Ingest: Carpenter, "Zhiyi on the Six Practices"

**Source**: raw/3_David-Carpenter.pdf — David Carpenter, "Zhiyi on the 'Six Practices': The Role of Vipaśyanā in the Sequential Practice of the Dhyānas," *Journal of Chinese Buddhist Studies* 39 (2026): 71–122. Re-added to `raw/`, which **unblocks** the `zhiyi.md` + `cidi-chanmen.md` item from the earlier 2026-10-12 entry.

Curator direction: include a standalone Sarvāstivāda page; add Vietnamese (Sino-Vietnamese) forms throughout, flagged as wiki-supplied since Carpenter gives none; weight the pages toward the **practical meditation side** rather than the textual-history argument.

**New pages**:
- `wiki/carpenter-zhiyi-six-practices.md` — source summary: bibliographic details, the argument in five steps, what's new, notable passages, editorial notes.
- `wiki/term-six-practices.md` — the main practical page: the six (苦麁障 / 勝妙出); the twelve-fold result/cause contemplation for leaving the desire realm; deepening within the first dhyāna (觀支, nine grades, four kinds of meditator); the transitions 1st→2nd→3rd→4th; three expedients (not attaching, scolding, contemplative/destructive analysis); the intermediate-dhyāna "one basket short" warning; insight vs calming; limits as a worldly practice; Eight Noble Types; practical notes (difficulty of access, cart-wheel balance, access concentration suffices, three types of meditator); Zhanran/Zhili.
- `wiki/zhiyi.md` — life (as far as the sources go), meditation works table with Vietnamese titles, Zhiyi as a teacher of practice, his Abhidharma sources, later Tiantai; biographical details not in current sources listed under "Needs verification".
- `wiki/cidi-chanmen.md` — origin, the two senses of 禪, twenty-five preliminaries table, dhyānas, access/intermediate concentrations (Śāriputra Abhidharma), classes of dhyāna, relation to *Mohe Zhiguan* / *Xiao Zhiguan* / Guanding's frame.
- `wiki/samatha-vipasyana.md` — 止觀 in Zhiyi's words (two wheels, two wings); dhyāna+wisdom vs śamatha+vipaśyanā as one balance; alternation in practice; Carpenter's account of why the frame changed; Guanding's three kinds of *zhiguan*.
- `wiki/sarvastivada-abhidharma.md` — key texts with Taishō numbers; four antidotes / four paths (thief-and-door image); the sixteen and six ākāras with a comparison table (Kośa 6.49, T1536, T1546, Zhiyi); nine grades; four kinds of pure dhyāna; bordering (sāmantaka) concentrations; limit of the worldly path. Notes a **discrepancy in the source**: Carpenter's prose (p. 100) attributes calm/superior/escape to the truth of suffering, while his own table (p. 99) puts them under cessation.

**Updated**:
- `wiki/yuquan-monastery.md` — **corrected** the gloss of *Fahua Xuanyi* 法華玄義 ("Profound Meaning of the Lotus Sūtra", not "Words and Phrases", which is the *Fahua Wenju* 法華文句); linked Zhiyi and *zhiguan*; added related pages.
- `wiki/dazhidulun.md` — Zhiyi/Tiantai sentence expanded (Jiankang lectures; Lamotte's "Sarvāstivādin by training"); related pages.
- `wiki/seated-meditation-posture.md` — pointer from Zhiyi's 調身 section to [[zhiyi]] / [[cidi-chanmen]]; related pages.
- `wiki/so-tuc.md`, `wiki/tuy-tuc.md` — related link to [[term-six-practices]], noting Zhiyi's 六妙門 opens with 數/隨; historical link to *Phương Pháp Tọa Thiền* marked **needs verification**.
- `wiki/kumarajiva.md` — related link to [[zhiyi]].
- `wiki/glossary.md` — 31 term rows and 11 proper-name rows (see the glossary's Last-updated line).
- `wiki/index.md` — [[zhiyi]] under Historical figures; five new Concepts rows; Yuquan row links Zhiyi.

**Open items**: confirm Zhiyi's birthplace and the 智者大師 title from a biographical source; check whether Thích Thanh Từ's *Phương Pháp Tọa Thiền* draws on Zhiyi's *Xiao Zhiguan* / *Six Wondrous Gates*; a future `term-six-wondrous-gates` (六妙門) page would anchor that link if a source is added.

---

## 2026-10-13 — Hongzhi Zhengjue and silent illumination (web research + CBETA)

Curator asked to fill in the wiki on Hongzhi Zhengjue's thought from online sources. Curator owns Guo Gu, *Silent Illumination* (2021), and Schlütter, *How Zen Became Zen* (2008), but not Leighton's *Cultivating the Empty Field*. Page references to the owned books are left as `[p. ??]`. Curator flagged the Yuanwu Keqin connection (Hongzhi possibly studied with Dahui's teacher) as of interest.

**Raw sources added** — `raw/hongzhi-T2001/` (new folder; nothing existing modified):
- `_source.md` — manifest. CBETA XML-P5 T48n2001 downloaded from GitHub (cbeta-org/xml-p5). CC BY-NC-SA 3.0 TW.
- `mozhao-ming_默照銘.txt` — T48:100a25–b14 (卷八). Matches the Terebess copy exactly.
- `zuochan-zhen_坐禪箴.txt` — T48:98a28–b05 (卷八). The Taishō text is chain-form; the Terebess copy drops the repeated clauses.
- `fayu-selections_法語選.txt` — three 法語 passages from 卷六 (73c14ff., 74b25ff., 78b19ff.).

**New pages**:
- `wiki/hongzhi-zhengjue.md` — life, with source disagreements recorded (ordination; Yuanwu Keqin as teacher marked needs verification); Caodong revival; Hongzhi and Dahui (Schlütter items `[p. ??]`); works table with Taishō locations and fascicle compilers (卷六 普崇; 卷八 道京淨覺); full translation of the 坐禪箴; two 法語 passages translated.
- `wiki/term-mac-chieu.md` — silent illumination, weighted to practice: the two words; six practice points from Hongzhi's texts (each with a T48 location, checked against CBETA line markers); the two failure modes table; modern lineages (Sheng Yen, Guo Gu `[p. ??]`, Sōtō *shikantaza*); the Dahui controversy; editorial note comparing it with Trúc Lâm *Tri Vọng* (needs verification).
- `wiki/mozhao-ming.md` — 默照銘 full Taishō text, a fresh wiki translation couplet by couplet, allusion notes, and a reading guide. Two lines marked † for comparison with Guo Gu's translation.

**Updated**:
- Hongzhi links repointed from [[tiantong-temple]] to [[hongzhi-zhengjue]] in `chan-and-politics`, `dahui-zonggao` and `mount-jing-foremost-chan-temple`.
- `tiantong-temple` — links to the new pages.
- `jingshan-temple` — pointer at the Dahui–Hongzhi debate section.
- `yangqi-branch` — Yuanwu entry notes Hongzhi as a possible student.
- Related-page backlinks added on `dahui-letters`, `samatha-vipasyana` and `tri-vong`.
- `wiki/glossary.md` — 默照 row repointed to [[term-mac-chieu]]; 10 term rows and 11 proper-name rows added.
- `wiki/index.md` — [[hongzhi-zhengjue]] under Historical figures; [[term-mac-chieu]] and [[mozhao-ming]] under Concepts.

**Open items for the curator**:
1. Schlütter `[p. ??]`: the Caodong revival / Touzi Yiqing proxy transmission; whom Dahui's early attacks targeted (Zhenxie Qingliao?); Hongzhi–Dahui personal relations (recommendation for an abbacy, after-death arrangements); whether Hongzhi studied with Yuanwu Keqin.
2. Guo Gu `[p. ??]`: his framing of the practice; his translation of the 默照銘, to compare with the † lines (28, 36).
3. Ordination details (Ziyun vs Jingming) remain unresolved.
4. Leighton's book hosted as a PDF on Terebess is in copyright and was not used as a source.


## 2026-10-21 — Dharma talk ingest: Sơ Tổ Trúc Lâm, Part 8 — Tóm Yếu Bài Kệ (2026-09-03)

Source: `talks/2026-09-03-ThichPhuocTinh/` — a single text file the curator transcribed from a **video recording** (he was away; audio poor). It is not recorder clips. Read in full and discussed with the curator before writing. Curator decisions: number it **Part 8**; mark transcription doubts **[?]**; **omit charged political asides** from the translation and PDF, but keep them verbatim in a curator-only file for later study of the speaker's views.

**New files**:
- `output/talk-2026-09-03-so-to-truc-lam-8-english.md` — full translation (spoken register; translator's section headings with Vietnamese in parentheses; [?] and [ed: …] apparatus; 10 footnotes).
- `output/talk-2026-09-03-so-to-truc-lam-8.pdf` — 24 pp.
- `pdf-notes/2026-09-03-so-to-truc-lam-8.txt` — the PDF note box.
- `build/build_2026-09-03-so-to-truc-lam-8.py` — **new pattern**: it reads the PDF body directly from the full-translation .md (strips [[links]], [?], [ed: …]; footnotes become endnotes), so edits to the translation carry into the PDF on rebuild.
- `curator-notes/thich-phuoc-tinh-political-remarks.md` — **new folder and file**, curator-only, deliberately not in the index. Five entries: the 08-13 U.S.–Pacific digression (backfilled), plus four from this talk (two omitted: the Trump/"human printer" loyalty story and a "send them back where they were born" remark; two retained as part of the teaching: socialist morality after 1975, and education that manipulates the mind).
- `wiki/talk-2026-09-03-so-to-truc-lam-8.md` — talk page.
- `wiki/term-chan-ly-quy-uoc-tuyet-doi.md` — conventional vs. absolute truth, the two "planes."
- `wiki/term-ngu-nhan.md` — the five eyes; the pure Dharma eye of stream-entry. Notes the speaker's reversal of the Dharma eye and wisdom eye.

**Updated**:
- `wiki/glossary.md` — 20 term rows and 5 proper-name rows.
- `wiki/index.md` — the talk added to the Dharma Talks table; the two term pages added under Concepts (Vietnamese Buddhism).
- Backlinks to the talk (Related pages and Last updated): `sung-nghiem-sermon`, `tran-nhan-tong`, `tue-trung-thuong-si`, `thich-thanh-tu`, `truc-lam-monasteries`, `thanh-tinh-phap-than`, `term-biet-vong-khong-theo`, `talk-2026-07-23-phuoc-tinh-15`, `talk-2026-08-13-so-to-truc-lam-7`, `thich-phuoc-tinh`. The `thich-phuoc-tinh` page also points to the curator-notes file.

**Open items for the curator**:
1. The garbled passages marked [?]: the "stone walls" aside; hut names at Chân Không; "Little love" / "Taylor"; "thầy Na Uy"; the famine dates.
2. The woman in the Trump anecdote is identified as Natalie Harp (Right to Try, bone cancer; news source cited in the curator file). The car-trunk detail is unverified.
3. ~~Check whether `thich-thanh-tu.md` is out of date in describing the master as living~~ — the curator confirms (2026-10-21) that Thích Thanh Từ is still alive, so the page is correct.
4. Earlier talks (before 08-13) have not been combed for political remarks.

## 2026-10-22 — Dharma talk ingest: Sơ Tổ Trúc Lâm, Part 9 — The Final Days (2026-09-10)

Source: `talks/2026-09-10-ThichPhuocTinh/`, a single text file transcribed from a video recording. The file title *Sơ Tổ Trúc Lâm: Phần 9* confirms the series numbering. The curator asked for a straight translation. Conventions from Part 8 were applied: [?] for doubtful passages, and political asides either omitted or preserved in the curator notes. Nothing needed omitting this time.

**New files**:
- `output/talk-2026-09-10-so-to-truc-lam-9-english.md` — full translation with 11 footnotes. The *Thánh Đăng Lục* readings are set off as *Reading:*. The battery/camera interruption is cut as logistics. Two lines of Thâm Tâm's *Tống biệt hành* (1940) are summarized, not reproduced.
- `output/talk-2026-09-10-so-to-truc-lam-9.pdf` — 26 pp.
- `pdf-notes/2026-09-10-so-to-truc-lam-9.txt`
- `build/build_2026-09-10-so-to-truc-lam-9.py` — reads the body from the translation .md, like Part 8's script.
- `wiki/talk-2026-09-10-so-to-truc-lam-9.md` — talk page.
- `wiki/term-lieu-ngo-triet-ngo.md` — seeing the Way vs. complete awakening.

**Updated**:
- `wiki/tran-nhan-tong.md` — new section "Final year and death (1308)".
- `wiki/glossary.md` — 16 term rows and 13 proper-name rows. The characters for Bảo Sát and Tuyên Từ are marked unverified.
- `wiki/index.md` — the talk added to the Dharma Talks table; the new term page added under Concepts (Vietnamese Buddhism).
- Backlinks: `phap-loa`, `mazu-daoyi`, `truc-lam-yen-tu`, `thich-thanh-tu`, `truc-lam-monasteries`, `thanh-tinh-phap-than`, `tue-trung-thuong-si`, `sung-nghiem-sermon`, `talk-2026-09-03-so-to-truc-lam-8`, `thich-phuoc-tinh`, `term-ngu-nhan`.
- `curator-notes/thich-phuoc-tinh-political-remarks.md` — entries 6–8 added, all retained: the 9/11 memorials and his identification with the U.S.; Yên Tử honored under the present political system; regimes shelling Buddha statues (Bamiyan).

**Open items for the curator**:
1. Check the garbled readings against Thích Thanh Từ's printed *Thánh Đăng Lục* translation: "Tú Lâm temple at An Kỳ," "Tư Phúc temple" at Cổ Châu, the "bamboo of the south / trees of the north" question, the dates (17th/18th), and "Thầy Tự Giác."
2. ~~Verify the Zhaozhou "at thirty" and *Diamond Sutra* citations~~ — checked on 2026-10-23 against the *Jingde* record; see the entry below.
3. The speaker meant to finish the Trần Nhân Tông series today but didn't, so a Part 10 may follow.

## 2026-10-23 — New page: Jingde Record of the Transmission of the Lamp (景德傳燈錄)

The curator asked for an anchor page on the *Transmission of the Lamp* mentioned in the Part 9 talk, as a base for later work on Song Chan literature known in Trần Vietnam.

**Raw sources added**: `raw/jingde-chuandeng-lu-T2076/` (new folder; nothing existing modified). Excerpts are from CBETA XML-P5 T51n2076 (CC BY-NC-SA 3.0 TW), with `_source.md` as the manifest:
- Yang Yi's preface (196b–197a);
- the 1316 Yuan reprint notice;
- Zheng Ang's 1132 colophon (the Gongchen story);
- Hongzhi's reprint appeal;
- Nanquan's "at eighteen" line (445a16);
- the *Huayan* verse quoted in Dazhu Huihai's sermon (441a01);
- the "Silent Tong" (不語通) entry (268a28).

**New page**: `wiki/jingde-chuandeng-lu.md`. Contents: names; compiler and editors with the preface's own wording (Daoyuan; Yang Yi, Li Wei, Wang Shu; 52 generations, 1,701 people, 30 fascicles); editorial principles; the Gongchen authorship story; a fascicle-by-fascicle structure table; size (367,917 characters, per the 1316 notice); sources; later lamp records and kōan collections; reception in Lý–Trần Vietnam; the speaker's commentary; a citation note; English translations. Items not supported by the raw excerpts are marked *needs verification*: Daoyuan's teacher, the 1011 canon date, the Five Lamp Records dates, and the translations.

**Findings that change earlier pages**:
- "At eighteen I knew how to make a living" is **Nanquan's** saying in the *Jingde* record, not Zhaozhou's. Footnote 3 of the Part 9 translation is corrected.
- The last gāthā of Trần Nhân Tông is quoted in the *Jingde* record as from the *Huayan Sutra*. Footnote 11 is strengthened.
- Trần Nhân Tông's reply "What things are the Five Emperors and the Three Sovereigns?" is **not** in the *Jingde* record. It is Xuedou's verse line (*Blue Cliff Record*, case 3), which shows that the *Blue Cliff* material was also known.

**Updated**:
- Part 9 translation footnotes 3 and 11, and the Part 9 PDF rebuilt.
- `talk-2026-09-10-so-to-truc-lam-9` editorial note.
- Glossary row for the *Transmission of the Lamp* now links to the new page.
- Index: the new page added under Concepts.
- Backlinks: `tran-nhan-tong`, `phap-loa`, `mazu-daoyi`, `hongzhou-school`, `baizhang-huaihai`, `hongzhi-zhengjue`, `dahui-zonggao`, `ly-tran-chan-poetry`, `truc-lam-texts`.

**Open items**:
1. Verify Daoyuan's lineage (heir of Tiantai Deshao?), the 1011 canon date, and the *Fozu tongcan ji* draft title.
2. Check Zhaozhou's own record for an "at eighteen" line.
3. Check Cuong Tu Nguyen's argument on the Vô Ngôn Thông lineage and its relation to the *Jingde* entry for the "Silent Tong."
4. Next anchors for Song literature in Trần Vietnam: Trần Thái Tông's *Khóa Hư Lục*, the *Blue Cliff Record*, and Dahui's *Recorded Sayings* (T1998A).

## 2026-10-23 — Three more anchors for Song Chan literature in Trần Vietnam: Blue Cliff Record, Dahui's Recorded Sayings, Khóa Hư Lục

The curator asked for these as companions to [[jingde-chuandeng-lu]].

**Raw sources added** (new folders; nothing existing modified). Both are CBETA XML-P5 excerpts, CC BY-NC-SA 3.0 TW, each with a `_source.md` manifest:
- `raw/blue-cliff-record-T2003/`:
  - prefaces dated 1128, 1300 (Fang Hui), 1304 and 1305 (Zhou Chi);
  - case 3 (Sun-face Buddha), with Xuedou's verse and Yuanwu's Shenzong note;
  - postscripts dated 1125 (Guan Wudang), 1302 and 1317.
- `raw/dahui-yulu-T1998A/`:
  - Yunwen's memorial of 1171 and the Fuzhou colophon of 1172;
  - Zhang Jun's stupa inscription;
  - the fascicle structure.

**New pages**:
- `wiki/blue-cliff-record.md`. Covers the three layers (cases, Xuedou's 頌古, Yuanwu's 評唱) and the book's own account of its origin (1125, 1128). Covers Dahui's burning, as explained in the 1317 postscript. Covers the Yuan reprint by Zhang Mingyuan (prefaces 1300–1305). Case 3 is given in full, with Yuanwu's note that Emperor Shenzong kept Xuedou's verse out of the canon as satire of the state. Discusses Trần Nhân Tông's deathbed quotation and the possible routes by which he knew it, and the book's history in Vietnam.
- `wiki/dahui-yulu.md`. Covers names (T1998A and its companion T1998B), the 1171 memorial explicitly citing the *Chuandeng lu* precedent, the 1172 carving of 30 fascicles into the Pilu canon, the 1163 death date from the stupa inscription, and the 30-fascicle structure. Discusses its relevance to Trần lay-court Chan. Direct Trần quotations of Dahui are marked *needs evidence*.
- `wiki/khoa-hu-luc.md`. Covers Trần Thái Tông, the contents per Nguyễn Lang (1943 edition), the 43-case Niêm Tụng Kệ, the textual history (1840 woodblock R.1200; the Đống Cao vs. Quất Tụ 1850 editions), the authorship dispute, the modern translations, Song genre parallels, and Thích Phước Tịnh's assessment.

**Correction**: `xuedou-monastery.md` says the *Blue Cliff Record* "disappeared for nearly two centuries." A dated note was added: the 1317 postscript says the Yuan reprint drew on surviving printed editions (Xuedang and Sichuan).

**Updated**:
- Backlinks on 16 pages: `jingde-chuandeng-lu`, `xuedou-monastery`, `thao-duong-school`, `yangqi-branch`, `mazu-daoyi`, `jingshan-temple`, `dahui-zonggao`, `dahui-letters`, `hongzhi-zhengjue`, `tran-nhan-tong`, `tran-thanh-tong`, `truc-lam-texts`, `truc-lam-yen-tu`, `talk-2026-05-21-phuoc-tinh-12`, `talk-2026-09-10-so-to-truc-lam-9`, `tue-trung-thuong-si`.
- `truc-lam-texts` sections now point to the anchor pages.
- Index: two text rows under Concepts, and *Khóa Hư Lục* under Concepts (Vietnamese Buddhism).
- Glossary: 9 terms and 6 names.

**Open items**:
1. **The 43 Niêm Tụng Kệ cases.** No online text gave the case list. Obtain Thích Thanh Từ's *Khóa Hư Lục giảng giải* or a Hán edition and trace each case to its Song source. This is the key test of the Song-literature hypothesis.
2. Check the Trần texts for Dahui huatou language.
3. The date of Dahui's burning; the attribution of the "birds carrying flowers before the blue cliff" line; editions of the English translations.
4. The Chinese identities of Thiên Phong and Đức Thành.

## 2026-10-23 — Dharma talk ingest: Sơ Tổ Trúc Lâm, Part 10 (final) (2026-09-17)

Source: `talks/2026-09-17-ThichPhuocTinh/`, a single text file transcribed from video. It is the tenth and final session of the Trần Nhân Tông series. Part 8–9 conventions apply.

**New files**:
- `output/talk-2026-09-17-so-to-truc-lam-10-english.md` — full translation with 11 footnotes. The Hán originals of *Đăng Bảo Đài Sơn* and *Xuân vãn* have fresh English translations. Modern Vietnamese verse translations, including Ngô Tất Tố's, are summarized rather than reproduced.
- `output/talk-2026-09-17-so-to-truc-lam-10.pdf` — 24 pp.
- `pdf-notes/2026-09-17-so-to-truc-lam-10.txt`
- `build/build_2026-09-17-so-to-truc-lam-10.py`
- `wiki/talk-2026-09-17-so-to-truc-lam-10.md`

**Updated**:
- `wiki/writings-tran-nhan-tong.md` — new section 5 (the four lost works, with Hán titles and the speaker's readings) and section 6 (short poems, with Hán text and wiki translations of *Đăng Bảo Đài Sơn* and *Xuân vãn*).
- Glossary: 10 terms and 5 names.
- Index: the talk added to the Dharma Talks table.
- Backlinks: `tran-nhan-tong`, `avatamsaka-sutra`, `tue-trung-thuong-si`, `truc-lam-monasteries`, `truc-lam-yen-tu`, `thich-thanh-tu`, `hongzhou-school`, `term-lieu-ngo-triet-ngo`, `talk-2026-09-10-so-to-truc-lam-9`, `thich-phuoc-tinh`.
- `curator-notes/thich-phuoc-tinh-political-remarks.md` — entries 9–13.
  - Retained: Xuyun under Mao; young monks behaving like the "socialist criminal police"; the Ming destruction of literature and "an extremely cruel country, our neighbor China"; the Jewish people's cultural survival.
  - **Omitted**: the Israel / American politicians / Middle East digression.

**Open items for the curator**:
1. Verify the Hán characters and the primary source for the four lost-work titles.
2. The "small boat to Guangzhou with Trần Thánh Tông" episode is unclear in the transcript.
3. The speaker's critical remarks about former Trúc Lâm disciples and about conduct at Trúc Lâm centers are kept in the translation. Consider whether to soften them in any public use of the PDF.
4. *Sơn Phòng Mạn Hứng* was named but not taught, so a review session may follow.

## 2026-10-23 — Part 10 talk page: candidates for the "self-proclaimed awakened" former Trúc Lâm disciples

Added to the curator-facing Editorial note of `talk-2026-09-17-so-to-truc-lam-10`. These are candidates to explore, not identifications. Thích Thông Lạc is the strongest documented fit. Thích Diệu Thiện (Thiền Viện Phổ Môn, Sugar Land, TX) fits the "self-proclaimed awakened" part, but no Trúc Lâm background is documented. Thanh Hải Vô Thượng Sư is the likely reference of "Vô Thượng Sư," with no Trúc Lâm tie. Open questions are listed on the page.
- Update (same day): the curator supplied a biography of **Thích Thông Hội**: ordained by Thích Thanh Từ in 1973 in Vũng Tàu; self-dated enlightenment in 1979; in 2013 he co-founded Suối Từ Zen Monastery (Euless, TX) with Thích Diệu Thiện. This gives the Phổ Môn / Suối Từ pair a documented Trúc Lâm origin, so it is now the strongest candidate. The editorial note was revised to match.
- Update: the editorial note now cites Thông Hội's official biography (Universal Door Meditation Center site). It confirms ordination under Thích Thanh Từ at Chân Không at age 23, work building Thường Chiếu from 1975, a self-dated awakening in 1979, and his meeting Thích Diệu Thiện in Hawaii in 2004. The site names them as its only two "Awakened Ones." It is silent on when or why he left Trúc Lâm.
- `thich-phuoc-tinh.md`: added his Trúc Lâm years (Chân Không 1973; Thường Chiếu 1975; three-year home retreat; back to Chân Không 1980), from the Đại Đăng and Mắt Thương Nhìn Đời biographies. Also added an open question on when he moved to the Plum Village tradition: between 1980 and 1993 by the published dates, with Deer Park from 2001.
- `thich-phuoc-tinh.md`: added a Timeline (Niên biểu) table, 1947–present, with sources and the 1980–1993 gap marked.

## 2026-10-23 — New living page: A Trúc Lâm Pilgrimage (truc-lam-pilgrimage)

The curator asked for an ongoing pilgrimage page. It is compiled from the wiki and talks 7–10, with UNESCO details from the Vietnam National Authority of Tourism (the 2025 inscription of the Yên Tử – Vĩnh Nghiêm – Côn Sơn, Kiếp Bạc complex) and Ngọa Vân details from VietnamPlus (2024) and Việt Nam News.

The page covers classical clusters A–E, modern revival sites in the south, highlands and north, overseas centers, and an optional Chinese-roots extension. Each site has a confidence mark, there is a draft route shape, and the page ends with open questions and its own page log.

New finding: Ngọa Vân, where Trần Nhân Tông died, stands on **Bảo Đài mountain**. This plausibly links the place of his death to his poem *Đăng Bảo Đài Sơn* (Part 10). It is marked as the curator's inference.

Backlinks added: `truc-lam-yen-tu`, `truc-lam-monasteries`, `tran-nhan-tong`, `thich-thanh-tu`, `five-mountains-pilgrimage-circuit`, `phap-loa`, `huyen-quang`. Index updated.

## 2026-10-24 — Digitization begun: Levering 1978 dissertation on Dahui (stage 1)

Source: `raw/Ta-Hui-Levering.pdf`, Miriam L. Levering, *Ch'an Enlightenment for Laymen: Ta-hui and the New Religious Culture of the Sung* (Harvard Ph.D., 1978), 382 PDF pages. It is the curator's photocopy, and the notice reads "Copyright reserved by the author," so this is a **private study copy only: do not publish**.

Output: `output/levering-1978/`. The text was machine-OCR'd (Tesseract) and lightly cleaned. **[p. N]** markers follow Levering's pagination and each page's footnotes stay with it. The editor added ⟨pinyin 漢字⟩ glosses at a term's first occurrence. [漢字] marks where her handwritten characters stand in the typescript. Each chapter opens with a Wade-Giles → pinyin → characters table.

Stage 1 has the README, the front matter, the Introduction (pp. 1–17), Chapter I "Ta-hui's Life" (pp. 18–62), and the full glossary (526 entries, pinyin added; pp. 335–345).

Page offset: PDF = Levering + 13 through at least p. 191. The offset falls to +4 by the glossary (PDF 339 = p. 335), so some pages may be missing from the photocopy; this will be checked in a later stage.

Known OCR gaps: a few pages lose a footnote or merge it into the body, and some ü forms are misread.

Next stages: Chapters II–VIII, the Conclusion, the Historical Note, the appendices and the bibliography.
- Update (same day): **all chapters done.** OCR finished for all 382 PDF pages, and `output/levering-1978/` now holds the full text: Chapters II–VIII, the Conclusion, the Historical Note, Appendices A–C and the Bibliography. The footnote detection was improved, and stage 1 was rebuilt with it.
- **Missing pages found:** Levering **pp. 222–230 (Ch. VI, Hua-yen) are not in the photocopy.** PDF 234 is p. 221 and PDF 235 is p. 231. The page images confirm this, and the text does not continue across the break. Page map: PDF = p. + 13 up to p. 221, then PDF = p. + 4. The gap is marked in `06-ch6-hua-yen.md` and the README.

## 2026-10-27 — Source of Blue Cliff case 3 ("Sun-face Buddha, Moon-face Buddha")

The curator asked whether the Blue Cliff cases come from the *Jingde* record, and suggested checking case 3. Checked against CBETA:

- The *Jingde* record's Mazu entry has **no** 日面佛 dialogue. It gives a plain account of his death (T51:246b28–c03).
- The dialogue is in the *Zutang ji* (952; B25n0144, p. 562b10–12) and the *Tiansheng guangdeng lu* (1036; X78n1553, p. 450a22–23).
- The Blue Cliff wording (和尚近日尊候如何) matches the *Guangdeng lu* verbatim. The *Zutang ji* phrases it differently (四體違和) and was not in circulation in Song China.
- Conclusion (an inference): case 3 was most likely taken from the *Guangdeng lu*.

Added a "Where the case comes from" subsection with a three-source table to `blue-cliff-record.md`. Also added Wikipedia's figure (82 of 100 cases from the *Jingde* record, the rest mostly from Yunmen's record) to the page, marked as unverified.
- Update (same day): `blue-cliff-record.md` now records that Xuedou's line 五帝三皇是何物 is borrowed from Guanxiu's (禪月) poem 公子行, where it mocks a spoiled noble. This comes from Yuanwu's commentary (T48:143a21–24), which rejects the "satire of the state" reading as "emotional views" (情見). A gloss of the Three Sovereigns and Five Emperors was added too.

## 2026-10-28 — Background to the loss of Trần Nhân Tông's four works

Researched in response to Part 10 of the talk series. Added a "Background to the loss" note to `writings-tran-nhan-tong.md` §5, covering:

- Yongle's 1406 burn order, which exempts Buddhist and Daoist scriptures, and the 1407 "do not preserve anything" edict (*Yueqiao shu*, via Liam Kelley);
- the *Toàn thư* entry for 1418 (Hạ Thanh and Hạ Thì take books to Jinling);
- other causes of loss: Chế Bồng Nga's 1371 sack of Thăng Long, the later wars, and Lê Neo-Confucian orthodoxy.

Conclusion: the Ming account is plausible, but there is no documentation for these four titles in particular. Open question: whether Lê Quý Đôn or Phan Huy Chú list the titles as extant in their own day.

## 2026-10-30 — Overlap between the Gateless Barrier and the Blue Cliff Record

The CBETA texts T2005 and T2003 were compared by matching each *Wumenguan* case text against every *Blue Cliff* case. Five stories are shared:

| Story | *Wumenguan* | *Blue Cliff* |
|---|---|---|
| Juzhi's finger | 3 | 19 |
| Nanquan's cat | 14 | 63–64 |
| Three pounds of flax | 18 | 12 |
| Not mind, not Buddha, not things | 27 | 28 |
| A non-Buddhist questions the Buddha | 32 | 65 |

Added an "Overlap with the Gateless Barrier" section with a table, Taishō citations and the differences in framing to `blue-cliff-record.md`. There is no separate *Wumenguan* page yet.

## 2026-10-30 — Talk ingest: Nhị Tổ Pháp Loa, Part 1 (2026-10-29), Thích Phước Tịnh

Source: `talks/2026-10-29-ThichPhuocTinh/` (a single text file). This is the first talk of a new series on Pháp Loa, following the Sơ Tổ Trúc Lâm series.

**New files**
- `wiki/talk-2026-10-29-nhi-to-phap-loa-1.md`
- `output/talk-2026-10-29-nhi-to-phap-loa-1-english.md` (full translation, with 23 endnotes)
- `output/talk-2026-10-29-nhi-to-phap-loa-1.pdf` (24 pp.)
- `pdf-notes/2026-10-29-nhi-to-phap-loa-1.txt`
- `build/build_2026-10-29-nhi-to-phap-loa-1.py`

**Updated pages**
- `phap-loa.md`: new "Career and work" section with the speaker's timeline, plus the first poem with characters and a translation, and the death-verse variant 更漫寬.
- Backlinks on `thich-thanh-tu`, `dahui-yulu`, `dahui-zonggao`, `blue-cliff-record`, `huyen-quang`, `writings-tran-nhan-tong`, `thich-phuoc-tinh` and `truc-lam-yen-tu`.
- Glossary: 19 terms and 7 names. Terms include pháp danh, thị giả / thủ giả, phân tòa, kiết tập, định chức Tăng đồ, Tăng thống, Quốc giáo, lưu hương, cộng nghiệp / biệt nghiệp, tái lai and nối tổ đăng. Names include Zhantang Wenzhun, Thạch Thất Mị Ngữ, Thanh Mai and Siêu Loại.
- Index updated.
- `curator-notes/thich-phuoc-tinh-political-remarks.md`: entries 14 (Song "cultural gifts" as a prelude to invasion) and 15 (Ming burning of Trần books, second mention). Both are retained in the translation.

**Cross-reference.** The Zhantang → Yuanwu story is checked against Levering 1978, p. 21 (`output/levering-1978/`). This is the first use of the new reading edition.

**Open items**
- The speaker's slips are noted in the text: "Lê Thánh Tông"; an elegy attributed to Trần Anh Tông, who died in 1320; death in 1329 vs 1330; Thanh Mai equated with Côn Sơn.
- Check the first poem's title and characters against *Thơ văn Lý Trần*.
- Check Pháp Loa's dates against the *Tam Tổ Thực Lục*.

## 2026-10-31 — Source ingest: Daniela Campo, "Chan Master Xuyun" (raw/Chan_Master_Xuyun_The_Embodiment_of_an.pdf)

The source is chapter 3 of Ownby, Goossaert and Ji, eds., *Making Saints in Modern China* (OUP, 2017), pp. 99–136. It is a critical study of how Xuyun's authoritative *Nianpu* was composed. The PDF's embedded Chinese font is garbled, so the characters on the wiki page come from standard forms; romanizations follow Campo.

**`xu-yun.md` rewritten.** It existed only as a web-sourced stub from 2026-06-03. The new page keeps the earlier material where it is not contradicted, and adds:
- **The *Nianpu* as edited hagiography.** It was dictated in 1951 and edited by Cen Xuelü. Editions: 1953, 1957, 1962 (uncensored), and the censored current PRC edition. It draws on the early biographies of 1924, 1933 and 1936. Episodes were doubled to fill an extra ~25 years, and Xuyun took part in the legend himself: his 1952 claim of birth in 1840 named a date that does not exist.
- **Corrected dates.** Born c. 1864, not 1840; died about 95.
- **Restorations.** Six public monasteries, with dates and patrons, instead of "80+ temples."
- **The Nianpu's factual errors** about 1905–1912, and the episodes it omits (the Gushan revolt, Liurong 1947).
- **The Yunmen Incident in detail.** The siege of 31 March–28 June 1951 by Ruyuan district; Miaoyun's death; the hidden gold for the Guangxiao vow; Ananda Jennings; the 1944 land dispute; Foyuan and Li Jishen; the central commission.
- **Last years.** The BAC, and his defense of the Vinaya; Zhenru and the self-ordination of 1955; the 1957–58 accusations; the 1959 inscription 應無所住.
- **His renewals.** Monastic education, nuns, agriculture, lay participation, and transmission abroad.
- **A section on Thích Phước Tịnh's references,** with Campo's corrections.

**Related edits**
- Backlinks: `talk-2026-05-20-phuoc-tinh-11`, `talk-2026-09-17-so-to-truc-lam-10`.
- Glossary Xuyun row updated.
- Date corrected to "c. 1864; traditionally 1840" in `zhenru-temple`, `chan-training-centers-china` and `chan-geographic-history`.
- Part 10 translation footnote 3 updated, and its PDF rebuilt.
- Political-remarks entry 9: added a note that the Yunmen siege was a local action, which the central government stopped.
- Index line rewritten.

**Open:** the source of the "lived stubbornly long" photo caption the speaker quotes; Campo's 2013 book; the five-house transmission; Wikipedia's Quanzhou birthplace and "Tian and Tan wives."

## 2026-10-31 — Source ingest: *Empty Cloud: The Autobiography of Xu Yun* (raw/Empty-Cloud_The_Autobiography_of_Xu_Yun.pdf)

This is Charles Luk's translation of the *Nianpu*, revised and edited by Richard Hunn (Element, 1988), 320 pp. The text was read in full for the life chapters, 1840–1959. The discourses were skimmed.

**New page `wiki/empty-cloud.md`**
- What the book is: its editions, Cen Xuelü's notes, and the first-person to third-person break after 1951.
- An episode-by-episode table of the "commonly accepted" life (birth, family, austerities, Wutai and Wenji, the journey west, Gaomin, the finger, Zhongnan and the name, Jizu and Peking, Li Genyuan, the Association, Singapore 1916, Tang Jiyao, Gushan, Nanhua dreams and miracles, Yunmen 1951 with the Tuṣita vision, Zhenru, 1958, death). Each episode is set against Campo's assessment: documented, partly true, doubled, inserted, or motif.
- Unsourced claims in Hunn's introduction.
- Connections to Thích Phước Tịnh's anecdotes. The 1959 entry ("the same age as the ancient Master Zhaozhou… a candle in the wind… ashamed of my empty reputation") is the likely source of the speaker's "same age as Zhaozhou" humility story.

**Related edits**
- `xu-yun.md`: source added, pointer to `empty-cloud`, and the Zhaozhou note.
- Backlinks on `gaomin-temple`, `zhenru-temple`, `talk-2026-09-17-so-to-truc-lam-10` and `talk-2026-05-20-phuoc-tinh-11`.
- Index updated.

**Copyright:** the translation is quoted only in short phrases.
- Update (same day): `xu-yun.md` has a new section on *Essentials of Chan Practice* (參禪要旨 / *Tham Thiền Yếu Chỉ*). It gives an eight-part outline with Chinese and Vietnamese headings, the core teaching, and online sources (checked 2026-10-31): the Chinese full text on fodizi.tw, the *Fahui* on bfnn, Thích Thanh Từ's Vietnamese on nigioikhatsi.net, niemphat.vn and *Thiền Đốn Ngộ* Part 5 on thientruclam.info, and Luk's "The Ch'an Training" reposts. `truc-lam-texts.md` entry updated.

## 2026-10-31 — Source ingest: *Master Hsu Yun's Discourses and Dharma Words* (raw/Hsu-Yun_Dharma-Words.pdf)

Charles Luk's translations, 135 pp., compiled largely from *Ch'an and Zen Teaching, First Series* (1960).

**New page `wiki/xu-yun-dharma-words.md`**
- A contents table with overlaps. Luk's 1964 *Mountain Path* biography is a digest; Hunn's introduction and the two December 1952 discourses are identical to *Empty Cloud*.
- A full outline of "The Ch'an Training," which corresponds to 參禪要旨 / *Tham Thiền Yếu Chỉ* §§1–2: four prerequisites, posture, host and guest, huatou and doubt, the dangers, 照顧話頭 as turning the hearing back, the emperor's sweet-potato story, and difficulty and ease for beginners and old practitioners.
- A summary of the 1953 Jade Buddha Monastery Chan-week lectures.
- Small biographical discrepancies:
  - Luk gives the birth as "26 April 1840," against *Empty Cloud*'s 26 August;
  - Xuyun's claim to have followed the fleeing Guangxu emperor in 1900.
- Relevance to Trúc Lâm. The host/guest teaching is close to *biết vọng không theo*. The speaker's warning about impermanence on 2026-10-29 echoes Xuyun's "demon of impermanence."

**Correction.** `xu-yun.md` and `truc-lam-texts.md` had said 參禪要旨 rests on the 1953 Jade Buddha talks. In fact its core is a Fahui meditation-hall discourse given to working monks at one of his rebuilding monasteries, and the Jade Buddha talks are a separate set.

**Other edits:** backlinks on `empty-cloud`, `talk-2026-10-29-nhi-to-phap-loa-1` and `chan-qi`; index updated.
- Update (2026-11-01): added the Chinese text and pinyin of Hanshan's 高高山頂上 poem as Xuyun quotes it in 參禪要旨, with the standard-edition variants (unverified) noted, to `xu-yun-dharma-words.md`.

## 2026-11-01 — Hanshan Deqing's autobiography (new raw source and page)

The curator asked for the "Han Shan's Autobiography" cited in Xuyun's *Dharma Words* (second week, second day, p. 105): "Master Han Shan also followed this method and attained Samadhi during his stay on the Five Peaked Mountain."

- **New raw folder `raw/hanshan-nianpu-X1456/`.** It holds 憨山老人自序年譜實錄 (juan 53–54 of 憨山老人夢遊集), downloaded from the CBETA XML P5 (X73 no. 1456), with notes removed and X73 line references kept, plus `_source.md`.
- **New page `wiki/hanshan-deqing.md`.**
  - The distinction between 憨山 Deqing and 寒山 the poet, with the 1573 origin of the name.
  - The 1575 Longmen (North Terrace) passage in Chinese with a literal translation: the roaring stream; Miaofeng's "circumstances arise from your own mind"; Avalokiteśvara's perfect penetration; the single-log bridge; "I suddenly forgot my body, and the sound was silent"; the great treasury of light and the verse; the pot gathering dust.
  - 1576: verifying by the *Laṅkāvatāra*, Lianchi's visit, the five-day absorption and the "Chan illness."
  - English translations: Luk's *Practical Buddhism*, Cheung (1995), Chang (1959).
- Backlinks on `xu-yun`, `xu-yun-dharma-words` and `empty-cloud`; glossary names (憨山德清 vs. 寒山); index updated.

## 2026-11-02 — Yongzheng's palace Chan assemblies and Tianhui Shiche (Gaomin)

The curator asked about Xuyun's claim (Dharma Words, first week, second day, p. 59) that the Yongzheng Emperor held Chan weeks in the palace, that "over ten persons" awakened, and that "T'ien Hui Ch'e" of Gaomin awakened there.

**Checked against CBETA X68n1319, *Yuxuan yulu* 御選語錄 (1733).** Its last section, 當今法會, with the emperor's preface of Yongzheng 11 (1733), records 8 princes and ministers (including the future Qianlong, 弘曆) and 6 monks and Daoists who awakened under his prompting: 14 in all. All names are listed in `gaomin-temple.md`.

**Tianhui Shiche (天慧實徹, d. 1745) is not among them.** Sources on him:
- fjdh.cn's Gaomin history: summoned in 1733 as Yulin Tongxiu's Dharma-descendant; Gaomin abbot from winter 1735 by Yongzheng's posthumous order.
- Lingyin Si's anecdote: the seven-day palace ordeal, awakening on striking a pillar, the origin of Gaomin's running meditation.

**No source found** for Yongzheng "revising the rules" of the Chan week.

**Edits:** a new section in `gaomin-temple.md`, with Tianhui added to its abbots table; `xu-yun-dharma-words.md`; `chan-qi.md`; glossary names (雍正 / 天慧實徹).
- 2026-11-02: `chan-qi.md` — new section, "Relation to Japanese sesshin" (Ogawa 2021: medieval jōza; the Edo sesshin shaped by Ming-derived Ōbaku; a possible Song prototype, the seven-day 小限).
- 2026-11-04: `xu-yun.md` — new section, "Xuyun and Dahui." Xuyun does not name Dahui in any of the three raw/ texts; he cites Gaofeng Yuanmiao instead. Includes Lin Juandi (2012) on how Xuyun's huatou (一念未生) differs from Dahui's, and the Yunju connection (Levering pp. 25–26). Backlink on `dahui-zonggao`.

## 2026-11-06 — Talk ingest: Nhị Tổ Pháp Loa, Part 2 (2026-11-05), Thích Phước Tịnh

Source: talks/2026-11-05-ThichPhuocTinh/ (one text file). Pháp Loa's Dharma words, five passages, with commentary on the one thread from *tuệ tri* (Nikāya) through *chân tâm thường trụ* (*Śūraṅgama*) to *mặt mũi thật* (Chan).

- New: `output/talk-2026-11-05-nhi-to-phap-loa-2-english.md` (full translation, 18 notes), `output/talk-2026-11-05-nhi-to-phap-loa-2.pdf` (27 pp.), `pdf-notes/2026-11-05-nhi-to-phap-loa-2.txt`, `build/build_2026-11-05-nhi-to-phap-loa-2.py`, `wiki/talk-2026-11-05-nhi-to-phap-loa-2.md`.
- `phap-loa.md`: new section "Dharma words (pháp ngữ)."
- CBETA checks (T51n2076): Daoxin to Farong 0227a18 (百千法門, where the Vietnamese has "three thousand"); Huineng to Huiming 0232a10; Linji 六道神光 0446c20.
- Glossary: 15 terms and 6 names.
- Backlinks: surangama-sutra, avatamsaka-sutra, thanh-tinh-phap-than, khoa-hu-luc, thich-phuoc-tinh, talk Part 1; index row.
- Curator notes: political-remarks entry 16 (the "elected" *Pháp chủ*).
- Open: the Hán text of the Dharma words in the *Tam Tổ Thực Lục*.

## 2026-11-07 — New page: five-watch songs and hô canh verses

Prompted by the chant sung solo with the bell before the 7 PM and 4 AM sittings at Đại Đăng Monastery.

- New `wugeng-zhuan.md`:
  - the two Dunhuang five-watch songs, the *Praise of the Southern School* (南宗讚) and Shenhui's 南宗定邪正五更轉 (Ren Bantang nos. 1025–1034), with Chinese, pinyin and draft English;
  - the hô canh verses: Plum Village (watches 1 and 5) and the five-watch version (Ventura/An Lạc), with Chinese reconstructed from the Sino-Vietnamese;
  - a table for telling them apart by line pattern.
- Open: the Đại Đăng text itself (the curator is obtaining the bell-striker's copy and the YouTube recording).
- Same day, later: **identified the Đại Đăng chant** ("Hộ Thiền") as the first and fifth watches of the *Night-Sitting Verse* (夜坐偈) at the end of Bodhidharma's *Treatise on Awakening to Nature* (悟性論, 少室六門, T48n2009, 0373a08–a28). Added §0 to `wugeng-zhuan.md` with all five watches in Chinese, pinyin and English, and the Vietnamese as sung.
- 2026-11-08: `output/ho-thien-canh-mot-canh-nam.xlsx`, a learner's spreadsheet of the Đại Đăng Hô Thiền (watches 1 and 5): Vietnamese syllables with literal English glosses and line meanings. Linked from `wugeng-zhuan.md` §0.
- 2026-11-08: `output/ho-thien-canh-mot-canh-nam.pdf`, a two-page learner's handout made from the spreadsheet (first watch on page 1, fifth watch on page 2).
- 2026-11-08: `output/ye-zuo-ji-first-fifth-watch-chinese.pdf`, a two-page Chinese handout of the 夜坐偈 first and fifth watches (Taishō T48n2009): each character with pinyin and a literal English gloss, plus line meanings.

## 2026-11-08 — PDF footnote cleanup: no local file references

- Pháp Loa Part 2: the PDF was rebuilt with the curator's edited note (`pdf-notes/2026-11-05-nhi-to-phap-loa-2.txt`).
  - The footnote on the noon talk was removed.
  - The curator-notes reference was removed from the *Pháp chủ* note.
  - "See [[…]]" wiki pointers were removed from the footnotes.
  - Three footnotes that were wholly `[ed:]` were unwrapped so readers see them (MN 10; *Lục thời sám hối khoa nghi*; Yongjia).
  - The footnotes are now numbered 1–17.
- Pháp Loa Part 1: the PDF was rebuilt after removing a local Levering path and a "see writings-tran-nhan-tong §5" pointer that had leaked into the printed endnotes.
- The earlier PDFs (Parts 8–10) were checked; no local references print.
- `CLAUDE.md` § Talk PDF format: new rule that footnotes are for outside readers. No local paths, wiki links or notes about the local collection.

## 2026-11-13 — Avataṃsaka hub page and Sudhana on Wonderful Peak

- `avatamsaka-sutra.md` restructured as the **hub** for the sūtra:
  - topic and talk index tables, to be extended as parts get their own pages;
  - the nine assemblies in seven places;
  - Chengguan's four parts (faith, understanding, practice, realization);
  - the Sudhana chapter mapped to the stages;
  - what follows the chapter (Samantabhadra's Practices and Vows from T293).
- New `sudhana-wonderful-peak.md`: the sūtra text (T279 fasc. 62), Chengguan (T1735), Li Tongxuan (T1739), *Blue Cliff Record* 23 (T2003) and Thích Phước Tịnh's reading, with a comparison table. Checked in CBETA.
- Backlinks: blue-cliff-record, talk-2026-11-05-nhi-to-phap-loa-2; index.
- The same material was also put in a Claude Doc for sharing ("Sudhana on Wonderful Peak").

## 2026-11-13 — Liturgy booklet transcriptions gathered in one raw folder

- Moved the six per-section transcriptions of *Nghi Thức Sám Hối* (VAN-SAM-HOI, TAM-QUY, NGU-GIOI, CHI-TAM-PHAT-NGUYEN, BA-TU-QUY-Y, VAN-PHAT-NGUYEN) from raw/ into `raw/nghi-thuc-sam-hoi/`. File contents are unchanged.
- Added a manifest, `_source.md`.
- Updated the paths in the 6 section wiki pages, `term-sam-hoi`, the 5 English translations in output/, and the master page `nghi-thuc-sam-hoi`.
- `raw/Nghi Thuc Sam Hoi.rtf` (the full-booklet OCR) is left at the top level.

## 2026-11-14 — Bilingual liturgy booklet: pilot

`output/booklet-pilot/` is a half-letter booklet with Vietnamese on the left page and English on the right, covering Văn Sám Hối (3 spreads, ending with the celebrant's verse) and Tam Quy (1 spread). Noto Serif 11.5 pt.

- **Outputs**: a spreads proof PDF, a single-pages PDF, per-page txt files, and Data Merge CSVs (UTF-8 and UTF-16, with ¶ for line breaks); see the README.
- **Sources**: Vietnamese corrected per the OCR corrections file; a new line-matched chanting English.
- **Build**: `build/booklet/content.py` and `build_booklet.py`, which run a fit check before building.
- **Open**: check *tánh tà mê* against the print (the scan has *hạnh*).

## 2026-11-14 — Bilingual liturgy booklet: complete

`output/booklet/` holds the whole of *Nghi Thức Sám Hối* as a half-letter booklet, Vietnamese on the left page and English on the right.

- **Size**: 52 pages (cover, 24 spreads, 3 blanks).
- **Sections**: session opening, Tán Pháp, Heart Sutra (the Trúc Lâm English), Lễ Phật Tổ, Văn Sám Hối, Tam Quy, Ngũ Giới, Chí Tâm Phát Nguyện, Hồi Hướng / Phục Nguyện, Ba Tự Quy Y, Văn Phát Nguyện, and Phương Pháp Tọa Thiền (8 spreads).
- **Outputs**: one txt per page, spreads and pages PDFs, Data Merge CSVs.
- **Build**: `build/booklet/content.py` and `build_booklet.py`.
- The pilot folder has been moved to `_to_delete/`.
- **Open items** (check against the print): *tánh tà mê*, *Thềm thang*, *lên đùi mặt*, *thô ồn*.
- 2026-11-14: added `output/booklet/nghi-thuc-sam-hoi-all-pages.txt`, all pages in one file with page markers. The build script now regenerates it; the per-page files are kept.

## 2026-11-15 — Talk ingest: retreat closing talk, Giữ Giới — Phòng Hộ Sáu Căn

Source: talks/2026-11-15-RetreatTalk-7/ (MIC019 and MIC020 transcripts). The teacher refers to himself as Thông Giải [?] and is not Thích Phước Tịnh; to be confirmed.

- **New files**:
  - `output/talk-2026-11-15-giu-gioi-phong-ho-sau-can-english.md` (14 notes);
  - its PDF (17 pp.);
  - `pdf-notes/2026-11-15-giu-gioi-phong-ho-sau-can.txt`;
  - `build/build_2026-11-15-giu-gioi-phong-ho-sau-can.py`;
  - `wiki/talk-2026-11-15-giu-gioi-phong-ho-sau-can.md`.
- **Omitted**: the master of ceremonies' introduction. The questioner is introduced only as "a retreat participant."
- **CBETA checks**: SA 1167, the tortoise (T02n99, 0311c09); *Yijiao jing*, "take the Prātimokṣa as teacher" and "a poor man finding treasure" (T12n389, 1110c20–22).
- **Glossary**: 10 terms.
- **Backlinks**: ngu-gioi, eight-precepts, chi-tam-phat-nguyen, tran-nhan-tong; index row.
- No political remarks.
- 2026-11-15: speaker confirmed by the curator as **Thích Thông Giải**. Updated the PDF header (rebuilt), the translation header, the wiki talk page and the index.

## 2026-11-16 — Jingshan Temple: modern state (2026)

- `wiki/jingshan-temple.md` — added a **Modern state (2026)** section: the 2021 reconstruction on Song-era plans preserved in Japan (from [[mount-jing-foremost-chan-temple]]); the curator's fall-2026 visit (fully restored, possibly finer than the original, the best woodwork the curator has seen in a Chinese temple); current abbot [[jiexing]] (121st, installed 2014). Updated the summary, sources, last-updated line and visitor notes.
- `wiki/index.md` — Jingshan row now notes the 2021 rebuild and the current abbot.
- Later the same day: added **Photographs (September 2026)** to `wiki/jingshan-temple.md` — five curator photos (`raw/IMG_7152`, `7154`, `7159`, `7160`, `7162`.jpeg, taken 2026-09-17) with transcribed signboards (徑山萬壽禪寺, 萬年正續, 潮音堂 / 藏經樓, 凌霄閣, 觀音殿, 明代古香爐) and the 1980s pre-reconstruction photo; added the tea fields near the bronze Guanyin, which the guide said the monks still harvest. raw/ files untouched.
- Curator confirmed the IMG_7160 drawing is a reconstruction design drawing; noted that the temple museum displays photographs of the Song drawings recovered from Japan (not photographed).

## 2026-11-16 — New concept page: Samādhi

- `wiki/term-samadhi.md` — created from a Q&A session with the curator (also kept as the Claude Doc "Samādhi in Chinese and Vietnamese Buddhism"): translation table, India → Tiantai → Chan development, Vietnamese/Trúc Lâm usage, the three samādhi terms in the liturgy booklet (thiền định p. 18, trăng Định p. 13, chân như Tam-muội ấn pp. 16–17), the savikalpa/nirvikalpa comparison, and modern Western usage. General background marked as needing verification.
- `wiki/glossary.md` — samādhi row expanded (三摩地, 等持) and linked; 14 related terms added.
- `wiki/index.md` — term-samadhi added under Concepts.

## 2026-11-17 — New concept page: The Five Ranks

- `wiki/five-ranks.md` — created at the curator's request after a Q&A on Tozan's Five Ranks. It has the Taishō text of Dongshan's five verses (T47n1986B, p. 525c; read via the Wikisource transcription and checked against a Dharma Drum paper's citation) with a fresh translation and four allusion notes (迷頭認影, 當今諱, 火裏蓮, 炭裏坐), plus the 兼中至/偏中至 variant, Caoshan's gloss and lord–vassal table, the Five Ranks of Merit, the *Jewel Mirror Samādhi* hexagram lines, and later history (Caodong, Sōtō, Hakuin per Ruggieri 2000). Claims without a source are marked as needing verification. No `raw/` source.
- Correction: the chat answer said 偏中至 was Dongshan's original fourth rank. The Taishō text reads 兼中至, and the page records the variant instead.
- Backlinks added: mozhao-ming (note 2 + related), term-mac-chieu, hongzhi-zhengjue, hongzhou-school (Caodong row), surangama-sutra, ly-tran-chan-poetry, zhenru-temple.
- `wiki/glossary.md` — 正偏 row repointed to [[five-ranks]]; 9 terms and 3 names added.
- `wiki/index.md` — five-ranks added under Concepts.

## 2026-11-22 — New study page: Heart Sutra hanzi

- `wiki/heart-sutra-hanzi.md` — the 117 distinct characters of the 心經 (268 characters with the title, counted from the curator-verified text in [[heart-sutra-study-zh-en]]), ordered by frequency; ties go in order of first appearance. Columns: day, traditional, simplified (28 differ), pinyin (Buddhist chanting readings, e.g. 般若 bōrě), English meaning, number of uses. Transliteration-only characters are marked (sound "…").
- `output/heart-sutra-hanzi.csv` — the same list as a CSV (UTF-8; simplified column filled in for every row), e.g. for Anki.
- `wiki/index.md` — added under Concepts (Vietnamese Buddhism), after tam-kinh.
- Later the same day: added **Hán-Việt** and **Strokes** columns to the page and the CSV (the CSV also gains the sutra phrase each character first appears in). New `output/heart-sutra-hanzi-practice.pdf` (120 pp.: a 3-page index, then one page per character). Each page has a large model in a 米字格 box, pinyin, Hán-Việt, meaning, simplified form, stroke count and uses, the first phrase containing the character (character in red), numbered stroke-order diagrams, and a practice grid whose first row is for tracing. Stroke counts and order come from hanzi-writer-data (Make Me a Hanzi, Arphic Public License; mainland stroke-order standard). 罣 is missing from that data (11 strokes per Unihan; its model is printed in a standard font, with no diagrams). Reproducible: `build/build_heart_sutra_hanzi.py` + `build/heart-sutra-hanzi-strokes.json` regenerate the page, the CSV and the PDF.
- Later the same day: new `wiki/heart-sutra-hanzi-by-strokes.md` + `output/heart-sutra-hanzi-by-strokes.csv` + `output/heart-sutra-hanzi-by-strokes-practice.pdf` (120 pp.), the same list ordered by stroke count (1–25; same-count characters ordered by frequency), each row with its frequency rank. The frequency page links to it. The build script now writes both orderings. Both CSVs gain a "Freq. rank" column. Index row added.

## 2026-11-24 — Project instructions: canon citation standard

- `Claude.md` — added "Canon citations" under Citation rules: the standard form is **T47, no. 1986B, p. 525c1** (ranges `p. 525c1–14`; same pattern for X, J, etc.), used in wiki pages, PDF footnotes and notes. The compact CBETA line ID (`T47n1986B_p0525c01`) is for search keys only. Older variant styles are converted when a page is next edited.

## 2026-11-24 — Local CBETA canon in reference/cbeta

- Downloaded the official **CBETA XML P5 release 2026R2** (github.com/cbeta-org/xml-p5) into `reference/cbeta/xml-p5/` (5,017 texts, 2.1 GB). An earlier download of the internal working repository (cbeta-git/xml-p5a) was removed with the curator's permission.
- `reference/cbeta/cbeta_to_txt.py` converts it to searchable text in `reference/cbeta/txt/` (1.1 GB, ~13 million lines). Each line is labelled with its CBETA line ID. All gaiji resolved.
- `reference/cbeta/README.md` describes the format, searching and updating.
- `Claude.md` — new section "Reference collection (`reference/`)": lookup collection, not a source; search `txt/`; cite in the standard form.
- Spot checks: T47, no. 1986B, p. 525c1–8 matches the Five Ranks verses used in [[five-ranks]] (CBETA reads 冲天志 where the page has 沖天志). p. 525c9–10 has Dongshan's own question on 向/奉/功/共功/功功 (the Five Ranks of Merit). T48, no. 2006, p. 313c23ff. (*Rentian yanmu*) has the lord–vassal correspondences. These items in five-ranks.md can now be verified.

## 2026-11-24 — five-ranks.md verified against CBETA

- `wiki/five-ranks.md` — every canon citation checked in the local CBETA 2026R2 copy and given in the standard form. Changes:
  - Sources list rebuilt.
  - Verse 4 text corrected to 冲天志 (CBETA).
  - Caoshan's gloss located (T47, no. 1987A, p. 527a5–7) and extended, with a noted contradiction: the *Rentian yanmu* pairs 背理就事 with 正中來, not 正中偏.
  - 兼中至/偏中至 settled as far as the canon allows: Juefan Huihong's objection and the 偏中至 recension (T48, no. 2006, p. 314b12, 314b23–28, 314c8–18), the *Blue Cliff* case 43 quotation (T48, no. 2003, p. 180b3), and mixed usage in Caoshan and Hongzhi.
  - New **Variant readings** table (Ruizhou / Rentian yanmu / Blue Cliff). Rank 4 要迴避 vs 不須避 reverses the sense.
  - **Correction:** the lord-and-vassal table was replaced with what Caoshan actually says (T47, no. 1987A, p. 527a10–12): lord = upright position, vassal = inclined position, 臣向君 = 偏中正, 君視臣 = 正中偏, 君臣道合 = 兼帶. The earlier one-to-one table is not supported.
  - Five Ranks of Merit confirmed as Dongshan's (T47, no. 1986B, p. 525c9–22; T48, no. 2006, p. 315c19ff.).
  - *Baojing sanmei*, Yajñadatta (T19, no. 945, p. 121b10) and lotus-in-fire (T14, no. 475, p. 550b4) cited.
  - [[blue-cliff-record]] added to related pages.
  - Still unverified (not in the canon): Sōtō/Dōgen remark, Vietnamese reception.

## 2026-11-25 — five-ranks.md: timeline of the sources

- `wiki/five-ranks.md`:
  - New **Timeline of the sources** section, Shitou to the Taishō, with CBETA citations: no verses in the *Zutang ji* (952); name only in the *Jingde chuandeng lu* (1004); first datable commentary by Fenyang (c. 1000); earliest full text in Huihong's *Chanlin sengbao zhuan* (1119–1124); later Blue Cliff, Dahui, *Rentian yanmu*, *Wudeng huiyuan*; T1986B is a Ming compilation (1630s *Wujia yulu*); T1986A/T1987A/B are Edo editions.
  - The translation note now states that the base text is Ming and that Huihong's text is the earliest surviving one.
  - The variant-readings table now runs chronologically and adds the *Sengbao zhuan*.
  - Sources list extended.

## 2026-11-25 — Five Ranks in Vietnam

- `wiki/five-ranks.md` — the "Vietnam" item under Later history is replaced with findings, kept separate by period:
  - Lý–Trần: no confirmed discussion found, only likely indirect contact via the *Jingde chuandeng lu* and *Blue Cliff Record*.
  - 17th century: Caodong arrives with Thủy Nguyệt (north, 1667) and Thạch Liêm (south, 1694). Thích Thanh Huy's claim that the ranks were used with Linji's Tứ liệu giản is unsourced.
  - Modern: Thích Thanh Từ's Vietnamese translation in *Thiền sư Trung Hoa* vol. 2 (page needed; curator may borrow a copy), Nguyên Giác's 2025 article, and Thích Thanh Huy's Vietnamese rank and lord–vassal names.
  - Thích Phước Tịnh's talks mention Tào Động only in passing.
- `wiki/ly-tran-chan-poetry.md` — the thesis's gloss of Trần Thánh Tông's 五玄 as the Five Ranks is marked doubtful. CBETA never uses 五玄 for the Five Ranks; it usually means Tiantai's 五重玄義 or Huayan's 玄門.

## 2026-11-26 — Five Ranks verses word by word

- `wiki/five-ranks-verses-word-by-word.md` — new study page: the five verses character by character (hanzi, pinyin, English gloss) with line translations. Base text: the Taishō / *Wudeng huiyuan* wording. Variants from Huihong, Yuanwu and the *Rentian yanmu* are listed under each verse, with a note on which reading to memorize (no single standard; Yuanwu's is a mixture).
- Linked from [[five-ranks]]; index row added.
- Also noted (not yet on a page): the *Jewel Mirror Samādhi* in T47, no. 1986B is 376 characters, 94 four-character lines (p. 525c24–526a19).

## 2026-11-26 — New page: Jewel Mirror Samādhi

- `wiki/jewel-mirror-samadhi.md` — the full poem in 47 couplets with a fresh translation. Base text: Huihong's *Sengbao zhuan* (X79, no. 1560, p. 492b18–c13), the first publication. The page also has:
  - Variant readings from the *Rentian yanmu*, T1986A and T1986B. The later editions agree with each other on 宜, 終不得物 and 石女; T1986B's 銀怨 is a copying error.
  - Huihong's account of the poem's discovery (Zhu Yan, 1108) and his own doubt that Dongshan wrote it, suspecting Yaoshan (p. 494b6–12).
  - Prevalence: daily Sōtō chanting, Western centers, Sheng Yen; Vietnam not documented.
  - Twelve notes, with allusions verified in CBETA: *Dazhidu lun* fire simile, *Nirvāṇa Sūtra* infant practice, *Lotus* ten kalpas, Nanquan's cat and ox, Dongshan's stream verse.
- Links added from [[five-ranks]]. Glossary row for 寶鏡三昧歌 now points to the new page. Index row added.

## 2026-11-26 — SFZC Jewel Mirror translation; word-by-word page

- New source: `raw/SFZC-daily_sutras_Song_of_the_Jewel_Mirror_Samadhi.pdf` (SFZC daily sutras, pp. 16–18), added by the curator. It follows the later recension (終不得物, 石女).
- `wiki/jewel-mirror-samadhi.md`:
  - SFZC listed as a source.
  - New "Comparison with the SFZC chanting translation" section (7 rows; short quotes only).
  - Couplet 30 revised to SFZC's concessive reading ("even when … still flows on").
  - Couplet 37 corrected: 馵 = a horse with a white hind leg (was "hobbled").
  - Note 9 updated with SFZC's interpretation.
- `wiki/jewel-mirror-samadhi-word-by-word.md` — new: 47 couplets × 8 characters with pinyin, gloss and translation. Follows the later wording (T1986B with 盌 and 狸). The character sequence was verified to match exactly. Huihong and other variants are noted under 8 couplets.
- Index rows added. Curator has ordered Sheng Yen, *The Infinite Mirror* (hard copy), to compare; page numbers to come.

## 2026-11-27 — GitHub setup: wiki and notes

- `.gitignore` (new, folder root) — whitelist: only `wiki/` and `notes/` (plus `.gitignore`) are tracked; `.DS_Store` ignored.
- `notes/` (new) with `README.md` — the curator's own notes, synced via GitHub.
- `Claude.md`:
  - `notes/` added to the folder structure.
  - New sections "Curator notes (`notes/`)" (read only when asked, never modify) and "GitHub (`.gitignore`)" (desktop edits the wiki; laptop reads the wiki and writes notes; curator pushes with GitHub Desktop).

## 2026-11-28 — Talk ingest: Nhị Tổ Pháp Loa, Part 3 (2026-11-26, Thích Phước Tịnh)

- Source: `talks/2026-11-26-ThichPhuocTinh/PhapLoa-3-ThichPhuocTinh.txt` (single file, ~14k words).
- `output/talk-2026-11-26-nhi-to-phap-loa-3-english.md` (new) — full translation, 15 footnotes (CBETA: X83 no. 1578; T48 nos. 2005, 2003, 2008; T51 nos. 2076, 2077).
- `pdf-notes/2026-11-26-nhi-to-phap-loa-3.txt`, `build/build_2026-11-26-nhi-to-phap-loa-3.py`, `output/talk-2026-11-26-nhi-to-phap-loa-3.pdf` (33 pp.) — new.
- `wiki/talk-2026-11-26-nhi-to-phap-loa-3.md` (new) — synopsis, themes, passages, editorial note (speaker's conflations; facts to check; copyright).
- `wiki/phap-loa.md` — new section "Encounter dialogues and last days" (works, death, Tịnh Trí title, Viên Thông stupa).
- Backlinks: huyen-quang, tue-trung-thuong-si, thich-thanh-tu, thich-phuoc-tinh, Part 1 and Part 2 talk pages.
- `wiki/glossary.md` — 12 terms, 6 names (see its Last updated line).
- `wiki/index.md` — Dharma Talks row.
- No political remarks logged.
