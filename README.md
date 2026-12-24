# Web học tiếng Nhật N5 → N1: Kế hoạch và chỉ đạo thực hiện

**Mục lục:** 1. Vai trò · 2. Quy tắc bắt buộc · 3. Tài liệu tham khảo · 4. Giáo án và ôn tập · 5. Tính năng · 6. Kỹ thuật và dữ liệu · 7. Phân công theo giai đoạn · 8. Prompt · 9. Checklist duyệt

---

## 1. Vai trò và quy trình

| Ai | Làm gì | Kiểm tra chéo |
|---|---|---|
| **Bạn** (chủ dự án) | Chuyển bài giữa các AI, tạo và nghe thử audio, dùng thử, quyết định cuối | |
| **C** = ChatGPT Plus 6.3 Astra | Toàn bộ code | Giải thử câu hỏi của Gemini |
| **G** = Gemini Pro Neon | Toàn bộ nội dung | Rà code của ChatGPT ở phần liên quan nội dung |
| **Claude** | Duyệt cuối từng giai đoạn: ĐẠT hoặc CẦN SỬA | |

Mỗi việc đi theo một vòng:

1. Bạn giao **một mã việc** (ví dụ P1-C2) kèm README.md.
2. AI phụ trách làm, script kiểm tra tự động phải chạy qua.
3. AI còn lại kiểm tra chéo.
4. Claude duyệt khi xong cả giai đoạn.
5. Lỗi được trả về đúng AI đã làm.

## 2. Quy tắc bắt buộc

1. **Nội dung biên soạn.** Website và sách ở mục 3
2. **Cào, chép hay viết lại** bài học, bài đọc, audio, câu hỏi, mục lục từ website, sách hoặc đề thi.
3. Đề trên web là **đề mô phỏng**, không gắn nhãn "đề thật".
4. **Furigana không được làm lộ đáp án.**
5. Phân cấp từ vựng, ngữ pháp N5–N1 là ước lượng (JLPT không công bố danh sách chính thức), phải ghi rõ trên web.
6. Không AI nào tự đổi schema (mục 6). Muốn đổi thì đề xuất và chờ duyệt.

## 3. Tài liệu tham khảo


### 3.1 Website (khảo sát cấu trúc ngày 23/12/2026)

