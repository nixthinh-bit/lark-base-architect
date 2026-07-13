---
name: lark-base-architect
description: Turn a business/department requirement into a production Lark (Feishu) Base. The user fills a requirement .md OR just describes their work in a sentence — the skill interviews them, confirms a framework sketch, then designs the Base structure (tables, fields, relationships) as a reviewable PLAN + ERD, gets explicit confirmation, optimizes, builds the Base + views + dashboard via lark-cli (cleaning up the default table), proposes automations and — once the user approves — builds & enables them via lark-cli, then publishes one Lark Doc with the ERD, a usage guide, and how each automation works. Bilingual EN/VI; replies in the user's language. Trigger with /lark-base-architect.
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
6. **The user gets a Base that's actually running** — including the automations they approved,
   already built and switched on. The usage guide documents each one (trigger → condition → result)
   so they understand what fires and why, not just tables.

---

## Workflow (8 steps)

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

**Or the user may already have a Lark Doc** describing their department's work — accept a Doc **URL
or token** and read it with `lark-cli docs` (never WebFetch — Lark URLs need auth). A useful doc
usually covers: **(1) Goal / KPI / objective**, **(2) department structure**, **(3) recurring
problems to improve**, and **(4) other notes — current workflow / how things are done today**. Mine
it for the same signals the template's Part B/C carry (the "things" they manage + how those things
relate), fill any gap with the interview below, then confirm the framework sketch before detailing.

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

### Step 6 — Offer sample data (optional; ask first)
Once the real tables exist, **ask the user whether they want sample data seeded** so they can see the
views and dashboard populated: *"Want me to add ~20 example records so you can see it working? (I'll
make up realistic-but-fake data.)"* Do this **before** Step 7 so the fake records already exist and
don't trip any record-created automation into mass-notifying.
- **Only if they say yes.** If they decline, skip straight to Step 7.
- Insert **~20 records** into the main table(s) with `base +record-batch-create` (`fields`+`rows`,
  ≤200 rows/call) — realistic-but-fictional values, respecting each field's type. **Seed parent rows
  first, capture their `rec_…` ids, then create children that reference them** via link cells
  (`[{"id":"rec_…"}]`) so relationships (and lookups/rollups) actually show. Never write formula /
  lookup / rollup fields. See `references/build-recipes.md` §Sample data.
- Keep it anonymized — invented names/companies only, never real ones.
- **Report the count** and add: *"Tell me if you want more (or fewer) and I'll adjust."* If they later
  ask for more, add another batch.

### Step 7 — Propose & build automations (only after approval) ⟵ hard gate
The CLI can now build Base Automations (`base +workflow-*`), so the skill builds the ones the user
approves — it does **not** hand off manual wiring. Same discipline as the Step-3 plan gate: propose
first, build only after an explicit yes.
1. **Derive 3–6 candidate automations** from the built schema + the user's Part-F wishes. Use the
   pattern catalogue in `references/build-recipes.md` §Automations as the idea source (overdue
   follow-up, contract expiry, overdue receivable, neglected customer, stage→contract, high-value
   lead…).
2. **Present them in the user's language**, each as **Trigger → Condition → Action**, naming the
   **real tables/fields** it touches and **who gets notified**. For each, state what it needs to be
   buildable:
   - a **receiver** — prefer a **`ref` to a user-type field** on the record (e.g. "Owner"), so no
     open_id lookup is needed; a **group chat** needs a `chat_id` (ask the user for it);
   - any **threshold** (e.g. amount ≥ X, N days) and any **schedule time** (for a Timer trigger).
3. **STOP for approval.** The user picks which to build, edits wording/conditions/receivers, and
   confirms. **Create no workflow before this yes.**
4. **Build only the approved ones.** First read the workflow SSOT that ships with the installed
   `lark-base` skill — `lark-base-workflow-guide.md` (entry guide) and `lark-base-workflow-schema.md`
   (steps JSON SSOT); **never invent** `steps[].type/data/next/children`. Get field **ids** via
   `base +field-list` (refs use fieldId `$.trigger.fldXXX`, not the field name). Then per automation:
   `base +workflow-create` with a **unique `client_token`** (workflows are created **disabled**), then
   `base +workflow-enable` the ones the user wants live. See `references/build-recipes.md`
   §Automations for the exact recipes.
5. **Verify & report** with `base +workflow-list` / `base +workflow-get`: list each workflow's title
   and its enabled/disabled state.
6. **Fallback (don't fake success).** If a `+workflow-create` fails (tenant/permission), keep that
   automation as a described Trigger→Condition→Action entry the user can build in **Base → Automation**,
   and say so plainly. Never silently retry a write that may have partially applied.

### Step 8 — Publish ERD + usage guide into one Lark Doc
Create a single Lark Doc (the deliverable) with `docs +create` (see `references/build-recipes.md`
§Doc for the working flags), containing, in the user's language:
- **Overview** — what the Base is for, who uses it.
- **ERD** — the Mermaid diagram rendered as a Lark whiteboard block (or a mermaid code block if a
  whiteboard block is not available); see `references/build-recipes.md` §Doc.
- **Table reference** — each table, its purpose, key fields, identity key.
- **How to use** — where to enter data (which View/Form), how to read the Dashboard, per-role notes.
- **Automations — what's running & how it works.** For each workflow **actually built** in Step 7,
  describe in plain words: the **Trigger** (what event fires it), the **Condition** (when it acts),
  the **Result** (what it does / who it notifies), its **enabled/disabled** state, and the fields it
  reads/writes. Render a small **Mermaid `flowchart`** *only when the automation branches or loops*
  (If/Else, Switch, Loop) — a linear trigger→action needs no diagram. If any automation was left as a
  UI to-do (Step 7 fallback), list it separately and mark it "set up in Base → Automation".
- **Maintenance notes** — the identity keys (to avoid duplicates), which fields are auto-computed
  (don't edit), the renamed link fields (and why), how to extend, and **how to edit/disable an
  automation** (Base → Automation UI, or `base +workflow-update` / `base +workflow-disable`).

Then return the **Doc URL** and the **Base URL**, and **confirm which automations are live** (and, if
the fallback applied, which were left for the user to build in Base → Automation) — mirror the user's
language.

---

## Guardrails
- Anonymize: never surface real company/tenant/team names or tokens in anything you publish.
- Destructive ops (`+table-delete`, `+field-update` which is a PUT, `+base` deletes) require an
  explicit user go-ahead each time; prefer additive changes.
- Automations are writes too: `+workflow-create` / `+workflow-update` run **only behind the Step-7
  approval gate**, and a workflow is enabled (`+workflow-enable`) only with the user's explicit
  go-ahead. Never build or switch on an automation the user hasn't confirmed.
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
  including default-table cleanup and the §Automations propose→approve→build recipes (`+workflow-*`).
  The workflow steps JSON is governed by two SSOT files read at build time from the installed
  `lark-base` skill: `lark-base-workflow-guide.md` and `lark-base-workflow-schema.md`.
- `scripts/preflight.sh` — auth + environment check.
- `SKILL.vi.md` — Vietnamese mirror of this file for repo readers (runtime loads `SKILL.md`).
