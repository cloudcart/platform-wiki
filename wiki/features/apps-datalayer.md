---
type: feature
nav_path: "Apps → Data Layer"
route_name: apps.datalayer.settings
route_path: /admin/apps/datalayer
aliases: ["Datalayer", "Data Layer", "GTM data layer", "Tracking data layer"]
tags: [apps, others, tracking, tag-manager, advanced]
plan_gates: []
created: 2026-05-22
updated: 2026-12-11
source_count: 7
---
# Data Layer

## Purpose

**Data Layer** integration — emits a structured **dataLayer JavaScript object** on every storefront page with rich ecommerce context (page type, products, customer info, cart contents, etc.). Used in conjunction with [[apps-google-tags]] (GTM) and other tag managers — the merchant's tags consume the data layer to fire pixels with full context (Facebook, TikTok, custom partners).

Critical for advanced tracking setups where the standard GTM data layer isn't rich enough.

## Where to find it

Sidebar → Apps → install → **Data Layer**.

## What the merchant can do here

- Install or uninstall the app. It has no settings (see below).

### What the merchant CANNOT do here
- Replace GTM — Data Layer is a SOURCE for GTM, not an alternative.

## Settings & fields

None.

## Business rules

### Companion to GTM

Data Layer is most useful when paired with [[apps-google-tags]]. Without GTM it is still read by the storefront script of [[apps-google-analytics]] and [[apps-google-dynamic]], which builds their events from it.

### Permission

Standard apps permission scope.

## How it works (verified against backend)

### Standard schema, not user-extensible
The data layer follows a fixed schema of standard ecommerce events emitted by the storefront. The merchant **cannot add custom fields** through the app's own settings — the schema is determined by CloudCart's storefront code.

