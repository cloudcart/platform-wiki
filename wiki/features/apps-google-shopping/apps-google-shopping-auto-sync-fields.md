---
type: feature
nav_path: "Apps → Google Shopping → Auto-sync"
route_name: apps.google_shopping
route_path: /admin/apps/google_shopping
aliases: ["Google Shopping update_columns", "which fields auto-resync", "Google Shopping auto-update fields", "Content API vs Merchant API updates", "Merchant API full product update", "Google Shopping brand re-evaluation", "полета за автоматично обновяване Google Shopping"]
tags: [apps, google, shopping, sync, events, plan-gated]
plan_gates: ["google_shopping", "google_shopping_update_products"]
created: 2026-11-17
updated: 2026-11-17
source_count: 2
---
# Google Shopping → Auto-sync: which fields an update re-sends

> Part of [[apps-google-shopping]], an aspect of [[apps-google-shopping-auto-sync]].

## Purpose

When automatic product updates are on, a product save re-pushes fields to Google Merchant Center. This page covers which fields the merchant can flag for re-sync (the `update_columns` allowlist), which fields are only ever sent at the first insert, how the **Google API** chosen in Settings changes what an update actually sends, and the brand re-evaluation a vendor change can trigger. The events that fire an update, and their gates, are on [[apps-google-shopping-auto-sync]].

## Where to find it

The checklist sits next to the **"Automatic product updates"** switch in the `settings_update` box on [[apps-google-shopping-settings]]; it has no screen of its own.

## What the merchant can do here

### Pick which fields auto-resync

The `update_columns` multi-select (visible only when `update_products = 1`) lets the merchant choose which 8 fields re-push on every save:

- `name` (product name / title)
- `description`
- `images`
- `price`
- `promo_price` (discount / sale price)
- `availability`
- `vendor` (brand)
- `category`

Fields NOT in this list (Google product category mapping, `item_group_id`, `gtin`, `condition`, `adult` flag, custom attributes, dimensions, weight) are set only at initial INSERT and never re-pushed — to change those on an already-uploaded product, the merchant deletes the item from Google via [[apps-google-shopping-products]] and re-uploads it.

## Settings & fields

### `update_columns` allowlist

How much an update sends depends on the **Google API** chosen on [[apps-google-shopping-settings]]:

- **Content API for Shopping**: Google merges an update into the stored product, so only the flagged fields are re-sent. Saving a product with `update_columns = [price, availability]` re-pushes only the price and availability; the description, images and brand stay as they were at insert time even if the merchant changes them in CloudCart.
- **Merchant API**: Google replaces the whole product on every write, so every update (a product or variant save, a stock change, **Update product**, a destination change) sends the **full product**, whatever is flagged here. The product's own destination choice is kept. The flags therefore do not narrow what is sent on this API.

Until 16.11.2026, Merchant API updates also sent only the flagged fields, which replaced each edited product in Merchant Center with a stub without its link, item group and category; Google could not serve those, and a store's catalogue could vanish from Merchant Center product by product as it was edited. Fixed: a product stripped that way is complete again after its next update or a re-send.

## Business rules

### `vendor` re-push triggers Google's "brand" re-evaluation

When the merchant flags `vendor` in `update_columns` and changes a product's vendor / brand, Google re-evaluates the product against brand-restricted policies. This can flip a previously-approved product into Disapproved if the new brand is on Google's restricted list — surfaced as a disapproval reason on [[apps-google-shopping-products]].

## Related

- [[apps-google-shopping]] — hub.
- [[apps-google-shopping-auto-sync]] — the events that trigger an update, and their gates.
- [[apps-google-shopping-settings]] — the Google API choice, `update_products` and the checklist.
- [[apps-google-shopping-feed-formatter]] — the full payload a product is built from.
- [[apps-google-shopping-products]] — delete and re-upload; disapproval reasons.

## Open questions

None specific to this aspect; see [[apps-google-shopping-auto-sync]].
