# Build recipes — verified lark-cli command patterns

All commands are `lark-cli …` run via Bash. Flags below are verified against the installed CLI.
**Do not invent flags or payload shapes.** For field JSON and dashboard `data_config`, the SSOT
files ship with the installed `lark-base` skill — read them before writing payloads:
`lark-base-field-json.md` and `dashboard-block-data-config.md`.

Capture ids as you go: `base_token` (a.k.a. app_token), each `table_id`, `dashboard_id`, `block_id`.
Add `--jq` to pull just what you need. Every command supports `--format json` (default).

## 0. Preflight / auth
```bash
bash "$SKILL_DIR/scripts/preflight.sh"          # verifies identities.user.tokenStatus == valid
```
If not logged in → tell the user to run the **lark-cli-setup** skill, then stop.

## 1. Create the Base
```bash
lark-cli base +base-create --name "<Base name>" \
  [--folder-token <folder_token>] --jq '.data'
```
- Save `.data.base_token` (a.k.a. `app_token`) as `BASE`; report `.data.url` at the end.
- If no `--folder-token`, it lands at drive root; move later if needed.
- **Do NOT pass `--time-zone`.** Even valid IANA names (`Asia/Ho_Chi_Minh`) return
  `param timeZone is not a valid IANA timezone` (error 800004006). Omit the flag.
- A new Base ships with a **default empty table named `数据表`** ("Data Table", Chinese). Capture its
  id from `+table-list` and delete it in §4.5 once your real tables exist.

## 2. Create every table WITH plain fields only (no link/lookup/formula yet)
`--fields` is a JSON array; the **first item replaces the default field**, so make it the identity
key or the main title.
```bash
lark-cli base +table-create --base-token "$BASE" --name "Orders" \
  --fields '[
    {"type":"text","name":"Order ID"},
    {"type":"datetime","name":"Order Date"},
    {"type":"number","name":"Amount","style":{"type":"plain","precision":2,"thousands_separator":true}},
    {"type":"select","name":"Status","multiple":false,"options":[{"name":"New"},{"name":"Confirmed"},{"name":"Shipped"},{"name":"Done"},{"name":"Cancelled"}]},
    {"type":"user","name":"Salesperson"}
  ]' --jq '.data'
```
- Save the returned `table_id` for each table (e.g. `ORDERS_TID`, `CUSTOMERS_TID`).
- Tables with no natural key: add `{"type":"auto_number","name":"No."}` as the first field.
- Repeat for every table BEFORE adding any links.

## 3. Add link fields (targets now have ids)
> ⚠️ **Never name a link field the same as any table.** In formulas, `[Name]` resolves to a *table*
> if a table has that name — so `[Customer].[Field]` (when a `Customer` table exists) returns the
> whole table (a global list) instead of the linked record, silently returning identical values on
> every row. Give link fields distinct names (suffix/shorten). See `schema-conventions.md` §4b.
```bash
lark-cli base +field-create --base-token "$BASE" --table-id "$ORDERS_TID" \
  --json '{"type":"link","name":"Customer","link_table":"'"$CUSTOMERS_TID"'","bidirectional":true,"bidirectional_link_field_name":"Orders"}'
```
- Put the link on the **many** side (Order → Customer). `bidirectional:true` creates the reverse
  ("Orders") field on Customer automatically.
- Many-to-many: build a junction table in step 2, then add a link from it to each side here.

## 4. Add lookup / formula fields (depend on links / other fields)
```bash
# formula — computed within the same row (read the formula guide for expression syntax)
lark-cli base +field-create --base-token "$BASE" --table-id "$ORDERLINE_TID" \
  --json '{"type":"formula","name":"Line Total","expression":"<qty * unit_price>"}'

# lookup — pull a value across a link (read the lookup guide for from/select/where/aggregate)
lark-cli base +field-create --base-token "$BASE" --table-id "$ORDERS_TID" \
  --json '{"type":"lookup","name":"Customer Tier","from":"Customer","select":"Tier"}'
```
- ⚠️ A **formula that aggregates across a link** (e.g. `MAX([Activities].[Date])`, or anything using
  `TODAY()` over linked rows) is **not filterable or sortable** in views. If a view must filter/sort
  by "last activity", add a **`lookup`** of the raw value (`aggregate:"max"`) — a lookup date IS
  sortable and supports `empty`/`non_empty` (but empty sorts LAST, and `< ExactDate(...)` on a lookup
  does not match — dynamic "older than N days" must be set in the Base UI). A same-row formula
  (`DAYS([Due], TODAY())`) filters/sorts fine.

## 4.5 Delete the default `数据表` table
Once your real tables exist and are verified, remove the auto-created Chinese-named empty table so it
doesn't linger in the Base:
```bash
lark-cli base +table-list --base-token "$BASE" --format json --jq '.data.tables[]'   # find 数据表 id
lark-cli base +table-delete --base-token "$BASE" --table-id "<数据表 id>" --yes
```

