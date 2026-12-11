---
type: feature
nav_path: "Orders → Details → Shipping → Fulfilment state"
route_name: admin.orders.details
route_path: /admin/orders/details/:order_id
aliases: ["Per-line fulfillment badge", "Ready for pack", "Fulfillment popover", "Order un-fulfilled after cancel", "Why does my paid order show Fulfilled", "Mark as completed and fulfilment"]
tags: [orders, order-details, shipping, fulfillment, status-badge]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 5
---

> Part of [[orders-details]]. Aspect of [[orders-details-shipping]] (the Shipping row).

# Order details — Fulfilment state

## Purpose

How the order's fulfilment state shows and changes on the details page: the per-line badges, the read-only per-line popover, the automatic reset when a fulfilled order is cancelled, the **Fulfilled** status badge, and how fulfilment relates to **Mark as completed**.

## Where to find it

Main column of `/admin/orders/details/<order_id>`, below the **Payment** row — the single **Shipping** row. It is hidden entirely for digital-only orders. On a draft order the row shows the shipping-method dropdown (how the courier is chosen for the draft) but no buttons; they appear once the draft is committed ([[orders-details-shipping-provider-change]]).

## What the merchant can do here

Per-line fulfilment state is shown as a **badge on each line of the products table**; clicking a fulfilled badge opens the info popover. Fulfilment is created by **Fulfill products** and removed by **Mark as unfulfilled** (see [[orders-details-shipping]]).

## Settings & fields

No editable fields — the badges read each line's fulfilment record.

## Business rules

### Per-line fulfillment badge states

Each line in the products table carries a fulfillment badge with three possible states:

- **Not fulfilled** (red) — the line has not been dispatched yet.
- **Fulfilled** (green) — the line has a fulfillment record; clicking it opens the read-only popover (below).
- **Ready for pack** (blue) — a pack-prep state shown when the line's `terminal_for_pack` count matches the ordered quantity (set by the warehouse / terminal pack flow), i.e. the line is staged for packing but the waybill/fulfillment isn't generated yet.

### Per-product fulfillment popover — info only

Clicking the "fulfilled" badge on a line opens a small modal showing the fulfilment details for ONE specific line. It is a **read-only info modal** — there are no partial-fulfilment controls anywhere on the order detail page. Fulfilment is created by **Fulfill products** (the whole shipment) and removed by **Mark as unfulfilled** — or, for a shipping method without a courier integration, by picking **Fulfilled** / **Not fulfilled** in the order's status menu; there is **no "Mark as fulfilled" button and no "generate per-product fulfillments" action** on this screen. Merchants who need per-line dispatch use a warehouse app (see [[fulfillment-and-warehouse]]).

### Cancellation reverses fulfilment

When the merchant moves an order to a negative status (cancelled / refunded / failed / voided / chargebacked / disputed / timeouted) AND it was previously fulfilled, the platform automatically resets `status_fulfillment = not_fulfilled`. So cancelling a fulfilled order makes it appear "un-fulfilled" in the system. The waybill tracking number is preserved but the row marks the order as un-fulfilled. This is the automatic counterpart to the manual **Mark as unfulfilled** button.

### Being fulfilled changes what the status badge SAYS

While the order is fulfilled and its status is neither `completed` nor `cancelled`, the status badge on this page and in the [[orders]] list reads **Fulfilled** rather than the order's real status — a paid, dispatched order therefore shows *Fulfilled*, not *Paid*. See [[orders-details-header]].

### Mark as completed and fulfilment

The one-click **Mark as completed** action (header 3-dot menu) shows only when `status == paid` AND `status_fulfillment == fulfilled` — see [[orders-details-header]]. The status change needs only one of the two ([[orders-status-change-transition-rules]]).

## Related

- [[orders-details]] — hub.
- [[orders-details-shipping]] — the Shipping row.
- [[orders-details-header]] — the "Fulfilled" status badge and **Mark as completed**.
- [[orders-status-change-transition-rules]] — what the Completed transition requires.
- [[fulfillment-and-warehouse]] — the fulfilment model + apps that do per-line dispatch.
- [[orders]] — the list's status column.

## Open questions

None.
