---
type: storefront-page
route_name: cart.add
route_path: /cart/add/{variant_id?}/{quantity?}
themes_using: [all]
aliases: ["Add to cart from custom JavaScript", "Cart request fields", "Cart POST fields", "cc.cart events", "Cart events payload", "Custom buy button script", "Ajax.ajax cart", "Storefront cart JavaScript API"]
tags: [storefront, cart, add-to-cart, ajax, javascript, custom-code, developer]
created: 2026-11-18
updated: 2026-12-11
source_count: 4
---

> Part of [[storefront-cart]]. The endpoints and the theme's own form pipeline are on [[storefront-cart-actions]].

# Cart — calling it from the merchant's own script

## Purpose

What a developer writing their own JavaScript for a standard-theme store (added through [[design-custom-assets]]) needs in order to put products in the cart, change it, and have the store's cart widgets follow: the request fields, the headers, the events and how to fire them. It covers the standard (Smarty) themes; the Liquid storefront engine ([[storefront-search-new]]) has scripts of its own, not described here.

## URL & route

| Action | Address | Fields |
|---|---|---|
| Add a product | `POST /cart/add` (or `/cart/add/{variant_id}/{quantity}`) | `variant_id` (the variant's ID; a product without variants has one), `quantity` (defaults to 1), `option[{field id}]` for the product's extra fields, `bundle_id` for a bundle |
| Add several products | `POST /cart/add-bulk` | `items[{product id}][variant_id]` and `items[{product id}][option][{field id}]` per product; `commit=1` on the second pass (see below) |
| Change all quantities at once | `POST /cart/update-bulk` | `cart[variants][{line key}] = quantity` |
| Change one line's quantity | `POST /cart/update-product-quantity/{line key}` | `listing_quantity` |
| Remove a line | `/cart/remove/{cart key}/{line key}` | — |

The **line key** is the key of a line in the cart; the theme prints it into the cart forms (`cart[variants][…]` inputs). The **cart key** is the cart's own 32-character key. A variant ID comes from the product page's form or the storefront's product data.

## How it loads

The requests are ordinary storefront requests in the shopper's session. What each needs:

- **Security token.** Every POST needs the page's security token, sent the way the theme's own requests send it.
- **Bots are refused.** A crawler calling a cart action gets HTTP 403 *"Forbidden"* (a crawler opening a cart page gets 404).
- **Same store only.** The requests run in the shopper's own session on the store's domain; a guest's cart is found through that session ([[storefront-cart]]).

## What the customer sees

The same as with the theme's own buttons: the product lands in the cart, the cart panel and the header count refresh, and (by the store's setting, [[settings-cart-ui-behavior]]) the cart or the checkout opens.

## Storefront behaviour

- **The checks are the theme's checks.** A request goes through the same validation as a click: the variant must exist and its product be active; the store's minimum and maximum quantities and stock rules apply ([[storefront-cart-actions]]).
- **Bulk add is the wishlist's "add all".** It adds one line per product id, quantity 1 each; the same product cannot appear twice in one call. For a signed-in customer only products in their wishlist are taken. The first call adds nothing if any product needs a variant or option choice or cannot be bought: it answers `needs_input` with the lists `ready`, `needs_input` and `not_addable` (reasons `requires_variant`, `requires_options`, `unavailable`, `out_of_stock`, `request`, `subscribe`). The second call, with `commit=1` and the choices filled in, adds every product that is ready, in one transaction, and reports the rest. Option values are taken from `option[{field id}]`; a required option left empty keeps the product in `needs_input`.
- **The add response's `reload` list** names page fragments to reload (e.g. the checkout total); `Ajax.ajax` handles it.

## JavaScript behaviour

The response of a cart action carries an `events` list. The storefront's request helper, `Ajax.ajax({url, data, type})` (global), fires each listed event on `document` with **the whole response** as its data, follows a `redirect`, and applies `replace` fragments. The add response, for example, holds `status`, `action` (`add` or `update`), `product` (the added line), `quantity`, `currency` and the events `cc.cart.product.addToCart` plus `cc.addToCart.product.added` (or `.updated` when the product was already in the cart).

The storefront refreshes its cart widgets (the cart panel, the header summary, the full cart) on any of these events: `cc.cart.product.added`, `cc.cart.product.updated`, `cc.cart.product.addToCart`, `cc.cart.product.removed`, `cc.cart.discount.added`, `cc.cart.discount.removed`, `cc.cart.shipping.setted`, `cc.cart.updated`. Other events seen in responses: `cc.cart.open.checkout`, `cc.cart.product.deleted`, `cc.cart.product.addToCart.disable-panel` (keeps the cart side panel closed).

So a script that posts through `Ajax.ajax` gets the same refresh as the theme's buttons. A script that posts with its own `fetch` or `$.ajax` gets the response but no event; it fires the event itself, e.g. `$(document).trigger('cc.cart.updated', [response])`, with the response as data.

### The `ccRoutes` address list

Every standard-theme page sets a global `window.ccRoutes` object with the addresses page scripts use: `home`, `cart`, `cart_add`, `cart_panel`, `checkout`, `bulk_cart`, `bulk_cart_embed`, `wishListMenu`, `fbPixelNew`, `update_cart_product_quantity` and `cart_clear`. `cart_panel`, `checkout`, `bulk_cart`, `update_cart_product_quantity` and `cart_clear` already carry the visitor's own cart key (the `/cart/{cart_key}` form); `cart` is the plain `/cart` address and `cart_add` takes no key. `update_cart_product_quantity` also holds the placeholder `ITEM_KEY`, to be replaced by a line's key. It is a list of addresses, not a cart API.

### No public cart object

There is no documented JavaScript cart API. The storefront has its own internal cart controller object, which is part of the theme scripts and not a stable interface. The supported surface is the requests above and the events. A page of the store can also query the storefront GraphQL API at `/api/sf` (products, search, shop data) without a token, since a call on the store's own domain is matched to the store by that domain ([[headless-storefront-api]]).

## Customisations available to the merchant

The merchant (or their developer) adds such a script in the head code of [[design-custom-assets]]; it runs on every storefront page, so the script itself checks which page it is on.

## Theme variations

All standard themes load the same shared storefront scripts, so the fields and events are the same. A theme's own markup decides where line keys and variant IDs are printed.

## Known issues / by-design vs bug

- **The widgets do not refresh after a request sent with `fetch`.** By design: the events come from the request helper. Firing the event with the response as data refreshes them.
- **A crawler-like client gets 403.** By design: cart actions are closed to bots.

## Related

- [[storefront-cart-actions]] — all cart endpoints and the theme's form pipeline.
- [[storefront-arch-js-bundles]] — the shared storefront scripts.
- [[design-custom-assets]] — where the merchant adds their own script.
- [[product-detail-javascript]] — the product page's scripts.
- [[headless-storefront-api]] — the storefront API of Nitrogen storefronts. A cart made through it follows the same rules, but the theme's widgets show the browser session's cart, which becomes the API cart only through the checkout hand-off ([[headless-cart-rules]]).

## Open questions

- How a support agent tells, from the admin, whether a given store runs on the Liquid engine or a standard theme.
