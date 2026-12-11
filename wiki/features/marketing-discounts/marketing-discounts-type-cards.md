---
type: feature
nav_path: "Marketing → Discounts"
route_name: discounts-list
route_path: /admin/marketing/discounts, /admin/marketing/discounts/edit/:id
aliases: ["Discount types", "Add discount modal", "Type-picker modal", "Which discount type to choose", "Global discount vs promo code", "Видове отстъпки", "Добави отстъпка"]
tags: [marketing, discounts, coupons, promo-codes, discount-types]
plan_gates: ["total_discounts", "discount_global", "discount_fixed", "discount_coupon", "discount_quantity", "discount_banner", "discount-code-pro", "discount-code-pro-generator"]
created: 2026-11-17
updated: 2026-12-11
source_count: 8
---

> Part of [[marketing-discounts]]. The hub lists the cards with their pages; this page says what each card's discount targets and how its amount applies.

# Discounts — the 10 cards of the **+ Add discount** modal

## Purpose

What each card in the **+ Add discount** type-picker modal creates: which engine or discount type it opens, what the discount targets, and how its amount comes off. Use it to answer *"which discount type do I need for this promotion?"* before drilling into a per-type page.

## Where to find it

**Sidebar → Marketing → Discounts → + Add discount.** The modal shows the cards in the order below; picking one opens the matching create form.

## What the merchant can do here

- Pick the card that matches the promotion and open its create form (or, for **Cart rules**, the separate engine).
- Compare targets and how the amount applies across cards before choosing.

## Settings & fields

The modal has no fields of its own. Each card opens its type's create form; the fields are on the per-type pages linked below.

## Sub-pages — per-type details

The **+ Add discount** modal offers **10 cards, in this order**. The first opens a separate engine, the last two are visual-only and managed under Products; the rest are the discount **types**, each with its own page (create-form fields, validation, worked example, storefront rendering). The same amount gives a different result depending on the code and the target: see [[discount-stacking-amount-by-target]].

- **Cart rules** — opens [[apps-cart-rules]] (a separate multi-condition engine, not a discount type).
- **Global discount** — an always-on, no-code discount. One "Discount type" select chooses the flavour: [[marketing-discounts-flat]] (fixed amount off, -10 EUR), [[marketing-discounts-percent]] (percentage off, -15 %), or [[marketing-discounts-shipping]] (Free shipping). Flat and percent target every product or specific products, categories, vendors or smart collections (off each unit, as the product's own price), or **Orders over** (one amount off the order). Free shipping targets all orders or orders over a threshold.
- **Discount with promo code** — a flat, percent or free-shipping discount applied only when the customer enters a code (the single-`code` variant on [[marketing-discounts-flat]] / [[marketing-discounts-percent]] / [[marketing-discounts-shipping]]). **For every product in the cart**: a flat amount off each line. A specific target: one flat amount split across the matching lines. **Orders over**: one amount off the order.
- **Discount with multiple promo codes - Container** — a discount that takes its value from codes in one store-wide pool (for mail-outs), with the same targets as a promo code. The codes belong to no particular Container and are listed on [[marketing-discounts-codes]].
- **Fixed discount** — a fixed replacement price per product / variant; the target is the products and variants listed on it: [[marketing-discounts-fixed]] + per-product table [[marketing-discounts-products]].
- **Quantity discount** — buy-more-pay-less unit-price tiers; the target is ONE product (up to 12 tiers on the form for a product with one variant): [[marketing-discounts-quantity]].
- **Countdown discount** — flash sale + timer + confetti / fireworks / parade effect. It targets every product or orders over a threshold, and reduces the order as a row in the totals: [[countdown-discount-cart-totals]]. A second one can be saved, but checkout uses only the first active one found: [[marketing-discounts-countdown]].
- **Discount code** (PRO) — multi-code campaign where each code carries its own conditions, each with its own target; the only card that can show an upgrade panel: [[marketing-discounts-code-pro]] (+ [[marketing-discounts-code-pro-generator]], [[marketing-discounts-code-pro-export]]).
- **Label Discount** — a text label on products (visual only, not a price cut): [[products-banners-labels]].
- **Visual Label/Image** — a sticker / image badge over products (visual only): [[products-banners-labels]].

The two visual cards sit in a separate block, *"Product labels — Manage from Products → Product labels"*. Choosing one opens the same create form as **Create new** on the Sidebar → Products → **Products labels** screen ([[products-banners-labels-fields]]); a label or banner made either way is the same record and is listed and edited on that screen, not in the Discounts list.

## Business rules

Per-card rules are the ones stated in the list above (targets, how the amount applies, the Countdown first-active rule, the Quantity form's 12-tier cap, the PRO upgrade panel). Rules shared by every type are on the [[marketing-discounts]] hub and its cross-cutting aspect pages; plan counters per kind are on [[marketing-discounts-plan-gates]].

## Related

- [[marketing-discounts]] — hub.
- [[marketing-discounts-plan-gates]] — which plan counter each kind uses.
- [[discount-stacking-amount-by-target]] — what a flat or percent amount comes off for each target, with and without a code.
- [[apps-cart-rules]] — the separate multi-condition engine behind the first card.
- [[marketing-discounts-flat]] / [[marketing-discounts-percent]] / [[marketing-discounts-shipping]] — Global and promo-code flavours.
- [[marketing-discounts-codes]] — Container codes.
- [[marketing-discounts-fixed]] / [[marketing-discounts-products]] — Fixed discount and its per-product table.
- [[marketing-discounts-quantity]] — Quantity discount.
- [[marketing-discounts-countdown]] / [[countdown-discount-cart-totals]] — Countdown discount.
- [[marketing-discounts-code-pro]] / [[marketing-discounts-code-pro-generator]] / [[marketing-discounts-code-pro-export]] — Code PRO.
- [[products-banners-labels]] — Label and Visual Label/Image.

## Open questions

None.
