---
type: feature
nav_path: "Marketing → Cross Sell & UpSell → Filters & limits"
route_name: admin.cross_sell.diagram
route_path: /admin/marketing/cross-sell/diagram/{id?}
aliases: ["Cross-Sell hide filters", "Cross-Sell hide cart products", "Cross-Sell hide out of stock", "Cross-Sell products limit", "Cross-Sell max user views", "Cross-Sell product settings"]
tags: [marketing, cross-sell, filters, limits, product-settings]
plan_gates: ["cross_sells"]
created: 2026-06-10
updated: 2026-12-11
source_count: 3
---

> Part of [[marketing-cross-sell]]. See the hub for the other aspects (offer form, trigger events, display modes & discounts, view tracking, engine comparison).

# Cross-Sell — filters & limits

## Purpose

These settings shape **which** products from the offer's action set actually appear, **how many** show, and **how often** a customer sees the offer. They sit on the **Products and Rules** tab of the [[cross-sell-offer-form]]: the **Product settings** box, plus **Number of offers** in **Conditions for display**. They're the merchant's tools against suggesting irrelevant products and against popup fatigue.

## Where to find it

Sidebar → Marketing → **Cross Sell & UpSell** → open or create an offer → **Products and Rules** tab → **Product settings** box (hide filters, max views) and **Conditions for display** box (**Number of offers**).

## What the merchant can do here

### Hide filters (Product settings)

- **Hide products which are out of stock** (`cross_sell[hide_out_of_stock]`) — don't suggest products that are out of stock.
- **Hide products which are already in cart** (`cross_sell[hide_cart_products]`) — don't suggest products already in the cart.
- (`hide_viewed` — "don't re-suggest products the customer already viewed" — is commented out in the current template and **not exposed** to merchants.)

### Max views (Product settings)

- **Max views from customer** (`cross_sell[max_user_views]`, integer min 0) — caps how many times one customer sees this offer. **`0` = unlimited** (see Business rules), NOT zero views.

### Number of offers (Conditions for display)

- **Number of offers** (`cross_sell[products_limit]`) — how many offered products are taken each time the offer fires: **1, 2, 3, 4, 5, 6, 8 or 10**.

## Settings & fields

| Field | Key | Notes |
|---|---|---|
| Hide products which are out of stock | `cross_sell[hide_out_of_stock]` | filters out-of-stock at render |
| Hide products which are already in cart | `cross_sell[hide_cart_products]` | `NOT IN` against current cart items |
| Max views from customer | `cross_sell[max_user_views]` | integer min 0; `0`/blank = unlimited |
| Number of offers | `cross_sell[products_limit]` | 1–6, 8, 10 |

## Business rules

### Hide filters apply per page-load

Both hide filters are evaluated **at render time**, so the offered set adapts dynamically as the customer's cart changes:
- **`hide_cart_products`** — when ON, products already in the cart are filtered OUT of the suggested set via a SQL `NOT IN` against the current cart's items.
- **`hide_out_of_stock`** — when ON, out-of-stock products are filtered out at evaluation time. A product that does not track stock, or that keeps selling at 0 stock, counts as in stock. When OFF, out-of-stock products are offered like any other.

### At most 10 offers per firing

The **Number of offers** list stops at 10; no plan changes this. With **Add matched to cart**, it is also how many products one firing adds.

### `max_user_views = 0` means unlimited (NOT zero)

Setting Max user views to `0` is interpreted as **"no limit"** — the popup keeps firing for that customer for the lifetime of the view cookie. Validation enforces `integer|min:0`; blank or non-numeric values are persisted as `null` (same effect — unlimited). The view-cap enforcement mechanism (the cookie) is documented on [[cross-sell-view-tracking]].

### Auto-add turns both hide filters on

When the display type is **Add matched to cart** ([[cross-sell-display-discounts]]), saving the offer turns both hide filters on, whatever was ticked. A product already in the cart is therefore never added again: each firing adds one unit of each offered product not yet in the cart. If the shopper removes an added product, a later firing of the event adds it again.

### Which offered products can be shown

An offered product is shown only if it is active and within its publish dates. Products marked **Hidden** in the catalog can be offered and auto-added like any other. Bundles, wallet top-ups and gift cards are never offered. On top of that come the offer's own filters above. Up to the products limit is taken, in a random order on each load. If no offered product passes, the offer shows nothing.

### `hide_viewed` is not available

The third hide filter (`hide_viewed`) is commented out in the current template. Merchants cannot suppress products the customer already viewed.

## Related

- [[marketing-cross-sell]] — hub.
- [[cross-sell-offer-form]] — the form; the Products and Rules tab hosts these fields.
- [[cross-sell-display-discounts]] — the auto-add display type and the Conditions for display box.
- [[cross-sell-view-tracking]] — how the `max_user_views` cap is enforced (cookie).
- [[inventory-in-stock-badge]] — the out-of-stock state that `hide_out_of_stock` reads against.

## Open questions

No outstanding questions.
