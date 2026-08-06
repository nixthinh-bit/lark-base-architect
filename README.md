# lark-base-architect

*English below · **[Tiếng Việt ở cuối trang](#tiếng-việt)** · the skill replies in whatever language
you write in.*

## 🚀 Install — paste this one line into Claude Code

**English:**
```
Install the lark-base-architect skill from https://github.com/nixthinh-bit/lark-base-architect — clone it to ~/.claude/skills/lark-base-architect, confirm SKILL.md exists, then remind me to restart the session. It's triggered with /lark-base-architect.
```

**Tiếng Việt:**
```
Cài skill lark-base-architect từ https://github.com/nixthinh-bit/lark-base-architect vào ~/.claude/skills/lark-base-architect giúp mình, kiểm tra SKILL.md đã có chưa rồi nhắc mình khởi động lại phiên. Kích hoạt bằng /lark-base-architect.
```

Restart the session after it's done, then run `/lark-base-architect`. Requires `lark-cli` installed
and authenticated (user identity) — see [Requirements](#requirements) below if you don't have it yet.

---

A Claude Code skill that turns a **plain-language description of your work** into a **live Lark
(Feishu) Base** — the tables, the fields, and (the hard part) the **relationships between them** —
designed for you, shown to you to confirm, and only then built. **You don't need to know anything
about Base, tables, or field types.** You describe your work; the skill does the rest and stops for
your approval at every important step.

## Why
Most requirement-gathering captures *pain points* but never the *data model* — especially how
tables relate (one-to-many? many-to-many? what's the join key?). That gap is where auto-generated
Bases go wrong. This skill forces those decisions out into plain-language questions and a simple
diagram, so you can catch a wrong arrow in seconds instead of discovering it after the Base is built.

---

## How it works — step by step (no Base knowledge needed)

### 1. Trigger it — and say what you want
Type `/lark-base-architect` in Claude Code. You can start in whichever way is easier:

- **Just describe your work in a sentence or two** — e.g. *"I run a sales team, I want a normal CRM."*
  The skill will interview you from there.
- **Or fill the short template** it hands you (`requirement-template`) — all in plain language, no
  jargon. Only two parts really matter: **B — the *things* you keep track of** (customers, orders,
  contracts…) and **C — how those things connect**. Leave the rest blank if unsure.
- **Or point it at a Lark Doc** you've already written about your team — just paste the link. A good
  one covers **(1) your goal / KPI**, **(2) how the department is structured**, **(3) the recurring
  problems you want fixed**, and **(4) your current workflow / anything else**. The skill reads it and
  pulls out what it needs.

> 💡 **Want only part of the result?** Say so right here. E.g. *"just build the Base, skip the
> dashboard and the automations"* or *"no usage doc needed."* (More on opting out below.)

### 2. Answer a few quick questions
The skill asks **3–6 targeted questions** — usually with a sensible default you can accept in one
word — then draws a **framework sketch**: just your list of "things", each one's unique ID, and a
one-line map of how they connect. You reply *"yes, that's my work"* or correct it. **This is a loop**
— it keeps adjusting until the shape is right. No Base is touched yet.

### 3. Approve the plan  ⟵ it will NOT build until you say yes
Now it shows a full **plan + an ERD** (a simple diagram: your tables as boxes, arrows showing which
connects to which). Look for wrong arrows or a missing field and tell it — this is the cheapest
moment to fix anything. **Nothing is built until you approve.**

### 4. It builds the Base
Once you approve, it creates everything in Lark in the correct order: tables → relationships →
calculated fields → **views** (filtered/grouped ways to look at a table) → **dashboard** (the
at-a-glance numbers). You get the Base URL.

### 5. Sample data? — your call
It asks whether you want it to add **~20 example records** (realistic but made-up) so you can see the
views and dashboard actually populated. Say no and it skips straight ahead. Say yes and — after it's
seeded — just tell it *"add more"* or *"fewer"* and it adjusts.

### 6. Approve automations  ⟵ another yes-gate
It proposes a handful of **reminders / automations** in plain words — *"when an order is 3 days
overdue → notify the owner"* — naming the real fields and **who gets notified**. You pick which to
build, edit any wording, or approve none. It builds and switches on **only the ones you approved**.

### 7. You get a usage guide
Finally it publishes **one Lark Doc**: the diagram, what each table is for, where to enter data, how
to read the dashboard, and **how each automation works** (what fires it, the condition, the result).
It returns the **Doc URL** and the **Base URL** and confirms which automations are live.

---

## What you end up with

| Output | What it is | Have to have it? |
|--------|-----------|------------------|
| **The Base** (tables + relationships) | Your actual working database in Lark | ✅ core — this is the point |
| **Views** | Filtered / grouped / sorted ways to see a table | Optional |
| **Dashboard** | The key numbers at a glance (totals, counts, charts) | Optional |
| **Sample data** | ~20 made-up records so you can see it working | Optional — you choose |
| **Automations** | Reminders & auto-updates ("when X → do Y") | Optional — you approve each one |
| **Usage-guide Lark Doc** | The manual: diagram + how to use + how automations work | Optional |

## Don't need all of that? Here's where — and when — to say so
You never have to take everything. There are three natural moments to trim the output:

1. **At the very start (step 1).** Just tell it up front, e.g. *"only the Base — no dashboard, no
   automations, no doc."* It plans only what you asked for.
2. **At the plan gate (step 3).** Before anything is built, say *"drop the dashboard"* or *"skip
   these views."* It removes them and re-confirms.
3. **At the automation gate (step 5).** Approve none, or only the ones you want. Nothing is built or
   switched on without your explicit yes.

Sample data and the usage-guide Doc both come near the end — say at step 1 or step 3 if you'd rather
skip either. **Because it stops for your approval before building and before automations, you're never
stuck with something you didn't ask for.**

---

## Requirements
- [Claude Code](https://claude.com/claude-code)
- `lark-cli` installed and authenticated (user identity).

**First time — no `lark-cli` yet?** Send this one message to Claude Code and it installs + connects
everything for you:
```
Pull repo https://github.com/nixthinh-bit/lark-cli-onboarding giúp tôi, rồi kết nối lark-cli theo hướng dẫn trong đó.
```
(Or use the **lark-cli-setup** skill.) Then come back and trigger `/lark-base-architect`.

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
├── SKILL.md                         # the 8-step flow Claude follows (English, loaded at runtime)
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

Một skill cho Claude Code, biến **mô tả công việc bằng lời thường** của bạn thành một **Lark (Feishu)
Base chạy được** — bảng, trường, và (phần khó nhất) **các quan hệ giữa chúng** — được thiết kế cho
bạn, trình cho bạn duyệt, rồi mới build. **Bạn không cần biết gì về Base, bảng hay kiểu trường.** Bạn
mô tả công việc; skill lo phần còn lại và dừng lại xin duyệt ở mọi bước quan trọng.

**Vì sao:** Đa số khảo sát nhu cầu chỉ ghi được *pain point* mà bỏ qua *mô hình dữ liệu* — nhất là
cách các bảng liên hệ (một-nhiều? nhiều-nhiều? khoá nối là gì?). Đó chính là chỗ các Base tự sinh bị
sai. Skill này ép những quyết định đó ra thành câu hỏi bằng lời thường và một sơ đồ đơn giản, để bạn
bắt được một mũi tên sai trong vài giây thay vì phát hiện sau khi Base đã build xong.

### Cách hoạt động — từng bước (không cần biết gì về Base)

**1. Kích hoạt — và nói bạn muốn gì.** Gõ `/lark-base-architect`. Bắt đầu kiểu nào tiện cũng được:
- **Chỉ mô tả công việc bằng một hai câu** — VD *"mình làm đội sales, muốn một CRM bình thường."*
  Skill sẽ hỏi han khai thác từ đó.
- **Hoặc điền form ngắn** skill đưa (`requirement-template`) — toàn bằng lời thường, không thuật ngữ.
  Chỉ hai phần thực sự quan trọng: **Phần B — những *thứ* bạn theo dõi** (khách, đơn, hợp đồng…) và
  **Phần C — các thứ đó nối với nhau ra sao**. Không chắc thì để trống.
- **Hoặc trỏ tới một Lark Doc** bạn đã viết sẵn về phòng ban — chỉ cần dán link. Một doc tốt nên có
  **(1) mục tiêu / KPI**, **(2) cấu trúc phòng ban**, **(3) những vấn đề lặp đi lặp lại cần cải thiện**,
  và **(4) quy trình làm việc hiện tại / nội dung khác**. Skill đọc và tự rút ra thứ cần dùng.

> 💡 **Chỉ cần một phần kết quả?** Nói ngay ở đây. VD *"chỉ build Base thôi, bỏ dashboard và
> automation"* hoặc *"không cần tài liệu hướng dẫn."* (Xem thêm mục bỏ bớt bên dưới.)

**2. Trả lời vài câu hỏi nhanh.** Skill hỏi **3–6 câu trúng đích** — thường có sẵn phương án mặc định
để bạn gật một chữ — rồi vẽ **bản phác thảo khung**: danh sách "thứ" của bạn, mỗi thứ có ID riêng, và
một dòng mô tả chúng nối với nhau. Bạn đáp *"đúng công việc của mình rồi"* hoặc sửa. **Đây là một vòng
lặp** — chỉnh tới khi đúng hình. Chưa động vào Base.

**3. Duyệt kế hoạch  ⟵ CHƯA build cho tới khi bạn gật.** Skill trình **KẾ HOẠCH + một ERD** (sơ đồ đơn
giản: bảng là các ô, mũi tên chỉ cái nào nối cái nào). Soi mũi tên sai hay trường thiếu và báo — đây
là lúc rẻ nhất để sửa. **Chưa build gì cho tới khi bạn duyệt.**

**4. Skill build Base.** Sau khi bạn duyệt, nó tạo mọi thứ trong Lark theo đúng thứ tự: bảng → quan hệ
→ trường tính toán → **view** (cách lọc/nhóm để nhìn một bảng) → **dashboard** (các con số tổng quan).
Bạn nhận link Base.

**5. Dữ liệu mẫu? — bạn quyết.** Skill hỏi có muốn thêm **~20 record ví dụ** (thật nhưng bịa) để bạn
thấy view và dashboard có số thật không. Nói không thì bỏ qua. Nói có thì sau khi nạp, cứ bảo *"thêm
nữa"* hoặc *"bớt đi"* là nó chỉnh.

**6. Duyệt automation  ⟵ một cổng gật nữa.** Skill đề xuất vài **nhắc nhở / automation** bằng lời
thường — *"khi đơn quá hạn 3 ngày → báo người phụ trách"* — nêu rõ trường thật và **ai được báo**. Bạn
chọn cái nào để build, sửa câu chữ, hoặc không duyệt cái nào. Nó chỉ build & bật **những cái bạn đã
duyệt**.

**7. Bạn nhận tài liệu hướng dẫn.** Cuối cùng skill xuất **một Lark Doc**: sơ đồ, mỗi bảng để làm gì,
nhập liệu ở đâu, đọc dashboard sao, và **từng automation chạy thế nào** (kích hoạt gì, điều kiện gì, ra
kết quả gì). Nó trả về **link Doc** và **link Base** và xác nhận automation nào đang chạy.

### Bạn nhận được gì

| Output | Là gì | Bắt buộc? |
|--------|-------|-----------|
| **Base** (bảng + quan hệ) | Cơ sở dữ liệu chạy thật trong Lark | ✅ cốt lõi — chính là mục đích |
| **View** | Cách lọc / nhóm / sắp xếp để nhìn một bảng | Tùy chọn |
| **Dashboard** | Các con số tổng quan (tổng, đếm, biểu đồ) | Tùy chọn |
| **Dữ liệu mẫu** | ~20 record bịa để bạn thấy nó chạy | Tùy chọn — bạn quyết |
| **Automation** | Nhắc nhở & tự cập nhật ("khi X → làm Y") | Tùy chọn — bạn duyệt từng cái |
| **Lark Doc hướng dẫn** | Sổ tay: sơ đồ + cách dùng + cách automation chạy | Tùy chọn |

### Không cần hết? Nói ở đâu — và lúc nào
Bạn không bắt buộc lấy hết. Có ba thời điểm tự nhiên để cắt bớt output:
1. **Ngay đầu (bước 1).** Cứ nói trước, VD *"chỉ cần Base — không dashboard, không automation, không
   doc."* Skill chỉ lên kế hoạch đúng thứ bạn cần.
2. **Ở cổng duyệt kế hoạch (bước 3).** Trước khi build gì, nói *"bỏ dashboard"* hoặc *"bỏ mấy view
   này."* Skill gỡ ra rồi xác nhận lại.
3. **Ở cổng duyệt automation (bước 6).** Không duyệt cái nào, hoặc chỉ cái bạn muốn. Không gì được
   build hay bật nếu bạn chưa gật rõ ràng.

Dữ liệu mẫu và Lark Doc hướng dẫn đều nằm gần cuối — không cần cái nào thì nói ở bước 1 hoặc bước 3.
**Vì skill luôn dừng xin duyệt trước khi build và trước automation, bạn không bao giờ bị dính thứ mình
không yêu cầu.**

### Cài đặt
**Dễ nhất — nhắn thẳng cho Claude Code** (nó tự chạy lệnh clone):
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
user).

**Lần đầu, chưa cài `lark-cli`?** Nhắn đúng một câu này cho Claude Code, nó tự cài + kết nối hết:
```
Pull repo https://github.com/nixthinh-bit/lark-cli-onboarding giúp tôi, rồi kết nối lark-cli theo hướng dẫn trong đó.
```
(Hoặc dùng skill **lark-cli-setup**.) Xong quay lại gõ `/lark-base-architect`. Chi tiết:
[INSTALL.md](INSTALL.md). Khi dùng, cứ nhắn bằng tiếng Việt — skill sẽ đáp lại bằng tiếng Việt.

**Lưu ý:** chỉ đọc/ghi Lark qua `lark-cli`; thao tác phá huỷ luôn hỏi trước; ẩn danh — không lộ tên
công ty/tenant/đội thật hay token.

## License
MIT — see [LICENSE](LICENSE).
