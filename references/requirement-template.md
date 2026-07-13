# Requirement — <Department / Company name>

> Fill this in plain language. **You do not need to know anything about tables, fields, or Lark
> Base.** Just describe your work. Parts **B** and **C** are the most important — they let the
> architect design the connections between your data correctly. Leave a line blank if it doesn't
> apply; write "not sure" rather than guessing.
>
> **Don't want to fill a form?** Fine — just describe your work in a few sentences, or hand over a
> **Lark Doc** covering your goal/KPI, department structure, recurring problems, and current workflow.
> Either way the architect asks a few quick questions, then shows a **framework sketch** to confirm
> before building.

---

## Part A — Context (who & why)
- **Department / team:** …
- **What this team does (1–2 sentences):** …
- **People who will USE this Base:** … (who enters data, who only views, who approves/manages)
- **Main goal for the next 3–6 months (the reason we're building this):** …
- **The single biggest pain today** (the manual/slow/error-prone thing you most want gone): …

## Part B — The "things" you manage  ← most important
List every **kind of thing** your team keeps track of. Think nouns: customers, orders, stores,
contracts, employees, tickets, shipments, campaigns, products… For each one:

| The thing | How you tell two of them apart (its unique ID) | Roughly how many? | Who "owns"/updates it |
|-----------|------------------------------------------------|-------------------|-----------------------|
| e.g. Order | Order number | ~500 / month | Sales |
| … | … | … | … |

> If a "thing" has no natural unique ID, just write "none" — the architect will generate one.

For the 2–3 most important things above, list what you record about each (its details):
- **<Thing 1>** records: … (e.g. date, amount, status, customer, store, salesperson)
- **<Thing 2>** records: …
- **<Thing 3>** records: …

Mark any detail that is **calculated** rather than typed (e.g. "total = qty × price", "days
overdue", "renewal month"): …

## Part C — How the things connect  ← most important
For each pair that relates, complete a sentence. This is the part a normal survey never captures.

- One **<Order>** belongs to **one / many** **<Customer>**? And one **<Customer>** has **one / many**
  **<Order>**? → …
- One **<Order>** contains **one / many** **<Product>**? And one **<Product>** appears in **one /
  many** **<Order>**? → …
- (add your own pairs) One **<…>** relates to **one / many** **<…>** … → …

> Tip: "one X has many Y, and one Y has many X" = a many-to-many link (the architect will add a
> connecting table). "One X has many Y, but each Y has only one X" = a simple one-to-many.

## Part D — Lifecycle & workflow
- **Statuses** each main thing moves through (e.g. Order: New → Confirmed → Shipped → Done → Cancelled): …
- **Approvals / notifications** needed (e.g. "notify the group when an order is overdue"): …
- **Where does data come from?** … (typed by hand / a form people submit / imported from Excel /
  copied from another system) — if you have a sample Excel/CSV, attach or mention it.

## Part E — What you want to SEE (dashboard)
List the numbers leadership or the team needs at a glance. For each: the metric, how to slice it,
and (optional) chart type.

| I want to see… | Broken down by… | As a… (number / bar / line / pie / table) |
|----------------|-----------------|-------------------------------------------|
| e.g. Total revenue this month | Store | big number |
| e.g. Orders overdue | Salesperson | bar |
| … | … | … |

- **Reporting cadence:** daily / weekly / monthly / quarterly — …

## Part F — Reminders & automations you'd like (optional)
Things you'd like the Base to do **automatically**. Don't worry about how — just the wish. The
architect turns each wish into a concrete automation (Trigger → Condition → Action), shows them to
you, and — **after you approve** — builds and switches them on for you. Anything that can't be built
automatically (e.g. a permission limit) is left as a step-by-step note in your usage guide to switch
on in **Base → Automation**.
- "Notify **<who / which group>** when **<something happens>**" (e.g. a deadline is overdue): …
- "Remind **<who>** **<how long>** before **<a date>**" (e.g. 7 days before a contract expires): …
- "Automatically **<change a status / flag a record>** when **<condition>**": …

---

### If you get stuck
You don't have to fill everything. The three lines that unlock the most:
1. **Part A** – the one biggest pain and the main goal.
2. **Part B** – the list of "things" and their unique IDs.
3. **Part E** – 3–5 numbers you want on the dashboard.

Return the file (or paste it) and the architect will design the structure, show you an ERD to
confirm, and only then build the Base.
