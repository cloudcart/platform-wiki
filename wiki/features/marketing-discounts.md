---
type: feature
nav_path: "Marketing → Discounts"
route_name: discounts-list
route_path: /admin/marketing/discounts, /admin/marketing/discounts/edit/:id
aliases: ["Discounts", "Promo codes", "Coupons", "Coupon codes", "Sales", "Promotions", "Промо кодове", "Отстъпки", "Купони"]
tags: [marketing, discounts, coupons, promo-codes, promotions]
plan_gates: ["total_discounts", "discount_global", "discount_fixed", "discount_coupon", "discount_quantity", "discount_banner", "discount-code-pro", "discount-code-pro-generator"]
created: 2026-05-21
updated: 2026-12-11
source_count: 8
---
# Discounts

## Purpose

The **Discounts** page is the merchant's main promotions toolbox — a catalogue of discount **types** that cover virtually every promotion model an online store needs. Compared to [[apps-cart-rules]] (a composable trigger + action engine), Discounts are simpler **single-condition** rules — one type, one target, one threshold.

## Where to find it

**Sidebar → Marketing → Discounts.** The route is `/admin/marketing/discounts` (modern Vue UI). The old address `/admin/discounts/` redirects permanently to it; the legacy Smarty discount pages were removed on 2026-10-21.

## What the merchant can do here

From the list view:

- See every discount with its name, action, date window, uses, limit and active status ([[discounts-list-view]]). **Uses** on a plain code with uses above 0 opens `/admin/orders?filters[discountCode]=<code>` in a new tab.
- **+ Add discount** — opens the **type-picker modal** (cards listed below); picking a card opens its create form. Only the **Discount code** (PRO) card can show an upgrade panel (*"To create a discount code, you need to upgrade your plan."*); the other cards always open their form.
- Toggle a discount **active / inactive** with the row switch. The change takes effect immediately, any number of times (see [[discounts-lifecycle]]). The switch is greyed out on the **Default Fixed Discount**; the bulk status actions still switch it.
- Bulk-toggle status or bulk-delete via the table action bar.
- Search by name or code, filter (type, code, dates, uses, active state and more) and sort. The list opens unfiltered, newest first, 25 rows per page; filters live in the address only, and every discount is listed, scheduled and expired included — see [[discounts-list-view]].
- Drill into per-type sub-pages — Code management ([[marketing-discounts-code-pro]]), Container codes ([[marketing-discounts-codes]]), per-product overrides ([[marketing-discounts-products]]).

Things the merchant CANNOT do:

- Take a promo code off a line that already holds a product discount, unless `code_apply` is on — see [[discount-stacking-code-apply]].
- Tie two Quantity discounts to the same product — see [[discounts-known-issues]].
- See "who changed this discount and when" — there is no internal audit log; see [[discounts-audit-trail]].

## Sub-pages — per-type details

The **+ Add discount** modal offers **10 cards, in this order**: the first opens a separate engine, the last two are visual-only and managed under Products, the rest are the discount **types**, each with its own page. What each card targets and how its amount applies: [[marketing-discounts-type-cards]]. The same amount gives a different result depending on the code and the target: see [[discount-stacking-amount-by-target]].

- **Cart rules** — [[apps-cart-rules]] (separate multi-condition engine, not a discount type).
- **Global discount** (always-on, no code) — [[marketing-discounts-flat]], [[marketing-discounts-percent]] or [[marketing-discounts-shipping]].
- **Discount with promo code** — the single-code variant of the same three.
- **Discount with multiple promo codes - Container** — codes from one store-wide pool: [[marketing-discounts-codes]].
- **Fixed discount** — fixed replacement price per product / variant: [[marketing-discounts-fixed]] + [[marketing-discounts-products]].
- **Quantity discount** — unit-price tiers on ONE product: [[marketing-discounts-quantity]].
- **Countdown discount** — flash sale with timer: [[marketing-discounts-countdown]] ([[countdown-discount-cart-totals]]).
- **Discount code** (PRO) — multi-code campaign: [[marketing-discounts-code-pro]] (+ [[marketing-discounts-code-pro-generator]], [[marketing-discounts-code-pro-export]]).
- **Label Discount** / **Visual Label/Image** — visual only: [[products-banners-labels]].

## Sub-pages — cross-cutting aspects

Behaviour that applies uniformly across every discount type:

- [[discounts-list-view]] — the list: columns, search, filters, sort, default view, finding a discount.
- [[discounts-lifecycle]] — `active`, date window, "No expiration", hourly auto-disable, immediate status switch, counted statuses.
- [[discounts-eligibility]] — customer-group / geo-zone / guest gating, `maxused_user`, `code_apply` stacking, `apply_regular_price`, `force_save`, resolution order.
- [[discounts-storefront-display]] — per-product attachment regen, cache invalidation, strikethrough, smart-collection refresh.
- [[discounts-badge-and-countdown]] — badge amount and number format, the SALE ribbon, the listing and product-page countdown.
- [[discounts-audit-trail]] — webhooks, per-order discount rows, `uses` mechanics, no internal audit log.
- [[discounts-known-issues]] — Countdown, Quantity per product, strict-greater rules, code lookup, JSON-API 5-type allowlist + HTTP 402.

