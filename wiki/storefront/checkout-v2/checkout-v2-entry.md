---
type: storefront-page
route_name: checkout-v2-entry
route_path: /checkout/v2/open, /checkout/v2/cart/:link, /checkout/v2/add/:lines
themes_using: [none]
aliases: ["New checkout entry", "Which carts open the new checkout", "checkoutUrl on the new checkout", "Cart link", "Checkout link with products", "Вход в новия чекаут", "Линк към чекаута с продукти"]
tags: [storefront, checkout, checkout-v2, handoff, headless, nitrogen]
created: 2026-12-11
updated: 2026-12-11
source_count: 3
---

# New checkout: the ways in

## Purpose

How a buyer reaches the [[checkout-v2|new checkout]], and which carts stay on the old one. There are three ways in: the store's own `/checkout`, the `checkoutUrl` of a headless storefront's cart, and a cart made from a `/checkout/v2/add/` link.

> Part of [[checkout-v2]]. See the hub for the other aspects (contact, delivery, payment, summary, Thank you, tracking).

## URL & route

| Way in | Address | Used by |
|---|---|---|
| The store's checkout | `/checkout` → `/checkout/v2/open` | The theme's checkout buttons |
| A cart's own link | `/checkout/v2/cart/<link>` | `Cart.checkoutUrl` of a headless (Nitrogen) storefront |
| A cart from a link | `/checkout/v2/add/<variant>:<quantity>,…` | A merchant's campaign, a message, a test |

## How it loads

### 1. From the store's `/checkout`

The buyer goes to `/checkout` as before. The store then decides:

- **Switched on for every buyer** (the switch's third state): the cart goes to the new checkout.
- **Preview**: only `/checkout?checkout_v2=1` goes to the new checkout; plain `/checkout` stays on the old one.
- **Old checkout**: nothing changes.

When the cart goes, the store hands it over with a short-lived, one-time link, so the buyer lands on `/checkout/v2/c/<id>` with the cart's lines, discount codes, note and, if signed in, their account. With the Store Locations app, the buyer's zone goes with the cart, so stock is counted for the same zone as on the store's pages ([[apps-store-locations]]).

These requests still get the **old checkout**, on a store that is switched on:

- a **wallet top-up** cart or a **gift-card purchase** cart (they open at `/checkout/<key>`);
- an **empty** cart;
- the checkout opened inside the theme's side panel (an AJAX request);
- a store domain the new checkout does not answer on yet: some domains added to the store after the switch was turned on. The switch box names them (*"Some of your domains still show the old checkout: … Turn the new checkout off and on again to move them too."*); see [[settings-cart-checkout-switch]].

A cart with a **subscription** product goes to the new checkout ([[apps-subscriptions]]).

### 2. From a headless storefront (`checkoutUrl`)

A Nitrogen storefront (or any storefront on the Storefront API) sends the buyer to its cart's `checkoutUrl`. On a store **switched on for every buyer**, that link is the cart's own link into the new checkout:

- It opens on the storefront's own domain when the new checkout answers there; otherwise on the store's main domain. The checkout's logo, **Cart** link and Thank you page lead back to the storefront.
- It works for **30 days** and as often as it is followed (back button, second tab, a cart page left open).
- The signed-in customer comes with it only while the storefront's sign-in is still valid.
- The store's state is checked when the link is followed: if the store went back to the old checkout, or the cart is one the new checkout does not take, the buyer goes to the old checkout instead.

On a store in **preview** or **off**, `checkoutUrl` is the old checkout's hand-off link (valid ten minutes). In preview, adding `?checkout_v2=1` to it opens the new checkout. See [[headless-checkout-submit]] for the storefront side.

Everything the storefront put on the cart arrives: lines, options and files, subscription plans, the signed-in customer, e-mail and phone, discount codes, the note, the delivery address and the visit's source.

### 3. A cart from a link (`/checkout/v2/add/`)

A link of the form `/checkout/v2/add/133:2,145:1` makes a new cart and opens it in the checkout: each pair is a **variant ID and its quantity** (a lone ID means one). Up to 25 lines. Optional query parameters:

- `discount=CODE`: a discount code put on the cart;
- `note=…`: the buyer's note for the store;
- `selling_plan=<id>`: a subscription plan for the lines.

The cart then opens through its own link, as a storefront's cart does, so on a store in preview or off it opens in the old checkout. If a pair is not a variant ID and a quantity, or none of the products can be added, the buyer goes to the store's cart.

## What the customer sees

A short loading cover, then the checkout page with the cart. Over the form the page may show store-wide notices:

- **Test store**: *"This is a test store: it takes orders only from its owner's e-mail."*
- **Order under the minimum / over the maximum** set under [[settings-cart-limits-and-decrement]]: the form closes with the amount and a **Back to the cart** button; the summary's offers stay beside it to make up the difference.

## Storefront behaviour

- One checkout per cart in a browser: two tabs with the same cart open the same checkout, and two different carts do not overwrite each other.
- A link that cannot be opened (expired, already used, another store's) leads to the store's `/cart`.
- The countdown discount starts when the checkout opens, as it does when the old checkout first shows it; see [[checkout-v2-summary-offers]].

## JavaScript behaviour

None of the store's scripts run here; see [[checkout-v2]].

## Customisations available to the merchant

- The switch's three states: [[settings-cart-checkout-switch]].
- Minimum and maximum order amount: [[settings-cart-limits-and-decrement]].

## Theme variations

None: the theme's checkout button leads to `/checkout` as before, and the store decides from there.

## Known issues / by-design vs bug

- A domain the switch box names as still showing the old checkout keeps it until the new checkout is turned off and on again.
- In preview, a headless storefront's `checkoutUrl` leads to the old checkout unless `?checkout_v2=1` is added.

## Related

- [[checkout-v2]]: hub.
- [[checkout]]: the old checkout these carts stay on.
- [[headless-checkout-submit]]: the headless storefront's hand-off.
- [[settings-cart-checkout-switch]]: the switch and its preview link.
- [[abandoned-cart-recovery]]: its restore link opens the store's cart page; the checkout button there leads to the new checkout on a store that is switched on.

## Open questions

- Whether themes that open the checkout in a side panel still do so on a store switched on (that request keeps the old checkout).
- Where a merchant reads the variant IDs for a `/checkout/v2/add/` link in the admin.
