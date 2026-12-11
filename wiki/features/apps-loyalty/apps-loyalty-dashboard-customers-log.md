---
type: feature
nav_path: "Apps → Loyalty Program → Dashboard / Customers / Log"
route_name: apps.loyalty.dashboard
route_path: /admin/apps/loyalty/dashboard, /admin/apps/loyalty/customers, /admin/apps/loyalty/log
aliases: ["Loyalty dashboard", "Loyalty program overview", "Loyalty customers", "Customers in the program", "Adjust points", "Award points", "Take away points", "Manual points", "Points history", "Loyalty log", "Loyalty export", "Points CSV", "Бонус от магазина", "Отнети от магазина", "Ръчна промяна", "Заредени точки", "Точки от минали поръчки", "В програмата от"]
tags: [apps, loyalty, dashboard, customers, log, export, csv]
plan_gates: ["loyalty_plan"]
created: 2026-12-11
updated: 2026-12-11
source_count: 4
---

# Loyalty Program — dashboard, customers and log

## Purpose

Three tabs of the [[apps-loyalty|Loyalty Program]] for following the program: the **Dashboard** with its totals and charts, the **Customers** table where the merchant looks up and adjusts one customer's points, and the **Log** of every points movement. Customers and Log both download as CSV.

> Part of [[apps-loyalty]]. See the hub for the other aspects (setup, settings, levels, campaigns, plans, the customer's page).

## Where to find it

Sidebar → **Apps** → **Loyalty Program**, then:

| Tab | Path | Route name |
|---|---|---|
| **Dashboard** | `/admin/apps/loyalty/dashboard` | `apps.loyalty.dashboard` |
| **Customers** | `/admin/apps/loyalty/customers` | `apps.loyalty.customers` |
| **Log** | `/admin/apps/loyalty/log` | `apps.loyalty.log` |

The Dashboard is where the merchant lands after finishing the setup.

## What the merchant can do here

- Read the program's totals and the points given over a period (Dashboard).
- Search the customers in the program, open a customer's **History**, and **Adjust** their points (Customers).
- Filter every points movement by status, source, campaign and customer (Log).
- **Export** the Customers table or the Log as CSV, with the filters applied.

## Settings & fields

### Dashboard — Loyalty program overview

Four all-time figures at the top:

| Figure | What it counts |
|---|---|
| **Customers in the program** | Customers with at least one points entry |
| **Points credited** | Confirmed points, all time |
| **Money credited to wallets** | Wallet money the points have produced, less what cancellations took back |
| **Pending transfers** | The money of the pending points, with *"{points} points on {count} orders"* |

**Period**: **7 days**, **30 days** (default), **90 days**, or **Custom period** (up to a year). The blocks below follow it:

- **Points given per day**: a chart of points from orders and manual awards (not cancelled), with the total and a comparison *"vs the previous period"*. Points taken away and imported past orders are not counted.
- **Customers by level**: customers on each level now, and **No level**. Without the Levels add-on: *"Levels are a paid add-on."*
- **Recent activity**: the latest movements, with **See all** leading to the Log.
- **Most active customers**: the five customers who earned the most points in the period, with *"{amount} to the wallet"*.

### Customers

*"Every registered customer who has earned or been awarded points. Credited points count towards the level. Adjust adds points, or takes them away with a minus."*

Columns: **Customer**, **Level**, **Points for the level**, **Points credited**, **Pending points**, **Credited to the wallet**, and the actions **History** and **Adjust**. A search box matches name and e-mail. **Adjust points** in the header opens the same dialog with a customer picker.

**Points history** (the History action) shows the customer's **Current balance** and every entry, as in the Log.

**Adjust points** dialog:

| Field | Rule |
|---|---|
| **Customer** | **Name or e-mail**, at least 2 characters; registered customers only |
| **Current balance** | The customer's credited points |
| **Points (+ or -)** | A whole number from −1,000,000 to 1,000,000, not 0 (`Enter a number other than 0`); e.g. 500 or -200 |
| **Reason** | Up to 255 characters, e.g. Birthday bonus. "The customer sees it in their account." |

Under the points the dialog says what will happen: *"{points} points = {value}, credited to the wallet at once."* or *"{points} points = {value}, taken from the wallet at once, as far as it is still unspent there."*

### Log

*"Points earned on orders, awarded and taken away by hand. Pending points are credited to the customer's wallet when the return period of the order is over."*

Columns: **Date**, **Customer**, **Source**, **Status**, **Points**, **Amount**.

| Filter | Values |
|---|---|
| **Status** | **Pending**, **Credited**, **Cancelled** |
| **Source** | **Orders**, **Manual award**, **Orders before the program** |
| **Campaign** | The store's campaigns |
| **Customer** | One customer |

**Source** shows **Order #…** (a link to the order, with the names of the campaigns that added points under it), **Manual award** or **Taken away by hand** (with the Reason under it), or **Orders before the program** with *"For the level only, not wallet money"*.

**Status** shows **Pending** with *"until <date>"* or *"waiting for the order to be completed"*; **Credited**; **Cancelled**, with *"<amount> taken back"* when credited money was reclaimed; **Taken away**, with *"<amount> taken from the wallet"* or *"the money was already spent"*.

### CSV exports

| Export | File | Columns |
|---|---|---|
| Customers | `loyalty-customers-<date>.csv` | Customer, E-mail, Level, Points for the level, Credited points, Pending points, Points from past orders, Credited to the wallet, In the program since |
| Log | `loyalty-log-<date>.csv` | Date, Customer, E-mail, Source, Order, Status, Points, Wallet amount, Taken back, Confirmed after, Confirmed at, Note, Campaigns |

The Level columns are left out of the Customers export while the Levels add-on is not active ([[apps-loyalty-plans]]). The files open correctly in Excel, Cyrillic names included. The column names follow the admin language (Bulgarian: *Клиент, Имейл, Ниво, Точки за нивото, Заредени точки, Чакащи точки, Точки от минали поръчки, Заредено в портфейла, В програмата от*).

## Business rules

- **An award is credited at once**, at the store's current point value, as a confirmed entry and a wallet credit of type Points. It counts towards the level.
- **Taking points away** lowers the customer's credited points, and their level with them, at once. It can take at most the customer's credited points: the dialog says *"The customer has only {points} points."*, and a save over the limit is refused with *"The customer has only … credited points — you cannot take away more."* The money those points are worth is taken first from loyalty money still waiting for a payout threshold, then from the unspent loyalty money in the wallet, soonest-expiring first. Money already spent stays with the customer, and other wallet money (top-ups, refunds, gift cards) is never touched.
- **Guests cannot be adjusted**: *"Guest customers have no wallet, so they cannot receive points."*
- **The Reason** is shown to the customer on their loyalty page next to the entry ([[apps-loyalty-customer-account]]). For an award it is also part of the wallet credit's text: *"Loyalty points (… points): <reason>"*.

## Related

- [[apps-loyalty]] — hub.
- [[virtual-wallet-customers]] — the customer's wallet, where the credits land.
- [[virtual-wallet-transactions]] — the wallet credits of type Points.

## Open questions

- None at present.
