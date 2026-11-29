# Nghi Thức Sám Hối — OCR proofreading and corrections

Source proofread: `raw/Nghi Thuc Sam Hoi.rtf` (curator's full-booklet phone OCR). Compared against correct Vietnamese orthography and the standard liturgical texts (Thích Thanh Từ's Nguyện Hương / Khai Kinh Kệ, the Bát-Nhã Tâm Kinh, and the sections already ingested).

## The big picture — recurring OCR error classes

1. **`đ` read as `d`** — by far the most common. Dozens of words: *đầu→dầu, được→dược, đều→dêu, đến→dến, đoạn→doạn, đùi→dùi, đem→dem, đối→dối, đứng→dứng, đỡ→dò*. Almost every stray `d` at the start of a syllable should be `đ`.
2. **`iê` / `ê` collapsed to `i`/`ê`** — especially *thiền→thiên, phiền→phiên, tiếng→tiềng*.
3. **Final-consonant tone slips** — *lần→lân/làn/lăn, thẳng→thăng, thắng→thăng, thắt→thăt*.
4. **Single wrong diacritic** — *Hổ→Hồ, tối→tôi, thờ→thở, thản→thán, đầy→đãy, sạch→sách, chỉ→chi, khởi→khơi*.

The full per-page list below is exhaustive so you can fix the file. A short list of **legitimate spellings you should NOT "correct"** comes first, because some look odd but are intentional.

## Legitimate — do NOT change

