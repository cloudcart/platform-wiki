---
type: feature
nav_path: "Design → Modules → Products → Product Catalog Settings → out-of-stock switches"
route_name: admin.storefront.widget
route_path: /admin/storefront/widgets/filters
aliases: ["Out of stock products in listings", "Hide out of stock products", "Show products without stock", "Sold out products at the end", "Покажи продукти без наличност", "Покажи маркирай продукти без наличност", "Покажи продуктите без наличност в края на листинга", "продукти без наличност"]
tags: [design, modules, products, catalog, listing, stock]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 1
---

# Product Catalog Settings — out-of-stock products in listings

> Part of [[design-modules-products]]. The card itself is [[design-module-product-filters]].

## Purpose

Three switches on the **Product Catalog Settings** card decide what product listings do with products that cannot be bought: leave them out, mark them, or move them to the end. They apply to every listing (category, vendor, search, smart collection, `/products`), not to the product page itself.

## Where to find it

Sidebar → **Design** → **Modules** → **Products** tab → **Product Catalog Settings** → the out-of-stock switches. Edit-panel URL: `/admin/storefront/widgets/filters`.

## What the merchant can do here

- Show or hide products that cannot be bought.
- Mark them with an out-of-stock ribbon.
- Move them after all other products, whatever the sort.

## Settings & fields

| Setting key | Bulgarian label | What it does |
|---|---|---|
| `show_out_of_stock_products` | **Покажи продукти без наличност** | OFF leaves out products that cannot be bought; ON keeps them |
| `mark_out_of_stock_products` | **Покажи маркирай продукти без наличност** | Red ribbon (storefront label, default "Няма наличност" / "Out of stock") and a faded card, where the theme shows labels on cards |
| `order_latest_out_of_stock` | **Покажи продуктите без наличност в края на листинга** | Puts them after all others |

## Business rules

### What "cannot be bought" means

It is a stock test only. A product counts as unsellable when it tracks quantity, does not allow selling without stock, and its variant has nothing left or less than its minimum order quantity ([[inventory-in-stock-badge]]). A product status such as Show as request or Hide Buy button does not change the test ([[products-statuses]]). A bundle always counts as sellable here.

### The ribbon follows the stock status

A product with variants gets the ribbon when none of its variants can be bought. A product without variants gets it only when its resolved stock status is of the out-of-stock type ([[products-statuses]]), so one whose status is, say, "Show as request" gets none. Bundles never get it.

### Which engine does the work

Leaving out and moving to the end are done by the indexed listing engine; a store on the basic database engine lists sold-out products in their normal place ([[apps-listing-engine]]). With **Покажи продукти без наличност** off, the filter sidebar also counts only sellable variants ([[design-module-product-filters-sidebar]]).

### A store that never saved the card

The first switch is a store setting that only this card writes. On a store that never saved the card, the panel shows it as **on**, while listings leave out products that cannot be bought, as if it were off. The first save stores whatever the panel shows, so saving the card unchanged turns the listing of sold-out products on.

### Stock at zero

Stock reaching 0 never redirects or deactivates a product; the product page stays reachable by its address ([[product-visibility]]).

## Related

- [[design-modules-products]] — hub.
- [[design-module-product-filters]] — the card.
- [[inventory-in-stock-badge]] — when a variant counts as sellable.
- [[products-statuses]] — stock statuses and their actions.
- [[apps-listing-engine]] — the listing engine.

## Open questions

None.
