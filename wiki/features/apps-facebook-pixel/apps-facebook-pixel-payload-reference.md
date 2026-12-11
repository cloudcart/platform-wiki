---
type: feature
nav_path: "Apps → XML Feed → Facebook → Event payload reference"
route_name: apps.facebook.overview
route_path: /admin/apps/xml_feed/facebook
aliases: ["Facebook event payload", "Facebook event attributes", "Facebook event fingerprint", "Is this a CloudCart Facebook event", "distinguish CloudCart Facebook events", "second Facebook pixel GTM custom js", "Facebook event contents fields", "Facebook eventID external_id", "foreign Facebook pixel"]
tags: [apps, facebook, meta, pixel, capi, events, payload, debugging]
plan_gates: []
created: 2026-06-19
updated: 2026-12-11
source_count: 1
---

> Part of [[apps-facebook-pixel]]. See the hub for the other aspects (events & dedup, CAPI, page address) and the settings tab.

# Facebook Pixel — event payload reference & fingerprint

## Purpose

The exact attributes CloudCart puts in **each** Facebook (Meta) Pixel event, and **how to tell a CloudCart event apart from a foreign one** on the same storefront, for example a second Meta Pixel the merchant added via [[apps-google-tags|Google Tag Manager]] or Custom CSS/JS ([[design-custom-assets]]). Those events do not carry the attributes below.

The event **vocabulary** + dedup mechanics are on [[apps-facebook-pixel-events]]; the server-side `user_data` PII chain is on [[apps-facebook-pixel-capi]].

## Where to find it