- **chơn** (= chân), **rún** (= rốn, navel), **giựt** (= giật), **dồn gòn** (kapok stuffing) — Southern/older forms, correct here.
- **Nhựt** (the counting method's name; the OCR mangled it to *Nhặt* — see p. 20, that one IS an error).
- **quy / qui** and **quỷ / quỉ** — both variants acceptable.
- **quản lý đại chúng** (p. 15) — this booklet's wording; the more common text has *thống lý*, but keep as printed.
- **Đại-Đầu-Đà, Tỳ-Bà-Thi, Di Lặc** — proper names, correct.

## Structural / non-spelling issues

- **Văn Sám Hối (pp. 7–8) is duplicated** — the whole block from *"Sát sanh hại vật thân gây tạo…"* to *"…thể sáng tròn"* appears twice (lines ~63–67 then ~68–72). The **first** copy is the more corrupted one (*Sat sanh hại vạt than gày tạo*); the **second** is cleaner but has *Đông→Đồng* twice. Keep one clean copy.
- **Ngũ Giới precept 5 (pp. 11–12)** — a fragment of the fifth precept is repeated (*"lầm với thân nhân… ma túy th đều tránh xa"*), and in that repeat *thảy* dropped to *th*. Delete the stray repeat.
- **"Đức Thế Tôn" is split across a line** (p. 2, "…Đức Thế / Tôn") — join it.

---

## Page-by-page corrections

### Page 2 — Kệ Nguyện Hương / Tán Phật / Tán Pháp
- *rừng **Thiên** hương* → **rừng thiền hương** (forest of meditation).
- ***Chiên dàn** vườn tuệ* → **Chiên đàn** (sandalwood).
- *hình non **thắm*** → **non thẳm** (deep/lofty).
- *(3 lần, **dứng lên**)* → **đứng lên**.
- *Nguyện hiểu nghĩa chơn Đức Thế / **Tôn*** → join: **Đức Thế Tôn**.
- *(3 **lăn**)* → **(3 lần)**.

### Page 4–5 — Bát-Nhã Tâm Kinh
- *cho **dến** không có già chết* → **cho đến**.
- *không có chứng **đăc*** → **chứng đắc**.
- *xa **hắn** điên đảo* → **xa hẳn**.
- *là **vô đắng chú*** → **là vô đẳng đẳng chú** (無等等咒 — note the missing repeated syllable, not just a diacritic).
- *(3 **lân**)* → **(3 lần)**.

### Page 6 — Lễ Phật Tổ
- *Vị Lai Phật Di Lặc-**Tồn*** → **Di Lặc Tôn**.
- *Tố Sư Pháp-Loa* → **Tổ Sư Pháp-Loa** (Tố → Tổ).
- *"**Chitam danh le: Tat ca chui vi To Sui An-Do**"* → this line lost all diacritics: **"Chí tâm đảnh lễ: Tất cả chư vị Tổ Sư Ấn-Độ, Trung-Hoa, Việt-Nam."** (chui vi→chư vị, To Sui→Tổ Sư, An-Do→Ấn-Độ).

### Pages 7–8 — Văn Sám Hối
- *Hôm nay tỉnh giác con sám hối, **Hồ** thẹn* → **Hổ thẹn**.
- *Sân si **tật đô** hạnh tà mê* → **tật đố**; and **hạnh tà mê** is very likely **tánh tà mê** (a deluded/wayward *nature*) — worth confirming against the print.
- *Gạt lường ác khẩu lời vu oan,**Sat sanh hại vạt than gày tạo*** → add a space after the comma; **Sát sanh hại vật thân gây tạo** (Sat→Sát, vạt→vật, than→thân, gày→gây).
- (second copy) ***Đông** phát Bồ-Đề* → **Đồng phát**; ***Đông** nhập chân như* → **Đồng nhập**.

### Page 10 — Tam Quy
- *(đánh 1 **tiềng** chuông - xá)* → **tiếng**.
- *tôn **thở** kính trọng* → **tôn thờ**.
- *Thích Ca Mâu **Nỉ*** → **Mâu Ni**.
- *bậc **thây** giác ngộ* → **bậc thầy**.
- *(đánh 1 tiếng **chuỗng** / **chuồng** - xá)* → **chuông** (several times).
- ***Quả y** Pháp là* → **Quy y Pháp**.
- *Quy y Phật **rôi**, Chúng **còn** không* → **rồi**, **Chúng con**.
- *Trời, Thần, **qui vật*** → **quỷ vật** (or quỉ vật).

### Pages 11–12 — Ngũ Giới
- Title *Ngũ **Giời*** → **Ngũ Giới**.
- *cũng không **nhân tâm** giết hại* → **nhẫn tâm** (have the heart to).
- *không **khơi** lòng **tham lên** hay **giựt lây*** → **khởi** lòng **tham lấy** hay **giựt lấy**.
- *bảo vệ **tải sán cua ngươi*** → **tài sản của người**.
- *chúng con **chi** một vợ* → **chỉ**.
- *làm **diều** tà vạy* → **điều tà vạy**.
- *mà **hăng** nói lời chân thật* → **hằng**.
- *khiến tâm trí rối loạn mờ **tôi*** → **mờ tối**.
- *chuốc lỗi **lâm** với thân nhân* → **lỗi lầm**.
- *khiến **chún còn** đầy đủ nghị lực* → **chúng con**.
- Stray **"Ả"** and **"&"** after the bell rubric are OCR artifacts of the bell/bow glyph — delete.

### Page 13 — Chí Tâm Phát Nguyện
- Title *Chí Tâm Phát **Nguyên*** → **Phát Nguyện**.
- *trăng Định mãi tròn **đãy*** → **tròn đầy**.
- *Năm nguyện **pháp trăn** không khởi diệt* → **pháp trần**.
- *Tám nguyện nghe suốt **bò** Tam thiên* → **bờ Tam thiên**.
- *Mười hai nguyện mến thích **Tồ Sư Thiên*** → **Tổ Sư Thiền**.

### Page 14 — Chí Tâm Hồi Hướng / Phục Nguyện
- *Ân cần **đầu củi** lễ Từ Tôn* → **đầu cúi**.
- ***Thêm thang** Thập Địa* → likely **Thềm thang** (the flight of steps) — your cleaner re-scan of this page read *Thềm*.
- ***Cưa Thiên** thường nghiêm tịnh* → **Cửa Thiền**.
- *Mưa Pháp hằng **nhuẩn** gội* → **nhuần gội**.
- ***Vui hướng cánh** thái bình* → **Vui hưởng cảnh thái bình**.

### Pages 16–17 — Văn Phát Nguyện
- *Nguyện con **dứt sách** mọi não phiền* → **dứt sạch**.
- *Yêu ma **qui mị** không ngăn nổi* → **quỷ mị** (or quỉ mị).

### Page 18 — Phương Pháp Tọa Thiền
- ***Hăng** ngày* → **Hằng ngày**.
- *sanh tử **phiên não*** → **phiền não** (also recurs pp. 20).
- *Phật phương tiện **chi** dạy* → **chỉ dạy**.
- *đi, đứng, ngồi, **năm*** → **nằm**.
- *trạng thái **tinh thức*** → **tỉnh thức**.
- *tọa **thiên** … thù **thăng*** → **tọa thiền … thù thắng**.

### Page 19 — A. Nhập
- *tọa **thiên**; đặt **bò doàn** … Ngồi lên **bò doàn** … giữa **bò đoàn*** → **tọa thiền**, **bồ đoàn** (all three).
- *mới kéo chân **ngôi*** → **kéo chân ngồi**.
- *Nếu **ngôi** bán già* → **ngồi**.
- *chân mặt để lên **dùi** trái* → **đùi trái** (and *để lên mặt* likely *lên đùi mặt*).
- *lấy bàn tay trái để lên **ban tay mật*** → **bàn tay mặt**.
- *hoặc ngược lại cũng **dược*** → **được**.
- *hai **dầu** ngón tay cái* → **đầu**.
- *Chuyển động thân 5 **lân**, ban **đâu** mạnh, sau yếu **dân*** → **5 lần, ban đầu mạnh, sau yếu dần**.
- ***Ngôi** lưng **thăng** … cũng **dừng dể** cong hoặc **eo*** → **Ngồi lưng thẳng … cũng đừng để cong hoặc ẹo**.
- *Chiều chóp mũi ngay **dầu** ngón tay cái, hai trái tai **dối** xứng* → **đầu**, **đối xứng**.

### Page 20
- *6 **tác tử** giao điểm* → **6 tấc từ giao điểm**.
- *gương mặt bình **thán ngôi** yên* → **bình thản ngồi yên**.
- *cũng **dừng** mạnh … phải **đêu** nhẹ nhẹ, **tương** như* → **đừng mạnh … phải đều … tưởng như**.
- *vô khắp châu **thần*** → **châu thân**.
- ***Tư dây vẻ** sau **chi** hít thở **bắng** mũi **dêu đêu** nhẹ nhẹ* → **Từ đây về sau chỉ hít thở bằng mũi đều đều nhẹ nhẹ**.

### Pages 20–21 — Sổ Tức / Tùy Tức / Tri Vọng
- Heading *1. **Số** Tức Quán* → **Sổ Tức Quán**.
- *2 cách Quán Sổ Tức: **Nhặt** và Khoan* → **Nhựt và Khoan** (and the bullet *• **Nhặt**:* → **Nhựt**).
- *hít vô **thờ** ra **dếm** hai* → **thở ra đếm hai**.
- *suốt thời gian tọa **thiên*** → **tọa thiền**.
- *Thở hơi ra đến **đầu*** → **đến đâu**.
- *bước sang giai **doạn** Tri Vọng* → **giai đoạn**.
- *Tri Vọng: **Đâu** tiên … liền biết vọng không theo … cho **dến** vọng thưa dần … chấn **chinh** thân trang* → **Đầu tiên … cho đến … chấn chỉnh**. (Good news: this page confirms the phrase **"biết vọng không theo"** verbatim — the ingested Tri Vọng translation is right.)

### Page 22
- *Trong lúc tọa **thiên*** → **tọa thiền**.
- *bài nguyện **hôi** hướng* → **hồi hướng**.
- *"Nguyện **dem** công đức này"* → **đem**.
- *máu huyết theo hơi **thờ** lưu thông* → **hơi thở**.
- *Động cái **dầu** … Xoay **dầu** sang phải* → **đầu** (both).

### Page 23
- *Động thân 5 **làn**, **làn** chót dời 2 bàn tay úp lên 2 **đâu** gối* → **5 lần, lần chót … 2 đầu gối**.
- *xoa hai tai 20 **làn**, xoa **dầu** 20 làn … xoa **cố** 20 làn* → **20 lần … xoa đầu … xoa cổ 20 lần**. (This page also adds *xoa cổ 20 lần* — "rub the neck" — which was missing from the earlier scan; worth adding to the translation.)
- *Đối tay và làm ngược lại 10 **lãn*** → **10 lần**.
- ***lưn** tay xoa lên lưng, hai tay kết hợp **xo: lượt*** → **lưng bàn tay xoa lên lưng … xoa một lượt**.
- *xoa **thăt** lưng, mông, **dùi** … sự **dau** nhiều* → **thắt lưng, mông, đùi … sự đau**.
- *một tay **dò** cổ chân* → **một tay đỡ cổ chân**.
- *xoa mạnh từ **dùi** đến bàn chân* → **từ đùi**.

### Page 24
- *Khi xả **thiên*** → **xả thiền**.
- *"Nhưng đừng **thô ồn**"* → check the print; probably **thô** (rough) — the phrase is likely *đừng làm thô/ồn* ("don't be rough or noisy"); the current *thô ồn* reads oddly.

---

## Notes for the wiki (not spelling)

- Pages **2–6** (Kệ Nguyện Hương, Tán Phật, Tán Pháp, **Tâm Kinh / Heart Sutra**, Lễ Phật Tổ) are the session opening and are **not yet ingested** — ready to add, and the Heart Sutra can link to the existing `raw/HeartSutra*` files.
- Page 21 confirms an extra Sổ Tức sentence ("once counting is fluent and you no longer lose count, move to Tùy Tức") and page 23 adds "xoa cổ" — minor completeness fixes for the sitting-manual translation whenever you want them.
