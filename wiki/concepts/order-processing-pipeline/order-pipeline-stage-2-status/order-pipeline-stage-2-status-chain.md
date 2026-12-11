---
type: concept
nav_path: "Concept → Order processing pipeline → Stage 2 Status → Status-change chain"
aliases: ["Order status change chain", "What fires on a status change step by step", "Auto-created return", "Reversal lock armed", "Route-gating post-events", "Status change no email after payment", "Invoice number on every status change", "Какво се случва при смяна на статус", "Автоматично създадено връщане"]
tags: [orders, lifecycle, status, side-effects, webhooks, concepts]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 5
---

> Part of [[order-processing-pipeline]] — split from [[order-pipeline-stage-2-status]], which covers the status groups and custom statuses.

# Order pipeline — Stage 2: the status-change chain

## Definition

The step-by-step chain that runs when an order's status changes — 13 steps on every change, two more on the cancel / refund of a committed sale — and the route-gating that skips the post-events (steps 9–13) on the storefront checkout-submit route and on the payment-gateway return / webhook routes.

## Scope

Covered: steps 1–13 with their timing and conditions; steps 14–15 (auto-recorded return, reversal lock); the route-gating of steps 9–13.

Not covered here: the status groups and custom statuses — see [[order-pipeline-stage-2-status]]; the allowed-transitions matrix — see [[order-status-workflow]].

## Contrasts

- **Admin-driven change vs gateway callback** — an admin / API change runs the whole chain; a routine gateway `pending → paid` skips the post-events entirely (no webhook, no email, no history row).
- **Inside vs outside the post-event block** — the discount-usage recount (step 8) sits outside the block, so it still runs on gateway routes.

## Where it applies

### The status-change chain — what fires, in order

| # | Side-effect | When | Conditional |
|---|---|---|---|
| 1 | **Stock movement** — decrement when the order is `fulfilled`, or when its snapshotted setting is `paid` and its status is `paid`/`authorized`/`completed`, or when its setting is `pending` and its status is any of those plus `pending`. Restock is **blocked** while the status is `paid`/`authorized`/`completed`, so stock comes back when the order leaves that set. Each movement writes an entry to the affected product's [[products-change-log\|Change log]] with the order as Initiator (action = order, a clickable *"Edit from order #N"* link) | Sync | Per-line `tracked` flag |
| 2 | **Low / out-of-stock admin emails** — queued when stock falls below the merchant's threshold OR reaches zero | Queued | Each notification's own on/off row on [[settings-admin-notifications]] plus the master `administrator_email_notifications` switch |
| 3 | **Storefront search-index re-sync + `product.updated` webhook** — for every product the stock movement touched | Sync | Skipped when the [[apps-store-locations]] multi-warehouse app is installed (it handles its own per-location sync) |
| 4 | **Invoice number generated** — tried on *every* status change, not only on `paid` | Sync | Assigned only when all hold: invoicing is on ([[settings-invoicing]]); the order has a billing address where `billing_invoicing` requires one; **Generate Invoice** is Automatic ([[settings-invoicing-activation-modes]]); and the order is paid, completed, fulfilled or digital-only ([[orders-invoice-single-eligibility]]). An order that already has a number keeps it |
| 5 | **Receipt number generated** | Sync | Same gating as invoice number |
| 6 | **Customer lifetime-spend recalculation queued** | Queued | Always (unless store statistics are disabled) |
| 7 | **Payment-gateway authorisation cancelled** — when the new status is "negative" AND the payment row has an `authorize_amount` (pre-auth held, not captured), the platform releases the hold (e.g. Stripe clears the pending charge on the customer's card) | Sync | Status in `voided`/`timeouted`/`cancelled`/`failed`/`refunded`/`chargebacked`/`disputed` AND a pre-auth exists |
| 8 | **Discount-usage figure recounted** — every [[discount]] attached to the order is re-counted across all orders in a counted status; a fallback job 10s later covers race conditions (retries up to 15× on duplicate-key) | Sync + queued | Sits OUTSIDE the post-event block, so it still runs on gateway routes |
| 9 | **Webhook `order.updated` fan-out** | Per-subscriber (sync or queued, set on the subscription) | [[settings-hooks]] subscribers |
| 10 | **Customer "status changed" email queued** — one shared template for all statuses; the job carries only the order id, so it renders the status the order has when it runs | Queued (~10s) | `notify_customer = yes` on the order and the template's own active flag (not the store-wide switch) — see [[orders-notify-customer]]. The store's own copy rides inside this step |
| 11 | **Digital-product download-link email** — separate email with download URLs when the new status is `paid` or `completed` | Queued | Order has at least one digital product |
| 12 | **Order history row written** — previous + new status; shown on [[orders-details]] History tab | Sync | Both built-in and custom statuses write it |
| 13 | **Status-history detail row written** — separate timestamped audit trail; basis for the *"how long in status X"* analytics on [[orders-details]] | Sync | Always |

### Steps 14–15 — cancel / refund of a committed sale

| # | Side-effect | When | Conditional |
|---|---|---|---|
| 14 | **System return auto-recorded** — created straight as `returned`, source `refund`, created by the system, covering the remaining quantity. Idempotent | Sync | New status is `cancelled` or `refunded` AND the order was a committed sale (invoiced, or coming from a positive status). Merchant-visible: it counts in return reporting — see [[orders-returns-lifecycle]] |
| 15 | **Reversal lock armed** — from then on the order's status only toggles between `cancelled` and `refunded` | Sync | A return record or an issued credit number exists on a cancelled / refunded order |

**Route-gating:** the post-status-change chain (steps 9–13) is **skipped** in two places, not one:

- The storefront's `checkout.payment.submit` route — the platform treats this as the order's first status assignment and lets the placement pipeline ([[order-pipeline-stage-1-place]]) handle the post-events.
- The **payment-gateway return and webhook routes** — with two exceptions that DO get the post-events: a **cancellation**, and a **recovery** (a negative status returning to `paid` / `authorized` / `completed`, so fulfilment partners see the correction).

So a routine online payment moving the order `pending → paid` writes **no history row, sends no customer email, and delivers no `order.updated`**. Steps 1–8 and 14–15 still run. See [[order-pipeline-known-edge-cases]].

The buyer's own notices for an online payment come from the checkout's return page instead, once per order: the order confirmation and, when the payment is already authorized or completed at that moment, the paid notice and the digital-product download-link email. An order paid through the Storefront API's server-side payment gets the same notices.

## Related

- [[order-pipeline-stage-2-status]] — status groups and custom statuses.
- [[order-processing-pipeline]] — hub.
- [[order-pipeline-stage-1-place]] — handles the post-events on the checkout-submit route.
- [[order-pipeline-known-edge-cases]] — route-gating exceptions and other non-obvious behaviour.
- [[products-change-log]] — each stock movement writes here.
- [[settings-admin-notifications]] — low-stock / out-of-stock admin email gating.
- [[apps-store-locations]] — multi-warehouse app handling its own search-index sync.
- [[settings-invoicing]] — invoice number generation gating.
- [[settings-hooks]] — webhook subscription + delivery log.
- [[orders-notify-customer]] — `notify_customer` flag gating customer emails.
- [[orders-returns-lifecycle]] — the auto-created system return and the reversal lock.

## Open Questions

- **Discount-counter race** — the belt-and-suspenders queued job retries up to 15× on duplicate-key. Confirm what happens after the 15th retry — does the merchant get an alert (verify)?
