---
type: concept
nav_path: "Concept → Order status workflow → Transitions → Transition paths"
aliases: ["Manual status change", "Bulk status change", "API status change", "Status pill", "manual flag order", "Gateway stopped updating order status", "Ръчна смяна на статус", "Масова смяна на статус", "Смяна на статус през API"]
tags: [orders, statuses, transitions, bulk, api, concepts]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 3
---

> Part of [[order-status-workflow]] — split from [[order-status-transitions]], which keeps the dropdown-vs-full-list rule and the rename guarantee.

# Order status — transitions: the three paths and the manual flag

## Definition

The three ways an order's status is changed by hand or by an integration — the per-order status pill, the bulk action from the list, and JSON-API v2 — all running the same validate-then-apply pipeline, and the `manual` marker that, once set, stops the platform from recomputing the status from payment rows.

## Scope

Covered: manual single-order changes; bulk changes; JSON-API v2 changes (settable subset, acting party, the single history row on auto-promotion); the `manual` flag.

Not covered here: the dropdown subset and status renames — see [[order-status-transitions]]; automatic transitions — see [[order-status-auto-transitions]]; what fires after a transition — see [[order-status-side-effects]].

## Contrasts

- **Manual single-order vs bulk vs JSON-API v2** — three entry points, same validate-then-apply pipeline. The bulk UI ribbon defaults to "Mark as completed"; the endpoint behind it accepts only the same merchant-pickable set the dropdown offers, not "any status".
- **Manual status vs gateway-driven status** — once the `manual` marker is set, a later gateway webhook updates the payment row but no longer moves the order.

## Where it applies

### The three transition paths

#### Manual — single order

The merchant opens [[orders-details]] and clicks the status pill in the breadcrumb. A dropdown opens with the merchant-pickable statuses (see [[order-status-transitions#Dropdown vs full status list]]). Picking a target status submits the change immediately and fires the full side-effect cascade ([[order-status-side-effects]]). The dedicated single-order change endpoint is [[orders-status-change]].

#### Bulk — multiple orders

From the [[orders]] list, the merchant selects multiple orders, opens the bulk action ribbon, and triggers a status change. The UI ribbon prominently shows **Mark as completed** as the default bulk action. The bulk-status endpoint behind it validates the requested status against the **same merchant-pickable set the dropdown shows** — so a script can bulk-transition to `paid` / `cancelled` / `refunded` / `authorized` / `pending` / a custom status, but the 5 gateway-driven statuses are rejected with *"Invalid status"* before anything is touched. Per-order changes for all other statuses currently require [[orders-details]].

#### Programmatic — JSON-API v2

The same [[orders-status-change]] pipeline runs when status is changed through [[api-orders]]. There is **no fast path** or side-effect-skipping mode for API-driven mutations; every status change runs through the same validate-then-apply pipeline regardless of source.

**API-settable subset**: the same 6 merchant-pickable statuses (positive 4 + `cancelled` + `refunded`) plus any custom statuses. The other 5 (`chargebacked`, `disputed`, `timeouted`, `failed`, `voided`) are NOT directly settable via the API. See [[order-status-auto-transitions]] for what payments produce.

**Acting party**: when a status change is initiated through JSON-API v2, the resulting [[orders-history]] entry stores `api2` in its namespace field, which renders as **"API"** in the audit timeline. All other side-effects (webhook payload, customer notification, stock effects, discount-uses recount, fulfillment reset, auto-created return, auto-promotion) fire identically.

**Every JSON-API v2 status PATCH also sets the order's `manual` flag** — see "The `manual` flag" below. The same is true of the status pill on the [[orders]] list.

Because API clients often batch status + fulfillment changes (creating a fulfillment via [[api-order-fulfillment]] simultaneously sets `status_fulfillment = fulfilled` and may trigger payment capture for two-phase providers), an order can land in `completed` after a single API call — but the promotion happens *before* the change event fires, so it produces **one** history row and **one** `order.updated`, showing `completed`. See [[order-status-auto-transitions]].

### The `manual` flag — why the gateway stops moving the order

The status pill on the [[orders]] list and every JSON-API v2 status PATCH set a `manual` marker on the order. From that point on the platform **stops recomputing the order's status from its payment rows**, permanently. A gateway webhook arriving afterwards still updates the payment row, but no longer drags the order's status with it.

That is usually what the merchant wants (their manual decision sticks), but it explains a common report: *"I set this order to Paid by hand, then the customer actually paid online, and the order never moved."* Once flagged, only another manual change moves the status.

### `abandoned` is a flag, not a transition

`abandoned` is never an order status. The order carries an `abandoned` flag copied from its cart when the order is placed: it is set when the cart was brought back through the abandoned-cart e-mail's restore link ([[abandoned-cart-recovery]]). It appears in the `order.updated` webhook payload and in analytics. Because it is not a status, it is never reached by any of the three paths above and writes no history row; the history action `order_abandoned` exists in the code list ([[orders-history-action-codes]]) but nothing records it.

## Related

- [[order-status-transitions]] — parent page.
- [[order-status-workflow]] — hub.
- [[orders-status-change]] — the single + bulk change flow.
- [[orders-details]] — per-order status pill.
- [[orders]] — list with bulk action and the status pill that sets `manual`.
- [[api-orders]] — JSON-API v2 endpoint.
- [[api-order-fulfillment]] — fulfillment created through the API.
- [[orders-history]] — the "API" acting party.

## Open Questions

None.
