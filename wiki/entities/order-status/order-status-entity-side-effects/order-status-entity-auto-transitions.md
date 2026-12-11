---
type: entity
nav_path: "Entity → Order Status → Side-effects → Auto-transitions"
aliases: ["Auto-promotion", "Auto-completion", "Order automatically marked Completed", "Who changed my order to Completed", "Automatic completion of the order setting", "Banned-IP auto-cancel", "Автоматично завършване на поръчка", "Маркирай поръчката като завършена"]
tags: [entity, orders, statuses, auto-transitions]
created: 2026-11-17
updated: 2026-12-11
source_count: 3
---

> Part of [[order-status]] — split from [[order-status-entity-side-effects]], which keeps the cascade order, per-order notification suppression, stock timing and the `manual` marker.

# Order Status — Auto-transitions

## Identity

The status changes the platform makes on its own: auto-promotion to `completed` when an order is `paid` + `fulfilled` and the store setting allows it, how many history rows that writes, and the automatic moves driven by the banned-IP rule and by payment events.

## Aliases

- **Auto-promotion** / **auto-completion** — the `paid + fulfilled + order_complete = 1` rule.
- **Automatic completion of the order** — the [[settings-cart]] toggle behind it.

## Key Attributes

### Auto-promotion to `completed` — the most common merchant question

Setup: [[settings-cart]] → "Automatic completion of the order" switch is ON (the `order_complete` setting). The merchant marks an order `paid` AND marks its fulfillment `fulfilled`. **Result**: the platform auto-promotes the order to `completed` in the same save.

To disable: turn OFF the "Automatic completion of the order" setting. Orders stop at `paid` even after fulfillment.

### Auto-completion writes ONE history row, not two

The promotion is applied **before** the change event fires, so there is no intermediate `paid` state for anything to observe. The merchant sees **one** history row, reading `completed`; subscribers get **one** `order.updated`, carrying `completed`; the customer gets **one** email.

**And when the promotion comes from adding a fulfilment to an already-`paid` order, it is completely silent** — the status is rewritten as the order saves, with no status-change event at all. No history row, no email, no webhook from the status side. This is the usual answer to *"who changed my order to Completed and why is there nothing in the History tab?"*

### Auto-transitions the platform performs

| Trigger | Action |
|---------|--------|
| `status = paid` AND `status_fulfillment = fulfilled` AND store setting `order_complete = 1` | Auto-promote to `completed` in the same save. Fires another history row and another webhook. |
| Order's source IP / email matches a [[settings-banned-ip]] rule | Auto-cancel to `cancelled`. The `notify_customer` flag is set OFF automatically so the customer is not emailed. |
| Payment gateway reports successful capture | Move to `paid`. |
| Payment declined, cancelled or timed out | Move to `cancelled`; the payment keeps its own status. An order already closed as unpaid stays as it is. See [[order-status-auto-transitions]]. |
| Payment provider event reports chargeback / refund | Move to `chargebacked` / `refunded`. |

## Where it appears

- [[settings-cart]] — `order_complete` (auto-promotion).
- [[settings-banned-ip]] — auto-cancel rule.
- [[orders-history]] — the single row written on auto-completion.

## Related

- [[order-status-entity-side-effects]] — the side-effect cascade.
- [[order-status]] — hub.
- [[order-status-auto-transitions]] — concept page on auto-transitions.
- [[order-status-entity-gates-and-bulk]] — the gates and bulk changes.

## Open Questions

None.
