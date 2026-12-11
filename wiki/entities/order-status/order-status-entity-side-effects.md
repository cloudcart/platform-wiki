---
type: entity
nav_path: "Entity → Order Status → Side-effects"
aliases: ["Order Status side-effects", "Status change side-effects", "Status change order of operations", "Bulk status change", "Auto-promotion"]
tags: [entity, orders, statuses, side-effects, auto-transitions]
created: 2026-06-10
updated: 2026-11-18
source_count: 3
---

> Part of [[order-status]]. See the hub for the other aspects (canonical values, relationships, custom statuses, API access, edge cases).

# Order Status — Side-effects on transition

## Identity

When the merchant changes an Order Status (single or bulk), the platform fires a **deterministic cascade** of side-effects in a fixed order. This aspect documents that order, the auto-promotion to `completed`, hard gates that block transitions, and bulk-operation semantics.

## Aliases

- **Status change cascade** / **firing order** — the side-effect pipeline.
- **Auto-promotion** / **auto-completion** — the `paid + fulfilled + order_complete = 1` rule.
- **Hard gates** — transitions the platform rejects with an error message.
- **Bulk status change** — the [[orders]] list action.

## Key Attributes

### Side-effects of a status change (in order)

When the merchant changes a status (single or bulk), the platform fires in this order:

1. **Stock decrement / restore.** Decided by the order's fulfillment state plus the decrement setting **snapshotted onto the order at placement** (`order_status_for_quantity_decrease`; new stores are seeded with `pending`). Decrement applies when the order is `fulfilled`, or when its setting is `paid` and its status is `paid` / `authorized` / `completed`, or when its setting is `pending` and its status is any of those plus `pending`. Restore never happens while the order sits in `paid` / `authorized` / `completed`. See [[inventory-decrement-timing]] + [[inventory-restock]].
2. **Invoice number + receipt number issued** — on every status change, provided an invoicing provider is active on [[settings-invoicing]].
3. **Customer lifetime-spend recomputation queued.**
4. **The "post" block — webhook, then customer email, then history rows.** `order.updated` goes to every endpoint subscribed in [[settings-hooks]] carrying the stable status CODE (see [[order-status-entity-api-access]]); then the single status-change customer email is queued when the order's `notify_customer` flag and the template's own active flag both allow it (the store-wide `customer_email_notifications` switch is not checked) (the store's own copy of that notification rides inside this same step); then two [[orders-history]] rows — a typed action row (`order_paid`, `order_cancelled`, `order_custom_status`, …) and a previous → new row. **This whole block is skipped on the payment-gateway return / webhook paths**, except for cancellations and for a negative → positive recovery.
5. **Discount uses recounted** — inline plus a resync queued ~10 s later.
6. **Payment authorisation released at the gateway** — negative statuses only.
7. **System return auto-recorded** — `cancelled` / `refunded` only, and only on a committed sale; the reversal lock follows it. See [[order-status-entity-edge-cases]].

Auto-promotion to `completed` is not a step in this list — it is applied to the order **before** the change event fires, so the whole cascade above simply runs once with `completed` as the new status.

### Aspect pages

- [[order-status-entity-auto-transitions]] — auto-promotion to `completed` (`order_complete` setting), why it writes one history row (or none, when a fulfilment completes a `paid` order), and the other automatic transitions (banned-IP cancel, gateway capture / decline / chargeback / refund).
- [[order-status-entity-gates-and-bulk]] — the hard gates that refuse a transition (archived, shipping-integration lock, `completed` / `cancelled` gates, reversal lock, under-authorised order, drafts), bulk status change (`completed` only, all-or-nothing), and the N-emails-for-N-orders gotcha.

### Customer notification can be suppressed per-order

Each order has a `notify_customer` flag (default ON), toggled via [[orders-notify-customer]]. When OFF, all future automated emails on this order are suppressed (across all status types). Useful for B2B / wholesale customers or test orders.

### Stock-decrement timing edge case

`order_status_for_quantity_decrease` on [[settings-cart]] picks which statuses count as "stock is out" (new stores are seeded with `pending`). Its value is **snapshotted onto each order when the order is placed**, so changing the store setting never affects orders that already exist — not just "no retroactive adjustment", but no effect at all on their future transitions either. Only orders placed after the change follow the new rule.

### The `manual` marker freezes gateway-driven status updates

Changing status from the [[orders]] list status pill, or through JSON-API v2, marks the order as manually managed. The platform then **stops recomputing its status from payment rows** — permanently. A gateway webhook arriving later still updates the payment but no longer moves the order.

## Where it appears

- [[orders-status-change]] — the per-order + bulk status-change flow.
- [[orders-details]] — the status pill fires the cascade on each change.
- [[orders-history]] — captures the two rows written in the post block.
- [[settings-cart]] — `order_complete` (auto-promotion) + `order_status_for_quantity_decrease` (stock).
- [[settings-statuses]] — status taxonomy (names only; no notification settings).
- [[marketing-omnichannel-mails-list]] — the status-change email template and its active flag.
- [[settings-invoicing]] — invoicing provider gating the invoice / receipt numbers.
- [[settings-hooks]] — webhook subscriptions.
- [[settings-banned-ip]] — auto-cancel rule.

## Related

- [[order-status-entity-auto-transitions]] / [[order-status-entity-gates-and-bulk]] — auto-transitions, hard gates and bulk changes in detail.
- [[order-status]] — hub.
- [[order-status-entity-canonical-values]] — values the cascade transitions between.
- [[order-status-entity-edge-cases]] — additional negative-status side-effects (fulfillment reset, auth release).
- [[order-status-side-effects]] — sibling concept page in the workflow cluster.
- [[order-status-auto-transitions]] — concept page on auto-transitions.
- [[order-processing-pipeline]] — the full pipeline this cascade is embedded in.

## Open Questions

None.
