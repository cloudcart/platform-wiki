---
type: feature
nav_path: "Products → Products → Variants matrix"
route_name: ""
route_path: "/admin/products/edit/:id (modal)"
aliases: ["Product type settings", "Simple Product", "Product with variants", "Add unit price", "Inventory card", "Track inventory", "Requires shipping", "Advanced inventory settings", "Custom statuses", "Not for parcel lockers", "Set Product to Simple", "Наличност на продукт", "Тип на продукта"]
tags: [catalog, products, variants, inventory, editor]
plan_gates: ["multi_variants"]
created: 2026-11-17
updated: 2026-11-17
source_count: 4
---

> Part of [[products-variants-matrix]] (in [[products-products]]).

# Products — Variants matrix: Product type settings and Inventory cards

## Purpose

The two editor cards around the variants matrix: the **Product type settings** card (the Simple Product / Product with variants toggle, Pricing and the **Manage variants** entry point) and the **Inventory** card (SKU / Barcode, Track inventory, Requires shipping and the advanced inventory settings).

## Where to find it

- From the [[products-editor]] → **Product type settings** card; the Inventory card appears inline in the same card.

## What the merchant can do here

### Product type settings card

The card opens with a two-choice toggle:

- **Simple Product** — **Pricing**: **Price**, and **On Sale** with **Discount** (amount or percent) + **Sale price**, saved as a fixed price into the auto-created **Default Fixed Discount**, which must be active to apply ([[discounts-products-business-rules]]). Going back from a product with variants asks *"Set Product to Simple"*.
- **Product with variants** — rows of **Variant name** + **Variant values**. Pick from the list or type a new name to create one; **Add value** adds a row, up to 3. **Save** turns them into the **Product variants** summary with a pen icon to edit, and **Manage variants** opens the window below.

With the Grocery store app, the **Pricing** block on physical products also has **Add unit price** (marked **Extended**), which adds the price type (**Price per measurement unit** / **Price per package**), measurement unit, **Minimum order qty** and **Visualization**.

### Inventory card on the editor

The **Inventory** card closes the **Product type settings** card, and also the digital product's **Product setup** card. Multi-variant products show only the advanced settings here, and set the rest per variant in the matrix.

**Top-level toggles:** **Product has SKU/Barcode** → SKU + Barcode inputs. **Track inventory** → **Product quantity** input (min 0). **Requires shipping** (hidden for digital `type_digital=page`) → **Product weight** input (min 0.01).

**Advanced inventory settings (**Show settings** / **Hide settings**):** **Minimum order qty** → numeric input (simple products without a unit price). **Continue selling when out ot stock**. **Notify me when quantity is below** (only when tracking is ON) → **Product quantity** threshold input. **Custom statuses** → two pickers, *"Product status in stock"* + *"Product status out of stock"* (the out-of-stock one is disabled, with the tooltip *"Enable Track Inventory or disable Continue Selling option"*, when `continue_selling = 1` or tracking is off); a *"Create new status"* link opens the [[products-statuses]] create modal inline. **Dimensions** → **Length** / **Width** / **Height** inputs in millimetres, and **Not for parcel lockers** (*"Delivery to a parcel locker is not offered at checkout when this product is in the cart"*, [[shipping-provider-mech-locker-fit]]), both on non-page product types only. Turning **Track inventory** off also clears **Continue selling** and the threshold.

## Settings & fields

Per-variant fields, caps and validation are on [[products-variants-matrix]].

## Business rules

### Variant quantity vs product quantity

For a product with variants, the **Qty** column on [[products-list-view]] shows the **sum across variants**, and quantity is set per variant. Without variants it is set on the Inventory card. When stock comes off is set on [[settings-cart]] (`order_status_for_quantity_decrease`).

## Related

- [[products-variants-matrix]] — the **Edit Variant options** window and side panel.
- [[products-products]] — hub.
- [[products-editor]] — where both cards live.
- [[discounts-products-business-rules]] — the **Default Fixed Discount** behind **On Sale**.
- [[products-statuses]] — picked in the Custom statuses block.
- [[products-digital]] — the digital product's **Product setup** card.
- [[shipping-provider-mech-locker-fit]] — **Not for parcel lockers**.
- [[inventory-oversell]] — what **Continue selling** does.
- [[settings-cart]] — `order_status_for_quantity_decrease`, `product_threshold`.

## Open questions

None.
