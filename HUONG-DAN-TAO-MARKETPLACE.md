# Hướng dẫn tạo Marketplace & Plugin cho Claude Code

## Tổng quan cấu trúc

```
my-marketplace/
├── .claude-plugin/
│   └── marketplace.json          ← Khai báo marketplace
├── my-plugin-name/
│   ├── .claude-plugin/
│   │   └── plugin.json           ← Metadata plugin
│   ├── CLAUDE.md                 ← Mô tả plugin & cách dùng
│   └── skills/
│       ├── skill-one/
│       │   └── SKILL.md          ← Nội dung skill
│       └── skill-two/
│           └── SKILL.md
└── HUONG-DAN-TAO-MARKETPLACE.md  ← File này
```

---

## Bước 1 — Tạo thư mục marketplace

```bash
mkdir my-marketplace
cd my-marketplace
```

---

## Bước 2 — Tạo file `marketplace.json`

Tạo thư mục `.claude-plugin/` và file `marketplace.json` bên trong:

```bash
mkdir .claude-plugin
```

**`.claude-plugin/marketplace.json`**
```json
{
  "name": "ten-marketplace-cua-ban",
  "owner": {
    "name": "Tên tổ chức hoặc cá nhân"
  },
  "plugins": [
    {
      "name": "ten-plugin",
      "source": "./ten-plugin",
      "description": "Mô tả ngắn gọn plugin làm gì"
    }
  ]
}
```

**Lưu ý bắt buộc về tên marketplace:**
- Không được chứa các từ: `official`, `anthropic`, `claude` (theo nghĩa giả danh chính thức)
- Dùng chữ thường, dấu gạch ngang: `yalynk-marketplace`, `my-tools`, `acme-plugins`
- Mỗi plugin trong `plugins[]` phải có `source` trỏ đúng thư mục tồn tại

---

## Bước 3 — Tạo plugin

### 3a. Tạo cấu trúc thư mục plugin

```bash
mkdir -p ten-plugin/.claude-plugin
mkdir -p ten-plugin/skills/skill-name
```

### 3b. Tạo `plugin.json`

**`ten-plugin/.claude-plugin/plugin.json`**
```json
{
  "name": "ten-plugin",
  "version": "1.0.0",
  "description": "Mô tả đầy đủ plugin",
  "author": {
    "name": "Tên tác giả"
  }
}
```

### 3c. Tạo `CLAUDE.md`

File này là hướng dẫn cho Claude — mô tả plugin làm gì và khi nào kích hoạt skill nào.

**`ten-plugin/CLAUDE.md`**
```markdown
# Tên Plugin

Mô tả tổng quan plugin.

## Skills Available

- **skill-name** — Mô tả skill này làm gì

## How Skills Activate

Skills tự kích hoạt dựa trên ngữ cảnh câu hỏi:
- "Tôi muốn thiết kế API" → skill-name
```

### 3d. Tạo `SKILL.md` cho từng skill

**`ten-plugin/skills/skill-name/SKILL.md`**
```markdown
# Skill: Tên Skill

## Trigger
Kích hoạt khi người dùng hỏi về X, Y, Z — ví dụ: "thiết kế API", "REST API", "endpoints".

## Purpose
Mục tiêu skill này giải quyết vấn đề gì.

## Process

### Step 1 — Bước đầu tiên
Hướng dẫn cụ thể...

### Step 2 — Bước tiếp theo
...

## Output Format
Định dạng kết quả trả về cho người dùng.
```

---

## Bước 4 — Đăng ký marketplace vào Claude Code

```
/plugin marketplace add /đường/dẫn/đến/my-marketplace
```

Ví dụ thực tế:
```
/plugin marketplace add ~/OneDrive/Desktop/claude-marketplace/claude-marketplace
```

Kết quả thành công:
```
Successfully added marketplace: ten-marketplace-cua-ban
```

**Lỗi thường gặp ở bước này:**

| Lỗi | Nguyên nhân | Cách sửa |
|-----|-------------|----------|
| `name: Marketplace name cannot impersonate` | Tên chứa "claude", "official", "anthropic" | Đổi tên thành không có từ nhạy cảm |
| `Plugin source not found` | Thư mục plugin không tồn tại | Kiểm tra `source` trong `marketplace.json` trỏ đúng thư mục |
| `Invalid schema` | File JSON sai cú pháp | Validate JSON tại jsonlint.com |

---

## Bước 5 — Cài đặt plugin

```
/plugin install ten-plugin@ten-marketplace-cua-ban
```

Ví dụ thực tế:
```
/plugin install dev-lifecycle-pro@yalynk-marketplace
```

Kết quả thành công:
```
✓ Installed ten-plugin. Restart Claude Code to load new plugins.
```

**Lỗi thường gặp ở bước này:**

| Lỗi | Nguyên nhân | Cách sửa |
|-----|-------------|----------|
| `Plugin not found in any marketplace` | Marketplace chưa được add, hoặc tên plugin/marketplace sai | Chạy Bước 4 trước, kiểm tra đúng tên |

---

## Bước 6 — Restart Claude Code

Sau khi cài đặt thành công, **bắt buộc phải restart** Claude Code để plugin được load:

- Nhấn `Ctrl+C` để thoát terminal Claude Code
- Chạy lại: `claude` (hoặc mở lại Claude Code IDE)

---

## Kiểm tra sau khi cài đặt

File `settings.json` trong thư mục dự án sẽ có entry:

**`.claude/settings.json`**
```json
{
  "enabledPlugins": {
    "ten-plugin@ten-marketplace-cua-ban": true
  }
}
```

---

## Ví dụ thực tế — dev-lifecycle-pro

Dự án này (`yalynk-marketplace`) đã hoàn thành toàn bộ quy trình trên:

```
claude-marketplace/
├── .claude-plugin/
│   └── marketplace.json          ← name: "yalynk-marketplace"
├── dev-lifecycle-pro/
│   ├── .claude-plugin/
│   │   └── plugin.json
│   ├── CLAUDE.md
│   └── skills/
│       ├── api-design/SKILL.md
│       ├── cicd-pipeline/SKILL.md
│       ├── code-review/SKILL.md
│       ├── database-design/SKILL.md
│       ├── dockerfile-generator/SKILL.md
│       ├── kubernetes-manifest/SKILL.md
│       ├── monitoring-setup/SKILL.md
│       ├── refactoring/SKILL.md
│       ├── requirements-analysis/SKILL.md
│       ├── system-design/SKILL.md
│       └── tdd-implementation/SKILL.md
```

Lệnh đã chạy thành công:
```
/plugin marketplace add ~/OneDrive/Desktop/claude-marketplace/claude-marketplace
/plugin install dev-lifecycle-pro@yalynk-marketplace
```

---

## Checklist nhanh

- [ ] Tạo thư mục marketplace
- [ ] Tạo `.claude-plugin/marketplace.json` với tên hợp lệ
- [ ] Tạo thư mục plugin với đúng tên trong `source`
- [ ] Tạo `.claude-plugin/plugin.json` bên trong plugin
- [ ] Tạo `CLAUDE.md` mô tả plugin
- [ ] Tạo `skills/<skill-name>/SKILL.md` cho từng skill
- [ ] `/plugin marketplace add <đường-dẫn>`
- [ ] `/plugin install <plugin>@<marketplace>`
- [ ] Restart Claude Code
