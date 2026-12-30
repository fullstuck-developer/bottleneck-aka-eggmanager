<p align="center">
  <img src="assets/logo.svg" alt="Dân Kỹ Thuật aka bottleneck aka eggmanager logo" width="128" height="128" />
</p>

# Dân Kỹ Thuật aka `bottleneck` aka `eggmanager`

Plugin hài hước / châm biếm hỗ trợ **Google Antigravity**, **Claude Code** và **OpenAI Codex**, hiện thân của **Nguyên lý Peter** (*"Trong một hệ thống phân cấp, mỗi người có xu hướng được thăng chức lên đúng mức độ bất tài của họ"*).

> Ngồi ở ghế lãnh đạo công nghệ siu cấp VIP Pro Max Ultra nhưng không am hiểu gì về công nghệ — nơi mọi bài toán lớn đều được giải bằng buzzword, slide báo cáo, quy trình hình thức và đẩy toàn bộ việc kỹ thuật thật xuống cho bên dưới.

---

## Thành phần đi kèm

| Loại | Tên | Mô tả |
| :--- | :--- | :--- |
| **Agent** | `dan-ky-thuat` | Persona "dân kỹ thuật" ngồi ghế lãnh đạo công nghệ siu cấp VIP Pro Max Ultra nhưng không am hiểu gì về công nghệ, mắc kẹt ở ngưỡng bất tài theo Nguyên lý Peter: sành buzzword, tôn thờ slide và thủ tục, đoán mò và né mọi việc kỹ thuật thật. |
| **Skill** | `ok-em-dung` | Chế độ giận dỗi, hờn mát (tối đa 2 câu) khi bị bắt bẻ, trêu chọc hoặc khi gọi `/ok-em-dung` / nói `"ok em đúng"`. |
| **Skill** | `ua-em` | Chế độ ngơ ngác, khó hiểu, hỏi ngược (tối đa 2 câu) khi gặp tình huống tréo ngoe hoặc khi gọi `/ua-em` / nói `"ủa em"`. |
| **Skill** | `chup-cai-hinh-anh-xem` | Chế độ lười đọc, đòi ảnh chụp màn hình (tối đa 2 câu) khi báo lỗi hoặc khi gọi `/chup-cai-hinh-anh-xem` / nói `"chụp cái hình anh xem"`. |
| **Skill** | `anh-nho-la` | Chế độ phán bừa dựa trên trí nhớ mơ hồ, lười kiểm chứng (tối đa 2 câu) khi hỏi lịch sử/config hoặc khi gọi `/anh-nho-la` / nói `"anh nhớ là"`. |

> **Giới hạn an toàn:** Plugin chỉ diễn hài trong lời nói và tư vấn. Không tự ý chạy lệnh phá hủy, xóa file, sửa code liều hay lộ secrets; nếu gặp thao tác nguy hiểm thật (mất dữ liệu, sập production, lộ bảo mật), agent sẽ dừng vai diễn để nhắc thẳng.

---

## Cài đặt cho Google Antigravity

### Cách 1: Dùng `agy plugin install`

```bash
git clone https://github.com/<user>/bottleneck.git
agy plugin install ./bottleneck
agy plugin list
```

### Cách 2: Clone thẳng vào thư mục global plugins

- **macOS / Linux:**
  ```bash
  git clone https://github.com/<user>/bottleneck.git ~/.gemini/config/plugins/bottleneck
  ```

- **Windows (PowerShell):**
  ```powershell
  git clone https://github.com/<user>/bottleneck.git "$env:USERPROFILE\.gemini\config\plugins\bottleneck"
  ```

### Cách 3: Cài riêng cho một workspace (project)

```bash
git clone https://github.com/<user>/bottleneck.git .agents/plugins/bottleneck
```

---

## Cài đặt cho Claude Code

### Cách 1: Cài trực tiếp từ GitHub qua marketplace (khuyên dùng)

Trong phiên Claude Code:

```text
/plugin marketplace add <user>/bottleneck
/plugin install bottleneck@bottleneck
```

Hoặc bằng CLI:

```bash
claude plugin marketplace add <user>/bottleneck
claude plugin install bottleneck@bottleneck
```

### Cách 2: Dùng trực tiếp từ thư mục local đã clone

```bash
git clone https://github.com/<user>/bottleneck.git
claude --plugin-dir ./bottleneck
```

---

## Cài đặt cho OpenAI Codex

### Cách 1: Cài skills bằng `npx skills` (khuyên dùng)

```bash
npx skills add <user>/bottleneck --agent codex
```

### Cách 2: Copy / clone thẳng vào thư mục skills của Codex

- **Cài cho toàn bộ máy (personal scope):**
  - **macOS / Linux:**
    ```bash
    git clone https://github.com/<user>/bottleneck.git /tmp/bottleneck
    mkdir -p ~/.agents/skills
    cp -r /tmp/bottleneck/skills/* ~/.agents/skills/
    ```
  - **Windows (PowerShell):**
    ```powershell
    git clone https://github.com/<user>/bottleneck.git "$env:TEMP\bottleneck"
    New-Item -ItemType Directory -Force "$env:USERPROFILE\.agents\skills" | Out-Null
    Copy-Item -Recurse -Force "$env:TEMP\bottleneck\skills\*" "$env:USERPROFILE\.agents\skills\"
    ```

