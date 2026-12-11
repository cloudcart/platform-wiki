---
type: feature
nav_path: "Orders → Details → Known issues + by-design → Status & lifecycle"
route_name: admin.orders.details
route_path: /admin/orders/details/:order_id
aliases: ["Auto-complete on save", "Draft pill only Cancelled", "Order status changed by itself", "Missing statuses in pill", "Cancellation un-fulfils order", "Credit note disappeared after status change"]
tags: [orders, order-details, known-issues, by-design, status, auto-complete]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 5
---

> Part of [[orders-details]]. Topic page of [[orders-details-known-issues]].

# Order details — Known issues: status & lifecycle

## Purpose

The by-design entries about **order status on the details page**: the silent auto-promotion to `completed`, the statuses the pill withholds, the draft pill, the **Fulfilled** badge, what a cancellation reverses and the lock a credit note or return puts on it, why custom statuses do not open canonical gates, the draft flag, and the side effects every transition fires.

## Where to find it

These behaviours surface on `/admin/orders/details/<order_id>`. Use this page when an order on that screen behaves unexpectedly; each entry names the surprise, the mechanism, and the canonical settings or aspect page.

## What the merchant can do here

Match the merchant's "the status did something unexpected" report to the entry below and follow the setting or page it names.

## Settings & fields

- [[settings-cart]] — `order_complete`, `order_status_for_quantity_decrease`.
- [[settings-statuses]] — status taxonomy (no per-status customer-email switch).

## Business rules

### Auto-promotion to `completed` on save (by-design, surprising)

EVERY save — even editing just the admin note — runs through the save pipeline. When **Automatic completion of the order** (`order_complete` on [[settings-cart]] — default ON) is enabled AND the order is `paid` + `status_fulfillment = fulfilled`, the status is silently rewritten to `completed`, which can trigger the Completed status's customer email. To prevent it, flip **Notify customer** OFF first — see [[orders-notify-customer]].

### Status pill omits five statuses (by-design)

The status dropdown from the breadcrumb pill OMITS five statuses: `chargebacked`, `disputed`, `timeouted`, `failed`, `voided`. The merchant cannot set them here: `chargebacked` and `voided` come from payment events, and `failed` and `timeouted` remain on older orders only (a declined or timed-out payment now leaves the order `cancelled`). See [[orders-details-header]].

Additionally, **`authorized` is removed from the order-detail pill too** — it is set when a pre-auth gateway places the order, and it clears via the **Capture / Cancel-authorization** flow on the Payment row, not by manually picking it here. So the order-detail pill actually withholds **six** statuses. [[order-status-taxonomy]] lists `authorized` among the merchant-reachable statuses because it is reachable via the gateway / [[api-orders|API]] — just not from this pill.

### Draft pill only offers "Cancelled" (by-design)

For orders with `is_draft = 1` AND status != `cancelled`, the pill shows the draft badge and the dropdown only offers **Cancelled**. Drafts can't move to paid / completed via the pill — use **Create order** on the draft alert first (see [[orders-details-header]]).

### The status badge can read "Fulfilled" instead of the real status (by-design)

Once the order is fulfilled and is neither `completed` nor `cancelled`, the badge shows **Fulfilled** rather than the order status — so a `paid` order reads *Fulfilled* on both the detail page and the [[orders]] list. Nothing has changed on the order. See [[orders-details-header]].

### Cancellation reverses fulfilment (by-design)

Moving a previously-fulfilled order to a negative status (cancelled / refunded / failed / voided / chargebacked / disputed / timeouted) resets `status_fulfillment = not_fulfilled`, so it appears "un-fulfilled". The waybill tracking number is preserved. See [[orders-details-shipping]].

### A reversed order with a credit note or return is locked (by-design)

Once a `cancelled` or `refunded` order carries a credit note or a return record, any move to another status is refused with *"The order is locked after a cancellation/refund — its status can no longer be changed."*; only switching between `cancelled` and `refunded` is accepted. A plain cancellation with neither can still be reversed. See [[order-status-negative-return-and-reversal-lock]].

### Custom statuses do NOT replace canonical gates (by-design)

Cancelling through the status pill is refused only for a `paid` or `completed` order (*"Only open orders can be canceled."*); the one-click **Cancel order** menu item shows only for a `pending` order with enough stock. Mark as completed requires the order to be `paid` **OR** fulfilled (the transition is refused only when it is *neither* — the error string itself reads *"Only paid and/or fulfilled orders can be marked as Completed"*). A merchant-defined custom status (per [[settings-statuses]]) replaces the order's status value, with no built-in status underneath, so it is neither `paid` nor `completed` for these gates ([[order-status-custom]]).

### Draft flag is auto-cleared on first status change (by-design)

If the order has `is_draft = 1` and the merchant triggers any status change, the draft flag is automatically cleared — an implicit "this order is now real" action, alongside **Create order**.

### Status-change side effects fire on every transition (by-design)

Each status change fires the order-event pipeline, which can trigger:

- **Stock recompute** — decrement on `pending` / `paid` / `completed`, restock on negative statuses (canonical 11 only). See [[inventory-decrement-timing]] + [[inventory-restock]].
- **Invoice / receipt number generation** — if the numbering rule fires.
- **Customer income totals recompute** — background recalculation of lifetime spend.
- **Discount usage counters** — applied codes have `times_used` bumped.
- **Authorisation cancellation** — moving to a negative status with an outstanding authorisation hold cancels it.
- **Downstream pipeline** — subscribed apps and webhooks are notified, except when the change came from a payment gateway return / webhook. See [[order-processing-pipeline]].

## Related

- [[orders-details]] — hub.
- [[orders-details-known-issues]] — the rest of the catalogue.
- [[orders-details-known-issues-editing]] — editing and invoicing entries.
- [[orders-details-header]] — the status pill and badge.
- [[orders-notify-customer]] — preventing the Completed email.
- [[orders-credit]] — credit notes; issuing one locks a reversed order's status.
- [[settings-statuses]] — canonical 11 vs custom statuses.
- [[inventory-decrement-timing]] / [[inventory-restock]] — stock effects on transitions.
- [[order-processing-pipeline]] — chained side-effect pipeline.

## Open questions

None.