## 5. Views
```bash
lark-cli base +view-create --base-token "$BASE" --table-id "$ORDERS_TID" \
  --json '{"name":"Overdue","type":"grid"}'
# then set filter / visible fields with the matching +view-* commands (see `lark-cli base` list)
```
- Types: `grid`, `kanban`, `gallery`, `calendar`, `gantt`. Do not pass `form` here (use form cmds).

## 6. Dashboard
```bash
lark-cli base +dashboard-create --base-token "$BASE" --name "Overview" --jq '.data'
# save DASH=<dashboard_id>, then create blocks SEQUENTIALLY (never parallel):

lark-cli base +dashboard-block-create --base-token "$BASE" --dashboard-id "$DASH" \
  --name "Orders this month" --type statistics \
  --data-config '{"table_name":"Orders","count_all":true}'

lark-cli base +dashboard-block-create --base-token "$BASE" --dashboard-id "$DASH" \
  --name "Revenue by store" --type column \
  --data-config '{ <read dashboard-block-data-config.md for the exact template> }'

lark-cli base +dashboard-arrange --base-token "$BASE" --dashboard-id "$DASH"   # tidy layout
```
- `data_config` uses **table/field names**, not ids. Confirm names via `+table-list` / `+field-list`.

## 7. Optional — forms & roles
```bash
lark-cli base +form-create --base-token "$BASE" --table-id "$ORDERS_TID" --name "New Order"
lark-cli base +role-create --base-token "$BASE" --json '{ <role config> }'
```

## 8. Verify & report
```bash
lark-cli base +table-list --base-token "$BASE" --format table
lark-cli base +field-list --base-token "$BASE" --table-id "$ORDERS_TID" --format table
```
Report the Base URL to the user.

## Doc — publish ERD + usage guide (Step 6)
Create ONE Lark Doc as the deliverable, in the user's language. Build a markdown file first, then:
```bash
# v1 (works today): --markdown @file  → renders a fenced ```mermaid block as a whiteboard board.
lark-cli docs +create --title "<Base name> — Usage guide" --markdown @"$SCRATCH/base-guide.md" \
  --jq '{doc_id:.data.doc_id,url:.data.doc_url}'
# (v1 prints a deprecation note but works. The v2 path uses --content, not --markdown; check the
#  installed lark-doc skill before switching. To place it in a folder/wiki: --folder-token / --wiki-node.)
```
- Include: Overview · ERD · Table reference · How to use (which View/Form to enter data, how to read
  the Dashboard, per-role notes) · **Suggested automations** (see §Automations) · Maintenance notes
  (identity keys, auto-computed fields, any renamed link fields).
- The tenant may return a `feishu.cn` `doc_url`; hand the user the URL on **their** tenant domain
  (e.g. `https://<tenant>.larkoffice.com/docx/<doc_id>`).
- **ERD rendering:** simplest is a fenced ```mermaid block in the markdown. For a live editable
  diagram, create/locate a whiteboard block and fill it from mermaid:
  ```bash
  lark-cli docs +whiteboard-update --whiteboard-token <wb_token> \
    --input_format mermaid --source @"$SCRATCH/erd.mmd" --overwrite
  ```
  (see the lark-whiteboard skill for obtaining a whiteboard token). If unavailable, keep the mermaid
  code block — it still documents the relationships clearly.
- Return the Doc URL and Base URL to the user.

## Automations — suggest, don't build
The CLI can list/create workflows (`base +workflow-*`) but Base **Automation** is fragile to build
blind and easy to get wrong, so this skill **recommends** automations in the usage Doc and lets the
user switch them on in **Base → Automation** (a no-code UI). Do NOT auto-create them unless the user
explicitly asks. In the Doc, for each suggestion give **Trigger → Condition → Action** in plain words.

Derive suggestions from the schema + the user's Part-F wishes. A reusable catalogue:
| Pattern | Trigger | Condition | Action |
|---|---|---|---|
| Overdue follow-up | Date field arrives / daily scheduled | `Next follow-up ≤ today` AND stage still open | Notify owner / group chat |
| Contract expiry | Scheduled daily | `days to expiry ≤ 30` | Notify owner; set status "Expiring soon" |
| Overdue receivable | Scheduled daily | status ≠ Paid AND `due date < today` | Notify finance/owner; set status "Overdue" |
| Neglected customer | Scheduled weekly | `days since last activity > N` | Ping owner to reach out |
| Stage → contract | Record updated | stage = "Won" | Create/flag a contract; notify admin |
| New high-value lead | Record created | `value ≥ threshold` | Notify manager |
- Keep it to 3–6 suggestions that match the built schema. Name the exact fields/views involved so the
  user can wire it up in minutes.

## Failure handling
- Writes are not transactional. If a step fails, report exactly which tables/fields/blocks were
  created (ids), and STOP — do not blindly re-run a create that may have partially applied. Use
  `+table-list` / `+field-list` to see actual state before retrying.
