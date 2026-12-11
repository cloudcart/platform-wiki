---
type: storefront-page
route_name: cart.list
route_path: /cart/{cart_key}
themes_using: [all]
tags: [storefront, cart, drawer, compact, rendering]
created: 2026-06-10
updated: 2026-12-11
source_count: 7
---

> Part of [[storefront-cart]]. See the hub for the other aspects (cart actions / mutations, merchant customisation + known issues).

# Cart — surfaces & rendering

## Purpose

The **three cart surfaces** — full page, side panel (drawer) and header bubble — what the customer sees on each, and the shared line markup. They stay in sync via AJAX reloads ([[storefront-cart-actions]]).

## URL & route

The render (GET) routes for the three surfaces:

- **Cart full page** — `cart.list` — `/cart/{cart_key}`.
- **Cart bare entry** — `cart.site` — `/cart` (redirects to `/cart/{cart_key}`).
- **Cart drawer** — `cart.panel` — `/cart/panel/{cart_key?}` (AJAX-only, returns the panel HTML); the edit variant is `cart.panel.edit` — `/cart/panel-update/{cart_key}`.
- **Cart compact (header)** — `cart.compact` — `/cart/compact` (AJAX-only, returns the header HTML).

## How it loads

1. The bare `/cart` route immediately redirects to `/cart/{freshKey}` so the customer's browser holds a stable URL.
2. The cart instance resolves the current cart — for guests by the cart key kept in the store session (there is no cart cookie), for logged-in customers by their account. If both exist they are merged (see [[cart-vs-order-lifecycle]]).
3. If the customer arrived from a **shared cart link** (the `{key}` in the URL differs from the resolved instance key), the controller merges that cart and redirects to the resolved cart's canonical URL.
4. The template `cart.full` renders the cart HTML, wrapped in the layout and breadcrumb except in AJAX mode, which returns the fragment only.
5. **The three AJAX wrappers** (the canonical refresh selectors the storefront AJAX pipeline uses to repopulate cart HTML after any mutation):
   - Full page: `data-module="cart" data-effect="populate"`; drawer: `js-cc-cart-panel`, `data-module="cart" data-effect="replace"`; compact: `_cart-compact`, `data-module="cart-compact"` — each with its own `data-ajax-box` URL.

## What the customer sees

### Cart full page

- Breadcrumb: Home → "Cart".
- Header bar: page title "Shopping cart" + "Clear cart" link (`js-cart-clear`).
- Left column: the cart lines.
- Right column (`_cart-sidebar`):
  - **Cart totals** — subtotal, applied discounts, applied cart-rule modifications, free-shipping-amount-left message (*"%s остават за безплатна доставка"* / *"%s left to free shipping"*, desktop only on this page; every screen size in the side panel; not in the header dropdown — [[checkout-page-steps]]), total.
  - **Submit button** — *Плащане* / *Proceed to checkout* (`sf.widget.cart.act.checkout`), in the theme's own button style (`_button js-order-submit`).
  - **Optional text module** (`checkoutText` widget, **Text fields** group on the Widgets screen) below the summary, when the widget is enabled.
- **Empty state** — the notice *"Your shopping cart is empty"* (BG *"Количката е празна"*, key `sf.widget.cart.nfy.cart_is_empty`) + nothing else.

### Each cart line

- Product image (300x300 thumb, linked to product page).
- Product name (clickable to product page).
- Parameters (variant attributes — size, color, etc.).
- Product **options** (configured option values; can be file uploads — clickable to download).
- **Discounts on the line** — the line shows *quantity × price*; when a discount applies (a no-code percent discount on every product included), a line under it shows the discount amount as a negative figure followed by *(Отстъпка)*, and the line total is the price after discounts. No badge or label is added. Discount codes and cart-rule modifications show the same way.
- Weight (when set).
- **Bundle sub-products** (when the line is a bundle and the sub-product has `setting('visible_cart')` on).
- **Quantity stepper** — input with `data-uicontrol="spinner"` (or `spinnerMask` in the drawer). It cannot go below the variant's minimum quantity and steps by 1 in whole numbers; a product sold by a unit of measure ([[apps-grocery-store-overview-new]]) steps by its unit value, with the unit's decimals (e.g. 0.5 kg). The cap is the stock when stock is tracked and **Continue selling** is off, otherwise 99999. Only such a line (stock tracked, Continue selling off) carries the out-of-stock marker on the cart page: an info icon, with the text *Изчерпан* / *Out of stock* beside it when the variant's stock is 0; a variant sold under Continue selling never shows it. A line with more than the stock shows *not enough quantity left* under the name.
- **Line total** — price with options, after discounts and cart-rule modifications.
- **Remove icon** (`js-cart-product-remove`) — clicks AJAX-delete the line.

