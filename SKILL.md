---
name: lark-base-architect
description: Turn a business/department requirement into a production Lark (Feishu) Base. The user fills a requirement .md OR just describes their work in a sentence — the skill interviews them, confirms a framework sketch, then designs the Base structure (tables, fields, relationships) as a reviewable PLAN + ERD, gets explicit confirmation, optimizes, builds the Base + views + dashboard via lark-cli (cleaning up the default table), and publishes one Lark Doc with the ERD, a usage guide, and automation suggestions to switch on. Bilingual EN/VI; replies in the user's language. Trigger with /lark-base-architect.
---

# Lark Base Architect — from requirement to a live Base

> **⚠️ TOOL RULE (mandatory):** Read and write EVERY Lark resource through `lark-cli` via Bash.
> Never use WebFetch/browser for Lark URLs — they need auth only `lark-cli` has and return a
> useless login page. All Base/Doc operations go through `lark-cli base …` / `lark-cli docs …`.

> **⚠️ NEVER invent flags, field JSON, or dashboard data_config.** The exact, verified command
> patterns live in `references/build-recipes.md`. Field JSON and dashboard configs have their own
> SSOT files shipped with the installed `lark-base` skill — read them before writing payloads.

This skill takes a company/department requirement and produces a working Lark Base **without the
user having to know Base internals**. The user only writes plain requirements; the skill does the
data modelling, the hard relationship design, the build, and the documentation.

`SKILL_DIR` below = the folder containing this SKILL.md. Usually
`~/.claude/skills/lark-base-architect`; as a plugin `${CLAUDE_PLUGIN_ROOT}/skills/lark-base-architect`.
Run scripts from there.

## Language
Communicate with the user in **the language they are using in the conversation** — detect it from
their messages and mirror it for every reply and deliverable. If it is unclear, or the requirement
file mixes languages, ask once: *"Which language for the requirement template, the plan, the ERD
labels and the usage guide?"* Produce ALL user-facing deliverables (questions, plan, ERD labels,
usage guide, automation suggestions) in that chosen language. Internal reasoning and lark-cli
commands stay as-is.

This skill ships bilingual on git: **English** (`SKILL.md`, `references/*.md`) and **Vietnamese**
(`SKILL.vi.md`, `references/requirement-template.vi.md`). The `.vi.md` files are for human readers of
the repo; at runtime you still load `SKILL.md` and simply respond in the user's language. When you
hand the user the requirement template, give the version matching their language.

## Design philosophy (why this skill exists)
1. **Meet the user where they are — interview before you architect.** Not every user has a crisp
   spec; many give a one-liner ("make it a normal CRM"). Do NOT jump straight to a full build. Ask a
   few targeted questions, then show a lightweight *framework sketch* and ask **"is this the right
   shape?"** Only after they're satisfied do you produce the detailed plan. Elicitation is a loop,
   not a single hand-off.
2. **Requirements first, schema second, build last.** Never open lark-cli until a plan is approved.
3. **Relationships are the hard part — make them explicit and visual.** A flat requirement never
   states cardinality or join keys. Extract them, show them as an ERD, and let a human catch a
   wrong arrow in seconds instead of reading prose.
4. **Every entity needs a stable identity key.** Without it, links break and records duplicate on
   re-import. Force this decision during planning.
5. **Prefer native Base modules; don't over-engineer.** Base + View + Dashboard + Form + Automation
   cover most needs. Data first, automation next, AI last.
6. **The user gets a Base they can actually run** — hence a usage guide (with automation
   suggestions), not just tables.

---

## Workflow (6 steps)

### Step 0 — Preflight
Run the auth + environment check. If it reports "not logged in", tell the user to run the
**lark-cli-setup** skill first, then stop.
```bash
bash "$SKILL_DIR/scripts/preflight.sh"
```
Ask the user for the **destination folder token** (where the Base should live). If they don't have
one, a Base can be created at the drive root and moved later — but ask first.

### Step 1 — Gather the requirement (template first; interview when it's thin)
If the user has NOT written a requirement file yet, give them the requirement template in **their
language** (`references/requirement-template.md` for EN, `references/requirement-template.vi.md` for
VI). Tell them:

