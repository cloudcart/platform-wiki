---
type: feature
nav_path: "Apps → XML Feed → CloudCart"
route_name: apps.cloudcart.overview
route_path: /admin/apps/xml_feed/cloudcart, /admin/apps/xml_feed/cloudcart/status, /admin/apps/xml_feed/cloudcart/settings, /admin/apps/xml_feed/cloudcart/mapping, /admin/apps/xml_feed/cloudcart/frame
aliases: ["CloudCart feed", "CloudCart native XML", "CloudCart full catalogue export", "native product feed"]
tags: [apps, exports, xml, feed, native, cloudcart]
plan_gates: []
created: 2026-06-11
updated: 2026-12-11
source_count: 1
---

> One of the predefined sub-feeds of [[apps-xml-feed]] (the XML Feed app). See that hub for the shared activation / settings / status / public-URL mechanics.

# CloudCart (native XML feed)

## Purpose

This sub-feed of the [[apps-xml-feed|XML Feed]] app generates CloudCart's **own native XML format** — the **most complete** of all the predefined feeds. It exposes far more of the product record than a price-comparison feed (options, properties, meta fields, units, minimum order, etc.), which makes it useful for **migrating to another CloudCart store**, feeding a generic / custom consumer, or as a full-catalogue export. For a fully bespoke field layout, use [[apps-xml-feed-generator]] instead.

## Where to find it

Sidebar → Apps → **XML Feed** → **CloudCart** (`/admin/apps/xml_feed/cloudcart`). Standard sub-feed tabs (Overview / Settings / Status); the public feed URL is shown on the app — see [[apps-xml-feed]].

## What the merchant can do here

- Activate / deactivate the native feed and copy its public URL.
- Scope which products are included (shared sub-feed controls).

## Settings & fields

The native feed exposes **no consumer-specific settings** — only the shared sub-feed controls:

- **Product filter** — category / vendor / product / tag / selection / all.
- **In-stock only** vs all products.
- **Include / exclude hidden products.** Hidden here means a product hidden from the storefront listings. Inactive products, **draft** products and products outside their publish window are never in any feed, whatever the settings; gift card and wallet products are never in it either.

(Common to every XML-Feed consumer — see [[apps-xml-feed]].)

### What the CloudCart feed includes

The fullest field set of any feed. **Per product:** id, product code, SKU, barcode, title, short description, description, minimum order, manufacturer (the vendor), weight, meta title and meta description, **category** (store path), category properties, tabs, tags, price and original price, quantity, images, and the Brand-Model brands and models when that app is installed. Unit, unit step and unit text are added with the Grocery Store app.

**Per option value** (nested under each option): name, SKU, barcode, quantity, price, discounted price and image. Weight is written once per product, from its main variant, in the store's weight unit (kg or lb, as the product form shows it, e.g. 0.25); option values carry none.

**Per store** (with the Local Pickup app, [[apps-stores]]): `quantitiesPerShop` holds one `quantity` entry per store, with `shop` (the store's name) and its quantity; each option value carries the same in `quantity_per_shops` (`shop` → `name`, `quantity`).

Custom metafield values (Settings → Metafields) are not part of the feed.

## Business rules

### Most complete export
Because it mirrors the native product record, this feed is the right choice when the **receiving system is another CloudCart store** or a tool that can consume rich product data — not when a marketplace expects its own narrow schema (use that marketplace's dedicated sub-feed).

### Prices

`price` is the price the storefront shows: the discounted price when the product has a product discount, otherwise the regular price; `original_price` is the regular price. When the discount is set to *Display discounted price as a regular price*, or carries an MSRP, both carry the discounted price. Each option value has its own `price` and `discounted_price`. Prices are those entered in the admin, in the store currency; the feed adds or removes no VAT ([[settings-taxes-pricing-display]]). Discount codes and cart-level discounts are applied in the cart, so they are not in the feed.

### One record per product
Each product is one record with its variants nested, and `<id>` is always the plain product id, so importers matching by id stay stable.

### Category is the store path
The `category` element is the store's own category breadcrumb; there is no external taxonomy mapping.

### Why a product might be missing
An inactive or draft product, one outside its publish window, a hidden product with hidden products excluded, the included-product filter, plan gating, or the feed not yet regenerated (every 4 hours). See [[apps-xml-feed]].

### Plan gating
Per-consumer (app key `app.xml_feed.cloudcart`) — see [[plan-gates]].

## Related

- [[apps-xml-feed]] — the XML Feed app hub.
- [[apps-xml-feed-generator]] — build a fully custom feed layout instead.
- [[products-categories]] — the category path the feed sends.
- [[plan-gates]] — per-consumer gating.

## Open questions

- Exact public feed URL pattern shown on the Status tab (verify).
- Whether this feed is intended/supported as a store-to-store migration source (verify).
