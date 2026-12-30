# Danh Mục Tài Nguyên Tái Sử Dụng (`assets_catalog.md`)

Danh mục đối chiếu trực tiếp 100% với kho tài nguyên thực tế trên VPS (`assets/`). Ưu tiên tái sử dụng tối đa bối cảnh, nhân vật, khẩu hình và âm thanh sẵn có khi viết kịch bản Tập 2+.

---

## 1. Bối cảnh (`assets/backgrounds/` — 6 file PNG `1920×1080`)

| Mã `bg` | Đường dẫn tương đối | Dung lượng | Gợi ý tái sử dụng |
| :--- | :--- |---:| :--- |
| `bg_ngan_hang` | `backgrounds/bg_ngan_hang.png` | 2.44 MiB | Quầy giao dịch ngân hàng, ký hợp đồng, rút sổ tiết kiệm |
| `bg_quan_an` | `backgrounds/bg_quan_an.png` | 2.66 MiB | Quán ăn/quán nướng buổi tối, gặp gỡ bạn bè, bàn chuyện làm ăn |
| `bg_van_phong` | `backgrounds/bg_van_phong.png` | 2.26 MiB | Văn phòng làm việc, họp giao ban, kiểm tra giấy tờ/tin nhắn |
| `bg_phong_khach` | `backgrounds/bg_phong_khach.png` | 2.39 MiB | Phòng khách gia đình, đối thoại vợ chồng, buổi sáng yên ắng |
| `bg_cua_hang_dem` | `backgrounds/bg_cua_hang_dem.png` | 2.84 MiB | Cửa hàng sáng đèn ban đêm, cảnh đối chất ngoài phố (hỗ trợ lớp mưa đêm v3) |
| `bg_kho` | `backgrounds/bg_kho.png` | 2.83 MiB | Kho hàng đóng cửa cuốn, hiện trường bỏ trống |

---

## 2. Nhân vật (`assets/characters/` — 3 nhân vật × 5 file PNG `800×1000` RGBA)

Mỗi nhân vật gồm đúng 5 file trong suốt cùng khung `800×1000 px` để xếp chồng khít 3 lớp với khẩu hình.

| Mã nhân vật | Bộ file sẵn có | Tâm mắt alpha Y% (cho Auto-Blink v3) | Ghi chú vai diễn |
| :--- | :--- |---:| :--- |
| `nv_ban` | `base.png`, `eyes_binh_thuong.png`, `eyes_buon.png`, `eyes_soc.png`, `eyes_vui.png` | `40.96%` | Nhân vật chính ("Bạn") — tái sử dụng xuyên suốt các tập |
| `nv_minh` | `base.png`, `eyes_binh_thuong.png`, `eyes_buon.png`, `eyes_soc.png`, `eyes_vui.png` | `41.50%` | Bạn thân / đồng nghiệp nam / đối tác trẻ |
| `nv_vo` | `base.png`, `eyes_binh_thuong.png`, `eyes_buon.png`, `eyes_soc.png`, `eyes_vui.png` | `41.69%` | Nhân vật nữ (vợ / người thân / đồng nghiệp nữ) |

---

## 3. Bộ khẩu hình Rhubarb (`assets/mouths/` — 9 file PNG `800×1000` RGBA)

Dùng chung 100% cho mọi nhân vật có cùng chuẩn tọa độ mặt `800×1000 px`:

| File | Mã Rhubarb | Mô tả chuẩn |
| :--- | :---: | :--- |
| `mouths/mouth_X.png` | `X` | Miệng khép trung tính (nghỉ / không nói / `speaker: null`) |
| `mouths/mouth_A.png` | `A` | Khép môi chặt (P, B, M) |
| `mouths/mouth_B.png` | `B` | Hé nhẹ lộ răng khít (K, S, T, N...) |
| `mouths/mouth_C.png` | `C` | Há vừa trung tính (không cười) |
| `mouths/mouth_D.png` | `D` | Há rộng (A, Ă) |
| `mouths/mouth_E.png` | `E` | Miệng tròn vừa (O, Ô, Ơ) |
| `mouths/mouth_F.png` | `F` | Chu môi tròn nhỏ (U, Ư, W) |
| `mouths/mouth_G.png` | `G` | Răng trên chạm môi dưới (PH, V) |
| `mouths/mouth_H.png` | `H` | Lưỡi nâng sau răng trên, độ há cỡ C (L) |

---

## 4. Nhạc nền CC0 (`assets/audio/` — 1 file)

| File | Nguồn & Bản quyền | Thông số | Mức trộn FFmpeg chuẩn |
| :--- | :--- | :--- | :--- |
| `audio/bgm_cang_thang_tram.mp3` | *Satin Danger* — Kevin MacLeod (`archive.org/details/freepd`, **CC0 1.0 Public Domain**) | MP3, `44100 Hz`, stereo, `256 kbps`, dài **2m 44s** (`164s`), `mean_volume` gốc `-21.1 dB` | `volume=-10dB`, `-stream_loop -1`, fade-in `1.5s`, fade-out `2.0s`, `normalize=0` |

---

## 5. Kho SFX & Ambience cho Pipeline v3 (`assets/sfx/` — 6 file MP3 `48kHz` stereo + metadata)

Đã tạo sẵn và kiểm định `ffprobe` để dùng từ Tập 2+:

| File | Loại | Thời lượng | Ứng dụng trong Pipeline v3 |
| :--- | :--- |---:| :--- |
| `sfx/sfx_radio_intro.mp3` | Spot SFX | `1.15 s` | Tiếng dò sóng radio / tách băng mở đầu tập (`s001`) |
| `sfx/sfx_pen_sign.mp3` | Spot SFX | `0.95 s` | Tiếng bút bi ký lên giấy hợp đồng |
| `sfx/sfx_phone_vibrate.mp3` | Spot SFX | `1.25 s` | Tiếng điện thoại rung trên bàn (cuộc gọi / tin nhắn đòi nợ) |
| `sfx/sfx_boom_twist.mp3` | Spot SFX | `1.85 s` | Cú bass trầm (sub-boom) tại điểm cao trào / cú lật |
| `sfx/amb_clock_tick.mp3` | Ambience loop | `8.00 s` | Đồng hồ kim tích tắc êm (`bg_ngan_hang`, `bg_van_phong`, mức ~`-40 dB`) |
| `sfx/amb_rain_soft.mp3` | Ambience loop | `12.00 s` | Tiếng mưa đêm nhẹ ngoài cửa sổ (`bg_cua_hang_dem`, `bg_phong_khach`, mức ~`-40 dB`) |
| `sfx/eye_centers.json` | Metadata | — | Lưu tọa độ tâm dọc Y% vùng mắt của 3 nhân vật cho Auto-Blink |