Storefront page types covered (each emits its own `cc_page_data` shape):
- **Home** (`site.home`).
- **Product view** (`product.view`).
- **Category** (`category.view`).
- **Selection / smart collection**.
- **Vendor / vendors list** (`site.vendor.view`, `site.vendors`).
- **Tag** (`site.tag`).
- **Page** (a CMS page).
- **Blog list / blog article** (`blog.list`, `blog.view`, `blog.article.view`).
- **Contacts**.
- **Cart** (`cart.list`).
- **Checkout** (`checkout`, plus `checkout/login`, `checkout/register`, `checkout/shipping-address`).
- **Checkout return / thank-you** (`checkout.return`).
- **Other** (anything that doesn't match the above).

### Client-side delivery
The data layer is emitted **client-side** on every storefront page (`var cc_page_data = {...}; dataLayer.push({cc_page_data});`); there is no server-to-server variant, and the tag manager reads `dataLayer` in the browser.

### Crawlers are skipped
For bot / crawler requests, the dynamic data-layer script is not emitted (saves the customer / subscriber lookup work).

### Browser-fingerprint collection
On each storefront page load, the integration also queues a background task that records the browser (once a week per user-agent) so the marketing module can analyse the browser / device population visiting the store.

### Two-stage data layer: static `cc_page_data` + dynamic `cc_customer_data` / `cc_subscriber_data`

The data layer is built in TWO stages so it can be cached + personalised at the same time:

**Stage 1 — `cc_page_data`** is emitted inline in the page HTML at render time. It contains the page-type-specific blob (product details, cart totals, order data on `checkout.return`, etc.). This is the same payload regardless of who is viewing — cacheable, search-engine-friendly.

**Stage 2 — `cc_customer_data` + `cc_subscriber_data`** are loaded asynchronously via a dynamic JS endpoint (`/datalayer.js`). This endpoint:
- Reads the logged-in customer (the platform code) OR guest cart customer.
- Reads the subscriber UUID cookie (from the marketing campaigns module).
- Returns customer / subscriber blobs that include identifiers, names, country, group, custom fields, subscriber QR code, etc.
- Is cached per-customer for 5 minutes (`datalayer.customer.{id}`).

This split means the page HTML can be CDN/edge-cached without leaking customer identity; the customer-specific portion is filled in by a second JS request.

### Customer "country" auto-detection via MaxMind

If the customer's profile has no shipping/billing address country, the `cc_customer_data.country` defaults to the country detected from the visitor's IP via MaxMind GeoIP. Useful for personalisation tags that key off country (e.g., showing different ads to BG vs RO visitors before the customer ever logs in).

### Admin sessions are NOT injected into the dynamic data layer (except in dev)

If an admin of the store is logged in in the same browser (whether or not they opened the store through a preview), the dynamic-content endpoint skips the subscriber data lookup unless running in `inDevelopment` mode. This avoids admin previews polluting marketing analytics with admin-side activity.

### Checkout sub-pages

`/checkout/login`, `/checkout/register` and `/checkout/shipping-address` carry the checkout payload (`type: checkout`), not `type: other`.

### The order on the thank-you page

On the thank-you page `cc_page_data` holds the order (`type: checkout`, `subType: checkout`) with these keys: `id`, `status` and `status_formatted`, `fulfillment_status` and `fulfillment_status_formatted`, `subtotal`, `discount`, `total` (the grand total the customer pays), `currency` (the order's own), `locale`, `products_count`, `products`, `discounts`, `chosen_shipping` (name, price and address), `chosen_billing_address`, `chosen_shipping_address`, `billing_addresses`, `shipping_addresses`, `taxes`, `payment` (`provider`, `provider_name`, `status`, `status_formatted`), `created_at`, `vat_included`, `totals`, `url`, `customer`, `js_events`, `fast_order`, `language`. Each entry of `products` carries `id`, `parameter_id`, `name`, `category`, `category_path`, `sku`, `barcode`, `brand`, `price` (the line total), `single_price`, `quantity`, `currency`, `digital`, `availability`, `url`, `image_url` and `parameters`. A cancelled return (`status` cancel) carries the cart instead.

**`js_events`**: the first render flags the order; every later render carries `js_events: false`. Google Analytics / Google Ads, TikTok Pixel and The Marketer read the flag and send their purchase only once. The Meta pixel does not read it: it sends Purchase on every render with the same event ID, and Meta drops the repeat ([[apps-facebook-pixel-events]]). The data layer itself pushes no `purchase` event and no `ecommerce` object: a GTM container gets only the `cc_page_data` push and builds its own tags on it ([[apps-google-tags]]).

### No consent condition

`cc_page_data` and the customer script are pushed on every page whatever the visitor answered in the cookie banner; [[apps-gdpr-cookies]] decides which tags may fire, not what the data layer holds.

### `cpadm` flag distinguishes admin previews

The `cc_customer_data.cpadm` field is `1` when the browser carries a logged-in admin session of the store, `0` otherwise. Tag managers can read this and conditionally skip events when `cpadm = 1` (i.e., don't pollute analytics with admin previews). This is a separate flag from the cookie-consent / GDPR flags.

### A failed lookup leaves a partial block

If one product, category or order lookup fails, that part of `cc_page_data` is left empty and the rest is still emitted; the page renders normally.

### Where the data layer FAILS to emit useful content

The list of explicitly-mapped routes is fixed. For these routes, `type: other` is emitted with no payload:
- Showcase pages (`site.showcase`) — commented out in the code (intentional, but no data).
- Bundle list pages (`bundles.list.list`, `bundles.list.category`) — also commented out.
- Account pages, login, register (outside checkout flow).
- Any custom route not in the `match` block.

For these merchant pages, GTM tags that depend on rich product data won't get it from `cc_page_data`.

### Install-only, no settings

`/admin/apps/datalayer` is the only screen, with no settings tab and no toggles for events, page types or fields. The app is installed on every new store, and the storefront emits `cc_page_data` and loads the customer script on every page whether or not it is installed.

## Related

- [[apps]] — App Store.
- [[apps-google-tags]] — primary consumer of the data layer.
- [[checkout-v2-tracking]] — the new checkout pushes the same `cc_page_data` (the checkout as `subType: cart`, the order as `subType: checkout`).
- [[apps-google-analytics]] — uses similar event data.
- [[apps-tiktok-pixel]] / [[apps-facebook-comments]] — alternative pixel consumers.

## Open questions

_None — all questions answered above._
