---
type: concept
nav_path: "Concept → Order status workflow → Why it matters to the merchant"
aliases: ["Why order status matters", "What order status controls", "Order status reporting impact", "Order status via API", "API status change side-effects", "Защо е важен статусът на поръчката", "Статус на поръчка през API"]
tags: [orders, statuses, lifecycle, reporting, api, concepts]
plan_gates: []
created: 2026-11-17
updated: 2026-11-18
source_count: 7
---

> Part of [[order-status-workflow]]. See the hub for the other aspects (taxonomy, custom statuses, transitions, auto-transitions, side-effects, negative semantics, action gates).

# Order status — why it matters to the merchant

## Definition

What an order's status actually controls for the merchant — reporting, customer emails, stock, discount accounting, edit availability, accounting documents and webhooks — and the guarantee that a status change made through JSON-API v2 behaves exactly like one made in the admin.

## Scope

Covered: the seven merchant-facing consequences of the status; programmatic (JSON-API v2) status changes.

Not covered here: the statuses themselves — see [[order-status-taxonomy]]; the cascade in detail — see [[order-status-side-effects]]; per-status action availability — see [[order-status-action-gates]].

## Contrasts

- **Admin change vs API change** — no difference in effect: the platform has no side-effect-skipping mode for API mutations.

## Where it applies

### Why it matters to the merchant

- **Reporting accuracy.** Dashboards filter by status; negative-status orders are excluded from "income" totals, customer LTV, and segment counts. See [[order-status-negative-semantics]].
- **Customer communication.** There is ONE status-change email template for all statuses — it is not per-status. Whether it goes out depends on the order's `notify_customer` flag, and the template's own on/off switch (the store-wide `customer_email_notifications` switch is not checked). See [[order-status-side-effects]].
- **Stock control.** Stock decrements according to the order's snapshotted decrement setting (`order_status_for_quantity_decrease`, seeded as `pending` for new stores — [[inventory-decrement-timing]]); cancel or refund returns it automatically.
- **Discount accounting.** A discount's `uses` counter increments only on a counted status (default `paid`, `completed`, `fulfilled`). Cancelled orders don't consume a discount slot.
- **Edit availability.** Edit line items, change addresses, mark paid, and refund are gated by current status. See [[order-status-action-gates]].
- **Accounting documents.** Invoices, credit notes, and receipts have their own status requirements before issuance.
- **Webhook fan-out.** Every status change emits an `order.updated` webhook to all subscribed apps ([[settings-hooks]]).

### Programmatic access

This entire workflow applies **identically when status is changed through JSON-API v2** ([[api-orders]]). The platform has no "side-effect-skipping mode" for API mutations — every status change runs through the same pipeline regardless of source. See [[order-status-transitions]] for the API-settable subset and [[order-status-side-effects]] for the cascade.

## Related

- [[order-status-workflow]] — hub.
- [[order-status-negative-semantics]] — revenue exclusion of negative statuses.
- [[order-status-side-effects]] — the cascade, including the customer-email switches.
- [[inventory-decrement-timing]] — stock decrement setting.
- [[order-status-action-gates]] — status-gated edits.
- [[order-status-transitions]] — the API-settable subset.
- [[settings-hooks]] — `order.updated` subscribers.
- [[api-orders]] — JSON-API v2 orders resource.

## Open Questions

None.
