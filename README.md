# Web học tiếng Nhật N5 → N1: Kế hoạch và chỉ đạo thực hiện

| Vai trò | Ai | Trách nhiệm |
|---|---|---|
| Chủ dự án | Bạn | Quyết định, chuyển bài giữa các AI, nghe thử và dùng thử |
| Lập trình chính | ChatGPT | Kiến trúc, code, kiểm thử, triển khai |
| Nội dung chính | Gemini | Giáo án, dữ liệu JSON, câu hỏi, furigana, kịch bản nghe |
| Giám sát, duyệt cuối | Claude | Duyệt từng giai đoạn, trả về ĐẠT hoặc CẦN SỬA |

ChatGPT kiểm tra chéo nội dung của Gemini, Gemini kiểm tra chéo code của ChatGPT, sau đó mới gửi Claude.

---

## 0. Tình trạng nguồn tham khảo (khảo sát 23/12/2026)

| Nguồn | Đã xem | Ghi nhận |
|---|---|---|
| vnjpclub.com | Trang chủ, điều khoản | Minna 50 bài (từ vựng, ngữ pháp, đọc, hội thoại, nghe, bài tập, Hán tự, kiểm tra); giáo trình N5–N1; flashcard/SRS; đề thi; nút bật/tắt furigana |
| onjlpt.com | Trang chủ | Luyện tập nhanh 10 câu, luyện theo dạng bài, luyện đề N5–N1, ngữ pháp, Kanji, từ hay ra trong đề, bảng xếp hạng, phòng học chung |
| Thư mục Google Drive | Đã liệt kê toàn bộ, xem phần đầu các PDF, đọc file bảng chữ cái | 108 file: 14 PDF, 1 PPTX, 39 MP3, 54 WMA. Chi tiết ở Phụ lục A |

Đây là khảo sát **cấu trúc và tính năng**, chưa phải thu thập toàn bộ nội dung bài học.

## 1. Quy tắc(bắt buộc với cả ba AI)

- cào, chép bài học, bài đọc, audio hay đề thi từ hai website trên. 
- Lấy dữ liệu: Minna no Nihongo, Shinkanzen, Somatome, Mimikara và đề JLPT thật 
- Nội dung của web là **tự biên soạn** hoặc lấy từ nguồn mở, có ghi công:
  - JMdict, KANJIDIC2 (EDRDG, CC BY-SA)
  - Tatoeba (câu ví dụ, giấy phép CC, kiểm tra theo từng câu)
  - KanjiVG (thứ tự nét, CC BY-SA)


## 2. Cấu trúc giáo án

**Bài 0 (trước N5): Bảng chữ cái.** Dựa trên `Giáo án Bảng chữ cái.pptx` (98 slide: Hiragana, Katakana, thứ tự nét, từ minh họa) nếu bạn là tác giả hoặc được phép dùng. Trước khi dùng, thay ví dụ thô tục `くそ` ở slide 20. Bài 0 không tính vào chu kỳ ôn 2 bài và 5 bài.

| Cấp | Số bài | Từ mới/bài (mục tiêu) | Mẫu ngữ pháp/bài |
|---|---|---|---|
| N5 | 25 | 30 | 4 |
| N4 | 25 | 30 | 5 |
| N3 | 30 | 55 | 5 |
| N2 | 30 | 60 | 6 |
| N1 | 30 | 80 | 6 |

Mỗi bài có 4 mục:

| Mục | Nội dung tối thiểu mỗi bài |
|---|---|
| Từ vựng | Toàn bộ từ của bài (từ, cách đọc, Hán Việt, nghĩa, loại từ, câu ví dụ, audio), 20 câu hỏi |
| Ngữ pháp | Mỗi mẫu: công thức, giải thích, lưu ý, 3 ví dụ, 3 câu kiểm tra nhanh; cả bài có 15 câu bài tập |
| Nghe nói | 6 câu nghe chọn đáp án kèm script và giải thích; 1 hội thoại shadowing; 3 đề luyện nói |
| Đọc hiểu | 2 bài đọc, mỗi bài 3 câu hỏi, có bản dịch và giải thích ẩn |

## 3. Quy tắc ôn tập