> "Fill this out — don't worry about tables or field types. Just describe your work in your own
> words. The two sections that matter most are **Part B (the things you manage)** and
> **Part C (how those things connect)** — that's what lets me design the relationships correctly."

**But many users won't fill a template — they'll type a couple of sentences** ("phòng sales, làm như
CRM bình thường"). That's fine. Do **not** silently invent a whole system from it. Instead run a
short **discovery interview + framework check** before the detailed plan:

1. **Ask 3–6 targeted questions** — only the ones that actually change the schema. Prefer offering
   sensible defaults the user can accept in one word, e.g.: the "things" they manage + each one's
   unique ID (Part B); the key relationships and their cardinality (Part C); the lifecycle/statuses;
   the 3–5 numbers they want to see (Part E); where the Base should live; and any **reminders /
   automations** they'd like ("notify when X", "remind before Y" — Part F). Ask them in a compact,
   answerable batch, not one at a time.
2. **Draft a lightweight framework sketch** (in chat) — just the entity list, each identity key, and
   a one-line relationship map (no field-level detail yet). Then ask **"Is this the right shape of
   your work? Correct anything before I detail it."**
3. **Iterate** on the sketch until the user is happy. Only then move to Step 2/Step 3 for the full
   field-level plan.

If they *did* return a filled template, still confirm the framework sketch quickly before detailing.
Do not proceed to a build on a half-empty file; if Part B/C are blank, use the interview above.

### Step 2 — Extract the data model
Read the filled requirement. Read `references/schema-conventions.md` first. Then derive:
- **Entities** → candidate tables (each recurring noun the user "manages").
- **Identity key** per entity (order_id, account_id, phone, employee_code…). Flag any entity with
  no natural key — you will add an `auto_number` field.
- **Attributes** per entity → fields, each tagged: manual input vs computed (`formula`/`lookup`/
  `rollup`) vs `link`.
- **Relationships** → for every pair, the cardinality (1-N, N-N) and which side holds the `link`
  field. N-N becomes a junction table.
- **Lifecycle/status** per entity → `select` options + the views that filter on them.
- **Decision questions (dashboard):** what numbers leadership needs → dashboard blocks.

### Step 3 — Present the PLAN and get explicit confirmation ⟵ hard gate
Produce, in the user's language, a **planning document** (in chat first, for speed):
1. **Table list** — name, purpose, identity key.
2. **Field spec per table** — a table of `field | type | manual/computed | links to | notes`.
3. **ERD** — a Mermaid `erDiagram` showing entities, keys, and relationship cardinality
   (see `references/schema-conventions.md` for the Mermaid pattern).
4. **Views** — per table/role: filter, group, sort.
5. **Dashboard** — each block: metric, dimension, chart type.
6. **Open questions / assumptions** — anything you guessed; ask the user to confirm or correct.

Then **STOP and ask for approval**: *"Does this structure match how your work actually flows?
Correct any wrong relationship or missing field before I build."* Do not build until the user
says yes. Iterate on Step 3 as many times as needed (Step 4).

### Step 4 — Refine & optimize
Apply the user's edits. Also proactively optimize: merge redundant tables, normalize repeated
select values into their own table when they carry attributes, collapse N-N that is really 1-N,
remove fields no dashboard/view/workflow consumes. Re-show the changed parts and re-confirm.

### Step 5 — Build via lark-cli (only after approval)
Follow `references/build-recipes.md` **in this exact order** (relationships break otherwise):
1. `base +base-create` → capture `base_token` (`app_token`). Do **not** pass `--time-zone` (the API
   rejects valid IANA names like `Asia/Ho_Chi_Minh` → error 800004006). A new Base ships with a
   **default empty table named `数据表`** ("Data Table" in Chinese) — note its id.
2. `base +table-create` for **every** table with its **non-link, non-lookup** fields only.
   Capture each returned `table_id`.
3. Add **`link` fields** now (they need the target `table_id` from step 2). **Never name a link
   field the same as any table** — in formulas `[Name]` then resolves to the whole *table* (a global
   list), silently breaking per-row traversal. Suffix or shorten instead (`DS Hoạt động`, `HĐ`).
4. Add **`lookup` / `formula`** fields (they depend on links existing). Note: a formula that
   aggregates across a link (e.g. `MAX([Activities].[Date])`) is **not filterable or sortable** in
   views — if a view needs to filter/sort by it, add a **`lookup`** of the raw value too (a lookup
   date *is* sortable). See `references/schema-conventions.md`.
5. **Delete the default `数据表` table** (`base +table-delete … --yes`) so the Base isn't left with
   a stray Chinese-named empty table — do this once your real tables exist and are verified.
6. `base +view-create` per planned view; set filters/visible fields.
7. `base +dashboard-create` then `base +dashboard-block-create` per block (sequentially, never in
   parallel). Read the dashboard `data_config` SSOT before each block.
8. Optional: `base +form-create` for data-entry tables; `base +role-create` for permissions.
Verify with `base +table-list` / `base +field-list` and report the Base URL.

### Step 6 — Publish ERD + usage guide into one Lark Doc
Create a single Lark Doc (the deliverable) with `docs +create` (see `references/build-recipes.md`
§Doc for the working flags), containing, in the user's language:
- **Overview** — what the Base is for, who uses it.
- **ERD** — the Mermaid diagram rendered as a Lark whiteboard block (or a mermaid code block if a
  whiteboard block is not available); see `references/build-recipes.md` §Doc.
- **Table reference** — each table, its purpose, key fields, identity key.
- **How to use** — where to enter data (which View/Form), how to read the Dashboard, per-role notes.
- **Suggested automations (⚠️ set up by the user in the Base UI)** — the CLI does **not** reliably
  build Base Automations, so the skill *recommends* them and the user wires them up in
  **Base → Automation**. Derive 3–6 concrete suggestions from the schema and the user's Part-F
  wishes: e.g. *notify a group / owner when a deal's follow-up date is due or overdue*, *remind
  before a contract expires*, *alert on an overdue receivable*, *ping the owner when a customer has
  had no activity for N days*, *auto-set a status when a date passes*. For each: the **trigger**, the
  **condition**, and the **action** in plain words. See `references/build-recipes.md` §Automations.
- **Maintenance notes** — the identity keys (to avoid duplicates), which fields are auto-computed
  (don't edit), the renamed link fields (and why), and how to extend.

Then return the **Doc URL** and the **Base URL**, and **explicitly remind the user** to open the
guide's *Suggested automations* section and set those up, since they aren't created automatically —
e.g. *"👉 Mở mục **Gợi ý tự động hoá** trong tài liệu hướng dẫn và bật các automation đó trong
Base → Automation (skill không tự tạo được phần này)."* (mirror the user's language).

---

## Guardrails
- Anonymize: never surface real company/tenant/team names or tokens in anything you publish.
- Destructive ops (`+table-delete`, `+field-update` which is a PUT, `+base` deletes) require an
  explicit user go-ahead each time; prefer additive changes.
- If a build step fails midway, report exactly which entities/fields succeeded and stop — do not
  silently retry a write that may have partially applied.
- Keep the plan and the built Base in sync: if you change the schema during build, update the Doc.

## Files
- `references/requirement-template.md` — the .md the user fills (Parts A–F; B & C drive
  relationships, F captures automation wishes). EN.
- `references/requirement-template.vi.md` — Vietnamese version of the template (hand to VI users).
- `references/schema-conventions.md` — field-type heuristics, link/lookup/formula rules (incl. the
  link-name-collision & non-filterable-aggregate-formula traps), build order, identity-key &
  anti-duplication rules, the Mermaid ERD pattern.
- `references/build-recipes.md` — verified `lark-cli base` / `docs` command patterns for every step,
  including default-table cleanup and the §Automations suggestion catalogue.
- `scripts/preflight.sh` — auth + environment check.
- `SKILL.vi.md` — Vietnamese mirror of this file for repo readers (runtime loads `SKILL.md`).
