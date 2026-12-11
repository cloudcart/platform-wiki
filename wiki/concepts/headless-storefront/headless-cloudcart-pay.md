---
type: concept
nav_path: "Concept → Headless storefronts → CloudCart Pay express buttons"
aliases: ["Headless CloudCart Pay", "Headless express checkout", "cloudCartPayExpressSettings", "cloudCartPayExpressQuote", "cloudCartPayExpressSubmit", "cloudCartPayExpressCartSettle", "cloudCartPayExpressReport", "INVALID_MERCHANDISE_LINE", "X-Storefront-Host", "allowedShippingCountries", "consentsRequired", "acceptedConsentIds", "Apple Pay on a headless storefront", "Apple Pay в Nitrogen", "Експресно плащане в Nitrogen"]
tags: [nitrogen, headless, storefront-api, cloudcart-pay, express-checkout, apple-pay, google-pay, concepts]
plan_gates: []
created: 2026-11-03
updated: 2026-12-11
source_count: 2
---

> Part of [[headless-storefront]].

# Headless — CloudCart Pay express buttons

## Definition

A headless storefront can show CloudCart Pay's Apple Pay and Google Pay express buttons through the Storefront API: on a product or bundle page, and for the whole cart on its page and drawer. The buttons follow the merchant's settings ([[cloudcart-pay-express-button-settings]]). The field list comes from the API's own schema; this page gives the rules around it, including those that differ from a theme storefront.

## Scope

Covered: when to show the buttons, which domain Apple Pay is checked for, delivery countries, the order consents, who the buyer is, reporting browser failures, how a cart is settled.

The embedded card form with its wallet buttons, and the repeated `form_validation` event, are on [[headless-checkout-submit]]. Request limits are on [[headless-storefront-limits]].

## Contrasts

- **Express buttons vs the embedded form** — express pays from the wallet sheet without a checkout; the embedded form sits in the storefront's own checkout and uses `cartSubmitForCompletion`.
- **API vs theme storefront: the wallet's e-mail** — on a theme storefront, a wallet e-mail that belongs to an account places the order on that account ([[cloudcart-pay-express-checkout]]). On the API it never does: the buyer is the signed-in customer, or a guest with the wallet's e-mail.
- **`domain` vs `X-Storefront-Host`** — `domain` is an argument of one query. The header goes with every call from the storefront's server, so it also covers the cart's buttons, the quote, the order and its settlement.

## Where it applies

### When to show the buttons

`cloudCartPayExpressSettings(domain:)` answers with the buttons as the merchant set them up, or `null` when they must not be shown: CloudCart Pay is off or not connected, the merchant switched the buttons off, or no express wallet is enabled. Its `wallets` follow the express buttons' own wallet switches, not the card form's ([[cloudcart-pay-express-button-settings]]). Merchants change these settings in the admin, so refresh them at most once a minute.

Show the buttons only when the settings are not null **and** the product's or cart's `cloudCartPayExpress` is not null. In the cart, `onCart` must also be true. A cart's field is null when the cart is empty, holds a subscription, or is below the store's minimum order. A product's field is null when the product or bundle has a stock status that shows **Show as request** or **Show as subscribe for quantity** in place of Add to cart, or every variant has one, as on a theme storefront ([[cloudcart-pay-express-placements]]). A line whose chosen variant has such a status is refused by the quote and the submit with `INVALID_MERCHANDISE_LINE`: *"This product cannot be bought with Apple Pay or Google Pay."*

`guestAllowed` is false when the product or cart is digital or the store sells to registered customers only: hide the buttons from a buyer who is not signed in.

### Apple Pay and the domain

`wallets` lists Apple Pay only on a domain of the store that Apple has verified ([[cloudcart-pay-apple-pay-domain]]). The domain is taken in this order:

1. the `domain` argument;
2. the `X-Storefront-Host` header, as a bare host name, sent by the storefront's server with its private token;
3. the page the browser calls from (Origin, then Referer);
4. the API's own host.

A domain that is not one of the store's never has Apple Pay and is never registered. Without the private token the header is ignored. An unregistered domain of the store is registered on the way, as on a theme storefront.

### Pricing and placing the order

`cloudCartPayExpressQuote` prices the sheet, and is asked again on each address or courier change. Send one of `line`, `bundle` and `cartId`. For a product or bundle it does not use or change any cart the buyer has.

`cloudCartPayExpressSubmit` places and pays the order. The charge is the order's own total, never an amount the client sends. Without a selected courier or complete address the order is refused, with the reason in `userErrors`.

### Delivery countries

`allowedShippingCountries` lists the countries the merchant delivers to with the buttons (two-letter codes), or is null for any. Pass it to the wallet sheet whenever it asks for a delivery address. A wallet can still offer an address elsewhere: the quote and the submit then refuse it with a user error on the address, *"We don't deliver to <country>. Please choose an address in another country."*

### Order consents

`consentsRequired` is true when the merchant asks for the checkout's agreements before the buttons pay and the store has some. Then show the consents of `checkoutSettings.legal` (the terms pages, or the GDPR app's policies of the order form) and the marketing opt-in before the buttons, and enable the buttons only once the required ones are ticked: the wallet opens on the tap itself, so ask first. Send the accepted ids as `acceptedConsentIds`; a submit missing a required one is refused, and the accepted ones are recorded with the order.

### Reporting a failure in the browser

`cloudCartPayExpressReport` records in the store's logs what the buttons saw go wrong in the buyer's browser, as a theme storefront's buttons do: an error from CloudCart Pay's browser library, or a quote or submit call that failed, was slow, stayed unanswered or was still running when the sheet closed. A wallet sheet that gives up shows only its own message, so this is the only trace such a failure leaves for support. Send the `code` and, when known, the `wallet`, the `stage` (`quote` or `submit`), the duration and the error's details. It is best effort: it never fails, and `recorded` is false when a visitor has sent too many.

### A cart becomes the order

A cart (`cartId`) becomes the order and is removed once the payment is through. When `cloudCartPayExpressSubmit` returns a `clientSecret` (3-D Secure), call `confirmPayment` and then `cloudCartPayExpressCartSettle` before sending the buyer to `redirectUrl`. If the payment failed, the cart stays as it was. Never store or log `clientSecret`.

## Related

- [[headless-storefront]] — hub.
- [[cloudcart-pay-express-checkout]] — the buttons, the wallet sheet, the order.
- [[cloudcart-pay-express-button-settings]] — the merchant's settings.
- [[cloudcart-pay-express-placements]] — which products the buttons sell.
- [[cloudcart-pay-apple-pay-domain]] — domain verification.
- [[headless-checkout-submit]] — the embedded form and `form_validation`.
- [[headless-storefront-limits]] — request limits.
- [[headless-storefront-api]] — tokens and headers.

## Open Questions

(none)