Áp dụng riêng cho **từng mục trong 4 mục**, đếm lại từ đầu ở mỗi cấp.

- Sau bài 2, 4, 6…: **Luyện tập nhỏ**, ôn 2 bài vừa học.
- Sau bài 5, 10, 15…: **Bài thi lớn**, tổng hợp 5 bài vừa học.
- Ở bài 10, 20, 30: làm bài nhỏ trước, rồi bài lớn.
- Cấp 25 bài: bài 25 nằm trong bài thi lớn 21–25.

| Mục | Bài nhỏ | Bài lớn | Thời gian (nhỏ / lớn) |
|---|---|---|---|
| Từ vựng | 20 câu | 50 câu | 10 / 25 phút |
| Ngữ pháp | 15 câu | 40 câu | 10 / 30 phút |
| Nghe nói | 8 câu + 1 đề nói | 20 câu + 3 đề nói | 10 / 25 phút |
| Đọc hiểu | 2 bài đọc | 5 bài đọc | 12 / 30 phút |

Bài ôn **do code sinh từ ngân hàng câu hỏi**, không soạn tay từng bài:

- Chia đều câu hỏi giữa các bài trong phạm vi.
- Ưu tiên câu người học từng làm sai.
- Khoảng 30% câu gắn `pool: "review"`, không xuất hiện trong bài tập thường. Với nghe và đọc, đây là câu mới nằm ngoài chỉ tiêu ở mục 2.
- Bài lớn đạt từ 70% thì đánh dấu hoàn thành. Không khóa bài tiếp theo.

## 4. Tính năng

### 4.1 Flashcard ngẫu nhiên
- Chọn phạm vi: một bài, nhiều bài, cả cấp, hoặc chỉ từ chưa thuộc.
- Xáo trộn Fisher–Yates, không lặp thẻ trước khi hết bộ.
- Hai chiều Nhật → Việt và Việt → Nhật; lật bằng phím Space, đánh giá "Nhớ / Chưa nhớ".
- Lặp lại ngắt quãng kiểu Leitner 5 hộp: 0, 1, 3, 7, 14 ngày.

### 4.2 Furigana bật/tắt
- Mọi Hán tự ở mọi trang đều có dữ liệu cách đọc, kể cả đáp án và giải thích.
- Hiển thị bằng `<ruby><rt>`. Một nút bật/tắt toàn web, lưu lựa chọn.
- Dữ liệu lưu dạng đoạn, không đoán lúc chạy:
  `[{"t":"日本語","r":"にほんご"},{"t":"を"},{"t":"勉強","r":"べんきょう"}]`
- Được sinh nháp bằng Kuroshiro/Kuromoji, sau đó **bắt buộc rà soát** (人, 日, 生 và tên riêng rất dễ sai).
- **Furigana không được làm lộ đáp án:** câu hỏi cách đọc Hán tự và mặt trước flashcard kiểm tra cách đọc phải ẩn furigana của từ đang hỏi.

### 4.3 Nghe nói
- Trình phát có tốc độ 0.75x / 1x, chỉ hiện script sau khi trả lời.
- Shadowing: nghe mẫu, ghi âm bằng MediaRecorder, nghe lại để so sánh.
- Nhận dạng giọng nói (Web Speech API) là tính năng phụ, vì không phải trình duyệt nào cũng hỗ trợ. Không dùng nó để tính điểm đỗ/trượt.
- Audio tạo bằng TTS có giấy phép phù hợp (ví dụ VOICEVOX, phải ghi công theo từng giọng), xuất sẵn file MP3. Người nghe kiểm tra trọng âm trước khi phát hành.

### 4.4 Thi thử JLPT theo thời gian thật

| Cấp | Các phần (phút) | Tổng | Điểm đỗ /180 | Điểm liệt |
|---|---|---|---|---|
| N1 | Kiến thức + Đọc 110; Nghe 55 | 165 | 100 | 19/60 mỗi phần |
| N2 | Kiến thức + Đọc 105; Nghe 50 | 155 | 90 | 19/60 mỗi phần |
| N3 | Từ vựng 30; Ngữ pháp + Đọc 70; Nghe 40 | 140 | 95 | 19/60 mỗi phần |
| N4 | Từ vựng 25; Ngữ pháp + Đọc 55; Nghe 35 | 115 | 90 | 38/120 và 19/60 |
| N5 | Từ vựng 20; Ngữ pháp + Đọc 40; Nghe 30 | 90 | 80 | 38/120 và 19/60 |

