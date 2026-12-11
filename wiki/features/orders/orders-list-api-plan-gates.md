---
type: feature
nav_path: "Orders → List → API access & plan gates"
route_name: admin.orders
route_path: /admin/orders/list
aliases: ["Orders API", "orders_amount", "Orders plan gate", "Orders upsell screen", "orders_revenue", "users_traffic"]
tags: [orders, list, api, plan-gates]
plan_gates: ["orders_amount", "orders_revenue", "users_traffic", "abandoned_orders_info", "new_orders"]
created: 2026-11-17
updated: 2026-12-11
source_count: 13
---

> Part of [[orders]].

# Orders list — API access & plan gates

## Purpose

What integrations can do with orders through JSON-API v2, and the plan features registered against the Orders screens — including why `orders_amount` is cumulative turnover, not an order count, and which gates can actually block the list.

## Where to find it

Sidebar → **Orders** (route `/admin/orders`, name `admin.orders`) and the order detail pages; the API side is [[api-orders]]. A fired gate shows the [[plan-features]] upsell screen.

## What the merchant can do here

Nothing extra — this page explains limits. A numeric gate is extended with a feature pack or lifted with a plan upgrade (below).

## Settings & fields

No settings of its own. The gates are the plan features listed below.

## Business rules

See the two sections below.

## Programmatic access

Orders can be read and (in limited ways) updated via **JSON-API v2** — see [[api-orders]] for endpoint, filters, attributes, and validation. Sub-resources (`order-products`, `order-payment`, `order-shipping`, `order-discount`) are read-only; only `order-fulfillment` is writable. **Orders cannot be created or deleted via the API** — creation is through the storefront checkout or the manual-order flow ([[orders-add]]), and orders are archived rather than deleted ([[orders-archive]]).

API `status` changes run the SAME pipeline as the bulk-action / status-pill flow (status gates, auto-promotion to `completed`, negative-status payment-authorization cancellation, stock decrement/restore, discount-uses recompute, customer email, `order.updated` webhook). The audit log shows "API" as the actor in [[orders-history]]. See [[orders-status-change]], [[order-processing-pipeline]], [[json-api-v2]].

## Plan gates

Gated by plan-features (see [[plan-gates]] / [[plan-vs-feature-pack]] / [[plan-features]]):

- `orders_amount` — **not an order count.** It is the **total money value of every order the store has ever taken**, expressed in the store's currency: the sum of each order's **Total** (the grand total the customer pays, shipping and VAT included as on the order), with no date window. Every order counts from the moment it is recorded — draft, archived, cancelled, refunded and voided ones included; the payment method, whether the money was received, and returns play no part. So an allowance of, say, 50 000 caps *cumulative turnover recorded in the platform*, not orders per month, and because nothing ages out a long-running store creeps toward the cap even in a quiet month. Sandbox stores are exempt (usage reads 0).
- `orders_revenue` — **has no active calculator**: usage always reads 0, so this cap never fires in practice, whatever the plan says. It remains registered on the paths.
- `users_traffic` — numeric: the storefront sessions recorded for the store's main domain for the **previous calendar month** (one stored monthly figure, not the store's own [[analytics]] visits). When no figure is stored for that month, usage reads 0 and the cap does not fire.
- `abandoned_orders_info` — boolean. Populates the dashboard abandoned-orders badge only; does NOT block this list.
- `new_orders` — boolean. Drives the dashboard pending-new-orders tile only; does NOT gate this list.

The gates are registered against the paths `orders` and `orders/details/%`. A numeric gate fires when usage reaches the allowance (used ≥ allowance). When one fires the merchant lands on [[plan-features]] for the per-feature upsell. Only those admin screens (and the single-order read in the admin API, [[plan-gates-every-path-checks]]) are blocked: the storefront checkout keeps taking orders, and no admin screen shows the running `orders_amount` figure.

### Not the six-month turnover of the Terms

`orders_amount` has no date window. The turnover "recalculated every month over the previous 6 months" in the Terms of use ([[terms-of-use-billing-renewal]]) is a separate contractual measure; this gate does not compute it. The numeric gates extend via feature packs ([[plan-vs-feature-pack]]); permanent lift needs a plan upgrade. The boolean dashboard counters are plan-upgrade only.

## Related

- [[orders]] — hub.
- [[orders-details-api-plan-gates]] — the same gates on the order detail page.
- [[api-orders]] — JSON-API v2 endpoint.
- [[json-api-v2]] — API overview + auth + rate limit.
- [[orders-status-change]] — API status changes run the same pipeline.
- [[plan-gates]] / [[plan-vs-feature-pack]] / [[plan-features]] — gate mechanics and upsell.
- [[orders-add]] — the manual-order flow (orders cannot be created via the API).
- [[orders-archive]] — orders are archived, not deleted.

## Open questions

None.
