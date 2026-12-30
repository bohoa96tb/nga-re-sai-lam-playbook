# Ngã Rẽ Sai Lầm — YouTube Long-form Playbook

**Kênh:** `Ngã Rẽ Sai Lầm` (`@ngaresailam`)
**Tagline:** *Một quyết định nhỏ • Một hệ lụy lớn*
**Định dạng:** Phim hoạt hình 2D kể chuyện ngôi thứ 2 (*"Bạn..."*) — YouTube Long-form `1920×1080`, `24fps`, thời lượng **8–12 phút/tập**, tần suất **1 tập/tuần**.

> **Lưu ý bảo mật:** Repo này là **Public Playbook (100% Sanitized)** — chỉ chứa quy chuẩn sản xuất, danh mục tài nguyên tái sử dụng, lịch sử tập phát sóng, schema JSON và bảng chỉ số. Tuyệt đối không chứa token, `chat_id`, `.env`, cookie, file video `.mp4` hay thư mục `cache/`.

---

## Hướng dẫn đọc nhanh cho Gemini / Antigravity ở mỗi khung chat mới

Khi bắt đầu sản xuất một tập mới (ví dụ Tập 2, Tập 3...), hãy đọc theo đúng thứ tự 4 file sau để nắm trọn ngữ cảnh:

1. **[SKILL.md](./SKILL.md)** — Toàn bộ luật `[LOCKED]` về định vị kênh, bảng 4 giọng VieNeu-TTS v3 Turbo, chuẩn PNG `800×1000` & khẩu hình Rhubarb, chuẩn Remotion v2 (hard-cut, `<Img>`, 24fps CFR, phụ đề chống rớt chữ), chuẩn trộn FFmpeg (`normalize=0`), quy trình duyệt/tải an toàn và lộ trình nâng cấp v3.
2. **[assets_catalog.md](./assets_catalog.md)** — Kiểm tra danh sách bối cảnh, nhân vật, khẩu hình, nhạc nền CC0 và SFX đã có sẵn để ưu tiên tái sử dụng tối đa trước khi vẽ mới.
3. **[episodes.md](./episodes.md)** — Xem các tập đã xuất bản (tránh trùng mô-típ), mốc timestamp chuẩn và hàng đợi ý tưởng cho tập tiếp theo.
4. **[schemas/scene_schema.json](./schemas/scene_schema.json)** — Dùng đúng cấu trúc JSON kịch bản tương thích với pipeline v2 & v3.

---

## Cấu trúc thư mục

```text
nga-re-sai-lam-playbook/
├── README.md                  # Tài liệu này — hướng dẫn đọc nhanh
├── SKILL.md                   # Quy chuẩn [LOCKED] toàn diện cho nội dung & kỹ thuật
├── episodes.md                # Hồ sơ các tập đã xuất bản + hàng đợi Tập 2+
├── assets_catalog.md          # Kho tài nguyên PNG, BGM CC0 & SFX tái sử dụng
├── metrics.csv                # Theo dõi chỉ số YouTube Long-form từng tập
├── CHANGELOG.md               # Lịch sử phiên bản pipeline (v1 -> v2 -> v3)
├── schemas/
│   └── scene_schema.json      # JSON Schema chuẩn cho kịch bản từng tập
└── .gitignore                 # Chặn file nhạy cảm & file nhị phân nặng
```
