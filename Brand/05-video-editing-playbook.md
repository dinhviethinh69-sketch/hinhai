# 05. Quy Chuẩn Quay & Dựng Video — HEKO DOOR (Gắn Bộ Tool `d:\HINH AI EDIT`)

## 1. Triết lý hình ảnh & nhịp dựng của HEKO DOOR

Khách hàng của Heko Door (25–55 tuổi, chủ nhà phố/nhà vườn & chủ doanh nghiệp) **không thích video màu mè ảo diệu kiểu quảng cáo thổi phồng** — họ muốn xem **thật, rõ, chắc, sắc nét**:
- **Thật & trực diện ("Nói đâu show đó"):** Lời nói nhắc tới chi tiết nào (mối hàn, thước kẹp, lá gió, bản lề, bánh xe, lớp sơn, tiếng đóng cửa) thì **hình ảnh phải cắt/zoom sát ngay chi tiết đó trong vòng 0,5 giây**.
- **Nhịp cắt gãy gọn:** Cắt sạch đoạn ậm ừ, khoảng lặng chết và đoạn lấy hơi dài; giữ nhịp cắt hình đều tay (mỗi góc quay 2–4 giây, ưu tiên xen kẽ *người nói thật tại xưởng/công trình* + *cận cảnh kỹ thuật B-roll*).
- **Âm thanh tạo cảm giác "chắc chắn":**
  - Giọng nói rõ ràng, sạch ồn xưởng ở mức vừa phải (vẫn có thể giữ nhẹ âm thanh thật khi đóng/mở cửa để nghe độ êm & độ đầm, tránh lạm dụng nhạc nền quá to át tiếng cửa thật).
  - Chuẩn đầu ra âm lượng: **`-14 LUFS`** (chuẩn Facebook Reels / TikTok / YouTube Shorts).
- **Phụ đề to, dễ đọc cho tệp 25–55 tuổi:**
  - Font không chân đậm, dễ đọc trên điện thoại (như Roboto Bold / Montserrat Bold), đặt ở **vùng an toàn (Safe Zone)** — không bị che bởi caption phía dưới và thanh nút bên phải của Facebook Reels / TikTok.
  - Nhấn màu nổi ở **từ khóa kỹ thuật & cam kết** (*Inox 304*, *Bảo hành 24 tháng*, *Cọc 2 triệu*, *Khảo sát miễn phí*, *Long Biên – Hà Nội*).
  - **Nhắc lại luật cấm:** Không chèn text giá cụ thể lên video!

---

## 2. Định dạng đầu ra đa nền tảng (1 lần dựng → xuất đa kênh)

| Nền tảng | Tỷ lệ & Độ phân giải | Độ dài tối ưu | Ghi chú riêng cho HEKO DOOR |
| :--- | :--- | :--- | :--- |
| **Facebook Reels & Ads** *(Ưu tiên số 1)* | `9:16` (`1080×1920`, 30fps) hoặc `4:5` (`1080×1350`) cho Feed Ads | 30 – 75 giây | 3 giây đầu phải có phụ đề tiêu đề lớn (Hook Title Bar) vì khách lướt Facebook hay tắt tiếng |
| **TikTok** (*@cuaxepinoxhekodoor* / *Hinh có cửa*) | `9:16` (`1080×1920`, 30fps) | 25 – 60 giây | Nhịp nhanh hơn, chừa Safe Zone dưới ~22% và phải ~15% |
| **YouTube Shorts** | `9:16` (`1080×1920`, 30fps) | Dưới 60 giây | Dùng chung bản 9:16 sạch watermark TikTok |
| **YouTube dài / Tư liệu gửi khách B2B** | `16:9` (`1920×1080`, 30fps) | 2 – 5 phút | Quay ngang review trọn bộ công trình, quy trình xưởng, vận hành cổng điện |

---

## 3. Dây chuyền dựng video bằng bộ công cụ có sẵn tại `d:\HINH AI EDIT`

Toàn bộ công cụ đã được cài sẵn và chạy GPU CUDA (Quadro T2000) theo [README-SETUP.md](../README-SETUP.md):

