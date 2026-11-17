---
type: concept
nav_path: "Concept → Order status workflow → Side-effects → Stock, discount uses & webhooks"
aliases: ["Stock decrement trigger", "When is stock restored", "Bulk cancel pending orders no stock", "Discount uses counter", "order.updated webhook", "order.created idempotency", "Order webhook events", "Кога се връща наличност", "Брояч на употреби на отстъпка"]
tags: [orders, statuses, side-effects, stock, discounts, webhooks, concepts]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 5
---

> Part of [[order-status-workflow]] — split from [[order-status-side-effects]], which keeps the cascade order and the custom-status participation.

# Order status — side-effects: stock, discount uses and webhook events

## Definition

Three parts of the cascade that merchants most often misread: the actual rule that decides whether stock moves (a decrement setting snapshotted onto each order), the discount `uses` figure (a recount run on two redundant paths), and the full set of order webhook events with what each carries.

## Scope

Covered: the stock rule and its common consequences; the two discount-uses recount paths; `order.created` / `order.updated` / `order.deleted`.

Not covered here: the cascade order itself and custom-status participation — see [[order-status-side-effects]]; the extra rules of the negative statuses — see [[order-status-negative-semantics]].

## Contrasts

- **Counted vs negative statuses** — the discount `uses` figure is a **recount** across every order in a counted status (`paid` / `completed` / `fulfilled` by default), so moving an order into a negative status makes the number fall on the next sync. See [[order-status-negative-semantics]].
- **History row vs webhook payload** — the [[orders-history]] row stores the renamed label / custom status name; the `order.updated` webhook always carries the stable status CODE (or the custom status's generated slug).

## Where it applies

### Stock — the actual rule

Two things decide whether stock moves: the order's fulfillment state, and the decrement setting **snapshotted onto the order when it was placed** (`order_status_for_quantity_decrease` on [[settings-cart]]; new stores are seeded with `pending`). Because it is a snapshot, changing the store setting **never** affects orders that already exist.

Stock is **decremented** when the order is `fulfilled`, or when:

- the order's setting is `paid` and its status is `paid`, `authorized` or `completed`; or
- the order's setting is `pending` and its status is `paid`, `authorized`, `completed` **or** `pending`.

Stock is **never restocked** while the order sits in `paid`, `authorized` or `completed` — the "any status other than the decrementing one gives stock back" mental model is wrong. Restock happens when the order leaves that qualifying set, most commonly into a negative status.

Two consequences merchants hit often: on a `paid`-configured store a `pending` order has **not** decremented anything, so bulk-cancelling old pending orders returns no stock; and a pre-auth order in `authorized` counts as decremented under **both** settings. Per-line tracking prevents double movement — see [[inventory-decrement-timing]] and [[inventory-restock]].

### Discount uses counter — two redundant paths

The discount's `uses` figure is **recounted**, not incremented: the platform re-counts every order attached to that discount whose status is a counted one (`paid`, `completed`, `fulfilled` by default). That recount runs twice — inline on the status change, plus a **delayed resync queued ~10 seconds later** as a fallback (it retries on duplicate-key conflicts). The fallback runs whether or not the inline path succeeded, which is also why the counter stays correct on gateway paths where the post block is skipped. Leaving a counted status makes the next recount drop the order, so the per-customer cap reopens.

### Webhook events — the full set

Three platform-wide order webhook events are emitted ([[settings-hooks]]):

| Event | When |
|-------|------|
| `order.created` | First persist of a new order (after draft confirmation if applicable — see [[order-status-auto-transitions]]). |
| `order.updated` | Any subsequent edit — status change, address edit, payment confirmation, line-item change, archive toggle, etc. **A status transition emits exactly one `order.updated`** — including one that auto-promotes to `completed`, because the promotion happens before the event fires. |
| `order.deleted` | Permanent delete (NOT fired on archive). |

The payload carries the status CODE (`pending`, `paid`, etc.) regardless of label customisations — integrations sync on stable codes. `order.created` carries a **24-hour idempotency guard**, so a retried or re-dispatched creation cannot deliver it twice for the same order.

## Related

- [[order-status-side-effects]] — the cascade fired by every status change.
- [[order-status-workflow]] — hub.
- [[settings-cart]] — `order_status_for_quantity_decrease` (stock trigger).
- [[inventory-decrement-timing]] — the stock-decrement step in detail.
- [[inventory-restock]] — the stock-restore step in detail.
- [[marketing-discounts]] — the `uses` figure.
- [[settings-hooks]] — webhook subscriptions.
- [[order-status-auto-transitions]] — draft confirmation before `order.created`.

## Open Questions

None.
