---
type: concept
nav_path: "Concept → Order status workflow → Auto-transitions"
aliases: ["Auto-promote to completed", "Auto-promotion", "order_complete setting", "Banned IP auto-cancel", "Gateway-driven status", "Draft order", "is_draft", "Order draft state"]
tags: [orders, statuses, auto, draft, gateway, concepts]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 3
---

> Part of [[order-status-workflow]]. See the hub for the other aspects (taxonomy, custom statuses, transitions, side-effects, negative semantics, action gates).

# Order status — auto-transitions

## Definition

Most status changes are merchant-driven, but the platform performs **several automatic transitions** without the merchant clicking anything: **auto-promotion to `completed`** when paid + fulfilled, **banned-IP auto-cancel** on offline-payment orders, **payment-driven moves** (`authorized`, `paid`, `cancelled`, `chargebacked`, `refunded`, `voided`), worked out from the order's payments, the **courier's COD report** that completes a cash-on-delivery order, and the implicit **draft sub-state** (`is_draft = 1`) that admin-placed orders start in.

## Scope

Covered: the five automatic paths above, including the background payment time-out.

Not covered here:

- Merchant-initiated changes — see [[order-status-transitions]].
- What side-effects fire on these auto-transitions — see [[order-status-side-effects]].
- The full taxonomy of statuses involved — see [[order-status-taxonomy]].

## Contrasts

- **Banned-IP auto-cancel vs merchant cancel** — auto-cancel silently sets `notify_customer = 0` and writes the ban description to the admin note; the merchant cancel goes through the normal cascade with `notify_customer` honoured.
- **Payment-driven moves vs merchant moves** — the platform works the order's status out from its payments. `chargebacked` and `voided` come only from there; merchants cannot pick them from the dropdown.
- **Draft sub-state vs status** — `is_draft = 1` is a parallel meta-flag, not one of the 11 statuses.

## Where it applies

Every order's lifecycle runs through at least one of these paths:

### Auto-promotion to `completed`

**Trigger**: `status = paid` AND `status_fulfillment = fulfilled` AND the store setting `order_complete = 1` on [[settings-cart]] (the "Automatic completion of the order" switch, box Order and product quantities).

**Behaviour**: the platform writes `completed` instead of `paid` **in the same save** that recorded "paid + fulfilled". There is no separate status-change event for the promotion, so the merchant sees:

- **ONE** history row on [[orders-history]], reading `completed` — no intermediate `paid` row.
- **ONE** `order.updated` webhook and **ONE** customer email, both for `completed`.

**The fulfilment route is completely silent.** When the order is already `paid` and the merchant adds the fulfilment (generates a waybill, marks it shipped), the promotion is applied as the order is saved with **no status-change event at all**: no history row, no status email, no `order.updated` from the status change. The pill jumps from Paid to Completed because of that fulfilment.

**To disable**: turn OFF "Automatic completion of the order" in [[settings-cart]]; orders then stop at `paid` after fulfilment. A single [[api-orders]] / [[api-order-fulfillment]] call that sets both can likewise land the order in `completed` in one delivery.

### Banned-IP auto-cancel

On every new **offline-payment** order, the platform checks the customer's IP against the `OrderBannedIp` list ([[settings-banned-ip]]). If the IP is on the banned list:

- The order's `notify_customer` is set to `0` (no customer email).
- The ban description / IP is written to the order's admin note.
- The order's status is immediately transitioned to `cancelled`.

Online-payment orders skip the IP-ban check.

### Payment-driven status moves

Each payment update recalculates the order's status from its payments. With several payments, the first match wins, in the order of this table:

| A payment is | The order moves to |
|---------|--------|
| Authorized | `authorized` |
| Captured | `paid` (`completed` when fulfilled and `order_complete` is on) |
| Still open (`initiated`, `requested`, `pending`, `held`) | `pending` |
| Chargebacked | `chargebacked` |
| Refunded | `refunded` |
| Voided | `voided` |
| Declined, cancelled or timed out | `cancelled`. The **payment** keeps its own status (`failed`, `cancelled`, `timeouted`). |

