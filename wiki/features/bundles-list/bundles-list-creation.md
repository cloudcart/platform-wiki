---
type: feature
nav_path: "Products → Bundles → Add / Edit bundle"
route_name: bundles-add
route_path: /admin/products/bundles/add
aliases: ["Add bundle", "Edit bundle", "Bundle editor", "Bundle item rows", "Bundle creation"]
tags: [apps, administration, products, bundles]
plan_gates: ["bundles"]
created: 2026-06-10
updated: 2026-12-11
source_count: 5
---
# Bundles — creation, item rows & list actions

> Part of [[bundles-list]]. See the hub for the other aspects (pricing, stock, plan gates).

## Purpose

This aspect covers the **mechanics of building and managing a bundle**: the list table, the Add/Edit form, the rich per-item override fields on each constituent row, time-window scheduling, the bulk actions on the list, and the server-side validation that runs on save. Pricing rules live on [[bundles-list-pricing]]; stock derivation lives on [[bundles-list-stock]].

## Where to find it

- **List**: Sidebar → Products → **Bundles** (route `bundles-list`, path `/admin/products/bundles`).
- **Add**: **+ Add bundle** button (route `bundles-add`, path `/admin/products/bundles/add`).
- **Edit**: row → Edit (route `bundles-edit`, path `/admin/products/bundles/edit/:id`).

## What the merchant can do here

### Bundle-level fields

- **Bundle details** — **Name**, image (with **Display photo in detailed page**), description, and the **Mark as new**, **Mark as featured** and **Hide from store** switches.
- **Show in category** — the bundle's category.
- **Select products** — the products in the bundle (**Select which products to be included into the bundle**) and **Products per row**; under the list, the price card (see [[bundles-list-pricing]]).
- **Date range** — start and end date, plus two timer switches (see below).
- **Advanced SEO settings** — SEO title, description, URL handle.

A bundle has no SKU or barcode field: the Bundles editor offers none, and a bundle does not open in the Products editor.

### Per-item settings (the bundle item rows)

Opening a product row in **Select products** shows these switches:

- **Change product quantity** → **Quantity** — how many of this product the bundle contains (min 1). With the switch off, the quantity is 1.
- **Change product price** → **Individual product price** — this item's price inside the bundle. Turning it on for any row changes how the bundle total is set ([[bundles-list-pricing]]).
- **Change product title** → **New title**, and **Change product description** → **Short description** — override the item's name and text inside the bundle.
- **Hide product thumbnail** — hides the item's thumbnail in the bundle layout.
- **Price on detailed page** — shows or hides the item's own price on the bundle page.

Example: a bundle of one product at quantity 4 for a fixed total — add the product, open its row, turn on **Change product quantity** and enter 4, then under **Apply discount to the bundle** pick **Price** and type the total.

## Settings & fields

### Date range

The **Date range** block holds the start date (`publish_date`) and, behind the **Active till** switch, the end date (`active_to`); with **Active till** off the bundle has no end date. Two switches work only while an end date is set:

- **Show timer in products listing** — a countdown on the bundle's listing card.
- **Show timer in product details page** — a countdown on the bundle page.

On the storefront a bundle follows the same publishing window as any product: before its start date and after its end date it is left out of listings and its page returns 404, even by direct URL ([[product-visibility]]).

### Bulk actions on the list

The list table supports multi-select with: **Publish** (set `active = 1`), **Unpublish** (set `active = 0`), **Duplicate** (clone the bundle with all items but a new ID/URL), and **Delete**. Each multi-select action is confirmed.

## Business rules

### Server-side validation rules

The bundle editor's Save runs these rules:

| Field | Rules | Wording on failure |
|---|---|---|
| `name` | **required**, max **191** chars | *"Field is required"* / *"Field may not be greater than 191 characters"* |
| `description` | max **250,000** chars (LONGTEXT column) | *"Field may not be greater than 250000 characters"* |
| `bundle_products` | **required**, at least one product. A bundle of a single product (for example at quantity 6) is accepted. | *"Field is required"* / *"Products are required"* |
| `bundle_products.*.qty` | whole number, min 1, required while **Change product quantity** is on | *"Field must be at least 1"* / *"Field is required"* |
| product in a row | must exist in the catalogue — a product deleted between page load and save fails | *"Field is invalid"* |

### Cart cleanup on bundle delete

When a bundle is deleted, all bundle-item rows for that bundle are removed from active carts. Customers who had the bundle in their cart see it disappear on the next page load — the constituent items do **not** auto-add separately. (This is also noted on [[bundles-list-stock]] where deletion intersects availability.)

## Related

- [[bundles-list]] — hub.
- [[bundle]] — the bundle entity model (per-item row fields).
- [[products-products]] — shared product validation + the constituent products.
- [[products-categories]] — categorising a bundle.

## Open questions

None.
