# ⚙️ setting — Bộ cấu hình VS Code cá nhân

Repo lưu trữ bộ cấu hình workspace **Visual Studio Code** được tối ưu sâu cho việc **đọc và viết code**, sử dụng **Vim keybindings**, terminal **zsh + Claude Code**, và bộ extension chọn lọc. Toàn bộ comment trong `setting.json` được viết bằng tiếng Việt, giải thích rõ lý do của từng lựa chọn cấu hình.

## 📁 Cấu trúc repo

```
setting/
├── .vscode/
├── extensions.json        # Danh sách extension khuyến nghị
├── global.code-snippets   # Snippet dùng chung cho mọi ngôn ngữ
├── keybindings.json       # Phím tắt tùy chỉnh
└── setting.json            # File cấu hình chính của VS Code (~3800 dòng)
```

> Đây không phải là một dự án phần mềm mà là một bộ **dotfiles / cấu hình workspace** dùng để đồng bộ trải nghiệm code giữa các máy, hoặc để người khác tham khảo/áp dụng cho VS Code của mình.

## 🧩 Nội dung chính của `setting.json`

File cấu hình được chia thành các nhóm rõ ràng bằng comment, bao gồm:

| Nhóm | Mục đích nổi bật |
|---|---|
| **Core Editor** | Font `Fira Code`/`JetBrains Mono` có ligature, tab size 2, format-on-save/paste, tự tổ chức import khi lưu |
| **Visual Enhancements** | Bracket pair colorization, indent guides, **sticky scroll** (giữ ngữ cảnh hàm/class cha khi cuộn), minimap tối giản để nhẹ GPU |
| **Inlay Hints & Semantic Highlight** | Hiện tên tham số / kiểu suy luận ngay trong code — hỗ trợ đọc hiểu nhanh |
| **Điều hướng / Peek** | Go to definition/reference mở dạng peek, hover nhanh (250ms) |
| **Suggestions/IntelliSense** | Tab completion, preview gợi ý, tắt gợi ý trong string/comment |
| **Workbench** | Breadcrumb bật (biết đang ở đâu trong cây file/symbol), sidebar bên phải, giới hạn 8 tab mỗi group |
| **Explorer** | File nesting theo pattern cho hầu hết framework phổ biến (React, Vue, Angular, Go, Rust, .NET, Laravel, Nuxt, Astro, v.v.) |
| **Git & GitLens** | Auto fetch, smart commit, tắt bớt code lens của GitLens để đỡ rối mắt |
| **Terminal** | Tối ưu riêng cho **zsh + Claude Code**: scrollback 20.000 dòng, tắt local-echo cho các chương trình TUI (vim, tmux, claude...), auto-reply cho các prompt xác nhận (Y/N) |
| **ESLint + Prettier** | Phân chia rõ trách nhiệm: ESLint chỉ lo logic, Prettier lo format — tránh xung đột giữa hai công cụ |
| **GitHub Copilot** | Chỉ bật cho `markdown`, tắt ở hầu hết ngôn ngữ khác |
| **Vim** | Bộ `leader key` (`<space>`) đầy đủ cho điều hướng, refactor, tìm kiếm, quản lý file theo phong cách Vim |

## 🧠 Triết lý cấu hình

Từ các comment trong file, có thể thấy các nguyên tắc xuyên suốt:
- **Ưu tiên khả năng đọc code** (sticky scroll, breadcrumb, inlay hints, peek definition).
- **Cân bằng hiệu năng** — ví dụ minimap giữ overview nhưng tắt render ký tự để nhẹ GPU.
- **Một công cụ, một trách nhiệm** — ESLint chỉ validate logic, Prettier lo format, tránh đè cấu hình lẫn nhau.
- **Tối ưu cho workflow với AI coding agent** (Claude Code) trong terminal — tăng scrollback, tránh giật hình khi TUI redraw liên tục.

## 🧰 Extensions khuyến nghị (`extensions.json`)

Được nhóm theo mức độ cần thiết:
- **Của tác giả (antfu.*)**: browse-lite, iconify, unocss, vite, where-am-i, open-in-github-button...
- **Theme & icon**: `theme-vitesse`, `icons-carbon`, `gruvbox-material`, `catppuccin-vsc-icons`
- **Thiết yếu**: `vscode-eslint`, `Vue.volar`, `GitHub.copilot`, `errorlens`, `code-spell-checker`
- **Tùy chọn**: `gitlens`, `EditorConfig`, GitHub Actions/PR extension, `tab-cycle`, `color-highlight`, `wakatime`, `grammarly`

## 🚀 Cách sử dụng

1. Clone repo vào máy:
   ```bash
   git clone https://github.com/NTbankey1/setting.git
   ```
2. Copy nội dung các file vào thư mục cấu hình VS Code:
   - **User settings**: copy nội dung `setting.json` vào `settings.json` (mở qua `Ctrl/Cmd + Shift + P` → *Preferences: Open User Settings (JSON)*).
   - **Keybindings**: copy `keybindings.json` vào file keybindings người dùng.
   - **Snippets**: copy `global.code-snippets` vào thư mục snippets toàn cục.
   - **Extensions**: mở Extensions panel → *Show Recommended Extensions* để cài theo `extensions.json`, hoặc cài thủ công từng extension liệt kê ở trên.
3. Cài font **Fira Code** hoặc **JetBrains Mono** (có ligature) để hiển thị đúng như cấu hình.
4. Nếu dùng Vim keybindings, cài extension **VSCodeVim** trước khi áp dụng phần `vim.*` trong `setting.json`.

## ⚠️ Lưu ý

- File `setting.json` khá dài và mang tính **cá nhân hóa cao** (theo workflow của tác giả với zsh, Claude Code, Vue/Vite). Nên xem qua và chỉnh sửa cho phù hợp với máy/stack của bạn trước khi áp dụng toàn bộ, thay vì copy nguyên xi.
- Một số phần phụ thuộc extension cụ thể (GitLens, Vim, i18n-ally, errorLens...) — cần cài extension tương ứng thì các setting mới có tác dụng.

## 📄 License

Repo hiện chưa có file `LICENSE` — nếu dự định chia sẻ công khai để người khác dùng lại, nên cân nhắc thêm license phù hợp (ví dụ MIT).
