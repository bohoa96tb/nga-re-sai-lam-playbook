# SKILL — Quy Chuẩn Sản Xuất Kênh YouTube "Ngã Rẽ Sai Lầm"

Tài liệu này khóa (`[LOCKED]`) toàn bộ quy tắc nội dung, giọng đọc, đồ họa 2D, render Remotion, hậu kỳ âm thanh FFmpeg và quy trình duyệt/đăng bài cho kênh **Ngã Rẽ Sai Lầm**.

---

## 1. Định vị kênh & Nhận diện thương hiệu `[LOCKED]`

- **Tên kênh:** `Ngã Rẽ Sai Lầm`
- **Handle:** `@ngaresailam` *(dự phòng: `@ngaresailamvn`)*
- **Tagline:** *Một quyết định nhỏ • Một hệ lụy lớn*
- **Định dạng:** YouTube Long-form ngang `1920×1080`, mục tiêu **8–12 phút/tập**, tần suất **4 tập/tháng** (1 tập/tuần, lịch dự kiến tối thứ Sáu 20:00 giờ VN / 22:00 giờ Nhật).
- **Phong cách kể chuyện:** Ngôi thứ 2 (*"Bạn..."*) kết hợp **Hiệu ứng Domino + Đề tài tiền bạc / hợp đồng / tâm lý đời thường**, có rải manh mối (foreshadowing) và cú lật (plot twist) thuyết phục ở hồi cuối.
- **Chuẩn an toàn bật kiếm tiền (Monetization Safe):**
  - Sạch 100%: không chửi thề nặng, không nội dung 18+, không bạo lực máu me.
  - Luôn kèm disclaimer ở cuối mô tả YouTube: kịch bản hoàn toàn hư cấu, phục vụ giải trí & góc nhìn đời sống, không thay thế tư vấn pháp lý chuyên môn.
- **Phong cách hình ảnh:** *Flat Retro Tông Tối Ấm / Late-Night Comic* — nền xanh đêm trầm, ánh đèn vàng hổ phách, viền nhân vật có rim-light mảnh để tách nền sắc nét.

---

## 2. Hạ tầng & Pipeline 0 đồng trên Windows VPS `[LOCKED]`

- **Cấu hình VPS chuẩn:** Windows x86_64, CPU AMD EPYC 7642 (4 cores, có `AVX2`, **không có `VNNI`**), 6.00 GB RAM.
- **Thư mục cô lập:** Toàn bộ quá trình chạy diễn ra trong thư mục production riêng trên VPS — **tuyệt đối không chạm vào các dịch vụ/dự án khác đang chạy**.
- **Độ ưu tiên tiến trình:** Luôn hạ xuống `psutil.BELOW_NORMAL_PRIORITY_CLASS` (áp dụng cho cả tiến trình chính lẫn mọi subprocess con).
- **Tách tiến trình giải phóng RAM:** Chạy TTS trong subprocess riêng và để tiến trình thoát hẳn trước khi chạy Rhubarb & Remotion.

### 2.1. Giọng đọc — VieNeu-TTS v3 Turbo `[LOCKED]`

- **Engine:** `vieneu==3.9.2` chạy CPU ONNX (`onnxruntime==1.32.0`, **không cài PyTorch/CUDA**).
- **Precision mặc định:** `fp32` (vì CPU không có VNNI; `int8` chỉ để tùy chọn CLI `--precision int8`).
- **Bảng 4 giọng preset đã xác minh khớp 100% `list_preset_voices()`:**

| Vai trong kịch bản | Tên giọng preset chính xác | Phong cách |
| :--- | :--- | :--- |
| `narrator` (Người dẫn chuyện) | `Thiện Minh` | Nam · Bắc · Phong cách kể chuyện |
| `nv_minh` (Nam trẻ / bạn bè) | `Xuân Vĩnh` | Nam · Bắc · Phong cách tự nhiên |
| `nv_vo` (Nhân vật nữ) | `Trúc Ly` | Nữ · Bắc · Phong cách tự nhiên |
| `tuan` (Nam trầm / đối tác) | `Thanh Bình` | Nam · Bắc · Phong cách kể chuyện |

- **Luật kiểm tra bắt buộc:** Trước khi render tập mới, luôn kiểm tra 100% tên giọng trong file kịch bản JSON khớp chính xác với `list_preset_voices()`. Nếu lệch dù 1 ký tự, dừng và báo ngay.

### 2.2. Lip Sync — Rhubarb Lip Sync `[LOCKED]`

- **Phiên bản:** `Rhubarb Lip Sync v1.14.0` (Windows x64 portable).
- **Chế độ:** `-r phonetic -f json` (phù hợp tiếng Việt, không phụ thuộc từ điển tiếng Anh).
- **Đầu vào audio:** Xuất `.wav` chuẩn `16-bit PCM` (`PCM_16`, `48000 Hz`) từ VieNeu để Rhubarb đọc trực tiếp không cần chuyển đổi.

---

