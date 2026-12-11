---
type: concept
nav_path: "Concept → Cart vs Order lifecycle → Order state machine"
aliases: ["Order state machine", "Order lifecycle states", "Order statuses", "11 canonical statuses", "Status-gated mutability", "Order draft", "Draft order", "Lock on edit", "Жизнен цикъл на поръчка", "Статуси на поръчка"]
tags: [cart, order, lifecycle, state-machine, concepts]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 3
---

> Part of [[cart-vs-order-lifecycle]]. See the hub for the other aspects (cart state machine, handoff, abandonment, restore).

# Order state machine

## Definition

An **[[order|Order]]** is the finalised record of a placed sale, created when the customer clicks **Place order** at checkout (see [[cart-to-order-handoff]] for the snapshot mechanics) and kept in the merchant's [[orders]] list. Its `status` is one of **11 hard-coded canonical states**; status drives mutability, accounting-document eligibility, discount-usage counting (see [[discount-stacking]]), stock decrement / re-credit (see [[inventory-tracking]]), and customer notification emails. A separate `status_fulfillment` field tracks courier dispatch independently of payment, and an `is_draft` metadata flag marks admin-created orders that bypass post-creation side-effects until finalised.

Mutability is **status-gated** — line-item edits are allowed only while `status` is `pending`, `paid`, or `authorized` and no invoice number exists; cancelled / refunded / completed orders have limited editability. A custom status defined on [[settings-statuses]] replaces the order's status value, so an order in a custom status passes none of the gates that name built-in statuses ([[order-status-custom]]). And once a cancelled / refunded order carries a return record or an issued credit number, its status is **locked** and only toggles between `cancelled` and `refunded` — see [[order-status-negative-semantics]].

## Scope

Covered:

- The 11 canonical order statuses (positive flow + negative branch).
- The `status_fulfillment` dimension and the `is_draft` admin meta-flag.
- Status-gated mutability table.
- Custom statuses + `order-<slug>` keys; webhook payload stability across rename.
- Lock-on-edit (7-min `lock_orders_time`); store-owner bypass.
- The reversal lock on a committed cancellation / refund.
- Per-order `notify_customer` suppression toggle.
- Archive as the only way to remove an order (orders are not deleted).
- Order-side webhooks (`order.created`, `order.updated`).

Not covered here: the Place-order snapshot + event fan-out ([[cart-to-order-handoff]]); cart-side states ([[cart-state-machine]]); allowed transitions + per-transition events ([[order-status-workflow]]); end-to-end side-effects ([[order-processing-pipeline]]); stock decrement / re-credit ([[inventory-tracking]]).

## Contrasts

- **Order draft vs Order pending**: a Draft order (admin-created via [[orders-add]] with `is_draft = 1`) is invisible to the customer, fires no emails, and doesn't decrement stock. A Pending order (the storefront default) is fully visible and triggers all post-creation events.
- **Order status vs fulfillment status**: `status` tracks payment / lifecycle (`pending` → `paid` → `completed`); `status_fulfillment` tracks courier dispatch (`not_fulfilled` → `fulfilled`). The two are independent — an order can be `paid` + `not_fulfilled` (paid but not shipped) or `pending` + `fulfilled` (rare; shipped before paid).
- **Order address vs Customer profile address**: editing the order's shipping address ([[orders-address-edit]]) does not change the saved profile unless the merchant ticks the profile checkbox, while a billing edit updates the saved billing address it came from ([[orders-address-edit-propagation]]); updating the profile address doesn't retroactively change historical orders.
- **Canonical status vs custom status**: a custom status defined via [[settings-statuses]] is stored in the order's `status` in place of a built-in one; gates and side-effects that name built-in statuses do not apply to it (slug + webhook details below).

## Where it applies

**The 11 canonical states (+ `is_draft` meta-flag).**

Positive flow:
- `authorized` — pre-auth on the card (funds reserved, not captured).
- `pending` — default for newly-created orders; awaiting payment.
- `paid` — payment captured.
- `completed` — fulfillment complete + paid + the `order_complete` setting is ON; auto-set or manually marked.

Negative branch (excluded from revenue analytics, discount usage counters, and most workflow gates):
- `voided` — pre-auth cancelled before capture.
- `timeouted` — older orders only; a timed-out payment now leaves the order `cancelled`.
- `cancelled` — merchant or auto-cancel cancelled it, or its payment was declined, cancelled or timed out.
- `failed` — older orders only; a declined payment now leaves the order `cancelled`.
- `refunded` — money returned.
- `chargebacked` — bank chargeback.
- `disputed` — pre-chargeback dispute.

Fulfillment (independent of order status):
- `not_fulfilled` — default; not yet dispatched.
- `fulfilled` — courier confirmed pickup / delivery.

Draft sub-state (admin-only): `is_draft = 1` is a metadata flag on orders created via [[orders-add]]. While drafted, the order is invisible to the customer and fires no confirmation emails or stock decrement. The merchant clicks "Create order" on [[orders-details]] to finalise — the flag clears and the post-creation pipeline runs.

See [[order-status-workflow]] for transitions; [[order]] for the full attribute table.

**Status-gated mutability.** Line-item and address edits are allowed only while `status` is `pending`, `paid` or `authorized`; the full action-by-status table is on [[order-state-machine-mutability-and-events]].

**Custom statuses use the slug `order-<slug>`.** Statuses created via [[settings-statuses]] are stored as keys `order-<slugified-name>`; the slugifier appends `-1`, `-2`, … on collision. Typing "Paid" produces `order-paid`, distinct from the built-in `paid` — the dropdown shows the merchant-facing label, and webhook payloads carry the stored key, so renaming the display name does NOT change the integration payload.

**Edit lock, notification suppression, archive and order webhooks.** The 7-minute lock-on-edit, the per-order `notify_customer` toggle, archive as the only removal and the `order.created` / `order.updated` events are on [[order-state-machine-mutability-and-events]].

## Aspect pages

- [[order-state-machine-mutability-and-events]] — what can be edited in which status, the edit lock, per-order email suppression, archive (orders are not deleted), and the order-side webhook events.

## Related

- [[order-state-machine-mutability-and-events]] — status-gated mutability, edit lock, notifications, delete, webhooks.
- [[cart-vs-order-lifecycle]] — hub.
- [[order]] — Order entity (full attribute table).
- [[order-status-workflow]] — allowed transitions + per-transition events.
- [[order-status-negative-semantics]] — the reversal lock on a committed cancellation / refund.
- [[order-processing-pipeline]] — end-to-end side-effects per lifecycle event.
- [[orders]] — placed-orders list.
- [[orders-details]] — per-order edit hub.
- [[orders-status-change]] — manual status transitions.
- [[orders-history]] — per-order audit log.
- [[orders-add]] — manual order creation (draft orders).
- [[orders-archive]] — archive / unarchive.
- [[orders-notify-customer]] — per-order email suppression toggle.
- [[orders-address-edit]] — address snapshot edits.
- [[orders-invoice]] / [[orders-credit]] / [[orders-receipt]] — accounting documents.
- [[orders-payment-mark-paid]] / [[orders-payment-capture]] / [[orders-payment-refund]] — payment actions.
- [[settings-statuses]] — status taxonomy + customer-notification + counted-statuses.
- [[settings-hooks]] — `order.*` webhook subscriptions.
- [[inventory-tracking]] — stock decrement / re-credit on transitions.
- [[discount-stacking]] — discount usage counting on counted-status orders.
- [[multi-currency]] — currency freeze on the order.
- [[multi-language]] — locale freeze on the order.

## Open Questions

None.
