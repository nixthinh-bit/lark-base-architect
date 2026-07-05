---
name: lark-base-architect
description: Turn a written business/department requirement into a production Lark (Feishu) Base. The user first fills a requirement .md; the skill reads it, designs the Base structure (tables, fields, relationships) as a reviewable PLAN, gets explicit user confirmation, optimizes it, then builds the Base + views + dashboard via lark-cli, and finally publishes an ERD + usage guide into one Lark Doc. Trigger with /lark-base-architect.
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
Communicate with the user in **the language they are using in the conversation**. If it is unclear,
or the requirement file mixes languages, ask once: *"Which language for the requirement template,
the plan, the ERD labels and the usage guide?"* Produce ALL user-facing deliverables (plan, ERD
labels, usage guide) in that chosen language. Internal reasoning and lark-cli commands stay as-is.

## Design philosophy (why this skill exists)
1. **Requirements first, schema second, build last.** Never open lark-cli until a plan is approved.
2. **Relationships are the hard part — make them explicit and visual.** A flat requirement never
   states cardinality or join keys. Extract them, show them as an ERD, and let a human catch a
   wrong arrow in seconds instead of reading prose.
3. **Every entity needs a stable identity key.** Without it, links break and records duplicate on
   re-import. Force this decision during planning.
4. **Prefer native Base modules; don't over-engineer.** Base + View + Dashboard + Form + Automation
   cover most needs. Data first, automation next, AI last.
5. **The user gets a Base they can actually run** — hence a usage guide, not just tables.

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

### Step 1 — Hand the user the requirement template
If the user has NOT written a requirement file yet, give them
`references/requirement-template.md` (translated to their language). Tell them:

> "Fill this out — don't worry about tables or field types. Just describe your work in your own
> words. The two sections that matter most are **Part B (the things you manage)** and
> **Part C (how those things connect)** — that's what lets me design the relationships correctly."

Wait for them to return a filled file (path or pasted content). Do not proceed on a half-empty file;
if Part B/C are blank, ask the targeted follow-ups listed in `references/requirement-template.md`.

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
1. `base +base-create` → capture `base_token` (`app_token`).
2. `base +table-create` for **every** table with its **non-link, non-lookup** fields only.
   Capture each returned `table_id`.
3. Add **`link` fields** now (they need the target `table_id` from step 2).
4. Add **`lookup` / `formula`** fields (they depend on links existing).
5. `base +view-create` per planned view; set filters/visible fields.
6. `base +dashboard-create` then `base +dashboard-block-create` per block (sequentially, never in
   parallel). Read the dashboard `data_config` SSOT before each block.
7. Optional: `base +form-create` for data-entry tables; `base +role-create` for permissions.
Verify with `base +table-list` / `base +field-list` and report the Base URL.

### Step 6 — Publish ERD + usage guide into one Lark Doc
Create a single Lark Doc (the deliverable) with `docs +create --api-version v2`, containing, in the
user's language:
- **Overview** — what the Base is for, who uses it.
- **ERD** — the Mermaid diagram rendered as a Lark whiteboard block (or a mermaid code block if a
  whiteboard block is not available); see `references/build-recipes.md` §Doc.
- **Table reference** — each table, its purpose, key fields, identity key.
- **How to use** — where to enter data (which View/Form), how to read the Dashboard, per-role notes.
- **Maintenance notes** — the identity keys (to avoid duplicates), which fields are auto-computed
  (don't edit), and how to extend.
Return the Doc URL and the Base URL to the user.

---

## Guardrails
- Anonymize: never surface real company/tenant/team names or tokens in anything you publish.
- Destructive ops (`+table-delete`, `+field-update` which is a PUT, `+base` deletes) require an
  explicit user go-ahead each time; prefer additive changes.
- If a build step fails midway, report exactly which entities/fields succeeded and stop — do not
  silently retry a write that may have partially applied.
- Keep the plan and the built Base in sync: if you change the schema during build, update the Doc.

## Files
- `references/requirement-template.md` — the .md the user fills (Parts A–E; B & C drive relationships).
- `references/schema-conventions.md` — field-type heuristics, link/lookup/formula rules, build order,
  identity-key & anti-duplication rules, the Mermaid ERD pattern.
- `references/build-recipes.md` — verified `lark-cli base` / `docs` command patterns for every step.
- `scripts/preflight.sh` — auth + environment check.
