---
type: feature
nav_path: "Apps → XML Feed Generator"
route_name: apps.xml_feed_generator.overview
route_path: /admin/xml-feed-generator/overview, /admin/apps/xml-feed-generator, /admin/apps/xml-feed-generator/create, /admin/apps/xml-feed-generator/edit/:id
aliases: ["XML Feed Generator", "Xml Feed Generator", "Outbound product feed", "Generic product XML feed", "Custom partner feed", "no enable disable button", "app has no active toggle"]
tags: [apps, exports, xml, feed, plan-gated]
plan_gates: ["xml_feed_generators", "xml_feed_generator_products"]
created: 2026-05-22
updated: 2026-12-11
source_count: 2
---
# XML Feed Generator (outbound product feeds)

## Purpose

**XML Feed Generator** publishes the store's product catalogue as one or more **outbound XML feeds**, each served at its own public URL for an external consumer — a marketplace, a partner / affiliate network, a price-comparison site, or an internal warehouse / accounting system — to pull on its own schedule.

The feed uses CloudCart's **own fixed XML format**; the merchant does **not** design the XML structure. What the merchant controls per feed is *which* products go in (filters), an optional price markup, UTM tags on the product links, optional access protection, and a few display toggles. For a consumer that needs a SPECIFIC pre-built structure (Google Shopping, Facebook, Skroutz, Glami, …) use [[apps-xml-feed]] instead.

> **No on/off control.** The app has no Enable / Disable button: installed means working, and **Uninstall** is the way to turn it off.

## Where to find it

Sidebar → **Apps** → install → **XML Feed Generator**. Two tabs:

- **Overview** (`/admin/xml-feed-generator/overview`) — install / app status.
- **Features** ([[apps-xml-feed-generator-features]]) — plan quota + usage.

The feed definitions are created and edited inside the app.

## What the merchant can do here

- Create **multiple** feed definitions — one per consumer.
- Choose which products each feed includes (all, or by category / vendor / tag / smart collection / specific products).
- Apply a price markup or markdown to the feed prices.
- Append `utm_source` / `utm_medium` / `utm_campaign` to the product links in the feed.
- Toggle whether the feed shows stock numbers, discounted price, hidden products, and out-of-stock products.
- Optionally password-protect the feed URL.
- Copy each feed's public URL to hand to the consumer.

### What the merchant CANNOT do here

- Design or hand-edit the XML structure — the format is fixed (CloudCart-native). For a consumer-specific layout use [[apps-xml-feed]].
- Map products to a custom schema / custom fields, or switch a feed's currency or language.
- Exceed the plan caps on number of feeds (`xml_feed_generators`) or products per feed (`xml_feed_generator_products`).

## Settings & fields

Per feed definition:

| Field | What it controls |
|---|---|
| `name` | Feed label (required, max 191). |
| `url_handle` | Slug in the public URL `/app/feed/{url_handle}`. |
| `filter` + `filter_value` | Which products: `all`, or `category` / `vendor` / `tag` / `selection` (smart collections) / `product`. A value is required for every filter except `all` (*"Filter value is required"*). |
| `manipulate_price` + `price_type` + `price_value` | **Decrease or Increase price by**: `percent` (±100) or `flat` (±100000, an amount in the store currency such as `2.50`). A negative value lowers prices. It applies to every price element of the feed: price, original price, discounted price and each variant's prices. |
| `utm_source` / `utm_medium` / `utm_campaign` | UTM params appended to product links in the feed. |
| `display_quantity` | **Include Product's Stock Levels**: on = a `<quantity>` (summed over the chosen stores when a store filter is set); off = `<stock_status>` instead (below). |
| `display_discounted_price` | **Include product's discounted price**, off by default — see *Prices* below. |
| `display_hidden_products` | **Include hidden products**, off by default. |
| `all_products` | **Include Out of stock products**, off by default: when off, only products that can be sold are included. |
| `password_protect` + `username` + `password` | Optional access protection on the feed URL — see Business rules. |
| `stores` | Per-store product filter (when the multi-store app is installed). |

