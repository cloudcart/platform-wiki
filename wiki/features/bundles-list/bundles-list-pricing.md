---
type: feature
nav_path: "Products → Bundles → Pricing"
route_name: bundles-edit
route_path: /admin/products/bundles/edit/:id
aliases: ["Bundle pricing", "Bundle price mode", "Fixed price bundle", "Percent discount bundle", "Bundle savings"]
tags: [apps, administration, products, bundles, pricing]
plan_gates: ["bundles"]
created: 2026-06-10
updated: 2026-12-11
source_count: 4
---
# Bundles — pricing modes

> Part of [[bundles-list]]. See the hub for the other aspects (creation, stock, plan gates).

## Purpose

This aspect covers **how a bundle is priced**: the two mutually-exclusive pricing modes (fixed price vs percentage discount), the validation rule that blocks fixed pricing when components carry variant pricing, the auto-derived `individual_price` total, and the savings shown to the customer.

## Where to find it

The pricing controls are on the bundle Add/Edit form (route `bundles-edit`, path `/admin/products/bundles/edit/:id`) — see [[bundles-list-creation]] for the rest of the form.

## What the merchant can do here

Under the product list in **Select products**, a price card shows **Products price** (the sum of the items' prices × quantity) and **Apply discount to the bundle**: a selector (**Percent** / **Price**) and an amount.

- **Price** (`variant.type = price`, fixed price) — the typed amount is the bundle price. **Price** is not offered while a product in the bundle has variants with different prices.
- **Percent** (`variant.type = percent`) — the bundle price is the products' total minus the percent. The bundle becomes a **price range** (`price_from` ≠ `price_to`) when a product's variants differ in price.

When **Change product price** is on for any item, the selector is locked to **Price** and the amount field becomes read-only, showing the sum of the items' prices (individual price where set, otherwise the product's price) × quantity; that sum is saved as the bundle price. A typed fixed total therefore cannot be combined with a per-item price.

## Settings & fields

- `variant.type` — `price` or `percent` (the pricing mode).
- The fixed amount (in `price` mode) or the discount percent (in `percent` mode).
- Per-item `individual_price` + `individual_price_enabled` — the per-row override that feeds the auto-derived total (the field itself is documented on [[bundles-list-creation]]).

## Business rules

### Fixed price is BLOCKED when components have variant pricing

If `variant.type = price` and any product in the bundle has variants with different prices (`price_from != price_to`), the editor does not offer **Price**, and a save that sends it anyway (for example over the API) fails with *"Fixed price is not allowed when the bundle contains products with variants"*. Such a bundle is priced in **Percent** mode.

### Where the bundle price comes from

The bundle price is stored on the bundle. In **Percent** mode it is the products' prices minus the percent, recalculated on save and again whenever the price of a product in the bundle changes. In **Price** mode a typed total stays as typed; with a per-item price it is the sum described above. The bundle's `individual_price` flag is 1 in **Percent** mode and 0 in **Price** mode.

### Per-item discount field

Each item row also stores a `discount` value. The editor has no control for it (it is saved as 0), and the bundle price calculation does not use it.

### Savings shown on the storefront

The bundle's price is typically less than the sum of the constituent prices — that discount is the merchant's tool to promote the bundle. The storefront shows both the bundle price and the "savings vs individual" calculation, so the customer sees how much the bundle saves them.

### Relationship to per-item quantity

The auto-derived total multiplies each item's overridden/original price by that item's `qty`. Per-item `qty` is only effective when `individual_qty_enabled` is toggled ON for the row — otherwise it counts as 1. The qty mechanics live on [[bundles-list-creation]].

## Related

- [[bundles-list]] — hub.
- [[bundle]] — the bundle entity (`variant.type`, `individual_price`).
- [[products-products]] — constituent products carry the `price_from`/`price_to` that drive `percent` mode.
- [[variants-model]] — why a component with variant pricing forces `percent` mode.
- [[marketing-discounts]] — alternative promotional pricing without a bundle.

## Open questions

None.
