---
type: feature
nav_path: "Design → Modules → Products → Product details info"
route_name: admin.storefront.widget
route_path: /admin/storefront/widgets/productsDetails
aliases: ["Product details module", "Product detail page module", "productsDetails module", "product.productsDetails", "Detail information for product", "Модул детайли на продукта", "Product page fields module", "Default variant is selected", "Варианта по подразбиране да бъде преизбран", "Pre-selected variant"]
tags: [design, modules, products, product-detail]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 4
---

# Product module — Product details info (`product.productsDetails`)

> Part of [[design-modules-products]]. See the category page for the other product modules.

## Purpose

The **Product details info** module (instance name `productsDetails`, type `product.productsDetails`) is the single most impactful product module — it controls which fields, badges, and actions appear on the product detail page. Price, Buy button, stock-status badge, SKU, vendor, category, characteristics, gallery, compare, wishlist, quantity selector, description, short description, page-link block, and a few variant-handling tweaks all live here. Almost every merchant question of the form "how do I show / hide X on the product page?" routes to this module.

## Where to find it

Sidebar → **Design** → **Modules** → **Products** tab → card labelled **"Detail information for product"** (or theme-translated equivalent).

Edit-panel URL: `/admin/storefront/widgets/productsDetails`.

The module controls every product detail page on the storefront.

## Aspect pages

- [[design-module-product-details-info-variants]] — which variant **Default variant is selected** picks on page load (the five-step order, the out-of-stock case since 11.11.2026), and appending the variant to the product name.

## What the merchant can do here

- Toggle visibility for every field on the product page (price, status, SKU, vendor, category, characteristics, gallery, tags, descriptions) — see Settings & fields.
- Show or hide the exact stock quantity inside the status badge.
- Show or hide the BUY button, QUANTITY selector, COMPARE and WISHLIST actions.
- Link to a static page (e.g., "Delivery info") from the product page; optionally render the link as a side-panel popup.
- Include characteristic images (e.g., colour swatches) in the category-characteristics table.
- Append the selected variant value to the product H1, and pre-select an orderable variant on page load.

## What the merchant cannot do here

- Cannot show the exact stock quantity without `show_product_status` (see Business rules), or pick WHERE each field renders (see Settings & fields).
- Cannot link to multiple static pages — `details_page_id` is a single page ID.
- Cannot hide the product images entirely (only the GALLERY toggle — the main image still renders).

## Settings & fields

| Setting key | Default | Label / what it controls |
|---|---|---|
| `show_price` | `true` | **Show Price** (*Покажи Цена*) — price block |
| `details_show_buy` | `true` | **Show "Add to cart" button** (*Показване на бутон "Купи"*) — Buy button |
| `show_product_status` | `true` | **Show Products statuses** (*Покажи Статус на продукти*) — stock-status badge |
| `show_product_quantity_in_status` | `false` | **Show product quantity in status** (*Покажи количеството в статуса*) — quantity in the badge (see Business rules) |
| `show_SKU` | `true` | SKU field |
| `show_brand` | `true` | Vendor / brand link |
| `show_category` | `true` | Category link |
| `show_categories_characteristics` | `true` | Category-characteristics table (specs) |
| `show_categories_characteristics_with_images` | `false` | Render characteristic values with images (swatches) |
| `show_images_in_gallery` | `true` | Show all product images in the gallery |
| `show_compare` | `true` | Add-to-compare action |
| `show_wishlist` | `true` | Add-to-wishlist action |
| `choose_quantity` | `true` | Quantity selector |
| `show_product_description` | `true` | Full description block |
| `short_product_description` | `true` | Short description block |
| `social_media_share` | `true` | Not on the panel any more, and no theme reads it: no effect |
| `choose_display_pages` | `true` | Saved, but no theme reads it: it changes nothing on the storefront |
| `show_page` | `false` | **Show Static page** (*Покажи Статична страница*) — link to a static page |
| `details_page_id` | `0` | Page to link to when `show_page` is on (a page from [[marketing-landing-pages]]) |
| `show_link_as_popup` | `true` | **Show as sidepanel** (*Покажи като страничен панел*) — open the page link in a side panel |
| `pre_selected_variant` | `true` | **Default variant is selected** (*Варианта по подразбиране да бъде преизбран*): pre-select a variant on load (which one: see [[design-module-product-details-info-variants]]) |
| `hide_tags` | `false` | Hide tag chips |
| `variant_in_name` | `false` | Append selected variant to the H1 product name |

### Validation strings

| Scenario | Message |
|----------|---------|
| Save success | *"Widget successfully edited"* |
| Reset success | *"Widget successfully reset"* |
| `details_page_id` out of 1-2 000 000 | Field-level integer-range error |

Apart from `social_media_share` and `choose_display_pages`, the toggles above are read by every theme's product detail page. Only the SLOT (where each field renders, and styling such as a heart icon vs a button for wishlist) is theme-controlled; the merchant controls visibility, not placement.

## Business rules

### `productsDetails` is auto-injected even when missing from the theme

`productsDetails` is a SYSTEM module: even when the active theme does not declare it, the platform injects it so the card always appears on the Modules screen and the merchant can always tune the product detail page.

### `show_product_quantity_in_status` requires `show_product_status`

The quantity is added to the status badge, so the badge must be on too. The badge then reads *<status name>: <quantity>* (for example *In stock: 3*), for the variant being viewed. The quantity is added only when that variant's status is an in-stock status and the product tracks quantity; with tracking off, or an out-of-stock, request or subscribe status, the badge shows the status name alone ([[product-status-actions-buy-button]]).

### Price and Buy are separate switches

Turning **Show Price** off hides the price on the product page only; the Buy button stays as long as **Show "Add to cart" button** is on. To hide both, switch both off. Hiding prices from guests (**Show product price only for logged in users**, [[settings-cart-accounts-registration]]) is different: for a guest it removes the price and the buying area together.

### Static page link supports popup mode

When `show_page=on`, the merchant picks a page from [[marketing-landing-pages]]. The link sits with the vendor and category lines and its text is the page's own name, so a page named *Delivery info* gives a *Delivery info* link. `show_link_as_popup=on` opens the page in a side panel instead of navigating away.

### Save rebuilds the storefront

Saving stores every toggle and clears the store's page cache; allow a few minutes for product pages to reflect it.

## Related

- [[design-modules-products]] — hub.
- [[design-module-product-details-info-variants]] — variant pre-selection and variant in name.
- [[products-products]] — product editor where field VALUES are entered.
- [[products-categories]] — category record that supplies characteristics.
- [[marketing-landing-pages]] — pages that `details_page_id` can link to.
- [[design-module-product-related]] — sibling row that appears below the product detail.
- [[design-module-product-in-bundles]] — sibling row showing bundles the product belongs to.
- [[design-module-product-linked]] — sibling row of merchant-pinned linked products.

## Open questions

- ✅ Resolved (2026-11-17): `choose_display_pages` is saved with the module, but no theme template or storefront script reads it, so it has no visible effect.
