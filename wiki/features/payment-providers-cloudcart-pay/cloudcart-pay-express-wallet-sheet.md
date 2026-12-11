---
type: feature
nav_path: "Settings → Payment methods → CloudCart Pay → Settings → Express checkout"
route_name: apps.cloudcart_pay.settings
route_path: /admin/payment-providers/cloudcart_pay/settings
aliases: ["Express checkout wallet sheet", "Apple Pay sheet address", "Google Pay sheet phone number", "Express checkout couriers", "Express checkout shipping options", "Express checkout no office delivery", "We don't deliver to", "The address in your wallet has no city or postcode", "Не доставяме до", "В адреса във вашия портфейл липсва град или пощенски код", "Междинна сума", "Доставка"]
tags: [paymentproviders, payment-providers, cloudcart-pay, express-checkout, apple-pay, google-pay, shipping]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 4
---

> Part of [[payment-providers-cloudcart-pay]]; an aspect of [[cloudcart-pay-express-checkout]].

# CloudCart Pay — express checkout wallet sheet

## Purpose

What the Apple Pay / Google Pay wallet sheet asks the shopper during express checkout, how couriers and the total are worked out for the address entered, and which addresses are refused, with the messages the shopper sees.

## Where to find it

- The settings: Settings → Payment methods → CloudCart Pay → **Settings** tab → **Express checkout** box (Експресно плащане). Address: `/admin/payment-providers/cloudcart_pay/settings`.
- The sheet: opens from the express buttons on the storefront pages listed on [[cloudcart-pay-express-placements]].

## What the merchant can do here

- **Limit the delivery countries** of the wallet sheet ([[cloudcart-pay-express-countries-agreements]]).
- Nothing else is set here: the couriers offered are the store's active couriers that deliver to an address.

## Settings & fields

No fields of its own. **Delivery countries** is on [[cloudcart-pay-express-button-settings]].

## Business rules

### What the wallet sheet asks

The sheet always asks for an **e-mail** and a **phone number**.

- **Something ships:** it asks for a **shipping address**, and a billing address as well, because Google Pay hands over the phone number only with it. By default any country can be chosen and gets the couriers that quote it; **Delivery countries** can limit the sheet to chosen countries or to the countries of the couriers' geo zones ([[cloudcart-pay-express-button-settings]]).
- **Nothing ships (digital):** no shipping address and no rates. The wallet's billing address becomes the order's only address, unless the store hides the billing address for digital carts (`checkout_hide_billing_address`). `checkout_digital_shipping` makes digital products shippable.
- **Gift card and wallet top-up:** no address at all. See [[wallet-gift-instrument-checkout]].

### Couriers and the total

For the address entered, the store quotes every active courier that **delivers to an address**, live, and lists them cheapest first, labelled "Courier (Service)". Delivery to a courier office or locker is not offered in express checkout: the wallet sheet hands the store a postal address only and has no office or locker picker, so every quote is for door delivery. A shopper who wants office or locker delivery uses the regular checkout, where the card form's Apple Pay and Google Pay pay with the delivery chosen there ([[cloudcart-pay-checkout-flow]]). The sheet shows **Subtotal** (Междинна сума) and **Shipping** (Доставка), and the total updates when the shopper picks another option. The final amount is always worked out by the store, never taken from the shopper's device.

The sheet's total is what the order will charge, priced as the order step prices it with CloudCart Pay as the payment method:

- **Subtotal** is the cart as the order totals it before delivery: products with the cart's discounts and fees, the **Discount** of the CloudCart Pay payment method ([[payment-providers-cloudcart-pay-settings]]), less any [[virtual-wallet|wallet]] balance the customer applies.
- Each courier option shows what it adds to that: the courier's price after free shipping and with the delivery's VAT, as the store's [[order-totals-pipeline|order totals]] work it out.

So the lines add up to the total, and the total before an address is entered is worked out the same way.

### Refused addresses

A wallet address with no courier is treated as not deliverable. An address in a country outside **Delivery countries** is refused before any courier is asked, in the sheet and again at the order step: *"We don't deliver to <country>. Please choose an address in another country."* (Не доставяме до <държава>. Моля, изберете адрес в друга държава.) A wallet address with no city, or no postcode unless `post_code_not_required` is on, is refused in the sheet and again at the order step, before anything is saved or charged. The shopper sees: *"The address in your wallet has no city or postcode. Please complete it or choose another address."* (В адреса във вашия портфейл липсва град или пощенски код. Моля, допълнете го или изберете друг адрес.)

## Related

- [[payment-providers-cloudcart-pay]] — hub.
- [[cloudcart-pay-express-checkout]] — when the buttons appear, who can buy, agreements, the order.
- [[cloudcart-pay-express-countries-agreements]] — how **Delivery countries** limits the sheet.
- [[cloudcart-pay-express-button-settings]] — the switches.
- [[wallet-gift-instrument-checkout]] — gift card and wallet top-up.
- [[order-totals-pipeline]] — how the order's totals are built.

## Open questions

- None specific to this aspect; see [[cloudcart-pay-express-checkout]].
