---
type: storefront-page
route_name: cart.add
route_path: /cart/add
themes_using: [all]
tags: [storefront, cart, add-to-cart, ajax, javascript]
created: 2026-06-10
updated: 2026-12-11
source_count: 7
---

> Part of [[storefront-cart]]. See the hub for the other aspects (the three render surfaces, merchant customisation + known issues).

# Cart — actions, AJAX pipeline & JS hooks

## Purpose

Every **cart mutation** (add, update, remove, clear, discount code, checkout, shared-link and sign-in merges), the AJAX reload that keeps the cart surfaces ([[storefront-cart-surfaces]]) in sync, and the `.js-*` hooks and `cc.*` events the cart code uses.

## URL & route

The POST (and a few GET) action routes:

- `cart.add` — `/cart/add` (also `cart.add.upload` for option-file uploads).
- `cart.validate` — `/cart/validate` (pre-flight check for required option files).
- `cart.remove` — `/cart/remove/{cart_item_key?}` (GET or POST).
- `cart.clear` — `/cart/clear`.
- `cart.update` — `/cart/update`.
- `cart.update-product` — `/cart/update-product/{item_key}`.
- `cart.update-product-quantity` — `/cart/update-product-quantity/{item_key}`.
- `cart.update-bulk` — `/cart/update-bulk`.
- `cart.checkout` — `/cart/checkout` (POST — redirects to `/checkout`).
- **Discount-code link** — `cart.discount.code` — `/cart/discount:{code}`.
- **Option-file download** — `cart.file` — `/cart/file/{option_id}`.

**Middlewares** on POST cart actions: `cart_cookie`, which sets the `ccchc` cookie (60 days, secure, HTTP-only) to a check value of the cart's current content. It does not carry the cart key: a guest's cart key lives in the store session ([[storefront-cart]]).

## How it loads

Action endpoints, not pages. Each POST returns JSON (`status`, `msg`, `events`, `reload`, `replaces`); the AJAX form-submit pipeline reloads every matching `[data-ajax-box]` fragment and fires the listed `document` events.

## What the customer sees

Updated totals and lines appear in place (no full-page reload), plus a toast for removes.

## Storefront behaviour

- **Add to cart** — POST to `cart.add`. Server validates against `cart_max_products` and `cart_max_quantity` before anything is added; a breach is refused with the translated *no more than N allowed in cart* message as an error response — the cart is unchanged and no add events fire. On success the JSON response carries `events: ['cc.cart.product.addToCart', 'cc.addToCart.product.added']` (`…updated` instead of `…added` when the line was already in the cart), the formatted cart total to swap into `.js-checkout-total-formatted`, and the storefront then acts per `action_after_add_to_cart` (see [[storefront-cart-customisation]]).
- **Which adds make a new line** — a line is one product + variant + its option values (+ bundle, + subscription plan). Adding the same variant again with the same option values raises that line's quantity; with different option values it makes a separate line.
- **Update quantity** — POST to `cart.update` (or `cart.update-product-quantity/{item_key}`). Re-computes totals server-side; response includes `reload: ['.js-checkout-total-formatted']` and the `cc.cart.product.updated` event. The form-submit-ajax pipeline finds every `[data-module="cart"]` and `[data-module="cart-compact"]` element and reloads them from their `data-ajax-box` URLs — so updating the drawer quantity also updates the full-page total and the header bubble in one round-trip.
- **Bulk update** — POST to `cart.update-bulk` with `cart[variants][{key}] = qty`. One transaction: an error rolls back every change.
- **Upload a file** — `cart/option-upload`, then `cart/add-upload`, which accepts only a file this session uploaded. Refusal: en *"This file no longer exists"*, bg *"Този файл не съществува"*.
- **50-line rule** — at 50 lines or more, no bundle goes in, and no new line of a variant the cart already holds. Message: en *"You have reached 50 cart items."*, bg *"Достигнахте лимит от 50 артикули в количката."* See [[headless-cart-rules]].
- **250-line cap** — since 23 November 2026, a cart with 250 lines takes no new line of any variant, and a bundle only if all its lines fit; quantities of lines already there still change. Same message, with 250.
- **Remove a line** — GET or POST to `cart.remove/{cart_item_key}`. Returns a toast-style notification (`data-ajax="toast"`) and refires the cart-module reload.
- **Clear cart** — `cart.clear`. Deletes all items on the cart row. Fires `cc.cart.product.removed` and `cc.cart.product.deleted`, not `cc.cart.product.updated`.
- **Add discount code** — GET `cart.discount.code/{code}`. Applies the code (a regular discount or a container code); the customer is redirected to `/checkout` (or home if the cart is empty) with a translated "discount accepted" flash. See [[discount-stacking]].
- **Proceed to checkout** — the `cartForm` form action is `cart.checkout` (POST) which simply redirects to `/checkout`.
- **Shared cart link** — visiting `/cart/{key}` with a key that doesn't match the resolved cart merges that cart into the current session.
- **A product that stops being sellable after it was added** — at the next cart read, a line whose product was deactivated, moved to draft, is past its **Active to** date or not yet at its publish date, or whose variant was deleted, is removed from the cart with no message. A hidden product stays. A line with more quantity than the stock (stock tracked, no continue-selling) stays and is stopped at checkout ([[checkout-page-routing]]).
- **Customer association** — a guest's cart key is held in the store session; the moment a guest logs in or registers, their guest cart is **merged** into their stored customer cart (see [[cart-vs-order-lifecycle]] for merge semantics).

