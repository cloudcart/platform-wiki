---
type: feature
nav_path: "Orders → Returns"
route_name: orders.returns.list
route_path: /admin/orders/returns
aliases: ["Returns list", "All returns", "Returns export", "Export returns", "Filter returns by status", "Returns list filters"]
tags: [orders, returns, list, export, filters]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 1
---

# Returns list

## Purpose

The store-wide list of every order return: full and partial, pending, returned and cancelled, with filters and a CSV export. Each row opens the return's own page ([[orders-returns-detail]]). Returns are created on the order, not here ([[orders-details-returns]]).

> Part of [[orders-returns]]. See the hub for the return mechanism and its other aspects.

## Where to find it

Sidebar → **Orders** → **Returns** (`/admin/orders/returns`). A moderator needs the **Orders** box and the **Returns** row in [[settings-staff-permissions-tree]].

## What the merchant can do here

- Browse every return, newest first, including cancelled ones (the order's **Returns & exchanges** box hides cancelled returns).
- Filter the list and export it.
- Open a return, its order, its replacement order (for an exchange) or its credit note PDF.
- Click the customer's name under a return to list that customer's returns only.

## Settings & fields

### Columns

| Column | Content |
|---|---|
| **Reference** | *Return #&lt;id&gt;*, linking to the return's page, with *By &lt;customer&gt;* under it. |
| **Type** | **Full return** or **Partial return**. |
| **Status** | Pending, Returned or Cancelled. |
| **Refund method** | By card, By bank transfer, CloudCart Wallet, Exchange (with a link to the replacement order), Voucher (older returns), No refund ([[orders-returns-refunds]]). |
| **Total** | The return's value. |
| **Created on** | Date and time the return was created. |
| **Credit note** | The credit note number, linking to its PDF; a dash until one is issued. |

### Filters

| Filter | Choices |
|---|---|
| **Date** | The return's creation date: Between, Exactly, Before, After. |
| **Status** | Pending, Returned, Cancelled. |
| **Type** | Partial return, Full return. |
| **Refund method** | By card, By bank transfer, CloudCart Wallet, Exchange, Voucher, No refund. |
| **Credit note** | Issued, Not issued. |
| **Customer** | One or more customers (search by name): Is, Is not. |

### Export

The **Export** button at the top right exports the returns that match the filters applied, as a CSV file, one row per return. Like the other exports it asks for a confirmation code first ([[csv-exports]]). Up to 5,000 returns download in the browser at once; a larger set is prepared in the background and a download link is sent by email, as for the orders export ([[orders-export-sync-vs-async]]).

The file's columns, in Bulgarian: *Референция*, *Поръчка*, *Клиент*, *Тип*, *Статус*, *Метод на възстановяване*, *Сума*, *Кредитно известие*, *Създадено на*, *Върнато на* (reference, order, customer, type, status, refund method, total, credit note, created on, returned on). The file has no per-line breakdown of the returned products; those are on each return's page.

## Business rules

- **Status values** are the return's own states — `pending`, `returned`, `cancelled` ([[orders-returns-lifecycle]]). In the Bulgarian admin texts they read *Заявено*, *Върнато* and *Отказано*; the types read *Пълно връщане* and *Частично връщане*.
- **Full returns created by the system** (when a committed order is cancelled or refunded) are listed like any other, with the system as creator ([[orders-returns-full-reversal]]).
- **Export permission** — the **Orders** or the **Returns** row allows the export ([[csv-exports]]).

## Related

- [[orders-returns]] — hub.
- [[orders-details-returns]] — issuing a return from the order.
- [[orders-credit]] — the credit note linked from the list.
- [[csv-exports]] — the confirmation code and the file format shared by the exports.

## Open questions

None.
