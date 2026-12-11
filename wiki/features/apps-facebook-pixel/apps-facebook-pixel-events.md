---
type: feature
nav_path: "Apps → XML Feed → Facebook → Events & dedup"
route_name: apps.facebook.overview
route_path: /admin/apps/xml_feed/facebook
aliases: ["Facebook Pixel events", "Meta standard events", "Facebook event vocabulary", "Facebook event_id dedup", "Facebook custom_data fields", "Facebook Dynamic Ads events", "Facebook events not firing when logged in admin", "test Facebook pixel without admin session", "no Facebook events for admin session", "SubscribedButtonClick", "Meta automatic events", "double AddToCart", "AddToCart fires twice", "duplicate add to cart event", "Meta over-counts AddToCart", "events I did not send"]
tags: [apps, facebook, meta, pixel, capi, events, tracking]
plan_gates: ["facebook.capi"]
created: 2026-06-10
updated: 2026-12-11
source_count: 4
---

> Part of [[apps-facebook-pixel]]. See the hub for the other aspects (CAPI gating, `event_source_url` known bug) and the settings tab.

Aspect pages:

- [[apps-facebook-pixel-events-duplicates]] — events in Meta Events Manager that CloudCart never sent (`SubscribedButtonClick`), and why one add to cart is one `AddToCart`.

# Facebook Pixel — events & dedup

## Purpose

This aspect documents **which events fire**, **when**, and **how Meta dedupes the two transport legs**. The integration fires Meta's fixed standard ecommerce event vocabulary at storefront user actions, sending each event on both the browser pixel leg (`fbq`) and the server-side [[apps-facebook-pixel-capi|CAPI]] leg with a shared `event_id`. There is no UI to add, rename, or toggle individual events — the vocabulary is fixed.

## Where to find it

The events fire automatically from the storefront once the Pixel is configured. There is no per-event screen in the admin. Configuration of the Pixel ID / Access Token / CAPI toggle that enables these events lives on [[apps-facebook-pixel-settings]].

## What the merchant can do here

- Verify that events are firing via Meta Events Manager (browser + server) — not inside CloudCart.
- Use a **Test Event Code** ([[apps-facebook-pixel-settings]]) to route server (Conversions API) events to Meta's Test Events panel.
- **Test from a browser that is NOT logged into the store's admin panel** — events are suppressed while an admin-panel session is active (see Business rules), so a logged-in admin sees no events even when the Pixel is configured correctly.

### What the merchant CANNOT do here

- Add custom events — only the fixed standard vocabulary below fires. For custom events use [[apps-google-tags]] (GTM).
- Toggle individual events on/off — they fire automatically per the customer's storefront actions.
- Change the `event_id` derivation or the dedup behaviour.

## Settings & fields

No fields of its own — see [[apps-facebook-pixel-settings]] (`pixel`, `token`, `test_event_code`, `capi_status`). The event payload assembles `custom_data` (below) and `user_data` (the PII chain on [[apps-facebook-pixel-capi]]) at fire time.

## Business rules

### Standard event vocabulary

The integration fires Meta's standard ecommerce events at storefront user actions:

