# Requirement — Store Operations (worked example, anonymized)

> A filled example to show the level of detail that lets the architect design correct
> relationships. Fictional retail chain; no real names.

## Part A — Context
- **Department / team:** Store Operations
- **What this team does:** Coordinates daily operations across retail stores — orders, stock
  requests, and issue tickets from store staff.
- **People who will USE this Base:** Store staff (enter orders & tickets), Area managers (view +
  approve), Ops HQ (view dashboard).
- **Main goal (3–6 months):** Cut the time to resolve store issue tickets and stop losing overdue orders.
- **Biggest pain today:** Orders and issues live in chat threads; nothing is tracked, things get missed.

## Part B — The things you manage
| The thing | Unique ID | How many | Owner |
|-----------|-----------|----------|-------|
| Store | Store code | ~150 | Ops HQ |
| Order | Order number | ~2,000 / month | Store staff |
| Product | SKU | ~800 | Purchasing |
| Ticket (store issue) | none | ~500 / month | Store staff |
| Employee | Employee code | ~1,200 | HR |

Details:
- **Order** records: order date, store, salesperson, status, amount, expected delivery date.
- **Ticket** records: store, raised by, category, description, status, opened at, resolved at.
- **Order Line** records: which order, which product, quantity, unit price.

Calculated details: Order `amount` = sum of its lines (qty × unit price); Ticket `days open` =
resolved/now − opened.

## Part C — How the things connect
- One **Order** belongs to **one** **Store**; one **Store** has **many** **Orders**. → 1-to-many.
- One **Order** contains **many** **Products**, and one **Product** is on **many** **Orders**. →
  many-to-many → junction table **Order Line**.
- One **Ticket** belongs to **one** **Store**; a **Store** has **many** **Tickets**. → 1-to-many.
- One **Employee** works at **one** **Store**; a **Store** has **many** **Employees**. → 1-to-many.
- A **Ticket** is raised by **one** **Employee**. → 1-to-many.

## Part D — Lifecycle & workflow
- **Order** status: New → Confirmed → Shipped → Done → Cancelled.
- **Ticket** status: Open → In progress → Resolved → Closed.
- Notify the area manager's group when an order is overdue or a ticket is open > 48h.
- Data comes from: staff typing in a form; product list imported from Excel monthly.

## Part E — What you want to SEE
| Metric | Broken down by | As a |
|--------|----------------|------|
| Orders this month | Store | big number |
| Overdue orders | Area / salesperson | bar |
| Revenue | Store | column |
| Open tickets | Category | pie |
| Avg ticket resolution time | Month | line |

- **Reporting cadence:** weekly (area managers), monthly (Ops HQ).
