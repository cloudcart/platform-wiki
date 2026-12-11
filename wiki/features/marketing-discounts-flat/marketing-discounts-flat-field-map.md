---
type: feature
nav_path: "Marketing → Discounts → Flat"
route_name: discounts-create
route_path: /admin/marketing/discounts/create/global, /admin/marketing/discounts/create/code
aliases: ["Flat discount fields", "Flat discount field map", "Flat discount backend keys", "Сума отстъпка"]
tags: [marketing, discounts, flat, fields]
plan_gates: ["discount_global", "discount_coupon"]
created: 2026-11-17
updated: 2026-12-11
source_count: 4
---
# Flat-amount discount — field map

> Part of [[marketing-discounts-flat]]. See the hub for the other aspects.

## Purpose

The top-level fields of the Flat discount form grouped as the form groups them, with their backend keys and the aspect page that documents each group's validation and semantics.

## Where to find it

**Sidebar → Marketing → Discounts → + Add discount.** The type-picker modal shows ten cards.

- **For a no-code promotion** ("20 EUR off orders over 100 EUR"): click the **Global discount** card. The route is `/admin/marketing/discounts/create/global`. In the form, set "Discount type" to **Fixed amount**.
- **For a promo-code-driven discount** ("20 EUR off with code WELCOME20"): click the **Discount with promo code** card. The route is `/admin/marketing/discounts/create/code`. In the form, set "Discount type" to **Fixed amount**.

In both cases, the same backend `flat` type is created — the difference is whether `code` is set. The list view labels the discount with its target-link summary (e.g., "10 EUR off orders over 50 EUR").

## What the merchant can do here

Find which aspect page documents a given Flat field, and which keys belong to the no-code form, the code form, or both.

## Settings & fields

Top-level fields on the Flat discount form. Per-field validation and detailed semantics live in the aspect pages.

| Field group | Backend keys | Documented in |
|-------------|--------------|---------------|
| **Status / name / type** | `active`, `name` (max 191), `type=flat` | [[flat-discount-form-entry]] |
| **Discount value** | `type_value` (entered EUR, stored cents) | [[flat-discount-value-mechanics]] |
| **Target enum** | `settings` ∈ `all` / `order_over` / `product` / `product_category` / `product_vendor` / `selection` / `category_vendor` | [[flat-discount-targeting]] |
| **Target arrays + threshold** | `order_over`, `force_save`, `products[]`, `product_categories[]`, `vendors[]`, `selections[]` | [[flat-discount-targeting]] |
| **Use limits** | `max_uses`, `maxused_user` (no-code form: only `all` / `order_over`; code form: every target) | [[flat-discount-eligibility]] |
| **Audience** | `customer_groups_target`, `customer_groups[]`, `only_customer`, `customers[]` | [[flat-discount-eligibility]] |
| **Date window** | `date_start`, `date_end`, `no_expire`; Global form also `timer_list`, `timer_details` | [[flat-discount-eligibility]], [[discounts-badge-and-countdown]] |
| **Region (code variant)** | `geo_zone_id`, `all_regions` | [[flat-discount-eligibility]] |
| **Label appearance (no-code form)** | `color`, `text_color`, `discount_amount_type_in_label` (radio: `in_percent` / `in_flat`; auto-defaults `in_flat` for Flat) | [[flat-discount-form-entry]] |
| **Promo code** | `code` (max 20 chars, unique, case-insensitive), `code_format` (`ean13` / `ean8`), `barcode_prefix` | [[flat-discount-form-entry]] |
| **Stacking toggles (code)** | `code_apply` (defaults OFF), `apply_regular_price` (visible when `code_apply=1`) | [[flat-discount-stacking]] |

## Business rules

The cluster-wide rules are summarised on [[marketing-discounts-flat]]; per-field rules live in the aspect named in each row.

## Related

- [[marketing-discounts-flat]] — hub.
- [[flat-discount-form-entry]] — status, name, label appearance, promo code.
- [[flat-discount-value-mechanics]] — discount value.
- [[flat-discount-targeting]] — target enum, arrays and threshold.
- [[flat-discount-eligibility]] — use limits, audience, date window, region.
- [[flat-discount-stacking]] — stacking toggles.

## Open questions

No outstanding questions.
