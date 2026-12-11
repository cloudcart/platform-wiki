---
type: feature
nav_path: "Orders → Order details → Status → Side effects → Stock, documents, webhook & email"
route_name: admin.orders.change-status
route_path: /admin/orders/action/status/:order_id/:status
aliases: ["Status change stock decrement", "Why didn't the paid email go out", "Status change webhook", "Status change history rows", "Discount usage recount", "Post block skipped on gateway"]
tags: [orders, status, side-effects, pipeline, stock, webhook, email]
plan_gates: []
created: 2026-11-17
updated: 2026-11-18
source_count: 5
---

> Part of [[orders-status-change]]. Aspect of [[orders-status-change-side-effects]] (the chain order, settings and cross-cutting rules).

# Order status change — side effects 1–4: stock, documents, webhook & email

## Purpose

The first four side effects of an accepted status change: stock decrement or restore, invoice and receipt numbers, the "post" block (the `order.updated` webhook, the customer email and the two history rows — and when that block is skipped), and the discount-usage recount.

## Where to find it

The side effects are not surfaced as a single UI block — the merchant observes them across multiple surfaces: a history row appears in [[orders-history]], a customer-notification email may arrive, stock may decrement on the affected variants ([[products-inventory]]), an invoice may be auto-generated ([[orders-invoice]]), and the `order.updated` webhook fires ([[settings-hooks]]).

## What the merchant can do here

Nothing directly — the chain runs automatically. Use the rules below to explain "my stock didn't move", "the paid email never went out" or "my ERP never saw the order go paid".

## Settings & fields

- [[settings-cart]] — `order_status_for_quantity_decrease` (decrement timing, snapshotted per order at placement).
- [[settings-invoicing]] — invoicing provider; without one, no invoice / receipt numbers are issued.
- [[marketing-omnichannel-mails-list]] — the single status-change email template, its active flag; the store-wide `customer_email_notifications` switch (not checked for this email, [[email-template-transactional]]).
- [[settings-hooks]] — `order.updated` webhook subscriber URLs.

## Business rules

### Side effect 1 — Stock decrement / restore

Two things decide it: the order's fulfillment state, and the decrement setting **snapshotted onto the order at placement** ([[settings-cart]] → `order_status_for_quantity_decrease`; new stores are seeded with `pending`). Because it is a snapshot, changing the store setting **never** affects orders that already exist.

Stock is **decremented** when the order is `fulfilled`, or when:

- the order's setting is `paid` and its status is Paid / Authorized / Completed; or
- the order's setting is `pending` and its status is Paid / Authorized / Completed **or** Pending.

Stock is **never restocked** while the order sits in Paid / Authorized / Completed. It comes back when the order leaves that set — most commonly into a negative status.

So a merchant on a `paid`-configured store who bulk-cancels old pending orders sees NO stock returned (those pending orders never decremented). And a pre-auth order in Authorized counts as decremented under both settings. Per-line tracking prevents double-counting — see [[inventory-decrement-timing]] and [[inventory-restock]].

### Side effect 2 — Invoice / receipt number issued

Every status change checks for invoice and receipt numbers; each is issued once, when the order first is paid, completed, fulfilled or digital. The invoice number needs invoicing on ([[settings-invoicing]]; modes on [[orders-invoice]]), the receipt number the N18 Audit app ([[orders-receipt]]).

### Side effect 3 — Webhook, customer email, history rows (the "post" block)

Fired in that order:

- **`order.updated`** to every active subscriber in [[settings-hooks]].
- **Customer status-change email**, queued with a ~10-second delay, when the two switches allow it — the order's `notify_customer` flag, the status-change template's own active flag; the store-wide `customer_email_notifications` switch (not checked for this email, [[email-template-transactional]]). There is ONE template for all statuses. The store's own copy of that notification rides inside this same step, so suppressing the customer email suppresses the admin one too. See [[orders-status-change-notification]].
- **Two history rows** on [[orders-history]] — the typed action row (matching the new status; `order_custom_status` for a custom one) plus a separate previous → new row. The source namespace is `admin` for the breadcrumb pill / bulk action and `api2` (rendered "API") for JSON-API v2 changes.

**This whole block is skipped on the payment-gateway return / webhook paths**, except for a cancellation and for a recovery (a negative status moving back to Paid / Authorized / Completed). So a routine online payment flipping the order `pending → paid` produces **no customer email, no `order.updated`, and no history row** — the most common explanation for *"the paid email never went out"* and *"my ERP never saw the order go paid"*. The storefront checkout-submit path suppresses the same block. Everything else in the chain still runs.

### Side effect 4 — Discount-usage recount

The discount's `uses` figure is recounted across every order in a counted state, inline and again ~10 seconds later as a fallback. Because the fallback sits outside the "post" block, the counter stays correct even on the gateway paths. See [[marketing-discounts]].

## Related

- [[orders-status-change]] — hub.
- [[orders-status-change-side-effects]] — the chain order and cross-cutting rules.
- [[orders-status-change-side-effects-negative-auto]] — side effects 5–10.
- [[orders-status-change-notification]] — customer-email gating + queue delay.
- [[inventory-decrement-timing]] — stock decrement timing setting.
- [[inventory-restock]] — automatic stock return mechanics.
- [[orders-invoice]] — invoice numbering.
- [[orders-receipt]] — receipt numbers (N18 Audit app).
- [[orders-history]] — where the two audit rows surface.
- [[marketing-discounts]] — the `uses` figure recounted on every transition.

## Open questions

None.
