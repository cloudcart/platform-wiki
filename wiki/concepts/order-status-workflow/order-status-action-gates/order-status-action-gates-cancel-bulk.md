---
type: concept
nav_path: "Concept → Order status workflow → Action gates → Cancel & bulk actions"
aliases: ["Cancel order gate", "Cancel order not in menu", "Only open orders can be canceled", "Bulk status change", "Mark as completed bulk", "Invalid status bulk", "Отказ на поръчка", "Масова смяна на статус"]
tags: [orders, statuses, gates, cancel, bulk, concepts]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 4
---

> Part of [[order-status-workflow]] — split from [[order-status-action-gates]], which keeps the action-availability table.

# Order status — action gates: cancel and bulk actions

## Definition

Two gates merchants often misread: **Cancel**, which is never refused for stock reasons (stock only hides the one-click menu item, and a skipped restock is silent), and the **bulk action** ribbon, whose endpoint accepts more than the ribbon shows but never the gateway-driven statuses.

## Scope

Covered: Cancel and stock; the real refusals on Cancel; the bulk-action ribbon vs the bulk-status endpoint.

Not covered here: the full action-availability table and worked examples — see [[order-status-action-gates]]; the transitions themselves — see [[order-status-transitions]].

## Contrasts

- **Cancel that restocks vs cancel that doesn't** — Cancel is never refused for stock reasons; but a deleted product / `tracking = no` line is skipped silently, so the cancel succeeds with no stock returned.
- **UI bulk action vs underlying endpoint** — the bulk ribbon exposes only "Mark as completed"; the endpoint behind it accepts the same merchant-pickable set the dropdown shows, and rejects the 5 gateway-driven statuses.

## Where it applies

### Cancel order — not gated by stock

No endpoint checks stock before cancelling. Stock only hides the one-click **Cancel order** menu item, shown for a `pending` order whose lines not yet taken from stock are in stock ([[orders-details-header]]); the status pill still cancels.

What can happen silently is the restock: if the product on the order has been DELETED since the order was placed, or its `tracking` flag has been toggled to `no`, the stock-reverse step is skipped — the cancel succeeds but no stock is added back. See [[inventory-restock]].

The real refusals on Cancel are elsewhere: a `paid` or `completed` order cannot be cancelled (*"Only open orders can be canceled."* — refund it instead), an archived order cannot change status, and an order whose authorised payment is smaller than its total cannot change status at all, cancel included.

### Bulk-action UI vs underlying endpoint

The [[orders]] list's bulk action ribbon prominently shows **Mark as completed**. The bulk-status endpoint behind it validates against the **same merchant-pickable set the dropdown offers** — the 5 gateway-driven statuses (`chargebacked`, `disputed`, `timeouted`, `failed`, `voided`) are rejected with *"Invalid status"*, as is `abandoned` (not a status at all). So:

- Default merchant UI flow → only `completed` is reachable in bulk.
- Scripts / [[api-orders]] integrations → can drive the other merchant-pickable statuses, but not the gateway-owned ones.

Per-order changes for all other statuses currently require [[orders-details]] (the per-order pill) or [[orders-status-change]] (the dedicated flow).

## Related

- [[order-status-action-gates]] — the action-availability table.
- [[order-status-workflow]] — hub.
- [[orders-details-header]] — the one-click **Cancel order** menu item.
- [[inventory-restock]] — stock-restore mechanics referenced by Cancel.
- [[orders]] — the bulk ribbon.
- [[orders-status-change]] — the dedicated status-change flow.
- [[api-orders]] — JSON-API v2 with the same gates applied.

## Open Questions

None.