## 3. Chuẩn Asset PNG & Khẩu hình Rhubarb `[LOCKED]`

- **Bối cảnh (`backgrounds/`):** PNG `1920×1080 px`.
- **Nhân vật (`characters/<id>/`) & Khẩu hình (`mouths/`):** PNG nền trong suốt, **cùng kích thước khung `800×1000 px`** để Remotion xếp chồng đúng 3 lớp (`base.png` → `eyes_<emotion>.png` → `mouth_<cue>.png`) khớp khít tọa độ tuyệt đối.
- **4 biểu cảm mắt chuẩn mỗi nhân vật:** `eyes_binh_thuong.png`, `eyes_soc.png`, `eyes_buon.png`, `eyes_vui.png`.
  - *Lưu ý đạo diễn:* Chỉ dùng `soc` cho đúng điểm cao trào/cú lật thật sự; các đoạn kể chậm hoặc dẫn chuyện giữ `binh_thuong` hoặc `buon`.
- **Định chuẩn 9 khẩu hình (`mouth_X` và `mouth_A`–`mouth_H`):**
  - `mouth_X`: Khép trung tính (khi im lặng hoặc `speaker: null`).
  - `mouth_C`: Há vừa trung tính (không cong khóe miệng lên kiểu cười).
  - `mouth_F`: Chu môi tròn nhỏ (âm u, ô, w).
  - `mouth_G`: Răng trên chạm môi dưới (âm ph, v).
  - `mouth_H`: Lưỡi nâng sau răng trên, độ há cỡ C (âm l).

---

## 4. Chuẩn Render Remotion (v2 đã duyệt) `[LOCKED]`

- **Thông số xuất:** `1920×1080`, **`24fps` CFR** (`r_frame_rate=24/1`, `avg_frame_rate=24/1`), H.264 (`yuv420p`), AAC `48kHz` stereo.
- **Concurrency mặc định:** `--concurrency=2` (đã benchmark trên VPS 6 GB RAM: giảm 27.9% thời gian render mà RAM trống thấp nhất vẫn > 2,200 MB).
- **Kiến trúc render & cache từng cảnh:**
  - Cache audio & Rhubarb theo `sha256(text + voice + precision)`.
  - Cache scene MP4 tại `cache/scenes/<scene_id>_<scene_hash>.mp4`, trong đó `scene_hash` tính từ toàn bộ đầu vào cảnh (`text`, `voice`, `precision`, `shot`, `characters`, `speaker`, `emotion`, `bg`, `fps`, độ phân giải, hash nội dung toàn bộ file PNG tham chiếu, và hash `PilotVideo.tsx` / `Root.tsx`).
- **Chuyển cảnh không nháy đen:**
  - **Bắt buộc hard-cut** giữa các cảnh (`opacity = 1` xuyên suốt từ frame 0 đến frame cuối).
  - Chỉ `fade-in` ở cảnh mở đầu (`s001`) và `fade-out` ở cảnh kết thúc tập.
  - **Bắt buộc dùng `<Img>`** từ `'remotion'` cho 100% ảnh (cấm dùng `<img>` HTML thường để tránh frame 0 bị đen).
- **Khung hình & Chuyển động:**
  - `shot`: hỗ trợ `toan_canh`, `trung_canh`, `can_mat`.
  - `pos`: hỗ trợ `left`, `center`, `right` (tối đa 2 nhân vật/cảnh).
  - Cảnh dài hơn **6 giây** tự động thêm hiệu ứng zoom nhẹ Ken Burns (`1.00 -> 1.04`).
  - Cảnh thoại qua điện thoại (như `s027`): chỉ giữ nhân vật đang nghe ở `center`, đặt `speaker: null` để nhân vật không nhép miệng theo giọng đầu dây bên kia.
- **Phụ đề & Giao diện sạch:**
  - Tuyệt đối không hiển thị khung chữ debug trên màn hình.
  - Phụ đề tiếng Việt đặt gọn phía dưới, dùng thuật toán `splitSubtitleLines()` cân bằng độ dài dòng và chặn rớt 1–2 từ đơn lẻ ở cuối câu.

---

## 5. Chuẩn Ghép FFmpeg & Trộn Nhạc Nền CC0 `[LOCKED]`

- **Ghép cảnh mượt không lệch tiếng:** File danh sách concat ghi rõ `duration <duration_frames / 24>` cho từng cảnh, copy luồng video `-c:v copy` (tất cả cảnh đồng nhất 1080p 24fps H.264) và mã hóa lại luồng audio cuối `-c:a aac -ar 48000 -ac 2 -b:a 192k -movflags +faststart`.
- **Nguồn nhạc nền 0 đồng an toàn bản quyền:** Kho Public Domain CC0 `https://archive.org/details/freepd` (CC0 1.0, bật kiếm tiền YouTube an toàn, không cần ghi công).
  - Bản chủ lực Tập 1: `Satin Danger.mp3` (lưu tại `assets/audio/bgm_cang_thang_tram.mp3`, `mean_volume` gốc `-21.1 dB`).
