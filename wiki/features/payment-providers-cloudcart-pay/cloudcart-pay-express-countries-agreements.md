---
type: feature
nav_path: "Settings → Payment methods → CloudCart Pay → Settings → Express checkout"
route_name: apps.cloudcart_pay.settings
route_path: /admin/payment-providers/cloudcart_pay/settings
aliases: ["Delivery countries express", "Chosen countries", "By shipping zones", "All countries express", "Choose at least one country", "We don't deliver to", "Ask for the checkout agreements before paying", "Express checkout terms", "Държави за доставка при експресно плащане", "Не доставяме до"]
tags: [paymentproviders, payment-providers, cloudcart-pay, express-checkout, apple-pay, google-pay, shipping]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 2
---

> Part of [[payment-providers-cloudcart-pay]]; an aspect of the [[cloudcart-pay-express-button-settings|express checkout settings]].

# CloudCart Pay — express delivery countries and checkout agreements

## Purpose

How two fields of the **Express checkout** box behave: **Delivery countries** (which countries the wallet sheet accepts for delivery, and when every country stays allowed) and **Ask for the checkout agreements before paying** (which terms and policies the express buttons ask for before the wallet opens).

## Where to find it

Settings → Payment methods → CloudCart Pay → **Settings** tab → **Express checkout** box (Експресно плащане). Address: `/admin/payment-providers/cloudcart_pay/settings`.

## What the merchant can do here

- **Limit the delivery countries** of the wallet sheet: all countries, chosen countries, or by the couriers' shipping zones.
- **Ask for the checkout's agreements** before the buttons pay.

## Settings & fields

The two fields, their values, defaults and help texts are in the table on [[cloudcart-pay-express-button-settings]].

## Business rules

### Delivery countries

- **All countries** — any address the wallet offers can be used, as long as a courier delivers there.
- **Chosen countries** — only the countries in **Countries**. Saving with none chosen is refused: *"Choose at least one country, or allow all countries."* The list is kept when another option is picked, so switching back does not lose it.
- **By shipping zones** — the countries of the geo zones ([[settings-geo-zones]]) of the active couriers that deliver to an address. A zone covering part of a country allows the whole country; the courier's own quote then decides. Every country stays allowed, with the reason shown, when: no active courier delivers to an address; a courier delivers to the rest of the world; a zone is set as "all countries except"; a zone has an area without a country (a polygon or a distance); or the zones have no countries.

The list goes to the wallet sheet, which then offers only those countries where the wallet supports it. An address in another country is refused anyway while quoting and when the order is placed, before anything is charged, with *"We don't deliver to <country>. Please choose an address in another country."* (Не доставяме до <държава>. Моля, изберете адрес в друга държава.) Nothing is limited when nothing is shipped (digital carts, gift cards, wallet top-up). See [[cloudcart-pay-express-checkout]].

### Checkout agreements

With **Ask for the checkout agreements before paying** on, the buttons ask for the same agreements as the checkout's payment step before the wallet opens: the terms pages set in the cart settings while the GDPR app is off ([[settings-cart-marketing-consent]]), or the GDPR app's **Completing an order** policies while it is on ([[apps-gdpr-policy-forms]]), with the marketing opt-in. The shopper's side is on [[cloudcart-pay-express-checkout]]. When the store has no such agreement, the switch changes nothing.

## Related

- [[payment-providers-cloudcart-pay]] — hub.
- [[cloudcart-pay-express-button-settings]] — every field of the Express checkout and Digital wallets boxes.
- [[cloudcart-pay-express-checkout]] — the shopper's side: the wallet sheet and the refused address.
- [[settings-geo-zones]] — the geo zones behind **By shipping zones**.
- [[settings-cart-marketing-consent]] — the checkout's terms pages.
- [[apps-gdpr-policy-forms]] — the GDPR app's **Completing an order** policies.

## Open questions

- None specific to this aspect; see [[cloudcart-pay-express-button-settings]].
