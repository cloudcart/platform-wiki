---
type: feature
nav_path: "Design → Static pages → Dynamic page → Page-builder modules → Product"
route_name: admin.pages.builder
route_path: /admin/marketing/pages/builder/{page_id?}
aliases: ["Product module", "Product detail block", "Single product block", "Модул продукт"]
tags: [design, modules, page-builder, product, marketing]
plan_gates: [storefront_builder]
created: 2026-06-10
updated: 2026-12-11
source_count: 3
---

# Product block (`product`)

> Part of [[design-modules-page-builder]]. See the category page for the other page-builder modules.

## Purpose

The **Product** block renders a full product detail view inline on a Dynamic page — image gallery, title, price, variants, description, and (when configured) detailed product information. Used for single-product landing pages, flash-sale launch pages, and campaign pages where the merchant wants the product detail surfaced without sending the customer to the product's own URL.

## Where to find it

Open a Dynamic page in [[marketing-landing-pages]] → in a column click **+ Add new widget** (*+ Добави нов модул*) → pick **Product** from the block picker.

## What the merchant can do here

- Pick the product the block surfaces (autocomplete search by name / SKU) via the `filter_value` picker.
- Pick a theme-shipped colour highlight (when the theme advertises `functions.product_showcase.color.status`).
- Pick a theme-shipped icon (when the theme advertises `functions.product_showcase.icon.status`).
- Switch the parts of the product view on or off for this block: the same switches as the product-page module ([[design-module-product-details-info]]).
- Toggle the master enable switch.

## What the merchant cannot do here

- The merchant cannot bind the block to a customer-picked product — the product is fixed at design time.
- The merchant cannot change the gallery layout, button placement, or variant picker style — those are controlled by the active theme.

## Settings & fields

| Field | Type | Default | Notes |
|-------|------|---------|-------|
| `enabled` | toggle | `true` | Master on/off. |
| `filter_value` | product picker (autocomplete) | `null` | Product ID the block surfaces. Source: `admin.autocomplete.products` route. |
| `color` | text input (hex) | `''` | Theme-shipped colour highlight. Only renders when theme advertises `functions.product_showcase.color.status`. |
| `icon` | select | `''` | Theme-shipped icon overlay. Only renders when theme advertises `functions.product_showcase.icon.status`. |

The panel also carries the product-page module's switches, saved on this block: price (`show_price`), Buy button (`details_show_buy`), product status and stock number (`show_product_status`, `show_product_quantity_in_status`), SKU, brand, category, quantity selector (`choose_quantity`), compare, wishlist, short and full description (`short_product_description`, `show_product_description`), all images in the gallery (`show_images_in_gallery`), characteristics, and the link to a static page (`show_page`, `details_page_id`, `show_link_as_popup`).

### Saving the block

The block's settings open in a modal with **Откажи** (*Cancel*) and **Запази** (*Submit*). **Запази** puts the change on the canvas, which is auto-saved as a draft until **Публикувай** — see [[landing-pages-builder-rules]].

## Business rules

### Product is fixed at design time

The bound product (`filter_value`) is picked when the merchant builds the page. To swap to a different product, the merchant edits the block. There is no runtime / customer-driven product selection.

### Its switches are its own

The block starts from the product-page module's switches and saves its own copy. On the storefront the block renders with its own values; a switch changed in the block's panel changes this block only, and the product pages keep the module's values ([[design-module-product-details-info]]).

### The product's main area only

The block shows the main area of the theme's product page, the part most themes also use for their quick-view window: the images with the theme's gallery and zoom, the name, the short description and the buying area (price, status, variants, quantity, Buy, and a countdown where the theme's buying area has one). The product page's own sections below that area, such as the tab strip with the full description and product tabs, and Linked products in the recommended section ([[design-module-product-linked]]), are not part of the block.

### Helper card when no product is picked

If the merchant hasn't picked a product yet, the block renders a helper card with a link to the product create flow — `getHelperData` returns the helper title / text / action URL.

### Theme dependencies for colour / icon

Some themes ship per-block colour / icon options (highlighted ribbon, icon overlay). The block only renders those rows when the theme's `theme_config` advertises them. On themes without those features, the colour / icon fields are hidden.

### Variants render based on the bound product

When the bound product has variants, the variant picker renders inside the block — the customer picks variant attributes (size, colour, etc.) and the price / stock updates accordingly. The merchant doesn't pre-select a variant from the block settings.

## Related

- [[design-modules-page-builder]] — hub.
- [[design-module-pb-add-to-cart]] — sibling: minimal product-bound add-to-cart button.
- [[design-module-pb-bundle-products]] — sibling: bundle showcase block.
- [[products-products]] — product catalogue (the bound product source).
- [[variants-model]] — variant model (how attribute pickers work).
- [[marketing-landing-pages]] — Dynamic pages — the surface this module appears in.

## Open questions

- 📡 **Out-of-stock behaviour.** When the bound product is out of stock, does the block hide the add-to-cart button, render disabled, or show a "notify me" toggle? (verify per theme)
