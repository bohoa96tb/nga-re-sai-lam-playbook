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

## v4.2 (Chuẩn Viết Kịch Bản, Nhịp Ngắt Nghỉ 5 Tầng & QA Tiền Kỳ)
- **Cấu trúc kể chuyện & Cảm xúc:** Chuẩn hóa Cold Open (`00:00–00:45` + nhịp màn đen), chiều sâu nhân vật đa chiều có chi tiết đối xứng cuối tập, và Ending không giảng đạo / không đọc hotline bằng giọng nói (chốt bằng khoảng lặng màn đen `3.5s–4.0s`, đưa hotline sang Mô tả & Comment ghim).
- **Hệ thống 5 tầng `pause_after_sec`:** Khóa bắt buộc 5 tầng nhịp nghỉ từ `0.3s` (ping-pong căng thẳng) tới `4.0s` (khoảng lặng đỉnh điểm), cấm để phẳng `0.5s`.
- **Thoại & Phiên âm VieNeu-TTS v3:** Bổ sung trường `tts_text` dùng dấu `…`/dấu phẩy tạo nhịp thở, thuần Việt hóa thuật ngữ nước ngoài (`Cục Xuất nhập cảnh`, `thẻ ngoại kiều`, `nợ cờ bạc`), phiên âm tên riêng (`Sato` → `Xa-tô`) và tránh câu quá cụt 1–2 âm tiết.
- **Phân vai giọng nữ (`voice_pitch_profile`) & BGM Drop:** Chuẩn hóa 5 profile pitch-shift từ giọng `Trúc Ly` (`nv_nu_ban`, `nv_me_trung_nien`, `nv_chi_moi_gioi`, `nv_hang_xom`, `nv_em_gai_tre`), dọn sạch `voice_map` thừa, và chuẩn hóa BGM Drop (`bgm: null` theo cảnh).
- **QA Tiền Kỳ & Thumbnail YouTube:** Bổ sung checklist toán học/timeline, liên tục `night_overlay`, cấm mưa SVG trong phòng kín, ẩn phụ đề ở `silent: true`, kiểm tra độ cao chớp mắt/giọt nước mắt Remotion, và chuẩn Thumbnail ảnh thực tế điện ảnh.
