---
type: feature
nav_path: "Design → Static pages → Dynamic page → Page-builder modules → Add to cart"
route_name: admin.pages.builder
route_path: /admin/marketing/pages/builder/{page_id?}
aliases: ["Add to cart module", "Add-to-cart block", "Buy button block", "Button \"add to cart\"", "Бутон \"добави в количката\"", "Модул добави в количка"]
tags: [design, modules, page-builder, add-to-cart, marketing]
plan_gates: [storefront_builder]
created: 2026-06-10
updated: 2026-12-11
source_count: 3
---

# Add to cart block (`add-to-cart`)

> Part of [[design-modules-page-builder]]. See the category page for the other page-builder modules.

## Purpose

The **Add to cart** block renders a standalone "Add to cart" button bound to a specific product. The customer clicks it and the product is added to the cart without leaving the page. Useful on landing pages where the merchant wants a single product hero with a direct purchase CTA (e.g., a flash-sale page, a single-product launch page, a campaign landing page).

## Where to find it

Open a Dynamic page in [[marketing-landing-pages]] → in a column click **+ Add new widget** (*+ Добави нов модул*) → pick **Button "add to cart"** (*Бутон "добави в количката"*) from the block picker.

## What the merchant can do here

- **Filters** (*Филтри*) — pick the product (search box *Select products* / *Избери продукти*, by name or SKU).
- **Color** (*Цвят*) — **Default** (*По подразбиране*), **Active** (*Активен*) or **Secondary** (*Вторичен*): the theme's button styles.
- **Position** (*Позиция*) — **Left** / **Center** / **Right** (*Ляво* / *Центриран* / *Дясно*).
- **Full width** (*Разпънат по ширина*) — the button stretches to the column width.
- **Override button text** (*Презапис на текста на бутона*) with **Text** (*Текст*) — a label of its own in place of *Add to cart*.
- The block's on/off switch.

## What the merchant cannot do here

- Bind the block to a product the shopper picks — the product is fixed when the page is built.
- Add a quantity or variant picker — use the Product block ([[design-module-pb-product]]).

## Settings & fields

| Field | Default | Notes |
|-------|---------|-------|
| `enabled` | on | Master on/off. |
| `filter_value` | empty | The product. Saving a product that no longer exists is refused. |
| `color` | Default | Theme button style. |
| `position` | Center | Horizontal position. |
| `full_width` | off | Stretch to the column. |
| `override_text` + `text` | off, empty | Custom label for the *Add to cart* state only. |

Save, history and publishing are the page builder's ([[marketing-landing-pages]]).

## Business rules

### The block is the listing card's Buy button

The block shows the same Buy button as a product card in a listing, for the bound product ([[products-list-card-buttons]]), so the product's own state decides what the shopper sees:

- **A product without variants, in stock** — **Add to cart** (or the override text). A click adds the product through the same request as a listing card, and the shopper gets the same confirmation as on a listing card; the cart's quantity and size limits apply as for any add ([[settings-cart-ui-behavior]]).
- **A product with variants** — a button that opens the product's details window, where the shopper picks the variant.
- **Out of stock** — a grey *Out of stock* label, not clickable.
- **Status Show as request / Show as subscribe** — that status's button and form ([[product-status-actions-buy-button]]).
- **A product without a price** — a quick-view button that opens its details.
- **Prices shown only to signed-in customers**, for a guest ([[settings-cart-accounts-registration]]) — no button.

### No product, no button

With no product picked, or when the product cannot be loaded for the storefront (deleted, or not visible to shoppers), the block shows nothing on the storefront.

### Button look

The button uses the storefront's `_button` styles, so it follows the theme's colours and the corner radius set in [[design-module-buttons-settings]].

## Related

- [[design-modules-page-builder]] — hub.
- [[design-module-pb-button]] — sibling: generic Button block with a custom link (not bound to a product).
- [[design-module-pb-product]] — sibling: full Product detail block (with variant pickers, gallery, description).
- [[design-module-buttons-settings]] — global button radii applied to this block.
- [[marketing-landing-pages]] — Dynamic pages — the surface this module appears in.
- [[products-products]] — the product the button binds to.
- [[products-list-card-buttons]] — the listing card's Buy button this block reuses.

## Open questions

None.
