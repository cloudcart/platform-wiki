---
type: storefront-page
route_name: product.view
route_path: /product/{slug}/{cart_key?}
themes_using: [all]
aliases: ["Variant picker on the product page", "Choose a variant first", "Моля, първо изберете разновидност.", "Изберете разновидност", "Sold-out variant in the picker", "Bundle builder", "Bundle variant choice", "Избор на разновидност в комплект"]
tags: [storefront, product, variants, bundle, picker]
created: 2026-12-11
updated: 2026-12-11
source_count: 3
---

# Product detail — variant pickers and the bundle builder

## Purpose

How the shopper chooses a variant on the product page: the pickers, their labels, what a sold-out value looks like, the notice that stands in for the buy button until a variant is chosen, and how a bundle lets the shopper choose a variant for each of its products.

> Part of [[product-detail]]. See the hub for the other aspects (routing & load, layout, buying flow, JavaScript hooks).

## URL & route

The pickers sit in the product page's sidebar at `product.view` (`/product/{slug}/{cart_key?}`) and in the quick-view pop-up, which renders the same form.

## How it loads

The page renders one picker per variant parameter of the product, in the parameter order. Each picker's shape follows the parameter's **type** chosen in the admin: dropdown, radio buttons, image tiles, colour swatches, or a two-parameter table (`2d`, `numeric_alpha`); see [[products-variants-types]]. Product options (typed text, uploads, extra choices) render under the pickers ([[products-options-order-handling]]).

With **Default variant is selected** on ([[design-module-product-details-info-variants]]), the page opens with a variant already chosen in the pickers.

## What the customer sees

- **Labels.** Each picker carries the parameter's own name as the merchant typed it in the product's variant settings (for example *Size* or *Цвят*). An empty dropdown shows the placeholder **Изберете разновидност** (EN *Select variant*, key `global.ph.choose_variant`).
- **Before a variant is chosen.** On a product with variants the Add-to-cart button starts hidden and disabled. In its place a button-styled notice reads **Моля, първо изберете разновидност.** (key `global.nfy.choose_variant_first_pls`, class `choose-variant-msg-js`). Once the choices identify one variant, the notice gives way to the button, the price, SKU and stock badge follow the variant, and the gallery shows its image ([[product-detail-buying]]).
- **Sold-out values.** In dropdown, radio, image and colour pickers a value whose variant is sold out stays selectable; choosing it shows **Няма наличност** (key `global.label.out_of_stock`) instead of the buy button. In the two-parameter table pickers, a sold-out combination's cell is disabled, and hovering a cell shows its stock status.

The three texts above are keys of the storefront language file, so each is a row of **Settings → Translations** ([[settings-translations-table]]).

## Storefront behaviour

### Bundles

A bundle's page shows its products one under another instead of the product's own pickers:

- Each product shows its picture (unless the bundle hides product pictures), and, when the bundle shows product details, its name, short description and price ([[bundle-entity-attributes]]).
- A product with variants or product options gets its own pickers under it, of the same kinds and with the same labels as on a product page, printed with their parameter names.
- The bundle's quantity field and **Купи** button stay hidden until every product with variants has a variant chosen. **Default variant is selected** pre-fills each product's default (or selected) variant.
- On Add to cart, the chosen variants go into the cart with the bundle as its own products, not as separate lines ([[bundle-entity-attributes]]).
- A bundle whose status is a request shows the request button instead.

## JavaScript behaviour

Hooks for Custom CSS / JS ([[design-custom-assets]]):

| Element | Hook |
|---|---|
| A picker row | `_form-row-variant`, `_parameter` plus `_parameter-select` / `_parameter-radio` / `_parameter-numeric-alpha` |
| A picker's input | `js-parameter-choose`, `parameter-value-js` |
| Choose-a-variant notice | `choose-variant-msg-js` |
| Out-of-stock block | `out-of-stock-js` |
| Bundle block | `_bundle`, `js-bundle-products-holder` (carries `data-bundle-id`) |
| One bundle product | `_bundle-item`, `js-bundle-product` (carries `data-product-id`) |
| Its pickers | `_bundle-item-parameters` |
| Bundle quantity and button | `_bundle-actions`, `_bundle-quantity`, `_bundle-button` |

The full product-page hook catalogue is on [[product-detail-javascript]].

## Customisations available to the merchant

- The picker type of each parameter: [[products-variants-types]].
- Pre-selecting a variant: **Default variant is selected** ([[design-module-product-details-info-variants]]).
- The texts: Settings → Translations ([[settings-translations-table]]).
- A bundle's picture and detail visibility: the bundle's own settings ([[bundles-list-creation]]).

## Theme variations

The pickers and the bundle block are shared templates used by the standard themes; a theme's CSS decides their look (dropdown style, swatch size, the notice's colours).

## Known issues / by-design vs bug

- The notice is not a disabled Add-to-cart button: it is a separate element shown in the button's place until a variant is identified.

## Related

- [[product-detail]] — hub.
- [[product-detail-buying]] — what happens once a variant is chosen.
- [[products-variants-types]] — picker type per parameter.
- [[design-module-product-details-info-variants]] — pre-selected variant and variant in the product name.
- [[bundle-entity-attributes]] — bundle products and their variants in the cart.
- [[settings-translations-table]] — editing the storefront texts.

## Open questions

- Does a variant pre-selected by **Default variant is selected** reveal the stock badge on load, as a shopper's own pick does?
