---
type: storefront-page
route_name: product.view
route_path: /product/{slug}/{cart_key?}
themes_using: [all]
tags: [storefront, product, add-to-cart, stock, conversion, tracking]
created: 2026-06-10
updated: 2026-12-11
source_count: 7
---

> Part of [[product-detail]]. See the hub for the other aspects (routing & load, on-page layout, JavaScript hooks & customisation).

# Product detail — the buying flow

## Purpose

Everything between "a variant is chosen" and "the product is in the cart": the price / SKU / stock rewrite, the Add-to-cart form and what follows it, the stock states and their CTAs, the quantity stepper, "Notify me", and the tracking events. The DOM these interactions touch is described on [[product-detail-layout]]; the underlying hook classes are catalogued on [[product-detail-javascript]].

## URL & route

The buying flow runs on the product page (`product.view` — `/product/{slug}/{cart_key?}`) and posts to `cart.add` (`/cart/add`). In cart "edit" mode the page is opened with a `cart_key` and the submit updates the existing line instead of adding a new one — see [[product-detail-loading]].

## How it loads

Stock state is computed server-side at load and stamped onto the status badge (`js-status-bar` `data-status`); for products with variants the badge is hidden until the customer picks a variant, then JS fills it in. The load sequence is on [[product-detail-loading]].

## What the customer sees

The Add-to-cart button reads **Купи** (key `global.act.add_to_cart`, a row of Settings → Translations, [[settings-translations-table]]); a request button shows the status's own **Button text** ([[product-status-actions-buy-button]]). Until the pickers identify a variant, and for a sold-out variant, other elements stand in the button's place: the pickers, their labels, sold-out values and a bundle's per-product choice are on [[product-detail-variant-picker]]. The CTA per stock state is under Storefront behaviour.

## Storefront behaviour

- **Variant selection** — as soon as the pickers identify a unique variant ([[product-detail-variant-picker]]), the JS pushes the matching variant's `price`, `SKU`, stock state and gallery main image into the existing DOM (`price-new-js`, `price-old-js`, `price-discount-js`, `variant-sku-js`, `js-status-bar`).
- **Add to cart** — the entire sidebar + main is wrapped in a `<form class="add-to-cart-form-js js-form-submit-ajax" action="{route('cart.add')}" method="POST">`. Submitting goes through the AJAX form-submit pipeline (see [[storefront-architecture]]) which POSTs to `cart.add` (`/cart/add`), and on success:
  - Fires, in this order, `cc.cart.product.addToCart` and then `cc.addToCart.product.added` (or `cc.addToCart.product.updated` when the product was already in the cart) on `document`, each with the whole response as data ([[storefront-cart-script-interface]]). `cc.cart.product.updated` is not fired by an add; it comes from a quantity change.
  - Follows the `action_after_add_to_cart` setting ([[settings-cart-ui-behavior]]): `show_popup` (default), `go_to_cart` (cart page or [[storefront-cart]] side panel), `checkout_redirect`, or `stay_on_page`.
  - **An up-sell comes first.** If the Up/Cross-Sell app is installed and an up-sell matches the variant, the product is **not** added yet: the up-sell window opens instead, and the add happens from the shopper's choice in it ([[marketing-up-sell-list]]). This is the Marketing UpSell system, distinct from the [[apps-bumpcart|BumpCart]] checkout-bump app.
  - **A cross-sell follows a completed add.** A Cross-Sell with the `add_to_cart` event is checked only after the product is in the cart, and opens its pop-up window or adds its products ([[cross-sell-trigger-events]]).
- **Stock states**:
  - `in-stock` — green badge, Add-to-cart enabled.
  - `out-of-stock` — when `tracking=yes` AND `continue_selling=no` AND `quantity` is below the variant's `minimum` (with the usual minimum of 1, that is `quantity=0`; see [[inventory-in-stock-badge]]); Add-to-cart button is **hidden** (replaced by "Notify me when in stock" if `request_subscribe` is configured).
  - `pre-order`, `request`, `subscribe` — render their own CTAs (request quote, subscribe to availability).
  - `continue_selling=yes` overrides 0-quantity → Add-to-cart stays enabled. See [[inventory-oversell]].
  - The full storefront badge logic (including `minimum` order-quantity blocking sellability at positive stock) is on [[inventory-in-stock-badge]].