## JavaScript behaviour

Hook classes / data attributes used (verified in `_global/templates/cart/include/*.tpl` and `flair/templates/cart/*.tpl`):

- `.cart-form-js`, `.js-form-submit-ajax` — the AJAX form-submit pipeline. Posts the form, parses the JSON response (`status`, `msg`, `events`, `reload`, `replaces`), reloads matching `[data-ajax-box]` elements, fires `document` events.
- `.js-cart-clear` — "Clear cart" link binding; sends to `cart.clear` and reloads cart modules.
- `.js-cart-product-remove` — per-line remove link; `data-ajax="toast"` means the response message is shown as a toast.
- `.js-cart-product-{key}` — each line in the panel template.
- `.js-checkout-total-formatted` — the formatted subtotal, reloaded after every mutation.

(Surface-targeting attributes — `[data-ajax-box]`, `[data-module]`, `[data-effect]`, `[data-ajax-panel]`, the spinner controls — are catalogued on [[storefront-cart-surfaces]].)

Custom `cc.*` events fired by cart code (verified in the cart controller + cart templates):

- `cc.cart.product.addToCart` + `cc.addToCart.product.added` / `.updated` — fire after an add ([[storefront-cart-script-interface]]).
- `cc.cart.product.updated` — fires after a quantity update, not after an add.
- `cc.cart.product.removed`, `cc.cart.product.deleted` — fire after remove / clear.
- `cc.cart.updated` — fires after a cart-rule modification re-applies.
- `cc.cart.open.checkout` — fires when the "Continue to checkout" path is triggered.

## Customisations available to the merchant

Settings that shape mutations (full detail on [[storefront-cart-customisation]]):

- `cart_max_products`, `cart_max_quantity` — caps enforced by `cart.add`.
- `checkout_min_price` / `checkout_max_price` — do **not** gate the "Proceed to checkout" button; the cart lets the customer through and the checkout page shows a notice instead of the steps ([[checkout-page-routing]]).
- `action_after_add_to_cart` — what the UI does after a successful `cart.add`.

## Theme variations

- The action endpoints are identical across themes; only the markup that posts to them varies. The discount-code field of the cart page, the drawer and `/checkout` posts to the same `checkout.discount.code` endpoint in every theme ([[checkout-step-discount]]).

## Known issues / by-design vs bug

- **`action_after_add_to_cart=stay_on_page` still fires the add events and reloads the cart module** — no page, panel or popup opens; a short *added to cart* notice shows for half a second.

## Related

- [[storefront-cart]] — hub.
- [[storefront-cart-surfaces]] — the fragments these mutations reload.
- [[cart-vs-order-lifecycle]] — guest-to-customer cart merge semantics.
- [[discount-stacking]] — how line discounts + global discount + discount codes interact in line totals.
- [[checkout]] — where `cart.checkout` lands.
- [[headless-cart-rules]] — the same cart rules through the Storefront API.

## Open questions

- Whether the `/cart/discount:{code}` short-link mechanism is a merchant-facing feature or only used by marketing-email templates. (verify)
