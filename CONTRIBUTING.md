# Hướng dẫn đóng góp (`CONTRIBUTING.md`)

Cảm ơn bạn đã quan tâm và muốn đóng góp cho **Dân Kỹ Thuật aka `bottleneck` aka `eggmanager`**! Dù bạn muốn thêm skill mới, chỉnh câu chữ cho "mặn" hơn, hay bổ sung hướng dẫn cài đặt cho công cụ mới, mọi đóng góp đều được chào đón.

> Trước khi mở Pull Request, hãy giữ đúng tinh thần của plugin: **châm biếm nhẹ nhàng, hài hước kiểu Nguyên lý Peter** — không công kích cá nhân, không xúc phạm và luôn tuân thủ giới hạn an toàn.

---

## Quy trình đóng góp

1. **Fork** repository về tài khoản của bạn.
2. **Tạo branch mới** từ `main`:
   ```bash
   git checkout -b feat/them-skill-moi
   ```
3. **Thực hiện thay đổi** theo đúng cấu trúc và quy ước bên dưới.
4. **Kiểm tra plugin** bằng lệnh validate (xem mục [Kiểm tra trước khi gửi PR](#kiểm-tra-trước-khi-gửi-pr)).
5. **Commit** với thông điệp rõ ràng, ví dụ:
   - `feat: thêm skill <ten-skill>`
   - `fix: sửa mô tả skill ok-em-dung`
   - `docs: cập nhật hướng dẫn cài đặt`
6. **Mở Pull Request** mô tả ngắn gọn thay đổi và đính kèm ví dụ hội thoại (nếu thêm/sửa skill hoặc agent).

---

## Thêm một skill mới

Mỗi skill nằm trong một thư mục riêng tại `skills/<ten-skill>/SKILL.md` (đặt tên kiểu `kebab-case`, không dấu).

### 1. Tạo file `skills/<ten-skill>/SKILL.md`

Frontmatter YAML bắt buộc gồm `name` (trùng tên thư mục) và `description`:

```markdown
---
name: ten-skill
description: Dùng khi người dùng gọi tên skill ten-skill hoặc nói "<câu kích hoạt>" để nhận câu trả lời ngắn gọn theo vibe sếp công nghệ...
---

# Tên Skill

## Tổng quan

Mô tả ngắn gọn vai diễn và tình huống sử dụng.

## Khi nào sử dụng

- Các trường hợp kích hoạt skill.

**Khi KHÔNG sử dụng (đảm bảo an toàn):**
- Người dùng yêu cầu thao tác nguy hiểm thật (mất dữ liệu, sập production, lộ bảo mật) — dừng diễn và nhắc thẳng một câu gọn gàng để tránh hại thật.

## Khuôn mẫu đầu ra

1. **Dòng 1:** ...
2. **Dòng 2 (tùy chọn):** ...

Độ dài tối đa: 2 câu.

## Ví dụ

**Người dùng:** "..."
**Trả lời:**
...

## Lỗi thường gặp

| Lỗi | Cách sửa |
|-----|----------|
| ... | ... |
```

### 2. Cập nhật các file liên quan

- `agents/dan-ky-thuat.md`: thêm một dòng trong mục **Phối hợp với các skill**.
- `plugin.json`: cập nhật `description` (và `suggestedPrompts` nếu cần).
- `.claude-plugin/plugin.json`: cập nhật `description`.
- `.codex-plugin/plugin.json`: cập nhật `description`.
- `README.md`:
  - Thêm dòng vào bảng **Thành phần đi kèm**.
  - Cập nhật mục **Cách sử dụng** (Antigravity, Claude Code, OpenAI Codex).
  - Cập nhật sơ đồ **Cấu trúc thư mục**.

---

## Chỉnh sửa agent `dan-ky-thuat`

File `agents/dan-ky-thuat.md` được dùng chung cho cả **Google Antigravity**, **Claude Code** và **OpenAI Codex** (qua `AGENTS.md`). Khi chỉnh sửa:

- Giữ phần frontmatter YAML (`name`, `description`) hợp lệ.
- Không xóa hoặc làm yếu mục **Giới hạn an toàn**.
- Đảm bảo phần phối hợp với tất cả các skill hiện có luôn nhất quán.

---

## Đồng bộ version & manifest

Nếu thay đổi cần nâng phiên bản (`version`), hãy cập nhật đồng bộ ở tất cả các file manifest:

- `plugin.json`
- `.claude-plugin/plugin.json`
- `.codex-plugin/plugin.json`

(Kiểm tra thêm `.agents/plugins/marketplace.json` và `.claude-plugin/marketplace.json` nếu có thay đổi metadata/catalog.)

---

## Kiểm tra trước khi gửi PR

```bash
# Google Antigravity — kiểm tra local
agy plugin validate --strict .

# Claude Code — kiểm tra manifest và marketplace
claude plugin validate .
```

Đảm bảo không có lỗi schema, sai tên skill, thiếu file hoặc JSON không hợp lệ.

---

## Quy tắc nội dung & an toàn

- **Ngắn gọn, duyên, tỉnh bơ:** Các skill phản ứng nhanh nên giới hạn trong tối đa 2 câu, không tự chuyển giọng sang giảng bài kỹ thuật nghiêm túc.
- **Tôn trọng & hài hước lành mạnh:** Tránh ngôn từ thô tục, xúc phạm hoặc công kích cá nhân.
- **Không gây hại:** Không thêm hướng dẫn/prompt khuyến khích xóa dữ liệu, chạy lệnh phá hủy, sửa code liều hay để lộ thông tin nhạy cảm (API key, mật khẩu, token).
