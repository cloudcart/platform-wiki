---
type: feature
nav_path: "Orders → Details → Header → Status badge"
route_name: admin.orders.details
route_path: /admin/orders/details/:order_id
aliases: ["Order status badge", "Status pill", "Why does my paid order show Fulfilled", "Status pill colours", "Draft status pill", "Missing statuses in pill"]
tags: [orders, order-details, header, status-pill, fulfillment]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 5
---

> Part of [[orders-details]]. Aspect of [[orders-details-header]] (breadcrumb, status pill, toolbar).

# Order details — Status pill & badge rules

## Purpose

How the status chip in the order-details breadcrumb behaves beyond the basic inline change: which statuses its dropdown never offers, what a draft order can pick, why the badge can read **Fulfilled** instead of the real status, and which colour each state gets.

## Where to find it

Top of `/admin/orders/details/<order_id>` — the status chip at the end of the breadcrumb. Clicking it opens the status popover; the full change flow is on [[orders-status-change]].

## What the merchant can do here

Read the order's state from the badge and open the pill to see the real status and the allowed targets. Changing status: [[orders-details-header]] and [[orders-status-change]].

## Settings & fields

No editable fields. The status taxonomy (custom statuses) is on [[settings-statuses]].

## Business rules

### Status pill omits five statuses

The status dropdown surfaced from the breadcrumb pill OMITS five statuses: `chargebacked`, `disputed`, `timeouted`, `failed`, `voided`. The merchant cannot move an order INTO them from this pill: `chargebacked` and `voided` come from payment events, and `failed` and `timeouted` remain on older orders only (a declined or timed-out payment now leaves the order `cancelled`).

### Status pill — draft orders only see "Cancelled"

For orders with `is_draft = 1` AND status != `cancelled`, the pill shows the draft-state badge and the dropdown is filtered to ONLY offer **Cancelled** as a target. Drafts can't transition to paid / completed / etc. via the pill — the merchant must use the **Create order** action on the draft alert first.

### The badge reads "Fulfilled" instead of the order status once the order is fulfilled

A frequent *"why does my paid order say Fulfilled?"* question. Whenever the order's **fulfillment status is `fulfilled`** and its order status is **not** `completed` and **not** `cancelled`, the badge shows the word **Fulfilled** — the fulfillment state, not the order status. A `paid` + fulfilled order therefore displays **Fulfilled**, even though its status is still `paid`. A draft shows **Draft** the same way.

This is display-only substitution: nothing has changed on the order, the status is still `paid`, and the badge keeps the **colour** of the real status (green for `paid`). The same substitution is applied in the **Status** column of the [[orders]] list, so the two surfaces agree. It does **not** apply to customer emails or campaign merge fields — those still print the real status. To read the underlying status, open the pill: the dropdown is built from the real status.

### Status pill colour scheme (verified)

The status badge's CSS class depends on combined state:

- **Completed** → green (`badge-green`).
- **Paid** → green (`badge-green`).
- **Pending** + `status_fulfillment = not_fulfilled` → orange.
- **Pending** + `status_fulfillment = fulfilled` → purple.
- **Cancelled** → red (`badge-red`).
- **Any custom status** → blue (`badge-blue`).
- **Archived** → gray (`badge-gray`).

## Related

- [[orders-details]] — hub.
- [[orders-details-header]] — the rest of the header, including the inline status change.
- [[orders-status-change]] — full status-change flow + per-transition side effects.
- [[orders-status-change-pill]] — the status pill flow.
- [[orders]] — the list's **Status** column applies the same substitution.
- [[settings-statuses]] — status taxonomy.
- [[orders-details-known-issues]] — the by-design catalogue entries for these rules.

## Open questions

None.
