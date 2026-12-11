---
type: concept
nav_path: "Concept → Cart vs Order lifecycle → Order state machine → Mutability & order events"
aliases: ["Status-gated mutability", "What can I edit in this order status", "Order lock on edit", "Order is opened from", "lock_orders_time", "notify_customer", "Order delete", "Order webhooks", "Редакция на поръчка според статуса", "Заключена поръчка за редакция"]
tags: [cart, order, lifecycle, state-machine, mutability, webhooks, concepts]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 3
---

> Part of [[cart-vs-order-lifecycle]] — split from [[order-state-machine]], which covers the 11 canonical states and custom-status slugs.

# Order state machine — Mutability, edit lock, notifications, archive & webhooks

## Definition

The controls that sit on top of an [[order|Order]]'s status: which edits each status allows, the 7-minute edit lock between admins, the per-order customer-email suppression flag, why orders are archived rather than deleted, and the order-side webhook events.

## Scope

Covered: the status-gated mutability table; lock-on-edit (`lock_orders_time`) and the store-owner bypass; per-order `notify_customer` suppression; archive as the only removal; `order.created` / `order.updated`.

Not covered here: the 11 canonical states, the `is_draft` flag and custom-status slugs — see [[order-state-machine]]; the reversal lock on a committed cancellation / refund — see [[order-status-negative-semantics]]; allowed transitions — see [[order-status-workflow]].

## Contrasts

- **Delete vs archive**: an order cannot be deleted — not from the order page, the list or the API. Archive (`date_archived`) is the only removal, fully reversible via [[orders-archive]].
- **Status-gated mutability vs edit lock** — the status table decides WHICH edits are possible at all; the edit lock only decides WHO may save while another admin has the order open.

## Where it applies

**Status-gated mutability.** Most order edits are gated by `status`:

| Action | Allowed status |
|--------|----------------|
| Edit line items (add / remove / change quantities) | `pending`, `paid`, `authorized`, and only while the order has no invoice number |
| Edit shipping / billing address | Shipping: until the order is `completed` or fulfilled. Billing: also blocked once an invoice number exists — see [[orders-details-addresses]] |
| Cancel order | Any status except `paid` / `completed`; not gated by stock |
| Mark as paid manually | Gated by the **payment**: an offline method (cash on delivery, bank transfer…) whose payment is still `requested` / `pending` — see [[orders-payment-mark-paid]] |
| Capture pre-auth | `authorized` |
| Refund | Gated by the **payment** status (`completed`), the provider's refund support and the staff grant — see [[orders-payment-refund-visibility]] |
| Mark as completed | `paid` **or** `status_fulfillment = fulfilled` — either is enough |
| Issue invoice | Order is `paid` / `completed`, fulfilled, or digital-only, with invoicing on — see [[orders-invoice-single-eligibility]] |
| Issue credit note | Per return, once an invoice number exists; the whole-order note also needs `cancelled` / `refunded` — see [[orders-credit-eligibility]] |
| Archive | Any |

The gates above check the order's status value; a custom status is its own status value — see [[order-status-custom]].

**Order lock-on-edit — 7-minute soft TTL.** When an admin opens an order for edit on [[orders-details]], the lock records that admin's username. Others opening it within **7 minutes** (the `lock_orders_time` setting, default 7) see *"Order is opened from `<user>`"*. The lock auto-expires after 7 minutes of inactivity. Store owners bypass it. Reads are not blocked — only saves fail.

**Per-order notification suppression.** Each order has a `notify_customer` flag. When ON (default), the customer is emailed on every status change — using the single status-change template shared by all statuses, subject also to that template's own active flag (the store-wide `customer_email_notifications` switch is not checked). There is no per-status notification toggle. When OFF, all future automated emails on this order are suppressed — useful for opt-out customers and fraud cases. Toggling the flag sends nothing on its own, and choosing the status the order already has is not a change, so it sends nothing either. The merchant flips it in [[orders-notify-customer]]; there is no storefront opt-back-in (the account-wide marketing-consent flag is a separate switch on the [[customer]] record).

**Orders are not deleted.** There is no delete action on the order details page, no bulk delete on the list, and the API refuses `DELETE` on orders. The way to take an order out of the working list is **archive** (`date_archived`), which keeps all its data and is fully reversible via [[orders-archive]].

**Order-side webhook events.** Fired via [[settings-hooks]]:

| Event | When |
|-------|------|
| `order.created` | A new order is persisted (post-cart-submission or post-draft-confirmation). |
| `order.updated` | The order is edited — status, address, payment confirmation, or line items. |

`order.deleted` is not offered in the webhook event list — see [[settings-hooks-events]].

There are no cart webhook events ([[cart-state-machine]]). Draft orders bypass `order.created` until the merchant clicks **Create order** — see [[cart-to-order-handoff]] for the event sequence.

## Related

- [[order-state-machine]] — the 11 canonical states this mutability is gated on.
- [[cart-vs-order-lifecycle]] — hub.
- [[cart-to-order-handoff]] — the draft-order `order.created` event sequence.
- [[cart-state-machine]] — cart-side events.
- [[orders-details]] — per-order edit hub (edit lock).
- [[orders-archive]] — archive / unarchive.
- [[orders-notify-customer]] — per-order email suppression toggle.
- [[customer]] — the separate account-wide marketing-consent flag.
- [[settings-hooks]] — `order.*` webhook subscriptions.

## Open Questions

None.
