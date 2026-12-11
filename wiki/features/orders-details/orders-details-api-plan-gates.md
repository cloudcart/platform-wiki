---
type: feature
nav_path: "Orders → Order details → API access & plan gates"
route_name: admin.orders.details
route_path: /admin/orders/details/:order_id
aliases: ["Order details API", "Order details plan gate", "orders_amount gate", "Order detail upsell screen", "Order details programmatic access"]
tags: [orders, details, api, plan-gates]
plan_gates: ["orders_amount", "orders_revenue", "users_traffic"]
created: 2026-11-17
updated: 2026-12-11
source_count: 23
---

> Part of [[orders-details]].

# Order details — API access & plan gates

## Purpose

What an integration can do with an order through the API compared with the order-details page, and which plan gates can stop the merchant from opening an order's detail page.

## Where to find it

From [[orders]] → click any order row → opens `/admin/orders/details/<order_id>`. Route name: `admin.orders.details`. The API side is [[api-orders]].

## What the merchant can do here

Nothing extra — this page explains limits. Rich actions stay on [[orders-details]]; a fired gate shows the [[plan-features]] upsell screen.

## Settings & fields

No settings of its own. The gates are the plan features listed below.

## Business rules

See the two sections below.

## Programmatic access

The full order resource is exposed via **JSON-API v2** — see [[api-orders]] for the canonical endpoint and the related sub-resources ([[api-order-products]], [[api-order-payment]], [[api-order-shipping]], [[api-order-discount]], [[api-order-shipping-address]], [[api-order-billing-address]], [[api-order-fulfillment]], [[api-order-tax]], [[api-order-total]]).

**Read-mostly.** Most sub-resources are READ-ONLY. The merchant can PATCH a small set of order-level attributes (`status`, `note`, `notify_customer` flag) and create / edit `order-fulfillment` records — but rich actions (refund, capture, mark-paid, manual confirm, invoice / credit-note generation, address edit, line CRUD, discount add / delete, waybill generate / remove) are admin-panel-only. Changing `status` via the API runs the SAME pipeline as the status pill — audit row is written with `api2` namespace. See [[json-api-v2]].

## Plan gates

Three numeric plan-features are registered against the path `orders/details/%`: `orders_amount`, `orders_revenue`, `users_traffic`. When one fires, the merchant lands on the [[plan-features]] upsell screen instead of the order detail. Gates extend via feature packs ([[plan-vs-feature-pack]]).

In practice only two of them can fire. `orders_amount` is **not** an order count — it is the **all-time sum of every order's total, in the store's currency** (see [[orders-list-api-plan-gates]] for which orders and amounts count), and `orders_revenue` has no active calculator at all, so it always reads 0 and never blocks. `users_traffic` reads the storefront sessions stored for the previous calendar month. The storefront checkout is not blocked by any of them.

Beyond the page-level path restriction: the **payment capture** flow is gated by `authorize_payment` (see [[orders-payment-capture]]) and the **invoice flows** require the `invoices` access gate (see [[orders-invoice]]).

## Related

- [[orders-details]] — hub.
- [[api-orders]] — JSON-API v2 endpoint (read + limited PATCH).
- [[json-api-v2]] — API overview.
- [[order-entity-api-access]] — the order entity's API surface: read + limited mutation, forbidden operations.
- [[plan-features]] — the upsell screen a fired gate shows.
- [[plan-vs-feature-pack]] — how gates extend.
- [[orders-list-api-plan-gates]] — the full explanation of `orders_amount` and `users_traffic`.
- [[orders-payment-capture]] — `authorize_payment` gate.
- [[orders-invoice]] — `invoices` access gate.

## Open questions

None.