- **Quantity stepper** — `spinnerMask` uicontrol; cap is `product_quantity_unit` when stock-tracked. When the `store_locations` app is installed and a `store_location` cookie is set, the cap is the sum of quantities at the cookie's selected shops.
- **"Edit" mode from cart** — when opened with a `cart_key` (see [[product-detail-loading]]), the submit updates that cart line's variant + options instead of adding a new line.
- **"Notify me when in stock"** — when the product's status is `subscribe`, a subscribe form appears in place of Add-to-cart (`request` shows a request button — [[product-status-actions-buy-button]]) and posts to the request-subscribe endpoint.
- **Tracking** — when the page loads, a `ViewContent` Facebook Pixel event fires (and equivalents on Google Analytics / Pinterest / TikTok), driven by `cc-analytics` injected into the head. The Add-to-cart success additionally feeds the cart-update tracking.

## JavaScript behaviour

The buying flow is driven by `.add-to-cart-form-js` / `.js-form-submit-ajax` (the form + AJAX submit), the price-block `*-js` rewrite targets, `.variant-sku-js`, `.choose-variant-msg-js`, `.js-status-bar`, and the `spinnerMask` / `select2` uicontrols. A successful add fires `cc.cart.product.addToCart` and `cc.addToCart.product.added` / `.updated`. The full verbatim catalogue is on [[product-detail-javascript]].

## Customisations available to the merchant

Settings that change the buying flow:

- `action_after_add_to_cart` — `show_popup` / `go_to_cart` / `checkout_redirect` / `stay_on_page` ([[settings-cart]]).
- `cart_max_products` — per-variant cap (also enforced at add-to-cart time).
- `cart_max_quantity` — total-cart cap.
- `show_price` (productsDetails module) — when off, no price and no Add-to-cart render (B2B catalogue mode).
- Per-product `tracking` / `continue_selling` / status (`request` / `subscribe`) — decide which CTA renders. See [[inventory-variant-model]].

The complete module-toggle list and per-product authoring options are on [[product-detail-javascript]].

## Theme variations

The buying flow is the same in every theme: the same `cart.add` POST and stock-state logic. Theme-visible differences (sticky buy bars, the `properties` theme's request buttons) are on [[product-detail-layout]].

## Known issues / by-design vs bug

- **Price block can be entirely hidden** — when `show_price` is off or prices are for logged-in customers only: the product shows with no price and no Add-to-cart.
- **A price of 0.00 shows as "Безплатно"** (key `global.free`, a row of Settings → Translations) on this page and on listing cards. The same key renders every zero price on the storefront, a discounted price of 0 included, so editing it changes them all. The admin accepts a price of 0 (only a negative price is refused), the cart adds the product like any other, and a listing card shows Add to cart for it. No per-product "hide price" flag exists; the native price-on-request routes are the **Show as request** status, `show_price` above (listing cards have their own price and buy switches, [[design-module-product-filters]]) and prices for logged-in customers only ([[settings-cart-accounts-registration]]).
- **`continue_selling=yes` keeps Add-to-cart enabled at zero stock** — by design; the product is sellable as a backorder. Stock clamps at 0 and never goes negative — see [[inventory-oversell]].
- **Two customers can race for the last unit** — under `paid`-timing decrement, stock is not reserved at add-to-cart, so simultaneous buyers can both add the last unit; the loser is caught at order time. See [[inventory-decrement-timing]].

## Related

- [[product-detail]] — hub.
- [[storefront-architecture]] — the AJAX form-submit pipeline behind Add-to-cart.
- [[storefront-cart]] — the drawer that opens after Add-to-cart succeeds.
- [[settings-cart]] — `action_after_add_to_cart`, `cart_max_products`, `cart_max_quantity`.
- [[discount-stacking]] — how the discounted price shown in the price block is computed.
- [[inventory-in-stock-badge]] — the storefront stock-badge logic + `minimum` order quantity.
- [[inventory-oversell]] — `continue_selling` and clamping at zero.
- [[inventory-decrement-timing]] — when a sold unit actually leaves stock.
- [[inventory-variant-model]] — `tracking` / `continue_selling` master switches.

## Open questions

- None at present.
