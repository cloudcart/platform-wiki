---
type: concept
nav_path: "Concept → Headless storefronts → Delivery and payment on the storefront"
aliases: ["Headless shipping", "Headless delivery", "Nitrogen shipping methods", "Nitrogen payment methods", "checkoutSettings", "cartDeliveryAddressUpdate", "cartDeliveryQuote", "cartPickupPoints", "cartDeliverySlots", "cartSelectedDeliveryOptionUpdate", "cartPaymentMethodUpdate", "cart.paymentMethods", "Доставка Nitrogen", "Плащане Nitrogen"]
tags: [nitrogen, headless, storefront-api, checkout, shipping, payments, concepts]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 2
---

> Part of [[headless-storefront]].

# Headless — delivery and payment on the storefront

## Definition

A Nitrogen storefront that collects the order on its own pages, then submits it with `cartSubmitForCompletion` ([[headless-checkout-submit]]), takes the delivery address, the courier, the pickup point and the payment method through the Storefront API. The prices, the couriers and the payment methods come from the same store settings and apps as the platform's checkout ([[shipping-calculation]]); the storefront only lays them out.

## Scope

Covered:

- The checkout settings the storefront reads.
- The delivery address, courier quotes, pickup points, slots and the chosen option.
- Which payment methods a cart offers, and choosing one.
- The card form.

Not covered:

- Submitting the order and how it ends — see [[headless-checkout-submit]].
- CloudCart Pay's express buttons — see [[headless-cloudcart-pay]].
- The exact types and fields, which introspection answers.

## Contrasts

- **The store's own methods vs couriers** — the store's own delivery methods are priced as soon as the address is saved. Each courier is quoted by a call of its own.
- **Storefront checkout vs `checkoutUrl`** — with `checkoutUrl` the platform's checkout shows all of this itself. The CloudCart starter takes that path and has no delivery or payment step of its own.

## Where it applies

### What the storefront reads first

`checkoutSettings` returns what the store's checkout is set to: its fields, registration, order limits, `delivery.availableMethodTypes`, the legal texts, custom fields, whether the store is a test store, and its look. Its `maps` part follows the store's map switches: `addressMapEnabled`, `officeMapEnabled`, `lockerMapEnabled`, with the store's `googleMapsApiKey` and `googleMapsApiVersion` for drawing them.

The Storefront API has no address search of its own. The storefront draws the map and the address search with Google's own scripts, using that key.

### The delivery address

`cartDeliveryAddressUpdate` saves the address on the cart. Send `latitude`, `longitude` and `fullAddress` as the address search placed them: couriers that price by distance (Glovo, Wolt) and the store's map-drawn [[geo-zone]] areas read them. A street sent without them clears the coordinates. The same call takes a saved address of a signed-in customer, or a `pickupPointId`.

The answer already holds the store's own delivery methods, priced (`quoted: true`).

### Courier quotes

`cartDeliveryQuote(cartId, carrierHandle)` prices one courier for the cart. Call it once for each courier the cart lists without a price, in parallel. A courier that has no service for the address returns no options and no error.

### Pickup points

`cartPickupPoints` lists a courier's offices or lockers: `type`, a text `query`, `carrierHandle`, `first` (up to 250), and `near` (a point) or `bounds` (the map's visible area). Points that cannot take the cart's weight are left out.

### Point prices and slots

`cartDeliveryEstimate` gives what a courier would charge to one office, locker or store before the buyer picks it, without changing the cart; it is null when no courier serves the point or it cannot be priced now. `cartDeliverySlots` lists a method's delivery windows; when it returns any, the buyer must pick one.

### The chosen option

`cartSelectedDeliveryOptionUpdate` takes the `optionHandle`, the `deliverySlotKey` when there is one, and may take the `paymentMethodHandle` in the same call.

### Payment methods

`cart.paymentMethods` is empty until a cart that needs delivery has its delivery chosen. It then lists the store's payment methods for this cart, without those the cart does not meet:

- a method's minimum order, and its amount window;
- a credit method, which needs a billing address;
- subscription lines, which need a method that can charge again;
- the category payment restriction ([[products-categories-cart-restrictions]]);
- cash on delivery and payment on pickup, which need a courier that supports them.

A wallet that covers the whole amount leaves only the wallet ([[headless-wallet-gift-cards]]).

`cartPaymentMethodUpdate` chooses the method. A method marked `recalculatesShipping` changes the delivery price, so read the cart again after it. `cartCreditPlans` lists the instalment plans of a credit method.

### The card form

`cartPaymentSessionCreate` opens CloudCart Pay's card form in the storefront's page:

- With `inline: true` it opens whatever display the merchant chose for CloudCart Pay (popup, a page of its own or inline). Without it, only the inline setting opens one.
- `withoutWallets` leaves Apple Pay or Google Pay out of the form, for a storefront that shows their buttons separately.
- `workingWalletsOnly` also leaves out a wallet that cannot start on this domain, such as Apple Pay before Apple has verified the domain ([[cloudcart-pay-apple-pay-domain]]).

A card payment made without the form ends at `redirectUrl` ([[headless-checkout-submit]]).

## Related

- [[headless-storefront]] — hub.
- [[headless-checkout-submit]] — submitting the cart.
- [[headless-cart-rules]] — what the cart refuses before this.
- [[shipping-calculation]] — how delivery prices are worked out.
- [[headless-cloudcart-pay]] — express buttons.
- [[headless-wallet-gift-cards]] — wallet and gift cards.
- [[geo-zone]] — the store's delivery areas.

## Open Questions

_None._
