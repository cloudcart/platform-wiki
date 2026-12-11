---
type: feature
nav_path: "Orders → Order details → Status → Side effects"
route_name: admin.orders.change-status
route_path: /admin/orders/action/status/:order_id/:status
aliases: ["Status change side effects", "Order status pipeline", "What happens on status change", "Status change downstream"]
tags: [orders, status, side-effects, pipeline]
plan_gates: []
created: 2026-06-10
updated: 2026-11-18
source_count: 5
---

> Part of [[orders-status-change]]. See the hub for the other aspects (pill, transition rules, notification, fulfillment gate, bulk, API).

# Order status change — Side effects

## Purpose

Once a status change passes the transition gates (see [[orders-status-change-transition-rules]]), the platform runs a deterministic chain of side effects. This page is the canonical catalogue of what happens, in roughly the order it happens. The chain runs identically whether the trigger is the breadcrumb pill ([[orders-status-change-pill]]), the bulk action ([[orders-status-change-bulk]]), or the JSON-API v2 PATCH ([[orders-status-change-api]]) — the only difference is the source namespace recorded in [[orders-history]].

For the full end-to-end pipeline including events outside the status-change flow, see [[order-processing-pipeline]].

## Where to find it

The side effects are not surfaced as a single UI block — the merchant observes them across multiple surfaces: a history row appears in [[orders-history]], a customer-notification email may arrive, stock may decrement on the affected variants ([[products-inventory]]), an invoice may be auto-generated ([[orders-invoice]]), and the `order.updated` webhook fires ([[settings-hooks]]).

## Aspect pages

- [[orders-status-change-side-effects-core]] — side effects 1–4: stock, invoice / receipt numbers, webhook + email + history (and when they are skipped), discount recount.
- [[orders-status-change-side-effects-negative-auto]] — side effects 5–10: negative statuses, auto-return, reversal lock, draft flag, digital auto-fulfilment, auto-promotion.

## What the merchant can do here

The merchant does not interact with the side-effect chain directly — it runs automatically. But understanding what fires (and when) prevents common surprises like "I changed status and now my customer got an email" or "I marked refunded and lost the credit-note number".

### The order the chain actually runs in

1. Stock movement.
2. Invoice number + receipt number issued.
3. Customer lifetime-spend recomputation queued.
4. The "post" block: `order.updated` webhook → customer email → the two history rows. **Skipped on gateway paths** — see below.
5. Discount-usage recount (inline + a resync queued ~10 s later).
6. Payment-authorisation release at the gateway (negative statuses only).
7. System return auto-recorded (`Cancelled` / `Refunded` only, on a committed sale).

Each side effect is detailed on an aspect page:

- Side effects 1–4 — stock decrement / restore, invoice / receipt numbers, the "post" block (webhook, customer email, history rows; skipped on gateway paths), discount-usage recount: [[orders-status-change-side-effects-core]].
- Side effects 5–10 — negative-status auto-effects, the auto-created system return, the reversal lock, draft-flag stripping, digital auto-fulfilment, auto-promotion to Completed: [[orders-status-change-side-effects-negative-auto]].

## Settings & fields

The side-effect chain is configured indirectly through other pages:

- [[marketing-omnichannel-mails-list]] — the single status-change email template, its active flag; the store-wide `customer_email_notifications` switch (not checked for this email, [[email-template-transactional]]).
- [[settings-cart]] — `order_status_for_quantity_decrease` (decrement timing, snapshotted per order at placement), `order_complete` (auto-promotion).
- [[settings-invoicing]] — invoicing provider; without one, no invoice / receipt numbers are issued.
- [[settings-hooks]] — `order.updated` webhook subscriber URLs.

## Business rules

- The chain runs synchronously up to "queue the customer email" — the email itself is queued with a ~10-second delay and processes asynchronously. Because the queued job carries only the order's identifier, the email is rendered from the order as it looks when the job runs; two changes inside that window produce two emails both showing the final status. See [[orders-status-change-notification]].
- A rejected transition (failed gate) writes NO side effects — the chain runs only AFTER the transition rules pass.
- Side effects fire for both per-order changes AND bulk status changes. So bulk-completing 100 orders may fire 100 emails AND 100 webhooks.
- Stock restore on Cancel does NOT undo any operational actions (waybill already sent, fiscal receipt already printed) — those need separate manual cleanup.
- Removing a fulfilment does **not** run this chain at all. The platform rewrites the order's status directly (back to `Paid` if a completed payment exists, otherwise `Pending`) with no status-change event — so no history row, no email, no webhook from the status side. And on a `pending`-configured store it does not restock either.

## Programmatic access

JSON-API v2 PATCH of `status` triggers the EXACT same side-effect chain — same history rows (with `api2` namespace), same notification gating, same stock rule, same auto-release of payment authorization, same auto-created return, same webhook. It also sets the order's `manual` marker, after which gateway events stop moving the order's status. See [[orders-status-change-api]].

## Related

- [[orders-status-change]] — hub.
- [[orders-status-change-transition-rules]] — gates that must pass before side effects fire.
- [[orders-status-change-notification]] — customer-email gating + queue delay.
- [[orders-status-change-fulfillment-gate]] — fulfillment + payment-authorization auto-effects.
- [[orders-status-change-bulk]] — side effects fire per-order in bulk.
- [[orders-history]] — where the two audit rows surface.
- [[inventory-decrement-timing]] — stock decrement timing setting.
- [[inventory-restock]] — automatic stock return mechanics.
- [[orders-invoice]] — invoice numbering.
- [[orders-credit]] — credit-note flow; the credit number arms the reversal lock.
- [[orders-returns-lifecycle]] — the system return auto-recorded on cancel / refund.
- [[order-status-auto-transitions]] — the auto-promotion to Completed, including the silent fulfilment route.
- [[settings-hooks]] — `order.updated` webhook.
- [[order-processing-pipeline]] — full end-to-end pipeline.
- [[marketing-discounts]] — the `uses` figure recounted on every transition.

## Open questions

None.