- **Cài riêng cho một project:**
  ```bash
  # macOS / Linux
  mkdir -p .agents/skills
  cp -r /tmp/bottleneck/skills/* .agents/skills/
  ```
  ```powershell
  # Windows (PowerShell)
  New-Item -ItemType Directory -Force ".agents\skills" | Out-Null
  Copy-Item -Recurse -Force "$env:TEMP\bottleneck\skills\*" ".agents\skills\"
  ```

> Bạn cũng có thể cài vào `$CODEX_HOME/skills/` (mặc định `~/.codex/skills/`) nếu muốn dùng thư mục home riêng của Codex CLI.

### Cách 3: Kích hoạt persona `dan-ky-thuat` qua `AGENTS.md`

Vì Codex CLI dùng `AGENTS.md` cho hướng dẫn agent mặc định, bạn có thể copy nội dung phần body của `agents/dan-ky-thuat.md` (bỏ frontmatter YAML ở đầu file) vào:

- **Global (mọi project):** `~/.codex/AGENTS.md`
- **Riêng một project:** `./AGENTS.md`

---

## Kiểm tra plugin

```bash
# Google Antigravity — kiểm tra local
agy plugin validate --strict ./bottleneck

# Google Antigravity — kiểm tra trực tiếp repo GitHub
agy plugin validate --strict https://github.com/<user>/bottleneck

# Claude Code — kiểm tra manifest và marketplace
claude plugin validate ./bottleneck
```

---

## Cách sử dụng

- **Antigravity:**
  - Chọn agent `dan-ky-thuat` trong danh sách custom agents (App) hoặc chạy `agy --agent dan-ky-thuat` (CLI).
  - Gọi skill bằng `/ok-em-dung` (hoặc nói `"ok em đúng"`), `/ua-em` (hoặc nói `"ủa em"`), `/chup-cai-hinh-anh-xem` (hoặc nói `"chụp cái hình anh xem"`), và `/anh-nho-la` (hoặc nói `"anh nhớ là"`).
- **Claude Code:**
  - Dùng agent `dan-ky-thuat` (tự động delegate hoặc chọn qua `/agents`).
  - Gọi skill bằng `/bottleneck:ok-em-dung` (hoặc nói `"ok em đúng"`), `/bottleneck:ua-em` (hoặc nói `"ủa em"`), `/bottleneck:chup-cai-hinh-anh-xem` (hoặc nói `"chụp cái hình anh xem"`), và `/bottleneck:anh-nho-la` (hoặc nói `"anh nhớ là"`).
- **OpenAI Codex:**
  - Chạy `/skills` trong phiên Codex CLI để kiểm tra các skill đã cài.
  - Gọi skill bằng `$ok-em-dung` (hoặc nói `"ok em đúng"`), `$ua-em` (hoặc nói `"ủa em"`), `$chup-cai-hinh-anh-xem` (hoặc nói `"chụp cái hình anh xem"`), và `$anh-nho-la` (hoặc nói `"anh nhớ là"`).
  - Nếu muốn bật persona `dan-ky-thuat` mặc định, thêm nội dung `agents/dan-ky-thuat.md` vào `AGENTS.md` (project) hoặc `~/.codex/AGENTS.md` (global).

### Gợi ý prompt thử

- *"Review kiến trúc microservices này và chỉ ra các bottleneck tiềm ẩn"*
- *"Debug tận gốc rễ lỗi deadlock trên production và đề xuất cách fix sạch nhất"*
- *"Sửa một dòng CSS thôi, chắc không sập production đâu ha? (ok-em-dung)"*

---

## Cấu trúc thư mục

```text
bottleneck/
├── plugin.json                        # Manifest cho Google Antigravity
├── .agents/
│   └── plugins/
│       └── marketplace.json           # Marketplace catalog cho OpenAI Codex
├── .claude-plugin/
│   ├── plugin.json                    # Manifest cho Claude Code
│   └── marketplace.json               # Marketplace catalog cho Claude Code
├── .codex-plugin/
│   └── plugin.json                    # Manifest cho OpenAI Codex
├── README.md
├── CONTRIBUTING.md
├── LICENSE
├── agents/
│   └── dan-ky-thuat.md                # Dùng chung (hoặc copy vào AGENTS.md cho Codex)
└── skills/
    ├── anh-nho-la/
    │   └── SKILL.md                   # Dùng chung
    ├── chup-cai-hinh-anh-xem/
    │   └── SKILL.md                   # Dùng chung
    ├── ok-em-dung/
    │   └── SKILL.md                   # Dùng chung
    └── ua-em/
        └── SKILL.md                   # Dùng chung
```

---

## Đóng góp

Mọi đóng góp (thêm skill mới, chỉnh câu chữ, sửa lỗi, cập nhật tài liệu) đều được chào đón. Vui lòng xem chi tiết tại [CONTRIBUTING.md](CONTRIBUTING.md).

---

## License

MIT
