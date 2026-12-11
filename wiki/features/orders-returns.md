---
type: feature
nav_path: "Orders → open an order → Returns / Issue return"
route_name: admin.core.orders.returns
route_path: ""
aliases: ["Order return", "Order returns", "Issue return", "Return goods", "Full return", "Partial return", "Return refund", "Returned status", "Върната поръчка", "Връщане на стока", "Издай връщане", "Частично връщане", "Пълно връщане", "Refund an amount", "Върни сума", "Price correction", "order return lifecycle", "return status", " return"]
tags: [orders, returns, refund, credit-note, restock, compliance]
plan_gates: []
created: 2026-07-24
updated: 2026-12-11
source_count: 3
---

# Order returns (Issue return)

## Purpose

An **order return** is the merchant-side record of goods (or value) coming back on a placed order — the core mechanism behind refunds, restock, and credit notes (fiscal basis: **Наредба Н-18**). A return can be a **full** reversal of the whole order or a **partial** one covering selected lines, and it moves the returned quantities back into stock and gives the customer their money back through a chosen method; the fiscal credit note is issued by a separate action.

> Do **not** confuse this with [[checkout-return]] — that is the *payment-gateway* return (the page a customer lands on after an off-site payment), an unrelated mechanism that happens to share the word "return".

Returns are created three ways: the merchant clicks **Issue return** on an order; the [[apps-aftercare|Withdraw-from-contract]] app mirrors a customer withdrawal into a return (see [[aftercare-order-return-sync]]); or the return is raised as part of a refund. A withdrawal that is not mirrored (the free tier, or an order not yet committed, e.g. unpaid and unshipped) has no return; the order page still shows it in its own **Отказ от договора** box above **Returns & exchanges** ([[aftercare-withdrawals-admin]]). This is a navigation hub; each aspect is on its own page.

## Where to find it

Returns are issued **on the order** — open an order from [[orders-details]] and use its **Returns** panel / **Issue return** action. Every return of the store is also listed under **Orders → Returns** (`/admin/orders/returns`, [[orders-returns-list]]), and each opens on its own page (`/admin/orders/returns/<id>`, [[orders-returns-detail]]). It is a **core** feature, not app-gated.

A moderator needs both the **Orders** box and the **Returns** row in [[settings-staff-permissions-tree]]. With only one of them the menu item can show, but the screen answers with the admin's 403 page.

## Sub-pages (in this cluster)

- [[orders-returns-lifecycle]] — the states (`pending → returned / cancelled`), full vs partial, how a return is created, and the two rules that trip people up: **a partial credit note locks the order out of a full reversal**, and a partial refund leaves the order status untouched.
- [[orders-returns-full-reversal]] — the **full return**: the order itself moves to `refunded` / `cancelled`, the return is recorded as returned at once, stock comes back once; and the return recorded automatically when a committed order is cancelled or refunded.
- [[orders-returns-list]] — **Orders → Returns**: every return with filters (date, status, type, refund method, credit note, customer) and the CSV export.
- [[orders-returns-detail]] — one return's page: **Mark received**, **Issue credit note**, **Refund the money**, **Cancel return**, and its history.
- [[orders-returns-amount-refund]] — **Refund an amount**: money back with no goods (overcharge, wrong price) as a *"Price correction"* line; single-VAT-rate orders only; the limit; how later returns account for it.
- [[orders-returns-refunds]] — how the money goes back: the refund methods (`card` / `bank` / `wallet` / `exchange` / `none`, with `voucher` on older returns), the platform-side **card refund** (full and partial, per provider), and how it relates to the standalone [[orders-payment-refund|Refund payment]] button.

## What the merchant can do here

- **Issue** a full or partial return against an order, or **refund an amount** with no goods coming back ([[orders-returns-amount-refund]]).
- **Receive** a partial return (`pending → returned`) — restocking the goods and notifying the customer.
- **Refund** the customer by card (via the gateway), bank transfer or [[virtual-wallet|CloudCart Wallet]], or record it as an exchange or no refund — see [[orders-returns-refunds]].
- **Issue the credit note** and **cancel** a still-pending return whose money has not been refunded.

## Settings & fields

There are no return-specific settings — a return is created and worked **per order**. The fields that shape a return (its type, source, refund method, frozen totals) are documented on [[orders-returns-lifecycle]] and [[orders-returns-refunds]]; the credit-note / invoicing settings it relies on live on [[orders-credit]] and [[settings-invoicing]].

## Business rules

- **Status set:** `pending` (*Заявено*) → `returned` (*Върнато*) or `cancelled` (*Отказано*, only from `pending` and only while its money has not been refunded). Detailed on [[orders-returns-lifecycle]].
- **Outbound waybill:** a partial return changes neither the outbound waybill nor the order's fulfilment; a full return's move to `cancelled` / `refunded` resets a fulfilled order to not fulfilled ([[orders-status-change-fulfillment-gate]]). While a return is `pending`, **Fulfill products** is hidden ([[orders-details-returns]]). The return shipment is recorded as the return's own carrier and tracking number, or made as a courier's return label ([[apps-sameday-return-waybill]]).
- **Full vs partial:** a full return is header-only (the whole order, read live); a partial return itemises and freezes the selected lines' totals. Returning every product but leaving the delivery or fees out is a **partial** return.
- **Return lines carry the price paid:** a new return freezes the discounted unit price (after the product's own discount, before the cart-rule share), and that price flows to credit notes, corrective invoices, the accounting export and the webhook. On the return detail page a discounted line shows the regular price struck through, the paid price and *"Discount: <name>"*.
- **The credit note is the fiscal commit** — a separate **Issue credit note** action on a returned return, not part of receiving it; once a **partial** one exists the order can no longer be reversed as a whole. See [[orders-returns-lifecycle]].
- **Full vs partial effect on the order:** issuing a **full** return moves the order to `refunded` (paid / completed) or `cancelled`, whatever the refund method ([[orders-returns-full-reversal]]); a **partial** return and its refund leave the order status unchanged ([[orders-returns-refunds]]).
- **Connection to the order:** the order gates **Issue return** behind `allow_return` (committed / invoiced, not already fully returned or reversed) and carries a derived **`return_status`** (`null` / `partial` / `full`) that reflects returns **without** overwriting its real [[order-status-workflow|status]]. Each return also keeps its own audit log. See [[orders-returns-lifecycle]].

## Related

- [[orders-returns-list]] — the returns list and its export ([[csv-exports]]).
- [[orders-details]] — the order the return is issued against; the Returns panel lives here.
- [[orders-returns-lifecycle]] / [[orders-returns-refunds]] — this cluster's aspects.
- [[orders]] — the Orders hub / list.
- [[order]] — the order entity (`return_status`, `allow_return`).
- [[order-status-workflow]] — how a full return / refund moves the order into a negative status.
- [[order-processing-pipeline]] — where a return sits among the order's lifecycle side-effects.
- [[orders-history]] — the order-level history (the return also keeps its own log).
- [[orders-payment-refund]] — the standalone full-only Refund button (a different surface).
- [[orders-payment-refund-partial-refunds]] — how partial refunds work across the two surfaces.
- [[orders-credit]] — the credit note issued for a return.
- [[apps-aftercare]] / [[aftercare-order-return-sync]] — EU withdrawals feed into this return flow.
- [[inventory-tracking]] — the restock a received return performs.
- [[checkout-return]] — the unrelated payment-gateway return page (name collision only).

## Open questions

None.
