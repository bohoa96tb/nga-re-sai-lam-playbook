# Hồ Sơ Các Tập — Ngã Rẽ Sai Lầm

---

## Tập 01 (`ep01`) — Đã hoàn thiện (Pipeline v2, sẵn sàng đăng YouTube)

- **Tiêu đề chính:** `Nể Bạn Thân 7 Năm, Tôi Ký Bảo Lãnh Không Đọc Hợp Đồng — Cái Giá 500 Triệu | Ngã Rẽ Sai Lầm #1`
- **Tiêu đề kịch bản:** *Tại sao một chữ ký 10 giây cho bạn thân có thể xóa sạch 5 năm tích góp của bạn?*
- **Chủ đề & Trục Domino:** Ký bảo lãnh hộ bạn thân 7 năm không đọc trang 2 hợp đồng vì món nợ ân tình 15 triệu → thành người đồng vay liên đới 500 triệu (nợ xấu nhóm 3) → cú lật về danh tính thật của "anh Tuấn" (chủ nợ) và sự thật đằng sau phong bì 15 triệu thời đại học.
- **Thông số kỹ thuật (bản chốt v2):**
  - Số cảnh: **64 cảnh** (`s001`–`s064`), 100% ảnh PNG thật (6 bối cảnh, 3 nhân vật, 9 khẩu hình).
  - Độ phân giải & khung hình: `1920×1080`, `24fps` CFR (`13,994` frames), H.264 + AAC `48kHz` stereo.
  - Thời lượng: **09:44** (`583.13 s` bản v2).
  - Kiểm định QA: **0 frame đen** (`blackdetect`), `mean_volume: -21.6 dB`, `max_volume: -3.3 dB`.
  - Nhạc nền: `Satin Danger` (Kevin MacLeod, CC0 Public Domain — `-10 dB`, `normalize=0`).
  - Giọng đọc (VieNeu-TTS v3 Turbo `fp32`): `Thiện Minh` (narrator), `Xuân Vĩnh` (Minh), `Trúc Ly` (Vợ), `Thanh Bình` (anh Tuấn).
- **Mốc Timestamp chuẩn (YouTube Chapters — 09:44):**
  - `00:00` - 16:45 chiều thứ Sáu tại phòng giao dịch ngân hàng
  - `01:03` - Món nợ ân tình 15 triệu từ thời đại học
  - `02:36` - Hai tháng đầu êm ả & bữa tiệc nướng của bạn thân
  - `03:06` - Vết nứt đầu tiên: tin nhắn quá hạn & kho hàng đóng cửa
  - `04:29` - Vỡ lở nợ xấu nhóm 3 & sự thật ở trang hai hợp đồng
  - `05:29` - Cuộc đối thoại với vợ trong phòng khách
  - `06:15` - Trích xuất dòng tiền 500 triệu & cú lật về tấm ảnh lớp
  - `07:37` - Chạm mặt tại cửa hàng đêm & bài học 10 giây đắt giá
- **Lưu ý hậu kỳ đã áp dụng:**
  - `s027` (Minh gọi qua điện thoại): chỉ giữ `nv_ban` ở `center`, `speaker: null`.
  - `s030`–`s031`: bối cảnh `bg_kho`.
  - `s052`: bối cảnh `bg_van_phong`.
  - Đã rà soát thu gọn `eyes_soc` về đúng các điểm cao trào/cú lật.

---

## Hàng Đợi Ý Tưởng Tập 02+ (Áp dụng Pipeline v3)

### Tập 02 (`ep02`) — *Chờ chọn chủ đề & lên kịch bản v3*
- **Pipeline dự kiến:** **v3** (Speaker Focus, Auto-Blink, Vignette/Mưa đêm, thẻ `time_stamp`, SFX/Ambience đa lớp).
- **Gợi ý ý tưởng theo trục Domino + Tiền bạc / Tâm lý đời thường:**
  1. **Đứng tên mua trả góp / vay hộ người thân:** Giúp em họ/anh rể đứng tên hợp đồng trả góp xe hoặc máy móc vì "lương anh đẹp", một quyết định gật đầu trong bữa cơm gia đình kéo theo chuỗi hệ lụy pháp lý & rạn nứt họ hàng.
  2. **Góp vốn mở quán chung bằng niềm tin không hợp đồng:** Chung vốn 50/50 với người quen lâu năm mở quán ăn/cà phê, mọi thứ đều thỏa thuận miệng cho đến khi quán đông khách và dòng tiền bắt đầu biến mất từng khoản nhỏ.
  3. **Cho mượn tài khoản ngân hàng / đứng tên hộ giấy phép kinh doanh:** Cầm vài triệu tiền "cảm ơn" mỗi tháng cho một chữ ký đứng tên hộ, để rồi nửa năm sau nhận giấy triệu tập vì công ty "ma" nợ thuế hàng tỷ.

### Khung ghi nhận tập mới (Template)

```markdown
## Tập XX (`epXX`) — [Trạng thái]
- **Tiêu đề chính:** ...
- **Chủ đề & Trục Domino:** ...
- **Thông số kỹ thuật:** ... cảnh, 24fps CFR, thời lượng ..., Pipeline v3
- **Bối cảnh tái sử dụng / vẽ mới:** ...
- **Nhân vật tái sử dụng / vẽ mới:** ...
- **Mốc Timestamp:**
  - `00:00` - ...
```
