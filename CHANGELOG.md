# CHANGELOG — Pipeline Sản Xuất "Ngã Rẽ Sai Lầm"

## v1.0 (Pilot 60s — Proof of Concept)
- Benchmark **VieNeu-TTS v3 Turbo** (CPU ONNX, không PyTorch/CUDA) trên VPS Windows 4 cores / 6 GB RAM (`fp32` RTF ~1.05, RAM đỉnh ~1.48 GB).
- Thiết lập pipeline end-to-end đầu tiên: `scenes.json` → VieNeu-TTS (subprocess cô lập) → **Rhubarb Lip Sync v1.14.0 (`-r phonetic`)** → Remotion `1920×1080 @ 30fps`, `--concurrency=1`.
- Hạ ưu tiên tiến trình `BELOW_NORMAL_PRIORITY_CLASS`, đo RAM đỉnh theo toàn bộ cây tiến trình.

## v2.0 (Chuẩn Production Tập 01 — Đã Chốt)
- Chuyển chuẩn sang **`24fps` CFR** và benchmark `--concurrency=2` (nhanh hơn 27.9%, RAM trống thấp nhất vẫn > 2,200 MB → đặt mặc định `concurrency=2`).
- Chuyển sang kiến trúc **render & cache từng cảnh** (`cache/scenes/<id>_<hash>.mp4`) kết hợp cache audio & Rhubarb riêng.
- Nạp trực tiếp **30 file PNG thật** (6 bối cảnh `1920×1080`, 3 nhân vật `800×1000` xếp 3 lớp, 9 khẩu hình Rhubarb) kèm pre-flight check 0 cảnh placeholder.
- **Sửa triệt để lỗi nháy đen chuyển cảnh:** bỏ fade-in trên từng cảnh sang **hard-cut** (`opacity = 1`), chỉ fade-in ở `s001` và fade-out ở cảnh cuối, dùng `<Img>` của Remotion, ghi `duration` chính xác trong concat FFmpeg → xác nhận `blackdetect` đạt **0 frame đen**.
- Thêm Ken Burns zoom nhẹ (`1.00 -> 1.04`) cho cảnh > 6 giây, phụ đề chống rớt 1–2 chữ đơn lẻ (`splitSubtitleLines`), tắt hoàn toàn khung debug.
- Tích hợp nhạc nền CC0 thật (*Satin Danger*, `archive.org/details/freepd`) trộn FFmpeg với `normalize=0` ở mức `-10 dB` (rõ trên loa điện thoại, không lấn giọng).
- Hoàn thiện quy trình tải bản gốc 1080p qua mini HTTP server có token 24 ký tự (`Accept-Ranges: bytes`) + `cloudflared` tự tắt sau 20 phút.

## v3.0 (Kế Hoạch Nâng Cấp — Áp Dụng Từ Tập 02+)
- **Âm thanh nhập vai đa lớp:** Thêm kho `assets/sfx/` (nhạc hiệu radio mở đầu, ambience tự động theo bối cảnh ở ~`-40 dB`, spot SFX ký bút / rung điện thoại / sub-boom ở `-16` đến `-20 dB`).
- **Hình ảnh điện ảnh nhẹ CPU (CSS/SVG thuần):**
  - *Speaker Focus:* Làm dịu nhân vật nghe (`brightness(0.76)`, `scale(0.97)`).
  - *Auto-Blink:* Chớp mắt tự nhiên 3 frame mỗi 3.5–5.0s theo tâm dọc mắt đo từ kênh alpha.
  - *Vignette & Mưa đêm nhẹ:* Phủ vignette toàn tập + vệt mưa chéo SVG cho cảnh đêm ngoài trời.
  - *Thẻ mốc thời gian (`time_stamp`):* Hiển thị gọn 2.8s đầu cảnh ở các mốc bước ngoặt.
- Đã chạy test thành công bản `v3` trên 4 cảnh đại diện (`s001`, `s006`, `s007`, `s054` — 0 frame đen), sẵn sàng áp dụng cho Tập 02.