### Cart drawer (panel)

- Right-side slide-over (the `data-ajax-panel` mechanism in [[storefront-architecture]]).
- "Clear cart" link at the top.
- Same line format as above (with `cc-cart-product-` class prefix instead of `_cart-product-`).
- Footer: totals (with the free-shipping hint) + the *Плащане* / *Proceed to checkout* link, styled as a checkout-page button (`cc-button`), not with the theme's `_button` style; the CloudCart Pay express button, when on, sits beside it.

### Cart compact (header bubble)

- Cart icon + bubble count (`bubble_count` — sum of quantities).
- Subtotal label.
- When clicked: if `compact_cart_panel` setting is on → opens the cart drawer (`/cart/panel/...`); otherwise → navigates to `/cart/{key}` (full page). See [[storefront-cart-customisation]] for the settings.
- Hovering exposes a dropdown of current cart items (`_cart-compact-dropdown`).
- The compact element is **completely hidden** when `setting('show_cart')` is `no` OR when the plan doesn't include `checkout`.
- Empty cart → renders just the icon with the label "Shopping cart" (no bubble, no dropdown).

## Storefront behaviour

Surface-level behaviour only: each surface is a fragment reloaded from its own `data-ajax-box` URL after any cart mutation, so updating one surface updates all three in a single round-trip.

A signed-in customer has one cart, found by the account on every device; an add from any device lands in it. Nothing pushes a change to other devices: a page shows the cart as it was when loaded and shows another device's change at its next load or cart action. The mutations themselves (add / update / remove / clear / discount-code / checkout) live on [[storefront-cart-actions]].

## JavaScript behaviour

Surface-targeting hooks (the full hook + event inventory is on [[storefront-cart-actions]]): the `data-ajax-box` / `data-module` / `data-effect` wrappers listed under How it loads; `[data-ajax-panel="true"]` opens a route in a side panel; `[data-uicontrol="spinner"]` / `"spinnerMask"` are the quantity steppers, `[data-spinner-max]` carrying the cap.

## Customisations available to the merchant

The surfaces respond to several settings (full detail on [[storefront-cart-customisation]]):

- `show_cart` — when `no`, no cart UI shows anywhere.
- `compact_cart_panel` — clicking the header bubble opens the drawer instead of navigating to `/cart`.
- `action_after_add_to_cart` — `show_popup` (when never saved; new stores start with `go_to_cart`) / `go_to_cart` / `checkout_redirect` / `stay_on_page` ([[settings-cart-ui-behavior]]).

## Theme variations

- Each theme has its own cart page and header-bubble layout, but takes the lines and totals from the shared cart blocks; the drawer is the same shared panel in every theme. Themes differ in layout only: hover dropdown or click on the bubble, and where the checkout button sits.
- Every theme's cart page, and the drawer, show the discount-code field and the applied codes above the totals, from the same block as `/checkout` ([[checkout-step-discount]]).

## Known issues / by-design vs bug

- **Compact bubble hidden on catalogue-only sites** — `show_cart=no` (or a plan without `checkout`) hides it everywhere. By design.

## Related

- [[storefront-cart]] — hub.
- [[cart-vs-order-lifecycle]] — Cart entity lifecycle + guest-merge semantics.
- [[settings-cart]] — `show_cart`, `compact_cart_panel`, `action_after_add_to_cart`.

## Open questions

None.