- **Quy tắc trộn BGM:**
  - Loop mượt bằng `-stream_loop -1`, `fade-in 1.5s` đầu video, `fade-out 2.0s` cuối video.
  - **Bắt buộc `normalize=0`** trong bộ lọc `amix` của FFmpeg (tránh `amix` tự chia đôi âm lượng giọng đọc).
  - Mức trộn đã kiểm định cho `Satin Danger`: `volume=-10dB` → giọng đọc đạt `mean ~ -21.6 dB / max ~ -3.3 dB`, nhạc nền ở khoảng nghỉ đạt quanh `-32 dB` đến `-37.5 dB` (rõ trên loa điện thoại, không lấn giọng).

---

## 6. Quy Trình Kiểm Định, Duyệt & Đăng YouTube An Toàn `[LOCKED]`

1. **Pre-flight Check:** Xác nhận 100% cảnh dùng ảnh PNG thật (0 cảnh fallback placeholder) và 100% giọng khớp VieNeu trước khi chạy.
2. **QA Tự động sau render:**
   - `ffmpeg -vf blackdetect=d=0.02:pix_th=0.10` trên toàn thân video (bỏ qua 1s fade-in đầu và 1.5s fade-out cuối) phải đạt **0 frame đen**.
   - `ffprobe` xác nhận `1920x1080`, `r_frame_rate=24/1`, `avg_frame_rate=24/1`, `aac 48000 Hz stereo`.
   - `volumedetect` xác nhận mức giọng & BGM đạt chuẩn.
3. **Duyệt qua Telegram:** Giữ bản gốc 1080p trên VPS để upload YouTube. Nếu bản gốc > 48 MB, nén bản xem duyệt 720p (`< 45 MB`) và gửi qua Telegram (dùng IPv4 ổn định).
4. **Tải bản gốc 1080p về máy cá nhân:**
   - Chạy mini HTTP server Python lắng nghe riêng `127.0.0.1` trên port ngẫu nhiên, chỉ cho phép đúng đường dẫn có **token ngẫu nhiên 24 ký tự** (mọi đường dẫn khác trả `404`), hỗ trợ đầy đủ `Content-Length`, `Content-Disposition: attachment` và `Accept-Ranges: bytes` (`206 Partial Content`).
   - Mở HTTPS quick tunnel bằng `cloudflared` (`--protocol http2`) kèm bộ hẹn giờ **tự tắt hoàn toàn cả Python server lẫn `cloudflared` sau 20 phút**.
5. **Đăng YouTube:**
   - **Tuyệt đối không đăng nhập YouTube Studio trên VPS.** Tải file 1080p về điện thoại/máy tính cá nhân và upload trực tiếp bằng mạng cá nhân.
   - Không đăng Shorts trong 3–5 tập đầu để YouTube định hình chuẩn tệp khán giả Long-form.

---

## 7. Kế Hoạch Nâng Cấp v3 (Áp Dụng Từ Tập 2 Trở Đi)

Các tính năng v3 đã được thiết kế và chạy thử thành công trên 4 cảnh đại diện, sẵn sàng áp dụng từ **Tập 2**:

- **Âm thanh nhập vai đa lớp (FFmpeg `normalize=0`):**
  - Nhạc hiệu mở đầu radio/cassette (`sfx_radio_intro.mp3`, ~1.1s ở `00:00`).
  - Lớp **Ambience tự động theo bối cảnh** ở mức `-38 dB` đến `-42 dB` (đồng hồ tích tắc êm cho ngân hàng/văn phòng; mưa đêm nhẹ cho cửa hàng đêm/phòng khách).
  - **Spot SFX** tại các cảnh đắt giá (`-16 dB` đến `-20 dB`): ký giấy (`sfx_pen_sign`), rung điện thoại (`sfx_phone_vibrate`), cú bass trầm cao trào/cú lật (`sfx_boom_twist`).
- **Hình ảnh điện ảnh nhẹ CPU (100% CSS/SVG trong `PilotVideo.tsx`):**
  - **Speaker Focus:** Khi có 2 nhân vật và `speaker != null`, nhân vật nghe dịu xuống `brightness(0.76)` + `scale(0.97)`; lời dẫn (`speaker == null`) cả hai sáng bình thường.
  - **Auto-Blink:** Chớp mắt 3 frame @ 24fps mỗi 3.5–5.0 giây theo chu kỳ giả ngẫu nhiên cố định (`sceneId + charId`), neo đúng tâm dọc Y% đo tự động từ kênh alpha của từng nhân vật.
  - **Vignette & Mưa đêm nhẹ:** Phủ vignette mờ nhẹ cho mọi cảnh; thêm lớp mưa chéo SVG (`opacity: 0.14`) cho cảnh đêm ngoài trời.
  - **Thẻ mốc thời gian (`time_stamp`):** Khung hồ sơ tối bán trong suốt góc trên trái, hiển thị 2.8 giây đầu cảnh ở các mốc chuyển giai đoạn.
