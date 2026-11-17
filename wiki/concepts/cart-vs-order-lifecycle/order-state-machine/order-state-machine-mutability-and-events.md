---
type: concept
nav_path: "Concept → Cart vs Order lifecycle → Order state machine → Mutability & order events"
aliases: ["Status-gated mutability", "What can I edit in this order status", "Order lock on edit", "Order is opened from", "lock_orders_time", "notify_customer", "Order hard delete", "Order webhooks", "Редакция на поръчка според статуса", "Заключена поръчка за редакция"]
tags: [cart, order, lifecycle, state-machine, mutability, webhooks, concepts]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 3
---

> Part of [[cart-vs-order-lifecycle]] — split from [[order-state-machine]], which covers the 11 canonical states and custom-status slugs.

# Order state machine — Mutability, edit lock, notifications, delete & webhooks

## Definition

The controls that sit on top of an [[order|Order]]'s status: which edits each status allows, the 7-minute edit lock between admins, the per-order customer-email suppression flag, the hard (cascading) delete, and the order-side webhook events.

## Scope

Covered: the status-gated mutability table; lock-on-edit (`lock_orders_time`) and the store-owner bypass; per-order `notify_customer` suppression; hard delete vs archive; `order.created` / `order.updated` / `order.deleted`.

Not covered here: the 11 canonical states, the `is_draft` flag and custom-status slugs — see [[order-state-machine]]; the reversal lock on a committed cancellation / refund — see [[order-status-negative-semantics]]; allowed transitions — see [[order-status-workflow]].

## Contrasts

- **Order soft-delete vs archive**: the order has no soft-delete / `deleted_at` — deletion is a hard cascade. The default cleanup pattern is archive (`date_archived`), fully reversible via [[orders-archive]].
- **Status-gated mutability vs edit lock** — the status table decides WHICH edits are possible at all; the edit lock only decides WHO may save while another admin has the order open.

## Where it applies

**Status-gated mutability.** Most order edits are gated by `status`:

| Action | Allowed status |
|--------|----------------|
| Edit line items (add / remove / change quantities) | `pending`, `paid`, `authorized` |
| Edit shipping / billing address | `pending`, `paid`, `authorized` (limited even then) |
| Cancel order | Any status except `paid` / `completed`; not gated by stock |
| Mark as paid manually | `pending` |
| Capture pre-auth | `authorized` |
| Refund | `paid`, `completed` (gated by the provider's refund API) |
| Mark as completed | `paid` **or** `status_fulfillment = fulfilled` — either is enough |
| Issue invoice | Any except `cancelled` / `failed` / `voided` |
| Issue credit note | `cancelled`, `refunded` + invoice exists |
| Archive | Any |
| Delete | Any (one-at-a-time from [[orders-details]]) |

The gates above check the underlying canonical status, not the merchant's custom sub-labels.

**Order lock-on-edit — 7-minute soft TTL.** When an admin opens an order for edit on [[orders-details]], the lock records that admin's username. Others opening it within **7 minutes** (the `lock_orders_time` setting, default 7) see *"Order is opened from `<user>`"*. The lock auto-expires after 7 minutes of inactivity. Store owners bypass it. Reads are not blocked — only saves fail.

**Per-order notification suppression.** Each order has a `notify_customer` flag. When ON (default), the customer is emailed on every status change — using the single status-change template shared by all statuses, subject also to that template's own active flag and the store-wide `customer_email_notifications` switch. There is no per-status notification toggle. When OFF, all future automated emails on this order are suppressed — useful for opt-out customers and fraud cases. Toggling the flag sends nothing on its own; to re-fire an email, re-apply the status. The merchant flips it in [[orders-notify-customer]]; there is no storefront opt-back-in (the account-wide marketing-consent flag is a separate switch on the [[customer]] record).

**Order soft-delete does NOT exist.** There is no `deleted_at`; deletion is a **hard delete** that cascades to all child records (line items, payments, discounts, fulfillment, history, meta, taxes, totals). The `order.deleted` webhook fires BEFORE the cascade, so the integration receives the final state. The default cleanup pattern is **archive** (`date_archived`), fully reversible via [[orders-archive]].

**Order-side webhook events.** Fired via [[settings-hooks]]:

| Event | When |
|-------|------|
| `order.created` | A new order is persisted (post-cart-submission or post-draft-confirmation). |
| `order.updated` | The order is edited — status, address, payment confirmation, or line items. |
| `order.deleted` | The order is permanently deleted (NOT fired on archive). |

For cart-side events (`cart.created`, `cart.updated`) see [[cart-state-machine]]. Draft orders bypass `order.created` until the merchant clicks **Create order** — see [[cart-to-order-handoff]] for the event sequence.

## Related

- [[order-state-machine]] — the 11 canonical states this mutability is gated on.
- [[cart-vs-order-lifecycle]] — hub.
- [[cart-to-order-handoff]] — the draft-order `order.created` event sequence.
- [[cart-state-machine]] — cart-side events.
- [[orders-details]] — per-order edit hub (edit lock, delete).
- [[orders-archive]] — archive / unarchive.
- [[orders-notify-customer]] — per-order email suppression toggle.
- [[customer]] — the separate account-wide marketing-consent flag.
- [[settings-hooks]] — `order.*` webhook subscriptions.

## Open Questions

None.