## Business rules

### Fixed CloudCart XML format

Every feed uses one built-in format, the native format of [[apps-xml-feed-cloudcart]] with the product link (carrying the UTM tags) added. `<id>` is always the plain product id. **Per product:** title, short and full description, minimum order, manufacturer (the vendor), weight, SKU, barcode, meta title and description, the store category path, category properties, tabs, tags, images, and the Brand-Model brands and models when that app is installed. **Per variant**, under `<variants>`: id, SKU, barcode, minimum order, **weight**, images, quantity or stock status, prices, and its `parameters` (each option's name and value). Custom metafield values are not written. Image links point at CloudCart's CDN.

### Prices

- **Discounted price on:** `price` is the price the storefront shows (the discounted price when the product has a product discount), `original_price` the regular price, and each variant has `price` and `discounted_price`.
- **Discounted price off:** `price` is the regular price and no discounted element is written. A discount set to *Display discounted price as a regular price*, or one with an MSRP, still puts its discounted price in `price`.
- Prices are those entered in the admin, in the store currency; the feed adds or removes no VAT ([[settings-taxes-pricing-display]]).
- The feed is built without a signed-in customer, so its prices are the ones a guest sees: a discount limited to another customer group ([[customer-group-targeting]]) is not in the feed, and discount codes and cart discounts never are.

### `<stock_status>` follows "can be sold", not the status label

With stock levels off, each product and variant gets `<stock_status>` *in stock* when it can be sold, otherwise *out of stock*. It can be sold when inventory tracking is off, when selling at zero stock is allowed, or when its quantity is at least the minimum order quantity; the manual status label is not read. With **Include Out of stock products** off, every item therefore reads *in stock*.

### Public feed URL + optional access protection

Each feed is served at the public URL `/app/feed/{url_handle}` and is reachable by anyone with the link. When `password_protect` is on, the consumer must pass the credentials as URL query parameters (`?username=…&password=…`); wrong or missing credentials return **HTTP 401 — *"Access denied. Contact your key account!"***. This is lightweight URL-level protection, not standard HTTP Basic Auth. Appending `?action=download` to the URL forces a file download instead of an inline view.

### Background regeneration (~6 h)

Feeds rebuild in the background, so the merchant never waits. About **every 6 hours** every feed is rebuilt (up to the plan's feed count), whether or not anything changed; a stock change alone triggers nothing sooner. Saving a feed starts a rebuild of all feeds on the next queue pass. The stable `/app/feed/{url_handle}` address always serves the current build, redirecting to the file when it is over 10 MB. There is no incremental "changed since" parameter: a consumer always fetches the full feed. Track in-progress regenerations on [[settings-queue-view]].

### Plan gates

Two separate plan-feature limits apply: `xml_feed_generators` caps how many feed definitions the merchant can create, and `xml_feed_generator_products` caps how many products each feed may include. Hitting either opens a plan-upgrade prompt. See [[apps-xml-feed-generator-features]] for current usage.

### Uninstall deletes all feeds

Uninstalling the app deletes every feed definition and stops the background regeneration; the public feed URLs stop responding.

## Related

- [[apps]] — App Store.
- [[apps-xml-feed-generator-features]] — plan quota + usage screen.
- [[apps-xml-feed]] — predefined marketplace feeds (Google Shopping, Facebook, Skroutz, …) — use when the consumer needs a specific structure.
- [[apps-xml-sync]] — inbound counterpart (you publish a feed; sync consumes one).
- [[apps-google-shopping]] — Google-specific feed alternative.
- [[products-products]] — the product catalogue the feed draws from.
- [[settings-queue-view]] — watch in-progress feed regenerations.
- [[background-queue-inventory]] — background-process catalogue.
- [[plan-gates]] — plan-feature gating model.

## Open questions

- Whether the merchant is warned before uninstall deletes all feed definitions (verify).
