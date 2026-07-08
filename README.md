# lark-base-architect

*English below · **[Tiếng Việt ở cuối trang](#tiếng-việt)** · the skill replies in whatever language
you write in.*

A Claude Code skill that turns a **plain-language business requirement** into a **live Lark
(Feishu) Base** — with the tables, fields, and (the hard part) the **relationships** designed
correctly, reviewed by you before anything is built.

You write what your department does (or just a sentence — it will interview you). The skill does the
data modelling, shows you a **framework sketch and an ERD to confirm**, builds the Base + views +
dashboard through `lark-cli`, then **proposes automations and builds the ones you approve**, and
hands back **one Lark Doc** with the ERD, a usage guide, and **how each automation works**.

## Why
Most requirement-gathering captures *pain points* but never the *data model* — especially how
tables relate (one-to-many? many-to-many? what's the join key?). That gap is where auto-generated
Bases go wrong. This skill forces those decisions out into a template and an ERD, so a human can
catch a wrong arrow in seconds instead of discovering it after the Base is built.

## Flow
```
requirement.md ─▶ extract entities/keys/relationships ─▶ PLAN + ERD ─▶ ✅ you confirm
      └─▶ refine/optimize ─▶ build Base+Views+Dashboard (lark-cli)
      └─▶ propose automations ─▶ ✅ you approve ─▶ build+enable them ─▶ Lark Doc: ERD + guide + how automations work
```

1. **You describe** your work — fill `references/requirement-template.md`, or just type a few
   sentences and the skill **interviews** you, then shows a **framework sketch** to confirm.
2. **The skill designs** the schema and presents a plan + Mermaid ERD. **It stops for your approval.**
3. **You correct** anything; it optimizes and re-confirms.
4. **It builds** the Base via `lark-cli` in the correct order (tables → links → lookups/formulas →
   views → dashboard), and cleans up the default table.
5. **It proposes automations** (Trigger → Condition → Action) and, **after you approve**, builds &
   enables them via `lark-cli` — then publishes one Lark Doc with the ERD, a how-to-use guide, and
   **how each automation works** (what fires, under what condition, with what result).

## Requirements
- [Claude Code](https://claude.com/claude-code)
- `lark-cli` installed and authenticated (user identity). First time? Use the **lark-cli-setup**
  skill.

## Install

**Easiest — just send this message to Claude Code** (it runs the clone for you):
```
Install the lark-base-architect skill for me:
git clone https://github.com/nixthinh-bit/lark-base-architect.git ~/.claude/skills/lark-base-architect
Then confirm ~/.claude/skills/lark-base-architect/SKILL.md exists and remind me to restart the
session so the skill loads. It's triggered with /lark-base-architect.
```

Or run it yourself in a terminal:
```bash
git clone https://github.com/nixthinh-bit/lark-base-architect.git \
  ~/.claude/skills/lark-base-architect
```
Restart the Claude Code session, then trigger it with `/lark-base-architect`. Full details in
[INSTALL.md](INSTALL.md).

## Layout
```
lark-base-architect/
├── SKILL.md                         # the 6-step flow Claude follows (English, loaded at runtime)
├── SKILL.vi.md                      # Vietnamese mirror for repo readers
├── references/
│   ├── requirement-template.md      # the .md you fill (EN)
│   ├── requirement-template.vi.md   # the .md you fill (VI)
│   ├── schema-conventions.md        # field types, link/lookup/formula, traps, build order, ERD
│   └── build-recipes.md             # verified lark-cli command patterns + automation build recipes
├── scripts/
│   └── preflight.sh                 # auth/environment check
└── assets/
    └── example-requirement.md       # a worked example (retail, anonymized)
```

## Notes
- Reads/writes Lark **only** through `lark-cli` (never WebFetch — Lark URLs need auth).
- Destructive operations always ask first; the skill prefers additive changes.
- Anonymized by design: no real company/tenant/team names or tokens are published.

---

## Tiếng Việt

Một skill cho Claude Code, biến **yêu cầu nghiệp vụ bằng lời thường** thành một **Lark (Feishu) Base
chạy được** — với bảng, trường, và (phần khó nhất) **các quan hệ** được thiết kế đúng, bạn duyệt
trước khi bất cứ thứ gì được build.

Bạn mô tả công việc của mình (hoặc chỉ một câu — skill sẽ **hỏi han khai thác**). Skill lo mô hình
hoá dữ liệu, trình **bản phác thảo khung và ERD để duyệt**, build Base + views + dashboard qua
`lark-cli`, rồi **đề xuất automation và build những cái bạn duyệt**, và trả về **một Lark Doc** gồm
ERD, hướng dẫn sử dụng, và **cách từng automation chạy**.

**Luồng:** mô tả (hoặc điền `references/requirement-template.vi.md`) → skill phỏng vấn + chốt khung →
KẾ HOẠCH + ERD → ✅ bạn duyệt → build Base+Views+Dashboard (dọn luôn bảng mặc định) → **đề xuất
automation → ✅ bạn duyệt → build + bật** → Lark Doc: ERD + hướng dẫn + mô tả cách từng automation
chạy (kích hoạt nào, điều kiện gì, ra kết quả gì).

**Cài đặt — dễ nhất là nhắn thẳng cho Claude Code** (nó tự chạy lệnh clone):
```
Cài skill lark-base-architect vào Claude Code giúp:
git clone https://github.com/nixthinh-bit/lark-base-architect.git ~/.claude/skills/lark-base-architect
Sau đó kiểm tra ~/.claude/skills/lark-base-architect/SKILL.md đã có chưa, rồi nhắc tôi khởi động lại
phiên để nạp skill. Skill kích hoạt bằng /lark-base-architect.
```
Hoặc tự chạy trong terminal:
```bash
git clone https://github.com/nixthinh-bit/lark-base-architect.git \
  ~/.claude/skills/lark-base-architect
```
Khởi động lại phiên Claude Code rồi gõ `/lark-base-architect`.

**Yêu cầu:** [Claude Code](https://claude.com/claude-code) + `lark-cli` đã cài & đăng nhập (định danh
user). Lần đầu? Dùng skill **lark-cli-setup**. Chi tiết: [INSTALL.md](INSTALL.md). Khi dùng, cứ nhắn
bằng tiếng Việt — skill sẽ đáp lại bằng tiếng Việt.

**Lưu ý:** chỉ đọc/ghi Lark qua `lark-cli`; thao tác phá huỷ luôn hỏi trước; ẩn danh — không lộ tên
công ty/tenant/đội thật hay token.

## License
MIT — see [LICENSE](LICENSE).
