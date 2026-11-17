---
type: feature
nav_path: "Design → Modules → Products → Product details info"
route_name: admin.storefront.widget
route_path: /admin/storefront/widgets/productsDetails
aliases: ["Default variant is selected", "Варианта по подразбиране да бъде преизбран", "Pre-selected variant", "Which variant opens on the product page", "Variant in product name", "Product opens with no variant selected"]
tags: [design, modules, products, product-detail, variants]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 4
---

> Part of [[design-module-product-details-info]] (in [[design-modules-products]]).

# Product module — Product details info: variant handling

## Purpose

Which variant the product detail page opens with when **Default variant is selected** (`pre_selected_variant`) is on, what happens when no variant is in stock, and how `variant_in_name` changes the product's H1. The module's other toggles are on [[design-module-product-details-info]].

## Where to find it

Sidebar → **Design** → **Modules** → **Products** tab → card labelled **"Detail information for product"** (or theme-translated equivalent).

## What the merchant can do here

- Turn **Default variant is selected** on or off.
- Turn on `variant_in_name` to append the selected variant value to the product H1.

## Settings & fields

| Setting key | Default | What it does |
|---|---|---|
| `pre_selected_variant` | `true` | **Default variant is selected** (*Варианта по подразбиране да бъде преизбран*): pre-select a variant on load |
| `variant_in_name` | `false` | Append selected variant to the H1 product name |

The full toggle table is on [[design-module-product-details-info]].

## Business rules

### Variant handling

`pre_selected_variant=on` (**Default variant is selected**) pre-selects a variant on page load instead of requiring the shopper to pick; turn it off when each variant materially changes price / availability. The variant chosen is, in this order:

1. The variant the page address points to (a link to a specific variant or option).
2. The product's default variant, if it is in stock.
3. The cheapest variant in stock.
4. When no variant is in stock (since 11.11.2026): the default variant if it can still be ordered under **"Continue selling when out of stock"**, otherwise the cheapest variant that can.
5. Otherwise none is suggested: the page opens with no variant chosen, and the shopper picks the options. On every theme but Zora New, a product with variants whose status is out of stock shows the **Out of stock** notice in place of the variant choice; Zora New keeps the choice and shows the notice once a sold-out variant is picked.

Before 11.11.2026 step 4 did not exist, and a quantity rule such as "Lower than 1 → Out of stock" could give a variant sold under "Continue selling" an out-of-stock status, so such a product could open with no variant selected. See [[products-statuses-evaluation]] and [[inventory-oversell]]. `variant_in_name=on` appends the chosen variant to the H1 (e.g., "T-Shirt — Red, M"); off keeps the H1 as the product name. Useful for SEO when each variant is a meaningfully distinct product.

## Related

- [[design-module-product-details-info]] — the module and all its toggles.
- [[design-modules-products]] — hub.
- [[products-statuses-evaluation]] — how a variant's stock status is worked out.
- [[inventory-oversell]] — **Continue selling when out of stock**.

## Open questions

None.