| Bước | Mục tiêu | Công cụ dùng trong dự án |
| :---: | :--- | :--- |
| **1. Mổ xẻ video mẫu / đối thủ** *(nếu có video tham khảo, ví dụ video hiệu quả của Dũng Cơ Khí hoặc video cũ của Heko Door)* | Bóc cấu trúc hook, nhịp cắt, góc quay, chữ nổi, âm thanh để học điểm mạnh & làm hay hơn | `rea-video` (`rea-video decompose input.mp4`) + skill `rea-video` |
| **2. Cắt thô khoảng lặng & ậm ừ** | Tự động bỏ khoảng trống khi người nói bị ngập ngừng tại xưởng/công trình | `auto-editor` (`auto-editor input.mp4`) hoặc cắt nhanh không re-encode bằng `LosslessCut` |
| **3. Tách lời thoại & tạo phụ đề tiếng Việt** | Ra file `.srt` / word-level timestamp chính xác tiếng Việt để chỉnh chính tả từ chuyên ngành (*Inox 304, CNC, sơn tĩnh điện, sơn nung, phủ bì, HEKODOOR*) | `whisper` / `whisperx` (`--model medium --language vi --device cuda`) |
| **4. Tách nền sản phẩm / tạo lớp đồ họa kỹ thuật** | Tách ảnh cửa/cổng hoặc tạo callout thông số, bảng so sánh, nhãn "Bảo hành 24 tháng / ISO 9001:2015", lower-third địa chỉ xưởng | `rembg` (tách nền ảnh GPU) + `remotion` / `hyperframes` (motion graphics & bản dựng tự động) |
| **5. Chèn SFX tinh tế & chuẩn hóa âm lượng** | Thêm tiếng whoosh/pop nhẹ khi hiện chữ kỹ thuật (không lố), giữ nguyên âm thanh đóng mở cửa thật, chuẩn hóa loudness `-14 LUFS` | `ffmpeg` (`ffmpeg-skill`) + `sound-design` (chọn tiếng tiết chế, đúng chất cơ khí thật) |
| **6. Xuất đa tỷ lệ & kiểm tra chất lượng** | Xuất 1 bản 9:16 (Reels/TikTok/Shorts) + 1 bản 4:5 (FB Feed Ads nếu cần), kiểm lỗi chữ đè Safe Zone, lỗi chính tả phụ đề, kiểm quy tắc không lộ giá | `ffmpeg` + kiểm soát khung hình mẫu (contact sheet) |

---

## 4. Các mẫu format video dễ thắng nhất cho HEKO DOOR (1–2 video/tuần)

1. **Format 1 — "Bóc tách 60 giây tại xưởng"** *(Chi phí quay thấp, ra đều hàng tuần)*:
   - Cầm máy quay đứng cạnh 1 bộ cửa chuẩn bị xuất xưởng → chỉ thẳng 3 chi tiết cấu tạo (độ dày, lá gió/khung, khóa/bản lề) → đo thước kẹp hoặc đẩy thử tại chỗ → CTA.
2. **Format 2 — "Trước & Sau thay cửa cũ"** *(Cực mạnh cho Cửa xếp inox & Cửa trượt quay)*:
   - 3 giây đầu: Cảnh bộ cửa sắt cũ gỉ sét, kéo kêu kẹt rít → chuyển cảnh dứt khoát sang bộ cửa Heko Door mới sáng bóng, đẩy 1 tay êm ru → chia sẻ ngắn của chủ nhà hoặc kỹ thuật → CTA.
3. **Format 3 — "Trả lời thẳng 1 câu hỏi khó của các bác"** *(Gần gũi kiểu Hinh có cửa)*:
   - Hiện thẳng câu bình luận/tin nhắn thật lên đầu màn hình (ví dụ: *"Sao bên em đắt hơn xưởng gần nhà chị?"*, *"Lá gió có phải inox 304 không?"*) → trả lời thẳng + show vật liệu thật chứng minh.
4. **Format 4 — "Bàn giao công trình thực tế quanh Hà Nội 50km"** *(Tăng độ tin cậy địa phương & B2B)*:
   - Mở đầu ghi rõ địa điểm (*"Bàn giao bộ cổng inox sơn nung cho bác chủ nhà tại Đông Anh..."*) → quay toàn cảnh mặt tiền → test đóng mở / motor → tổng kết thời gian lắp + bảo hành 24 tháng → CTA.