## Sub-pages — reference

- [[marketing-discounts-type-cards]] — the 10 **+ Add discount** cards: what each targets and how its amount applies.
- [[marketing-discounts-plan-gates]] — plan counters per kind of discount and when they are checked.
- [[marketing-discounts-routes-and-api]] — sub-screen routes, staff-only backend endpoints, JSON-API v2 / GraphQL paths.
- [[discounts-admin-graphql]] — the Admin GraphQL API: amounts in whole units, what a write checks, updates keep unsent fields, Fixed and variant sale prices.

## Sub-screens (routes)

Create is `/admin/marketing/discounts/create/:type` and edit `/admin/marketing/discounts/edit/:id`; the other sub-screen addresses (Fixed products, Code PRO, Container codes) and the backend endpoints are on [[marketing-discounts-routes-and-api]].

## Settings & fields

- Scheduling fields (`date_start`, `date_end`, `max_uses`, timer switches) → [[discounts-lifecycle]].
- Eligibility / stacking fields (`customer_groups[]`, `geo_zone_id`, `only_customer`, `maxused_user`, `code_apply`, `apply_regular_price`, `force_save`) → [[discounts-eligibility]].
- Display fields (`color`, `text_color`, `discount_amount_type_in_label`, `position`, `countdown_popup_effect`) → [[discounts-storefront-display]].
- Targeting fields (`type`, `type_value`, `settings`, `order_over`, `products[]`, `product_categories[]`, `vendors[]`, `selections[]`) → the per-type page.
- Code / barcode fields (`code`, `code_format`, `code_prefix`, `barcode_prefix`) → the per-type page (code variants) and [[marketing-discounts-code-pro]].

## Business rules

- **Active = `active=yes` AND in date window AND `max_uses > uses`** → [[discounts-lifecycle]].
- **Customer-group / region / guest gating; `code_apply` stacking; ONE no-code `order_over` winner (highest threshold passed); Cart Rules run after line-level discounts and before order-level discounts** → [[discounts-eligibility]] / [[discounts-eligibility-stacking]].
- **Per-product attachment regen + cache invalidation** → [[discounts-storefront-display]]; badge and countdown rendering → [[discounts-badge-and-countdown]].
- **`discount.created` / `discount.updated` / `discount.deleted` webhooks; no internal audit log** → [[discounts-audit-trail]].
- **Staff access:** a Moderator needs **Marketing** (**Маркетинг**) or its **Discounts** (**Отстъпки**) row; it opens the list, create and edit alike. Without either, **Discounts** is missing from the sidebar and the list, create and save requests are refused with *"Forbidden! You do not have permission to access this page."* The **Customer groups** picker also needs a Customers row → [[percent-discount-editor]].
- **Edge cases (Countdown, Quantity per product, strict-greater `order_over`, code lookup, JSON-API 5-type allowlist + HTTP 402)** → [[discounts-known-issues]].

## Plan gates

Plan counters limit how many discounts of each kind the store has, checked on every path when a discount is saved: [[marketing-discounts-plan-gates]].

## Programmatic access

[[json-api-v2]] covers 5 types; Quantity and Countdown only the admin and the Admin GraphQL API: [[marketing-discounts-routes-and-api]].

## Related

- [[marketing]] — parent hub.
- [[marketing-discounts-type-cards]] / [[marketing-discounts-plan-gates]] / [[marketing-discounts-routes-and-api]] — reference aspect pages.
- [[discount-stacking]] — how multiple discounts / codes / cart-rules combine (the cross-cutting model behind this screen).
- [[discount-stacking-amount-by-target]] — what a flat or percent amount comes off for each target, with and without a code.
- [[order-totals-pipeline]] — where discounts land in the order total (stage 2: before shipping + VAT).
- [[headless-listing-filters]] — a Nitrogen storefront lists and counts a campaign's products (an "Offers" page).
- [[apps-cart-rules]] — composable multi-condition rules engine (ordering in Business rules).
- [[apps-cart-rules-rules]] — Cart Rules sub-page.
- [[marketing-cross-sell]] — conditional product recommendations (different system).
- [[products-banners-labels]] — visual-only Label / Banner type.
- [[products-smart-collections]] — auto-curated lists; referenced by `selection`-target discounts.
- [[customers-custom-groups]] — `customer_groups[]` restriction.
- [[geo-zone]] — `geo_zone_id` restriction.
- [[settings-hooks]] — discount webhooks.
- [[analytics-top-order-discounts]] / [[analytics-top-order-product-discounts]] — analytics dashboards.
- [[marketing-segments]] — segment conditions reference discount usage.
- [[marketing-campaigns]] — campaigns can include dynamic-code replacements via PRO codes.
- [[apps-up-cross-sell]] — Cross-sell app references discounts in its conditional offers.
- [[discount]] / [[discount-code]] — entity pages.
- [[products-products]] / [[products-categories]] / [[products-vendors]] — discount targets reference these.

## Open questions

None — all previously-flagged items resolved or distributed to sub-pages.