An order already closed as unpaid (`cancelled`, `failed`, `timeouted`, `voided`) is not moved to another unpaid status, so a merchant's cancel stays when a decline or timeout arrives later. A late successful payment, a new attempt, an authorization, a refund or a chargeback still update it. Older orders can still show `failed` or `timeouted`; this calculation no longer produces them.

A payment reported as `failed` (for example a Fibank BNPL result the bank marks as failed) counts as declined, so its order moves to `cancelled`.

These run the same [[order-status-side-effects|side-effect cascade]] as manual changes — stock, discount recount, authorisation release, and invoice / receipt numbers when **Generate Invoice** is Automatic ([[settings-invoicing-activation-modes]]; under Manual no number is assigned) — **but with a significant exception**. On the gateway return / webhook routes the "post" part of the cascade (webhook, customer email, history rows) is deliberately skipped for everything except a **cancellation** and a **recovery** (negative → `paid` / `authorized` / `completed`). A routine `pending → paid` from a gateway therefore leaves **no history row, no customer email and no `order.updated`** — see [[order-status-side-effects]].

The **background time-out** is not on those routes. When a provider's background check closes a still-open payment ([[payment-provider-confirmation]]), the order moves to `cancelled` with the full cascade: a history row, the customer's status email (when `notify_customer` is on) and `order.updated`.

**A changed cart gets its own order.** When the shopper submits again from the same cart with the same total and item count within 3 hours, the checkout goes back to the order that cart already placed — while its payment is still open, or once it is paid — instead of creating a second one. When the cart has changed, a new order is created and the earlier one is not cancelled by that: it stays `pending` until its own payment resolves — a provider with a background time-out closes it as above; otherwise it stays `pending` until the provider reports or the merchant changes it.

Note also that once a merchant has changed the status by hand from the list pill or via JSON-API v2, the order carries a `manual` marker and the platform **stops recomputing its status from payment rows** — gateway events no longer move it. See [[order-status-transitions]].

### Courier COD report

When a courier reports the cash collected for a cash-on-delivery order, the order goes straight to `completed` — see [[orders-sync-cod-status-flip]].

### Draft sub-state (`is_draft`)

Orders created via [[orders-add]] (admin-placed orders) start with a meta-flag `is_draft = 1`. This is **NOT one of the 11 statuses** — it is a parallel sub-state on top of whatever `status` the order has (typically `pending`).

While draft:

- Order is invisible to the customer.
- No confirmation email fires.
- No stock is decremented (regardless of `order_status_for_quantity_decrease`).
- The status pill on [[orders-details]] shows a **"Draft"** badge instead of a status pill.
- The status dropdown shows **only `Cancelled`** as an option — the merchant cannot flip a draft to other statuses directly.

The merchant transitions out of draft by clicking **Create order** on [[orders-details]], which clears `is_draft` and runs the normal post-create pipeline (stock decrement, confirmation email, webhooks). Picking `Cancelled` from the limited dropdown also clears the flag: any status change removes `is_draft`, so the draft becomes an ordinary cancelled order.

## Related

- [[order-status-workflow]] — hub.
- [[settings-cart]] — `order_complete` toggle controlling auto-promotion + `order_status_for_quantity_decrease` for the stock trigger.
- [[settings-banned-ip]] — IP-ban list driving auto-cancel.
- [[orders-sync-cod-status-flip]] — the courier's COD report completing the order.
- [[orders-add]] — admin-placed orders that start as drafts.
- [[orders-details]] — Draft badge + "Create order" button.
- [[orders-history]] — both manual and auto-transition rows appear here.
- [[order-status-transitions]] — merchant-initiated changes.
- [[order-status-side-effects]] — the cascade these auto-transitions run through.
- [[order-status-taxonomy]] — the gateway-driven statuses that get auto-emitted.
- [[api-orders]] / [[api-order-fulfillment]] — API batching that often triggers auto-promotion.

## Open Questions

None.
