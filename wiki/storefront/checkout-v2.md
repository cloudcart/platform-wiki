---
type: storefront-page
route_name: checkout-v2
route_path: /checkout/v2/c/:id
themes_using: [none]
aliases: ["New checkout", "Checkout V2", "One-page checkout", "Новият чекаут", "Нов чекаут", "Чекаут V2", "Плащане на една страница"]
tags: [storefront, checkout, checkout-v2, conversion, payment, shipping]
created: 2026-12-11
updated: 2026-12-11
source_count: 4
---

# New checkout (checkout V2)

## Purpose

The **new checkout** is a one-page checkout that runs beside the store's [[checkout|old checkout]]. The buyer fills in the contact, the delivery and the payment on one page, with the order summary beside the form (on a phone, behind a bar under the header). It has express payment with Apple Pay and Google Pay through CloudCart Pay, an embedded card form, courier offices and lockers on a map, saved addresses for signed-in customers, and a look the merchant sets in the appearance editor.

**Status (December 2026): no store is switched on to the new checkout yet.** The switch and the appearance editor are in the admin, but for now only CloudCart staff see and use them; see [[settings-cart-checkout-switch]]. Every store's buyers get the old checkout until the switch is turned on for that store.

Both checkouts write the same carts and orders, so a store can go back to the old checkout at any time.

## Sub-pages (in this cluster)

**What the buyer sees:**

- [[checkout-v2-entry]]: the ways in (the store's `/checkout`, a headless storefront's `checkoutUrl`, a `/checkout/v2/add/` cart link), and which carts stay on the old checkout.
- [[checkout-v2-contact-sign-in]]: the e-mail, sign-in with a code, Google and Facebook sign-in, account creation, custom fields, the marketing box, stores for registered customers only.
- [[checkout-v2-delivery]]: to an address, an office, a locker or the merchant's store; the map; couriers priced in parallel; time slots; the free-shipping bar; the default courier.
- [[checkout-v2-payment]]: the payment methods and when they appear, redirect providers, instalments, the wallet, the invoice and VIES.
- [[checkout-v2-cloudcart-pay]]: the CloudCart Pay card form in its row, and the Apple Pay and Google Pay buttons at the top of the page.
- [[checkout-v2-summary-offers]]: the order summary, discount codes, the totals rows, cross-sell, Bumper Offer, the countdown, and the merchant's own checkout blocks.
- [[checkout-v2-order-thank-you]]: placing the order, stock changes, the return from a payment provider, e-mails and order events, the Thank you page.
- [[checkout-v2-tracking]]: the store's cookie banner, pixels after consent, server events, the store's `dataLayer`, Profitshare and Trusted Shop tags.

**What the merchant controls in the admin:**

- [[settings-cart-checkout-switch]]: the **Checkout** box in Settings → Cart and checkout, with three states (old checkout, preview, new checkout for every buyer).
- [[settings-cart-checkout-appearance]]: the appearance editor at `/admin/settings/cart/appearance` (layouts, ready designs, palettes, colours, corners, logo, draft and publish).

## URL & route

- **Entry** `/checkout/v2/open`: the hand-off from the store's `/checkout`. See [[checkout-v2-entry]].
- **A cart's own link** `/checkout/v2/cart/…`: a headless storefront's `checkoutUrl` on a store that is switched on.
- **A cart made from a link** `/checkout/v2/add/…`.
- **The checkout page** `/checkout/v2/c/<id>`, and its **Thank you** page `/checkout/v2/c/<id>/thank-you`.
- **Back from a payment provider** `/checkout/v2/c/<id>/returned`.

The new checkout lives under `/checkout/v2/` on the store's own domain. Any other address under it leads back to the store's `/cart`.

## How it loads

The buyer presses the checkout button as before. On a store that is switched on, the store's `/checkout` hands the cart (and the signed-in customer) to the new checkout, which opens the page with the cart's lines, codes, note and buyer. A cart the new checkout does not take, and a store that is off, stay on the old checkout. Details: [[checkout-v2-entry]].

## What the customer sees

From top to bottom on the left: the store's logo, **Express checkout** (Apple Pay / Google Pay where CloudCart Pay offers them), **Contact**, **Delivery** (with the free-shipping bar, the ways of delivery and the couriers' prices), **Payment**, the consents and the **Complete order** button. On the right, the **order summary**: the lines, the cross-sell and Bumper Offer, the discount-code field, the totals and the total. The page is in the store's language; it has its own texts in 20 storefront languages and falls back to English for any other.

## Storefront behaviour

- Every amount is the platform's own (prices, shipping, discounts, VAT). The page does not compute money; the summary is re-read after every change.
- Choices are kept as the buyer goes: the address, the courier and the payment method are saved on the cart when chosen, so a reload or a second tab opens the same state.
- Field errors show when the buyer presses the button, not while typing.
- The store's settings for the old checkout apply here too (fields, customer access, marketing box, default courier and payment method, maps, minimum and maximum order). There is no separate set of checkout settings.

## JavaScript behaviour

The new checkout is a page of its own. The old checkout's `.js-*` hooks and `cc.*` events, the theme's scripts and apps' storefront scripts do not run in it. Tracking runs through the store's tracking apps; see [[checkout-v2-tracking]].

## Customisations available to the merchant

- The look: [[settings-cart-checkout-appearance]].
- Content blocks and product fields under the summary lines, without code: [[checkout-v2-summary-offers]] (the `checkout_block` metaobject).
- Everything set under [[settings-cart]] for the checkout (fields, accounts, marketing, defaults, maps, limits).

## Theme variations

None. The store's theme does not draw the new checkout, so a theme's checkout templates and texts do not apply to it. Its look comes only from the appearance editor.

## Known issues / by-design vs bug

- **Cross-sell and Bumper Offer show in the order summary, not in a pop-up.** The switch's confirmation says so. See [[checkout-v2-summary-offers]].
- **Wallet top-ups, gift-card purchases and empty carts go through the old checkout** for now. See [[checkout-v2-entry]].
- **A guest who types an e-mail that has an account orders with that account's code.** See [[checkout-v2-contact-sign-in]].

## Related

- [[checkout]]: the old checkout.
- [[checkout-flow]]: the cart-to-order flow both checkouts share.
- [[settings-cart]]: the Cart and checkout settings.
- [[settings-cart-checkout-switch]]: the switch.
- [[settings-cart-checkout-appearance]]: the look.
- [[headless-checkout-submit]]: how a headless storefront hands its cart to a checkout.
- [[payment-providers-cloudcart-pay]]: the card form and express wallets.

## Open questions

- When the switch becomes available to merchants themselves.
