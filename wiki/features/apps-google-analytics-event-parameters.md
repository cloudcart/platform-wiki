---
type: feature
nav_path: "Apps → Google Analytics → Event parameters"
route_name: ""
route_path: ""
aliases: ["GA4 event parameters", "GA4 add_to_cart parameters", "GA4 view_item parameters", "GA4 begin_checkout parameters", "GA4 item_id", "Google Analytics items array", "Параметри на събитията в Google Analytics"]
tags: [apps, google, analytics, ecommerce-events, gtag]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 1
---

> Part of [[apps-google-analytics]]. See the hub for the list of events, consent and the app's settings.

# Google Analytics → what each storefront event carries

## Purpose

The parameters the storefront sends with each GA4 ecommerce event before the purchase: the product fields in `items`, the `value` and the `currency`. The `purchase` event has its own page, [[apps-google-analytics-purchase-event]].

## Where to find it

There is no screen. The events leave the visitor's browser through `gtag.js` while [[apps-google-analytics]] is active with a `G-` code. In GA4 they show in DebugView when the app's debug switch is on ([[apps-google-analytics-settings]]), and in the ecommerce reports.

## What the merchant can do here

- Check which product fields a report can group by, for example ranking products by add-to-cart.
- Tell apart `value` on cart and checkout events from the order total.

Nothing here can be changed: the parameters are fixed by the platform. For other parameters, use [[apps-google-tags]] with the merchant's own tags.

## Settings & fields

### The product ID in `item_id`

Every event identifies a product by its **SKU**. On `view_item` and the listing events, a product without a SKU is sent with its barcode, or else an internal product ID. On `view_cart`, the checkout events and the `purchase`, each line is sent with the SKU stored on the cart or order line, so a line without a SKU has an empty `item_id`. A product with a SKU keeps the same ID across the funnel.

### Parameters per event

| Event | When | `items` (per product) | `value` |
|---|---|---|---|
| `view_item` | Product page | ID, name, brand, category, price, discount | Not sent |
| `view_item_list` / `select_item` | Listing pages / a click on a product in them | ID, name, brand, category, price, discount, position in the list and list name; `select_item` also the list type (`item_list_id`) | Not sent |
| `add_to_cart` / `remove_from_cart` | A product added or removed | ID, name, brand, category, quantity, unit price, variant (its option values, comma-separated) | Sum of quantity × unit price of the added or removed lines |
| `view_cart` | Cart page | ID, name, brand, category, price, discount, quantity | Cart subtotal |
| `begin_checkout` | Checkout opened | As `view_cart` | Cart subtotal |
| `add_shipping_info` | Address step, then again when a shipping method is chosen (with `shipping_tier`, the method's name) | As `view_cart` | Cart subtotal |
| `add_payment_info` | Each pick of a payment method (with `payment_type`, the method's label) | As `view_cart` | Cart subtotal |

Every event also carries `currency`, the store's currency. `price` is the product's price after its own product discount, and `discount` is the difference to the regular price. The cart subtotal is the products' total, without shipping. None of these events carries a `transaction_id`; only the `purchase` does.

## Business rules

### Same consent and visitor rules as the purchase

The events follow the GDPR app's consent the same way as the purchase ([[apps-gdpr-overview-script-gating]]), and none is sent for crawlers or while an admin of the store is signed in in the same browser ([[apps-google-analytics]]).

### Sent from the browser only

On the platform's storefront these events are sent by the visitor's browser. Anything that stops the browser from loading Google's tag or reaching Google (an ad blocker, a privacy setting, a network filter) also stops them; the store has no server-side copy of them.

## Related

- [[apps-google-analytics]] — hub.
- [[apps-google-analytics-purchase-event]] — the `purchase` payload and value.
- [[apps-google-analytics-settings]] — the code, API secret and debug switch.
- [[apps-gdpr-overview-script-gating]] — consent rules for the Google tag.
- [[apps-google-tags]] — the merchant's own tags through Tag Manager.

## Open questions

None.