Số liệu lấy từ nguồn thứ cấp vì jlpt.jp đang bảo trì. Trước khi phát hành phải đối chiếu lại, cùng với **số câu từng dạng bài**, trên trang chính thức.

- Hết giờ phần nào tự nộp phần đó, không quay lại phần trước.
- Đồng hồ tính theo mốc thời gian bắt đầu, tải lại trang không được thêm giờ. Tự lưu đáp án.
- Phần nghe phát một lần, không tua, không tạm dừng.
- Furigana trong đề mặc định theo đúng đề; nếu bật thêm thì kết quả ghi "có hỗ trợ".
- JLPT dùng điểm quy đổi, web **không tái tạo chính xác được**. Hiển thị "điểm ước tính" và ghi rõ.
- Mục tiêu: 2 đề mỗi cấp ở bản đầu, sau đó tăng lên 5.

## 5. Kiến trúc kỹ thuật

- Next.js + TypeScript + Tailwind, xuất tĩnh; triển khai Cloudflare Pages hoặc Vercel.
- Nội dung là file JSON trong repo, kiểm tra bằng Zod khi build.
- Tiến độ lưu IndexedDB, có nút xuất/nhập file sao lưu. Đăng nhập và đồng bộ (Supabase) để giai đoạn sau.
- Ưu tiên giao diện điện thoại, có chế độ tối, font Noto Sans JP.

```
/content/{n5..n1}/lesson-01/{vocab,grammar,listening,reading}.json
/content/exams/{level}/exam-01.json
/public/audio/...
/src/{app,components,lib}
/scripts/validate-content.ts
/docs/reviews/
```

Trang: `/`, `/[level]`, `/[level]/[skill]/[lesson]`, `/[level]/[skill]/review/[range]`, `/flashcard`, `/exam`, `/progress`.

