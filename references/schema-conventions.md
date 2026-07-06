# Schema conventions & relationship rules

Read this before Step 2 (extract) and Step 3 (plan). It turns a plain requirement into a correct,
buildable Base schema — especially the relationships, which are the hard part.

## 1. From requirement → tables
- Each **kind of thing the user manages** (Part B noun) = one table.
- A repeated **select value that carries its own attributes** should become its own table, not a
  select option. Rule of thumb: if you'd ever want to store *more than a label* about it (e.g. a
  Store has an address, a manager, a region) → make it a table and `link` to it.
- A pure label with no attributes (e.g. Priority: High/Med/Low) → a `select` field, not a table.

## 2. Identity key (do this for every table) — prevents duplicates
Every table needs one field that uniquely identifies a row:
- If the user named a natural key (order_id, account_id, phone, employee_code) → make it the first
  text field and treat it as the dedupe key on any import/upsert.
- If none exists → add an `auto_number` field.
- Anti-duplication: when re-importing or syncing, match on this key and use `+record-upsert`, never
  a blind `+record-batch-create`. State the key for each table in the plan and the usage guide.

## 3. Field-type selection (SSOT: `lark-base-field-json.md` in the installed lark-base skill)
| Requirement wording | Field type |
|---|---|
| free text, note, name | `text` (phone/url/email/barcode via `style.type`) |
| money, quantity, %, score | `number` (`style.type`: plain/currency/percent…) |
| a date / deadline | `datetime` |
| auto record/update time | `created_at` / `updated_at` |
| a person / owner / assignee | `user` (`multiple` for several) |
| one choice from a fixed list | `select` (`multiple:false` + `options`) |
| several choices | `select` (`multiple:true`) |
| yes/no | `checkbox` |
| files/photos | `attachment` |
| **points at a row in another table** | **`link`** (see §4) |
| **pulls a value across a link** | **`lookup`** (see §4) |
| **computed from other fields in the same row** | **`formula`** (see §4) |
| running sequence / auto ID | `auto_number` |

**Never invent field JSON.** Read the field-json SSOT for the exact shape. Key shapes:
- `link`: `{"type":"link","name":"Customer","link_table":"<target table_id>","bidirectional":true,"bidirectional_link_field_name":"Orders"}`
- `formula`: `{"type":"formula","name":"Total","expression":"<expr>"}` (read the formula guide first).
- `lookup`: `{"type":"lookup","name":"Customer Tier","from":"<link field>","select":"<field in target>","where":…,"aggregate":…}` (read the lookup guide first).

## 4. Relationships — the core of this skill
### Cardinality → structure
- **1-to-many** (one Customer has many Orders, each Order has one Customer): put a single `link`
  field on the **many** side (Order → Customer). With `bidirectional:true` Lark auto-creates the
  reverse field on Customer.
- **many-to-many** (an Order has many Products AND a Product is on many Orders): create a
  **junction table** (e.g. `Order Line`) with a `link` to each side, plus its own attributes
  (qty, unit price). Do NOT try to model N-N with a single multi-link if line-level data matters.
- **one-to-one**: a `link` on either side; consider whether it should just be extra fields on one
  table instead.

### Rollup / aggregation
- To show a total/count from the many side on the one side (e.g. Customer's total order value),
  use a `lookup` with an `aggregate`, or a `formula` over a lookup — read the lookup guide.

### Build order (MANDATORY — links break otherwise)
A `link` field requires the target table's `table_id`, which only exists after that table is
created. So:
1. Create **all** tables first with their plain fields (text/number/date/select/user…). No links.
2. Then add `link` fields (targets now have ids).
3. Then add `lookup` fields (they reference a link).
4. Then add `formula` fields that depend on the above.
Record every `table_id` as you go; you will paste them into `link_table`.

### 4b. Formula / link traps (learned the hard way — check these)
- **Link-field name must NOT equal any table name.** In a formula, `[Name]` means the *table* `Name`
  if such a table exists — so a link field named `Hoạt động` (with a table also named `Hoạt động`)
  makes `[Hoạt động].[Ngày]` return the ENTIRE table's column (a global list), giving the same value
  on every row. Symptom: a computed column shows one identical value everywhere. Fix: name link
  fields distinctly (`DS Hoạt động`, `HĐ`, `KH ký HĐ`). Rename via `+field-update` full-PUT keeping
  `link_table`+`bidirectional`+`bidirectional_link_field_name`, with `--yes`.
- **Formulas that aggregate across a link are NOT view-filterable or -sortable.** e.g.
  `IF(ISBLANK([Acts].[Date]),999,DAYS(TODAY(),MAX([Acts].[Date])))` displays fine but a view filter
  `> 30` returns all rows and sort is ignored. A *same-row* formula (`DAYS([Due],TODAY())`) filters &
  sorts fine. For a sortable "neglect" view, add a **`lookup`** (`aggregate:"max"`) of the raw date:
  it sorts (empty last) and supports `empty`/`non_empty`. Dynamic "older than N days" isn't
  expressible in a CLI datetime filter (only `==,>,<` + `Today/Yesterday/Tomorrow`); leave that to the
  Base UI's relative-date filter, or ship a prioritized ascending-sort worklist instead.

## 5. Views (per role / per question)
- One **grid** view per "who needs what slice": filter + group + sort + visible fields.
- `kanban` for status pipelines (group by the status `select`).
- `calendar`/`gantt` when a date/deadline drives the view.
- Name views after the job they serve ("Overdue orders", "By salesperson", "This month").

## 6. Dashboard blocks (SSOT: `dashboard-block-data-config.md` in the installed lark-base skill)
Each Part-E line → one block. Decide three things per block: **metric**, **dimension (breakdown)**,
**chart type**. `data_config` uses **table and field names**, not ids. Common mappings:
- single KPI → `statistics` (`count_all` or a metric over a field).
- breakdown over a category → `column`/`bar`/`pie`.
- trend over time → `line`/`area`.
- section header/notes → `text`.
Confirm real names with `+table-list` / `+field-list` before creating blocks. Create blocks
sequentially.

## 7. Mermaid ERD pattern (use in Step 3 plan and Step 6 doc)
Show entities, their key, and cardinality. Example:
```mermaid
erDiagram
    CUSTOMER ||--o{ ORDER : places
    ORDER ||--|{ ORDER_LINE : contains
    PRODUCT ||--o{ ORDER_LINE : "appears in"
    STORE ||--o{ ORDER : "fulfilled at"
    CUSTOMER {
        string account_id PK
        string name
        string tier
    }
    ORDER {
        string order_id PK
        date order_date
        number amount
        string status
    }
    ORDER_LINE {
        string line_id PK
        number qty
        number unit_price
    }
    PRODUCT {
        string sku PK
        string name
    }
    STORE {
        string store_id PK
        string region
    }
```
Cardinality notation: `||--o{` = one-to-many (zero-or-more), `||--|{` = one-to-many (one-or-more),
`}o--o{` = many-to-many. Always mark the `PK` (identity key). Let the user read the arrows and
correct any wrong one before you build.