| Event | Fires when | Browser pixel | CAPI server-side |
|---|---|---|---|
| `PageView` | Any storefront page view | Yes | Yes (when `data.url` set) |
| `ViewContent` (product) | Product detail page view | Yes | Yes |
| `ViewContent` (product_group) | Category, collection, vendor or tag page view, only with **Enable Extended ViewContent** on ([[apps-facebook-pixel-settings]]) | Yes | Yes |
| `Search` | Storefront search results page | Yes | Yes (see [[apps-facebook-pixel-event-source-url]]) |
| `AddToCart` | A successful add through the storefront cart (the store's add-to-cart event, from any button that uses it); a quantity change in the cart does not fire it | Yes | Yes (see [[apps-facebook-pixel-event-source-url]]) |
| `AddToWishlist` | Customer adds item to favourites | Yes | Yes (see [[apps-facebook-pixel-event-source-url]]) |
| `InitiateCheckout` / `InitiateFastCheckout` | The checkout page loads with the cart (fired from the page's data); a cart turned away before the page renders fires nothing | Yes | Yes |
| `Purchase` / `FastPurchase` | Order successfully placed | Yes | Yes |

When the store sends the shopper to checkout right after an add ([[settings-cart-ui-behavior]]), the add completes and fires `AddToCart` first; the checkout page then fires `InitiateCheckout`.

### Dedup via `event_id`

The browser pixel and the server CAPI call both carry the same `event_id`. Meta dedupes them within 48 hours, Meta's rule ([[apps-facebook-pixel-meta-side-checks]]):

- `AddToCart`, `AddToWishlist`, `ViewContent`, `PageView`, `Search` — `event_id` is generated client-side per event (`generateEventId` — hex hash).
- `InitiateCheckout`, `Purchase` (and their `Fast*` variants) — `event_id` is deterministic: an md5 of the cart id (checkout) or order id (purchase) with the product ids ([[apps-facebook-pixel-payload-reference]]), so a repeat for the same order carries the same id and Meta dedupes it.

### Events in Events Manager that look like duplicates

Meta's pixel records some events by itself (for example **`SubscribedButtonClick`** on a click of *Buy*), so an entry in Events Manager is not proof that CloudCart sent it; the platform fires a single `AddToCart` per add. How to tell the two apart, and where Meta's automatic events are switched off, is on [[apps-facebook-pixel-events-duplicates]].

### Event payload `custom_data` fields

For each event the `custom_data` object includes:

- `currency` (defaults to site currency; `AddToCart` sends the currency the shopper is viewing).
- `value` (numeric; per event on [[apps-facebook-pixel-payload-reference]]). `AddToCart` carries the sum of the added products' unit prices, not multiplied by quantity.
- `contents[]` (array of `{ id, quantity, item_price, title, brand, category }`).
- `content_ids[]` (string IDs).
- `content_name` (joined product titles for multi-item events).
- `content_type` (`product` or `product_group`).
- `search_string` (Search event only).
- `num_items` (InitiateCheckout / Purchase only).

### `Purchase` fires from the storefront, not the order pipeline

`Purchase` / `FastPurchase` fire from the storefront thank-you page after the order is successfully placed — it is a storefront client action, not a server-side hook off the [[order-processing-pipeline]]. This is why an order created via admin, API or any other channel that skips the storefront thank-you page (a point-of-sale sale included) does not fire a `Purchase` event.

It fires whenever the thank-you page renders, whatever the payment status (pending, cash on delivery, bank transfer, paid), for a test order placed on the storefront too, with no setting to exclude orders; the only exception is a return with status `cancel` (the customer cancelled at the payment page), which carries the cart and sends nothing. Its `value` is the order's grand total, what the customer pays (subtotal + shipping + tax − discounts), and its `currency` is the order's own currency, both read from the thank-you page's order data ([[apps-datalayer]]).

### Events are suppressed while an admin-panel session is active (a safeguard)

Storefront events are **not sent to Meta** when the same browser also has an **active admin-panel (sitecp) session** for the store. This is a deliberate safeguard so the merchant's / staff's own storefront browsing doesn't pollute the Pixel + Dynamic Ads data with internal traffic.

**Implication for testing:** to confirm events actually reach Meta (Events Manager / Test Events), open the storefront in a browser — or a private / incognito window — that is **not signed into the store's admin panel**. While logged into the admin, no events fire, so the setup looks broken even when the Pixel is correct. The same caveat applies to the [[apps-facebook-pixel-capi|CAPI]] server leg.

### Permission

Standard apps permission scope (any admin with Apps access can edit the Pixel config). CAPI access requires plan feature `facebook.capi`.

## Related

- [[apps-facebook-pixel]] — hub.
- [[apps-facebook-pixel-capi]] — the server-side leg that sends these events (gating + PII).
- [[apps-facebook-pixel-event-source-url]] — the page address on server events (the June 2026 issue is closed).
- [[apps-facebook-pixel-settings]] — Test Event Code + Pixel ID.
- [[apps-facebook-pixel-events-duplicates]] — events that look duplicated in Events Manager.
- [[apps-google-tags]] — GTM alternative for custom events.
- [[checkout-flow]] — where `InitiateCheckout` + `Purchase` originate.
- [[order-processing-pipeline]] — `Purchase` fires from the storefront after the order is placed (not from the pipeline).
- [[multi-currency]] — `currency` default.

## Open questions

- **Meta's "PCM" plugin and deduplication.** CloudCart sends each event to the browser pixel and to the Conversions API with the same event ID, as Meta's deduplication rule requires (https://developers.facebook.com/documentation/ads-commerce/conversions-api/deduplicate-pixel-and-server-events). A report says a Meta-side plugin ("PCM") replaces the browser event ID with `pcm_plugin-set_…`; nothing on Meta's public pages read on 18.11.2026 describes such a plugin, so whether and when it does this is open. CloudCart's code sets the same ID on both sides.