## 6. Chuẩn dữ liệu (không AI nào tự ý đổi)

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
  "source": "original",
  "status": "draft"
}
```

```json
{
  "id": "n5-l01-g-q001",
  "lesson": 1,
  "skill": "grammar",
  "type": "single_choice",
  "pool": "practice",
  "prompt": [{"t": "私", "r": "わたし"}, {"t": "（　）"}, {"t": "学生", "r": "がくせい"}, {"t": "です。"}],
  "choices": [[{"t": "は"}], [{"t": "を"}], [{"t": "で"}], [{"t": "へ"}]],
  "answer": 0,
  "explanation": "は đánh dấu chủ đề của câu.",
  "source": "original",
  "status": "draft"
}
```

`status`: `draft` → `cross_checked` → `approved`. Bản phát hành chỉ dùng `approved`.

## 7. Lộ trình

| GĐ | Việc | ChatGPT | Gemini | Điều kiện Claude cho qua |
|---|---|---|---|---|
| 0 | Chốt đặc tả | Schema Zod, khung dự án, script kiểm tra | Giáo án 140 bài (chủ đề, từ, ngữ pháp) | Không trùng, không sót, đúng cấp |
| 1 | **Thí điểm N5 bài 1–5** | 4 mục, furigana, flashcard, sinh bài ôn | Đủ dữ liệu 5 bài | Chạy được bài nhỏ 1–2, 3–4 và bài lớn 1–5 |
| 2 | Đủ N5 + 2 đề N5 | Máy thi có tính giờ, lưu tiến độ | Bài 6–25, 2 đề, audio | Thi trọn 90 phút không lỗi |
| 3 | N4 | SRS, thống kê câu sai | 25 bài, 2 đề | Như GĐ 2 |
| 4 | N3 → N1 | Tối ưu tốc độ, tìm kiếm | Theo lô 5 bài | Duyệt từng lô |
| 5 | Phát hành | PWA, sao lưu, trang ghi công | Rà soát toàn bộ | Đạt checklist mục 9 |

Không sang giai đoạn mới khi giai đoạn trước chưa ĐẠT. Giao việc **mỗi lần một lô nhỏ** (1–2 bài hoặc 1 tính năng) để tránh AI viết thiếu hoặc cắt bớt.

## 8. Prompt giao việc

### 8.1 Cho ChatGPT
```
Bạn là lập trình viên chính của dự án trong README.md đính kèm. Đọc toàn bộ trước.
Nhiệm vụ lần này: [GĐ / tính năng].
Yêu cầu:
- Theo đúng mục 4, 5, 6. Không đổi schema; nếu cần đổi, nêu đề xuất và chờ duyệt.
- Đưa file hoàn chỉnh, không viết "phần còn lại giữ nguyên".
- Viết test cho: sinh bài ôn, xáo flashcard, đồng hồ thi, chấm điểm, ẩn furigana.
- Cuối bài liệt kê: file đã tạo/sửa, lệnh chạy, kết quả test thật, việc còn thiếu.
Không tự nhận đã chạy thử nếu chưa chạy.
```

### 8.2 Cho Gemini
```
Bạn là người biên soạn nội dung của dự án trong README.md đính kèm. Đọc toàn bộ trước.
Nhiệm vụ lần này: [cấp, bài, mục].
Yêu cầu:
- Tự biên soạn chép từ giáo trình, website hay đề thi có sẵn (mục 1).
- Trả JSON đúng schema mục 6, status = "draft".
- Chỉ dùng từ và ngữ pháp đã học tới bài này, ngoại lệ phải ghi chú.
- Mỗi câu hỏi đúng một đáp án; giải thích bằng tiếng Việt.
- Đủ số lượng ở mục 2. Nếu không đủ trong một lượt, dừng ở mục hoàn chỉnh và ghi còn thiếu gì.
- Đánh dấu "needsCheck": true ở chỗ không chắc.
```

### 8.3 Kiểm tra chéo
```
Kiểm tra sản phẩm đính kèm theo README.md. Liệt kê lỗi theo bảng:
id/file | lỗi | mức độ (nặng/vừa/nhẹ) | cách sửa.
Giải từng câu hỏi trước khi nhìn đáp án, rồi so sánh. Không khen chung chung.
```

### 8.4 Gửi Claude duyệt (đính kèm README.md, sản phẩm, kết quả kiểm tra chéo)
```
Bạn là người duyệt cuối của dự án. Giai đoạn: [số]. Đối chiếu sản phẩm với README.md
theo mục 9. Kết luận ĐẠT hoặc CẦN SỬA, nêu lỗi theo mức độ và prompt sửa lỗi
để tôi gửi lại cho ChatGPT hoặc Gemini.
```

Mỗi cuộc trò chuyện mới, hãy đính kèm lại README.md. Lưu kết quả duyệt vào `/docs/reviews/`.

## 9. Checklist duyệt cuối

**Nội dung**
- [ ] Đáp án đúng và duy nhất; vị trí đáp án đúng phân bố đều.
- [ ] Không có từ ví dụ thô tục hoặc không phù hợp.
- [ ] Tiếng Nhật tự nhiên, đúng cấp; nghĩa tiếng Việt chính xác.
- [ ] Không còn Hán tự thiếu cách đọc; furigana không lộ đáp án.
- [ ] Đủ số lượng mỗi bài.
- [ ] Audio khớp script, đọc đúng.

**Chức năng**
- [ ] Bài ôn đúng phạm vi (bài nhỏ 2 bài, bài lớn 5 bài) ở cả 4 mục.
- [ ] Flashcard không lặp trong một vòng.
- [ ] Đồng hồ đúng khi tải lại, chuyển tab, khóa màn hình.
- [ ] Điểm đỗ và điểm liệt đúng bảng 4.4.
- [ ] Dùng tốt trên điện thoại và máy tính; test và build đều qua.

Lỗi **nặng** (sai đáp án, mất tiến độ, sai đồng hồ) phải bằng 0 mới ĐẠT. AI duyệt vẫn có thể sót lỗi tiếng Nhật, nên nhờ giáo viên hoặc người có N2 trở lên kiểm tra mẫu ít nhất 10% nội dung.

## Phụ lục A: Kiểm kê thư mục Drive (23/12/2026)

### Tài liệu

| Tài liệu | N5 | N4 | Mục liên quan |
|---|---|---|---|
| 本冊 (bản dịch và giải thích ngữ pháp tiếng Việt) | Có | Có | Từ vựng, ngữ pháp |
| 本冊 (Sách giáo khoa tiếng Nhật) | Có | Chưa thấy | Tổng hợp |
| 聴解 / 聴解タスク25 | Có | Có | Nghe |
| 読解 / 初級で読めるトピック25 | Có | Có | Đọc hiểu |
| 文型練習帳 / 書いて覚える文型練習帳 | Có | Có | Ngữ pháp |
| 標準問題集 | Chưa thấy | Có | Bài tập |
| 文法宿題 | Có | Chưa thấy | Bài tập |
| 漢字 | Có | Có | Hán tự |
| 漢字宿題 | Có | Chưa thấy | Hán tự |
| Giáo án Bảng chữ cái.pptx | Bài 0 | | Nhập môn |

### Audio

| Cấp | Đang có | Ghi chú |
|---|---|---|
| N5 | 54 file WMA, thư mục `Disc A` | Chỉ thấy một đĩa. WMA không phát được trên hầu hết trình duyệt |
| N4 | 39 file MP3, đều thuộc CD1 | Bìa sách ghi kèm 3 CD, nên có vẻ thiếu CD2 và CD3 |

Thư mục **không có** tài liệu N3, N2, N1 và không có đề JLPT.


---

## 10. Tính năng "Tài liệu của tôi" 

- Trình đọc PDF (PDF.js) đặt cạnh trình phát audio: tốc độ 0.75x/1x, lặp đoạn A–B.
- Người học tự gắn số trang và track vào từng bài để mở nhanh.
- WMA không phát được trên hầu hết trình duyệt, trang cần báo rõ khi gặp định dạng này.

## 11. Phân công chi tiết

Ký hiệu: **C** = ChatGPT Plus 6.3 Astra (code), **G** = Gemini Pro Neon (nội dung). Phân vai theo dự án này, chưa dựa trên đánh giá năng lực của hai mô hình.

### 11.1 ChatGPT

| Mã | Nhiệm vụ | Sản phẩm | Xong khi | Cần trước |
|---|---|---|---|---|
| C01 | Khung dự án | Next.js, Tailwind, cấu trúc thư mục mục 5 | Build và chạy được | Không |
| C02 | Schema và kiểm tra dữ liệu | Zod, `validate-content.ts` | Báo lỗi đúng với dữ liệu sai | C01 |
| C03 | Furigana | Component ruby, nút bật/tắt | Test ẩn furigana câu hỏi cách đọc | C02 |
| C04 | Trang 4 mục và kiểm tra nhanh | Trang bài học | Làm, chấm, xem giải thích được | C02, C03 |
| C05 | Flashcard | Xáo ngẫu nhiên, Leitner | Không lặp trong một vòng | C04 |
| C06 | Sinh bài ôn | Bài nhỏ và bài lớn theo mục 3 | Đúng phạm vi ở cả 4 mục | C04 |
| C07 | Nghe nói | Trình phát, ghi âm shadowing | Ghi và nghe lại trên điện thoại | C04 |
| C08 | Máy thi JLPT | Đồng hồ, tự nộp, điểm ước tính | Đúng bảng 4.4, tải lại không thêm giờ | C02 |
| C09 | Tiến độ | IndexedDB, xuất/nhập | Khôi phục đủ dữ liệu | C05, C06 |
| C10 | Tài liệu của tôi | Theo mục 10 | Không có yêu cầu mạng chứa file | C01 |
| C11 | Phát hành | PWA, triển khai | Dùng được trên điện thoại | Tất cả |

### 11.2 Gemini

| Mã | Nhiệm vụ | Sản phẩm | Xong khi | Cần trước |
|---|---|---|---|---|
| G01 | Giáo án riêng N5–N1 | Bảng 140 bài: chủ đề, từ, mẫu ngữ pháp | Không trùng, không sót | Không |
| G02 | Bài 0 | JSON bảng chữ cái | Đủ Hiragana, Katakana | C02 |
| G03 | Từ vựng N5 bài 1–5 | `vocab.json`, câu hỏi | Đủ số lượng mục 2 | G01, C02 |
| G04 | Ngữ pháp N5 bài 1–5 | `grammar.json` | Đủ ví dụ, kiểm tra nhanh, bài tập | G03 |
| G05 | Nghe nói N5 bài 1–5 | `listening.json`, script TTS | Script khớp đáp án | G03, G04 |
| G06 | Đọc hiểu N5 bài 1–5 | `reading.json` | Chỉ dùng kiến thức đã học | G03, G04 |
| G07 | N5 bài 6–25 | Theo lô 2 bài | Mỗi lô được duyệt | GĐ 1 đạt |
| G08 | Đề mô phỏng N5 | 2 đề tự soạn | Đúng cấu trúc và thời gian | G07 |
| G09 | N4 → N1 | Theo lô, kèm 2 đề mỗi cấp | Mỗi lô được duyệt | GĐ 2 đạt |

### 11.3 Kiểm tra chéo và duyệt

- Gemini kiểm tra code C03, C05, C06, C08, C10 theo prompt 8.3.
- ChatGPT giải thử toàn bộ câu hỏi của mỗi lô G, rồi mới so đáp án.
- Claude duyệt cuối mỗi giai đoạn theo mục 9.

### 11.4 Lượt giao đầu tiên

Gửi ChatGPT (đính kèm README.md):
```
Làm C01 và C02 theo README.md (prompt 8.1). Trả file hoàn chỉnh, lệnh chạy,
kết quả test thật và một bộ dữ liệu mẫu đúng, một bộ sai. Không làm việc khác.
```

Gửi Gemini (đính kèm README.md):
```
Làm G01 cho N5 trước (25 bài) theo README.md (prompt 8.2). Trả bảng:
số bài | chủ đề | từ mới | mẫu ngữ pháp. Tự xây thứ tự bài,
không sao chép mục lục giáo trình nào. Riêng G01 trả bảng, chưa cần JSON.
```

---

## 12. Sách tham khảo N5 → N1


### N5

| Kỹ năng | Sách | Ghi chú |
|---|---|---|
| Giáo trình chính | Minna no Nihongo I | |
| Ngữ pháp, bài tập | Mondaishuu, TRY! N5, Nihongo 500 Mon (N4–N5) | Làm quen dạng câu |
| Kanji | Kanji Look and Learn (kèm workbook), Kanji Master N5, Nihongo Challenge Kanji | |
| Nghe, đọc | Choukai Tasuku (25 bài nghe), sách đọc Topic 25 bài | |
| Tổng hợp, luyện đề | Tanki Master Drill N5, Zettai Goukaku N5, JLPT Koushiki Mondaishuu N5 | Dùng giai đoạn nước rút |

Thời gian tham khảo cho N5: khoảng 3–4 tháng nếu học đều.

### N4

| Kỹ năng | Sách | Điểm mạnh |
|---|---|---|
| Giáo trình chính | Minna no Nihongo II | |
| Ngữ pháp, tổng hợp | Sou-matome N4 (bản mới) | Chia tuần/ngày, gọn, có minh họa |
| | Speed Master N4 (ngữ pháp) | Mẫu câu ngắn gọn, bài tập sát dạng đề |
| | TRY! N4, Shin Kanzen Master N4 | Bổ trợ ngữ cảnh hoặc đào sâu |
| Từ vựng, Kanji | Sou-matome N4 (Từ vựng, Hán tự), Basic Kanji Book, Kanji Look and Learn (N4–N5), bảng tổng hợp N4 | |
| Nghe hiểu | Mimikara Oboeru N4, Mainichi no Kikitori 50 Nichi | |
| Luyện đề | 500 câu hỏi N4, Gokaku Dekiru N4, Gokaku Kanzen Moshi N4, đề các năm | Tổng duyệt |

### N3

| Kỹ năng | Sách | Điểm mạnh |
|---|---|---|
| Ngữ pháp | Shin Kanzen Master N3 Bunpou | Chi tiết, phân biệt sắc thái sâu |
| | Sou-matome N3 Bunpou | Chia theo tuần, dễ bám |
| | TRY! N3 | Học qua hội thoại, bài đọc |
| Từ vựng | Mimikara Oboeru Goi N3 | Gắn với âm thanh, dễ nhớ |
| | Shin Kanzen Goi, Speed Master | Lựa chọn thay thế |
| Kanji | Sou-matome N3 Kanji, Kanji Look and Learn | Có thể học gộp với từ vựng |
| Đọc hiểu | Shin Kanzen Dokkai, Speed Master Dokkai, N3 Dokkai Mondai 55+ | |
| Nghe hiểu | Mimikara Oboeru Choukai N3, Shin Kanzen Choukai | |
| Luyện đề | Goukaku Dekiru N3, Zettai Goukaku, Moshi Taisaku | |

### N2

| Mục đích | Sách |
|---|---|
| Ngữ pháp và đọc hiểu chuyên sâu | Shin Kanzen Master N2 |
| Ôn có lộ trình, nhẹ đầu | Sou-matome N2 |
| Ngữ pháp qua ngữ cảnh, hội thoại | TRY! N2 |
| Từ vựng và nghe kèm ví dụ | Mimikara Oboeru N2 |
| Từ vựng theo chủ đề, Kanji | Kanji Master N2, Speed Master, bộ Tango / Goi |
| Luyện đề, căn giờ | 500 câu hỏi, Gokaku Dekiru N2, Supa Moshiki N2, đề các năm |

### N1

| Nhóm | Sách | Điểm mạnh |
|---|---|---|
| Cốt lõi | Shin Kanzen Master N1 | Giải thích sâu, sát đề; mạnh ngữ pháp, đọc hiểu, Kanji |
| | [Nihongo Sou-matome N1](https://unojapano.com/somatome-n1-fullset/) | Chia theo tuần/ngày, rà soát nhanh |
| | [Mimikara Oboeru N1](https://vnjpbook.com/bo-mimikara-oboeru-n1-ban-dich-tieng-viet-kem-cd-bo-mimikara-n1-ban-dich-tieng-viet/) | Từ vựng, ngữ pháp gắn với âm thanh |
| | Nihongo Tango N1 | Từ vựng theo cấp độ (khoảng 3.000 từ, số liệu tổng hợp) |
| | 生きた素材で学ぶ 新・中級から上級への日本語 | Học qua tư liệu thực tế (theo tên sách) |
| Bổ trợ | TRY! N1, Speed Master | Ôn nhanh mẫu câu, chiến thuật, căn giờ |
| | Power Drill, Drill & Drill N1 | Luyện trắc nghiệm theo dạng, nhận diện bẫy |
| | Đề thi các năm | Tốc độ và độ ổn định ở giai đoạn cuối |

Ghi chú:
- Giáo án 25 bài N5 và 25 bài N4 của web tự sắp xếp, không sao theo thứ tự bài của Minna no Nihongo I, II.
- Đường dẫn do chủ dự án cung cấp, chưa được kiểm tra. Khi mua, chọn bản chính hãng của nhà xuất bản.
- "Đề các năm" trôi nổi trên mạng thường không phải bản phát hành chính thức. Ưu tiên sách đề chính thức (公式問題集).

## 13. Yêu cầu thiết kế bổ sung (ưu tiên N3–N1)

| Yêu cầu | Cách làm trên web (nội dung tự biên soạn) | Người làm |
|---|---|---|
| Phân biệt sắc thái ngữ pháp | Mỗi mẫu có khối "So sánh với mẫu gần nghĩa" và 2 câu hỏi phân biệt | G09, C04 |
| Học ngữ pháp qua ngữ cảnh | Mỗi bài có 1 hội thoại hoặc đoạn văn dùng các mẫu của bài | G09 |
| Từ vựng gắn âm thanh | Audio cho từ và câu ví dụ; chế độ flashcard nghe rồi đoán nghĩa | G09, C05 |
| Kanji gộp vào từ vựng | Chạm vào Hán tự để xem âm on/kun, Hán Việt, thứ tự nét | G09, C04 |
| Luyện theo dạng bài | Lọc câu hỏi theo dạng, giải thích vì sao từng đáp án sai | G09, C04 |
| Căn thời gian | Chế độ luyện tính giờ từng phần, báo thời gian mỗi câu | C08 |
| Lịch học theo tuần | Người học chọn số bài mỗi tuần, web nhắc tiến độ | C09 |