Events fire from the storefront — there is no admin screen. Inspect them in **Meta Events Manager** (Test Events / Overview) or the browser network tab (the `fbq` call + CloudCart's `/pixel/v2/<event>` relay to the server CAPI leg).

## What the merchant can do here

Nothing is configured here: read a storefront event's attributes in Meta Events Manager or the browser network tab and compare them with the fingerprint below. The payload shape is fixed ([[apps-facebook-pixel-events]]).

## Settings & fields

This page has no settings of its own — the payload is assembled at fire time from the storefront action. Pixel ID / Access Token / CAPI toggle are on [[apps-facebook-pixel-settings]].

## The common envelope (every CloudCart event)

Every event CloudCart fires carries:

| Attribute | What it is | Foreign-pixel signature |
|---|---|---|
| **`eventID`** | CloudCart-generated dedup id, sent on **both** the browser `fbq(..., {eventID})` and the CAPI server event so Meta dedupes the two legs. | A GTM / custom pixel fires without a matched `eventID` (a reported Meta-side `pcm_plugin-set_<hash>` id is an open question on [[apps-facebook-pixel-events]]). |
| **`external_id`** | The visitor's anonymous browser ID from the storefront (the same value on the browser pixel and the server leg; inside `user_data`). **Required** — CloudCart drops the CAPI relay entirely if it's missing. | Foreign events have no `external_id`. |
| **`event_source_url`**, **`action_source = website`**, **`event_time`** | Standard CAPI envelope. | — |
| **`user_data`** (server leg) | `fbp` + `fbc` cookies, client IP, user-agent, and the hashed PII chain (email / phone / name / address) — full chain on [[apps-facebook-pixel-capi]]. | Foreign events usually send only `fbp`, no hashed PII. |
| **Customer data** (browser leg) | Meta's own script sends the browser's cookies, IP and user agent. CloudCart starts the pixel with a signed-in customer's e-mail and phone (Meta's advanced-matching fields `em` and `ph`, which Meta's script hashes), adds the shopper's e-mail (hashed) to each event, and on `InitiateCheckout` / `Purchase` passes the checkout's phone, name, city, region, country and post code with the event, which the server leg uses for its matching. With **Enable CAPI** off, this browser call is all Meta receives. | — |
| **`value`** + **`currency`** | See *Value per event* below; `currency` is the order's or the store's currency ([[multi-currency]]). | — |

## Per-event `custom_data`

| Event | `content_type` | Carries | `eventID` derivation |
|---|---|---|---|
| `PageView` | — | `url` only (no `contents`) | generated per event |
| `ViewContent` (product) | `product` | `contents[]`, `content_ids[]`, `content_name`, `content_category`, `value`, `currency` | generated per event |
| `ViewContent` (listing, with **Enable Extended ViewContent** on) | `product_group` | the same, for the listing's products; `content_name` = the listing's name | generated per event |
| `Search` | `product_group` | `search_string`, `contents[]`, `content_ids[]`, `content_name`, `value` | generated per event |
| `AddToCart` | `product` | `contents[]`, `content_ids[]`, `content_name` (titles joined with `; `), `value`, `currency` | generated per event |
| `AddToWishlist` | `product` | one product in `contents[]` / `content_ids[]`, `content_name`, `content_category`, `value`, `currency` | generated per event |
| `InitiateCheckout` / `InitiateFastCheckout` | `product` | `contents[]`, `content_ids[]`, `content_name`, `num_items`, `value`, `currency` | `md5(cart id + "_" + product ids joined by ":")` |
| `Purchase` / `FastPurchase` | `product` | `contents[]`, `content_ids[]`, `content_name`, `num_items`, `value`, `currency` | `md5(order id + "_" + product ids joined by ":")` |

### Value per event

- `ViewContent` (product) and `AddToWishlist`: the product's price, or its discounted price when it has one.
- Listing `ViewContent` and `Search`: the sum of the listed products' prices.
- `InitiateCheckout`: the sum of the cart lines' totals.
- `Purchase`: the order's grand total as the customer pays it (products, shipping and tax, minus discounts); the sum of the lines only when the order total is missing.

### Which ID `content_ids` and `contents[].id` carry

Always the **product's own ID**, never a variant or SKU: a multi-variant product sends the same ID whichever variant is chosen. A bundle sends its own product ID on its product page (`ViewContent`); in the checkout and the order (`InitiateCheckout`, `Purchase`) its component products are listed, each with its own product ID.

In the Meta catalogue feed ([[apps-xml-feed-facebook]]) a row's `g:id` is the bare product ID when the feed has one row per product, and the product ID followed by the option ids (`{product}_{v1}_{v2}_{v3}`) when it has one row per variant.

### The `contents[]` element shape — CloudCart's signature

Each item in `contents[]` is an object with CloudCart's specific keys:

`{ id, quantity, item_price, title, brand, category }` (`AddToCart` items carry `id, quantity, item_price, title` only)

(the CAPI leg adds `product_id` = the same `id`). These per-item fields are the clearest sign that an event is CloudCart's.

## Business rules — how to tell a CloudCart event from a foreign one

In Meta Events Manager (or the browser), a genuine CloudCart event shows **all** of:

1. With **Enable CAPI** on, a matched **`eventID`** across the browser and server legs, which Meta deduplicates.
2. An **`external_id`**.
3. **`contents[]`** with the `item_price` / `title` keys above (plus `content_type` = `product` / `product_group`).
4. For `Purchase` / `InitiateCheckout`, an `event_id` in the md5 shape above.

An event **missing** these — e.g. a `ViewContent` or `AddToCart` with no `contents[]`, no `content_ids` and no `value` — was **not** fired by CloudCart: every CloudCart product event carries them. Such events come from another pixel on the page ([[apps-google-tags|GTM]], Custom CSS/JS) or from Meta's own automatic events ([[apps-facebook-pixel-events-duplicates]]).

> Reminder: CloudCart events don't fire at all while the browser is logged into the store admin panel (a safeguard — see [[apps-facebook-pixel-events]]), so always test from a logged-out / incognito session.

## Related

- [[apps-facebook-pixel]] — hub.
- [[apps-facebook-pixel-events]] — event vocabulary + dedup + the admin-session testing caveat.
- [[apps-facebook-pixel-capi]] — the `user_data` PII chain + server CAPI leg.
- [[apps-google-tags]] — GTM, a common source of a second (foreign) pixel.
- [[design-custom-assets]] — Custom CSS/JS, another common source of a second pixel.
- [[multi-currency]] — the `currency` default.

## Open questions

- None.