| Trang | Điểm đáng học hỏi |
|---|---|
| [vnjpclub.com](https://www.vnjpclub.com/) | Chia bài theo kỹ năng, flashcard/SRS, đề thi, bật/tắt furigana.
| [onjlpt.com](https://onjlpt.com) | Luyện nhanh 10 câu, luyện theo dạng bài, luyện đề, bảng xếp hạng, phòng học chung |

Bảng xếp hạng và phòng học chung cần tài khoản và máy chủ, nên để sau bản phát hành đầu.

### 3.2 Google Drive

[Thư mục](https://drive.google.com/drive/u/0/folders/1l8pNEzuN_Sh3LrHx8X6MNmnuAXvA3AZC): 108 file (14 PDF, 1 PPTX, 39 MP3, 54 WMA).

| Nhóm | Hiện có | Cách dùng |
|---|---|---|
| N5 | Bản dịch và giải thích ngữ pháp, sách giáo khoa, nghe, đọc, mẫu câu, bài tập ngữ pháp, Kanji, bài tập Kanji. Audio: 54 WMA, chỉ thấy `Disc A` | 
| N4 | Bản dịch và giải thích ngữ pháp, nghe, đọc, mẫu câu, bài tập chuẩn, Kanji. Audio: 39 MP3 của CD1 (bìa sách ghi 3 CD) | Như trên |
| Bảng chữ cái | PPTX 98 slide | Làm Bài 0 nếu bạn được phép dùng; thay ví dụ `くそ` ở slide 20 |
| N3–N1, đề JLPT | Không có | |

### 3.3 Sách theo cấp

| Cấp | Ngữ pháp, tổng hợp | Từ vựng, Kanji | Nghe, đọc | Luyện đề |
|---|---|---|---|---|
| **N5** | Minna no Nihongo I; Mondaishuu; TRY! N5; Nihongo 500 Mon (N4–N5) | Kanji Look and Learn (kèm workbook); Kanji Master N5; Nihongo Challenge Kanji | Choukai Tasuku (25 bài); Topic 25 bài đọc | Tanki Master Drill N5; Zettai Goukaku N5; JLPT Koushiki Mondaishuu N5 |
| **N4** | Minna no Nihongo II; Sou-matome N4 (bản mới); Speed Master N4; TRY! N4; Shin Kanzen Master N4 | Sou-matome N4 Từ vựng, Hán tự; Basic Kanji Book; Kanji Look and Learn; bảng tổng hợp N4 | Mimikara Oboeru N4; Mainichi no Kikitori 50 Nichi | 500 câu hỏi N4; Gokaku Dekiru N4; Gokaku Kanzen Moshi N4; đề các năm |
| **N3** | Shin Kanzen Master Bunpou; Sou-matome Bunpou; TRY! | Mimikara Oboeru Goi; Shin Kanzen Goi; Speed Master; Sou-matome Kanji; Kanji Look and Learn | Shin Kanzen Dokkai; Speed Master Dokkai; N3 Dokkai Mondai 55+; Mimikara Oboeru Choukai; Shin Kanzen Choukai | Goukaku Dekiru; Zettai Goukaku; Moshi Taisaku |
| **N2** | Shin Kanzen Master; Sou-matome; TRY! | Mimikara Oboeru; Kanji Master; Speed Master; bộ Tango / Goi | Shin Kanzen Master (đọc); Mimikara Oboeru (nghe) | 500 câu hỏi; Gokaku Dekiru; Supa Moshiki; đề các năm |
| **N1** | Shin Kanzen Master; [Sou-matome](https://unojapano.com/somatome-n1-fullset/); TRY!; Speed Master; 生きた素材で学ぶ 新・中級から上級への日本語 | [Mimikara Oboeru](https://vnjpbook.com/bo-mimikara-oboeru-n1-ban-dich-tieng-viet-kem-cd-bo-mimikara-n1-ban-dich-tieng-viet/); Nihongo Tango N1 (khoảng 3.000 từ theo tổng hợp) | Shin Kanzen Master (đọc); Mimikara Oboeru (nghe) | Power Drill; Drill & Drill N1; đề các năm |

- N5 thường mất khoảng 3–4 tháng nếu học đều.
- Hai đường dẫn mua sách chưa được kiểm tra; chọn bản chính hãng.
- "Đề các năm" trên mạng thường không chính thức; ưu tiên 公式問題集.

## 4. Giáo án và ôn tập

### 4.1 Số bài

Giáo án do dự án tự sắp xếp. **Bài 0** là bảng chữ cái, không tính vào chu kỳ ôn.

| Cấp | Số bài | Từ mới/bài | Mẫu ngữ pháp/bài |
|---|---|---|---|
| N5 | 25 | 30 | 4 |
| N4 | 25 | 30 | 5 |
| N3 | 30 | 55 | 5 |
| N2 | 30 | 60 | 6 |
| N1 | 30 | 80 | 6 |

### 4.2 Mỗi bài gồm

| Mục | Nội dung | Luyện tại bài | Dự phòng cho ôn tập |
|---|---|---|---|
| Từ vựng | Từ, cách đọc, Hán Việt, nghĩa, loại từ, ví dụ, audio | 20 câu | 10 câu |
| Ngữ pháp | Công thức, giải thích, lưu ý, 3 ví dụ và 3 câu kiểm tra nhanh cho mỗi mẫu | 15 câu | 8 câu |
| Nghe nói | 1 hội thoại shadowing, 3 đề nói, script và giải thích | 6 câu nghe | 4 câu |
| Đọc hiểu | Bản dịch và giải thích ẩn, mỗi bài đọc 3 câu hỏi | 2 bài đọc | 1 bài đọc |

Từ N3 trở lên, thêm: so sánh mẫu gần nghĩa (kèm 2 câu phân biệt), và một hội thoại hoặc đoạn văn dùng các mẫu của bài.

### 4.3 Ôn tập

Áp dụng **riêng cho từng mục**, đếm lại ở mỗi cấp. Sau mỗi 2 bài có bài nhỏ, sau mỗi 5 bài có bài lớn. Ở bài 10, 20, 30 làm bài nhỏ trước. Bài 25 nằm trong bài lớn 21–25.

| Mục | Bài nhỏ (2 bài) | Bài lớn (5 bài) | Thời gian |
|---|---|---|---|
| Từ vựng | 20 câu | 50 câu | 10 / 25 phút |
| Ngữ pháp | 15 câu | 40 câu | 10 / 30 phút |
| Nghe nói | 8 câu + 1 đề nói | 20 câu + 3 đề nói | 10 / 25 phút |
| Đọc hiểu | 2 bài đọc | 5 bài đọc | 12 / 30 phút |

Code tự sinh bài ôn từ ngân hàng câu hỏi: chia đều giữa các bài, dùng câu dự phòng và ưu tiên câu từng sai. Bài lớn đạt từ 70% thì đánh dấu hoàn thành, không khóa bài tiếp theo.

## 5. Tính năng

| Tính năng | Yêu cầu |
|---|---|
| Furigana | Mọi Hán tự có cách đọc; `<ruby>`; một nút bật/tắt toàn web, lưu lựa chọn; sinh nháp bằng Kuroshiro/Kuromoji rồi rà soát |
| Flashcard | Chọn một bài, nhiều bài, cả cấp, từ chưa thuộc; xáo Fisher–Yates không lặp trong một vòng; Nhật↔Việt và nghe đoán nghĩa; Leitner 0, 1, 3, 7, 14 ngày |
| Kanji (gộp vào từ vựng) | Chạm Hán tự xem âm on/kun, Hán Việt, thứ tự nét |
| Luyện theo dạng bài | Lọc theo dạng, giải thích vì sao từng đáp án sai, đo thời gian mỗi câu |
| Nghe nói | Tốc độ 0.75x/1x; script hiện sau khi trả lời; ghi âm shadowing bằng MediaRecorder; nhận dạng giọng nói chỉ là phụ, không tính điểm |
| Audio | TTS có giấy phép phù hợp (ví dụ VOICEVOX, ghi công từng giọng), xuất MP3 sẵn, người nghe kiểm tra trọng âm |
| Tiến độ | IndexedDB, xuất/nhập sao lưu, chọn số bài mỗi tuần và nhắc tiến độ |
| Tài liệu của tôi | Mở PDF, audio trên máy, lặp đoạn A–B, tự gắn trang/track vào bài. báo rõ khi gặp WMA |
| Thi thử JLPT | Theo bảng dưới |

### Thi thử JLPT

| Cấp | Các phần (phút) | Đỗ /180 | Điểm liệt |
|---|---|---|---|
| N1 | Kiến thức + Đọc 110; Nghe 55 | 100 | 19/60 mỗi phần |
| N2 | Kiến thức + Đọc 105; Nghe 50 | 90 | 19/60 mỗi phần |
| N3 | Từ vựng 30; Ngữ pháp + Đọc 70; Nghe 40 | 95 | 19/60 mỗi phần |
| N4 | Từ vựng 25; Ngữ pháp + Đọc 55; Nghe 35 | 90 | 38/120 và 19/60 |
| N5 | Từ vựng 20; Ngữ pháp + Đọc 40; Nghe 30 | 80 | 38/120 và 19/60 |

- Số liệu từ nguồn thứ cấp; đối chiếu lại thời gian, điểm và số câu từng dạng trên jlpt.jp trước khi phát hành.
- Hết giờ tự nộp, không quay lại phần trước. Tải lại trang không được thêm giờ. Tự lưu đáp án.
- Phần nghe phát một lần, không tua, không dừng.
- Furigana theo đúng đề; nếu bật thêm, kết quả ghi "có hỗ trợ".
- Chỉ hiển thị **điểm ước tính** vì không tái tạo được điểm quy đổi của JLPT.
- 2 đề mỗi cấp ở bản đầu, sau đó tăng lên 5.

## 6. Kỹ thuật và chuẩn dữ liệu

Next.js, TypeScript, Tailwind, xuất tĩnh; Cloudflare Pages hoặc Vercel. Nội dung là JSON trong repo. Đăng nhập và đồng bộ (Supabase) làm sau. Ưu tiên điện thoại, có chế độ tối, font Noto Sans JP.

```
/content/{n5..n1}/lesson-01/{vocab,grammar,listening,reading}.json
/content/exams/{level}/exam-01.json
/public/audio/
/src/{app,components,lib}
/scripts/{validate-content,generate-audio}.ts
/docs/reviews/
```

Trang: `/`, `/[level]`, `/[level]/[skill]/[lesson]`, `/[level]/[skill]/review/[range]`, `/flashcard`, `/exam`, `/my-files`, `/progress`.

Từ vựng:
```json
{
  "id": "n5-l01-v001",
  "word": [{"t": "学生", "r": "がくせい"}],
  "kana": "がくせい",
  "hanViet": "HỌC SINH",
  "meaning": "học sinh, sinh viên",
  "pos": "noun",
  "example": {
    "ja": [{"t": "私", "r": "わたし"}, {"t": "は"}, {"t": "学生", "r": "がくせい"}, {"t": "です。"}],
    "vi": "Tôi là sinh viên."
  },
  "audio": "/audio/n5/l01/v001.mp3",
  "source": "extracted",
  "sourceRef": "Minna no Nihongo I - Bài 1",
  "status": "draft"
}
```

Câu hỏi:
```json
{
  "id": "n5-l01-g-q001",
  "lesson": 1,
  "skill": "grammar",
  "type": "single_choice",
  "pool": "practice",
  "prompt": [{"t": "私", "r": "わたし"}, {"t": "（ ）"}, {"t": "学生", "r": "がくせい"}, {"t": "です。"}],
  "choices": [[{"t": "は"}], [{"t": "を"}], [{"t": "で"}], [{"t": "へ"}]],
  "answer": 0,
  "explanation": "は đánh dấu chủ đề của câu.",
  "source": "rewritten",
  "sourceRef": "Minna no Nihongo I - Bài 1",
  "status": "draft"
}
```

`Text` là mảng `{t, r?}`. Mọi bản ghi có `source`, `sourceRef`, `status`, `needsCheck` (tùy chọn) theo quy định bên dưới. Câu hỏi có thêm hai trường tùy chọn: `passageId` (đọc hiểu) và `audio` (nghe).

Ngữ pháp (`grammar.json`): `examples` đủ 3 câu, `quickCheck` đủ 3 id; từ N3, `compareWith` chứa id mẫu gần nghĩa.

```
{
  "id": "n5-l01-g001",
  "pattern": "N1 は N2 です",
  "structure": "Danh từ 1 + は + Danh từ 2 + です",
  "explanation": "Dùng để giới thiệu hoặc khẳng định.",
  "notes": ["は làm trợ từ đọc là わ."],
  "examples": [{"ja": Text, "vi": "..."}],
  "quickCheck": ["n5-l01-g-q001", "n5-l01-g-q002", "n5-l01-g-q003"],
  "compareWith": [],
  "source": "extracted",
  "sourceRef": "Minna no Nihongo I - Bài 1",
  "status": "draft"
}
```

Nghe nói (`listening.json`):

```
{
  "dialogues": [{"id": "n5-l01-d001", "lines": [{"speaker": "A", "ja": Text, "vi": "..."}], "audio": "/audio/n5/l01/d001.mp3", "source": "original", "status": "draft"}],
  "speakingPrompts": [{"id": "n5-l01-s001", "prompt": "...", "sample": Text, "source": "extracted", "sourceRef": "Minna no Nihongo I - Bài 1", "status": "draft"}],
  "questions": []
}
```

Đọc hiểu (`reading.json`): mỗi bài đọc có 3 câu hỏi.

```
{
  "passages": [{"id": "n5-l01-r001", "pool": "practice", "text": Text, "translation": "...", "questionIds": [], "source": "extracted","sourceRef": "Minna no Nihongo I - Bài 1", "status": "draft"}],
  "questions": []
}
```

Đề thi (`exam-01.json`):

```
{
  "id": "n5-exam-01",
  "level": "n5",
  "sections": [{"name": "vocabulary", "minutes": 20, "questionIds": []}],
  "questions": [],
  "source": "extracted",
  "sourceRef": "Minna no Nihongo I - Bài 1",
  "status": "draft"
}
```

`vocab.json` và `grammar.json` là mảng chứa bản ghi từ/mẫu cùng các câu hỏi của mục đó.

- `pool`: `practice` hoặc `review`.
- `source`: `original` (tự biên soạn), `rewritten` (viết lại từ tài liệu hoặc nguồn internet), hoặc `extracted` (cào, chép, trích từ website, sách, đề thi hoặc file ở mục 3).
- `sourceRef`: tên sách/bài, tên file, URL website hoặc đề thi nguồn; tùy chọn khi `source` là `original`, bắt buộc khi `source` là `rewritten` hoặc `extracted`.
- `status`: `draft` → `cross_checked` → `approved`. Web chỉ phát hành `approved`.
- `needsCheck: true` đánh dấu chỗ AI không chắc.

`validate-content.ts` tự bắt: sai schema, trùng id, thiếu số lượng, Hán tự thiếu cách đọc, đáp án ngoài phạm vi, vị trí đáp án đúng bị lệch, thiếu file audio, bài thiếu một trong 4 tệp (khi `--release`), thiếu `sourceRef` khi `source` khác `original`. Nhờ vậy AI kiểm tra chéo chỉ cần tập trung vào tiếng Nhật, nghĩa và logic.

## 7. Phân công theo giai đoạn

Làm lần lượt. Giai đoạn trước ĐẠT mới sang giai đoạn sau. Trong một giai đoạn, làm theo cột "Cần trước".

### P0. Nền móng

| Mã | Ai | Việc | Cần trước |
|---|---|---|---|
| P0-C1 | C | Khung dự án | |
| P0-C2 | C | Schema (Zod), script kiểm tra, dữ liệu mẫu đúng và sai | P0-C1 |
| P0-G1 | G | Giáo án N5 (25 bài): chủ đề, từ, mẫu ngữ pháp | |

**Đạt khi:** build được, script bắt đúng lỗi mẫu, giáo án không trùng và đúng cấp.

### P1. Thí điểm N5 bài 0–5

| Mã | Ai | Việc | Cần trước |
|---|---|---|---|
| P1-G1 | G | Bài 0 (bảng chữ cái) | P0 |
| P1-G2 | G | Từ vựng, ngữ pháp bài 1–5 | P0 |
| P1-G3 | G | Nghe nói (kèm script), đọc hiểu bài 1–5 | P1-G2 |
| P1-C1 | C | Trang 4 mục, furigana, kiểm tra nhanh, Kanji | P0 |
| P1-C2 | C | Flashcard và sinh bài ôn | P1-C1 |
| P1-C3 | C | Trình nghe, ghi âm, script tạo audio | P1-C1 |
| P1-B1 | Bạn | Tạo audio, nghe kiểm tra | P1-G3, P1-C3 |

**Đạt khi:** học được bài 1–5 trên điện thoại; bài nhỏ 1–2, 3–4 và bài lớn 1–5 chạy đúng ở cả 4 mục.

### P2. Hoàn thiện N5

| Mã | Ai | Việc | Cần trước |
|---|---|---|---|
| P2-G1 | G | Bài 6–25, mỗi lượt 2 bài | P1 |
| P2-G2 | G | 2 đề mô phỏng N5 | P2-G1 |
| P2-C1 | C | Máy thi tính giờ | P1 |
| P2-C2 | C | Tiến độ, sao lưu, lịch tuần, luyện theo dạng | P1 |
| P2-C3 | C | Tài liệu của tôi | P1 |
| P2-B1 | Bạn | Tạo audio, thi thử trọn đề | Các việc trên |

**Đạt khi:** học đủ 25 bài, thi trọn 90 phút không lỗi, sao lưu khôi phục được.

### P3. N4 và P4. N3 → N1

| Mã | Ai | Việc |
|---|---|---|
| P3-G1 | G | Giáo án N4, rồi nội dung theo lô 2 bài, 2 đề |
| P3-C1 | C | Thống kê câu sai, ôn lại theo điểm yếu |
| P4-G1 | G | Lần lượt N3, N2, N1: giáo án, nội dung theo lô, 2 đề mỗi cấp; thêm phần so sánh sắc thái |
| P4-C1 | C | Tìm kiếm, tối ưu tốc độ, giao diện so sánh mẫu |

**Đạt khi:** mỗi cấp qua checklist mục 9.

### P5. Phát hành

| Mã | Ai | Việc |
|---|---|---|
| P5-C1 | C | PWA, triển khai, trang ghi công nguồn |
| P5-G1 | G | Rà soát nhất quán toàn bộ nội dung |
| P5-B1 | Bạn | Dùng thử, nhờ người có N2 trở lên kiểm tra mẫu ít nhất 10% |

Kiểm tra chéo: ChatGPT giải thử mọi câu hỏi của Gemini trước khi xem đáp án. Gemini rà code furigana, sinh bài ôn, flashcard và máy thi.

## 8. Prompt

Luôn đính kèm README.md bản mới nhất và tài liệu nguồn được phép dùng (nếu có). Mỗi lượt chỉ giao một mã việc.

**Giao việc cho ChatGPT**
```
Bạn là lập trình viên của dự án trong README.md. Làm việc [mã].
Tuân thủ mục 2, 5, 6. Trả file hoàn chỉnh, không viết "phần còn lại giữ nguyên".
Viết test cho logic mới. Cuối bài ghi: file đã sửa, lệnh chạy, kết quả test thật,
việc còn thiếu. Không nói đã chạy nếu chưa chạy.
```

**Giao việc cho Gemini**
```
Bạn là người biên soạn của dự án trong README.md. Làm việc [mã], phạm vi [cấp, bài].
Thực hiện theo mục 2: biên soạn chép hay viết lại từ các nguồn
mục lục hoặc danh sách từ của giáo trình làm khung. Trả JSON đúng mục 6 (ghi đủ source và sourceRef),
đủ số lượng mục 4, status "draft" (riêng giáo án thì trả bảng). Chỉ dùng kiến thức đã học tới bài này,
ngoại lệ phải ghi chú. Mỗi câu một đáp án đúng, giải thích bằng tiếng Việt. Nếu không đủ trong một lượt,
dừng ở mục hoàn chỉnh và ghi còn thiếu gì.
```

**Kiểm tra chéo**
```
Kiểm tra sản phẩm đính kèm theo README.md (và tài liệu nguồn nếu có). Giải câu hỏi trước khi xem đáp án.
Trả bảng: id/file | lỗi | nặng/vừa/nhẹ | cách sửa.
```

**Gửi Claude duyệt** (kèm sản phẩm và kết quả kiểm tra chéo)
```
Duyệt giai đoạn [P?] theo mục 7 và 9 của README.md. Kết luận ĐẠT hoặc CẦN SỬA,
kèm prompt sửa lỗi cho ChatGPT hoặc Gemini.
```

**Lượt đầu tiên:** yêu cầu ChatGPT cập nhật P0-C2 theo README này và Gemini làm lại P0-G1.

## 9. Checklist duyệt

- [ ] Script kiểm tra, test và build đều qua.
- [ ] Đáp án đúng và duy nhất; tiếng Nhật tự nhiên, đúng cấp; nghĩa tiếng Việt chính xác.
- [ ] Furigana đủ, đúng, không lộ đáp án; audio khớp script.
- [ ] Nội dung không có ví dụ thô tục.
- [ ] Bài ôn đúng phạm vi; flashcard không lặp trong một vòng.
- [ ] Đồng hồ đúng khi tải lại, chuyển tab, khóa màn hình; điểm đỗ, điểm liệt đúng.
- [ ] Dùng tốt trên điện thoại và máy tính.

Lỗi **nặng** (sai đáp án, mất tiến độ, sai đồng hồ) phải bằng 0 mới ĐẠT. Kết quả duyệt lưu ở `/docs/reviews/`.
