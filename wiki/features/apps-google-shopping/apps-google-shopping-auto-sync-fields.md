---
type: feature
nav_path: "Apps → Google Shopping → Auto-sync"
route_name: apps.google_shopping
route_path: /admin/apps/google_shopping
aliases: ["Google Shopping update_columns", "which fields auto-resync", "Google Shopping auto-update fields", "Merchant API full product update", "Google Shopping brand re-evaluation", "полета за автоматично обновяване Google Shopping"]
tags: [apps, google, shopping, sync, events, plan-gated]
plan_gates: ["google_shopping", "google_shopping_update_products"]
created: 2026-11-17
updated: 2026-12-11
source_count: 2
---
# Google Shopping → Auto-sync: which fields an update re-sends

> Part of [[apps-google-shopping]], an aspect of [[apps-google-shopping-auto-sync]].

## Purpose

When automatic product updates are on, a product save re-sends the product to Google Merchant Center. This page covers the field checklist next to that switch (the `update_columns` allowlist), why every update sends the full product, and the brand re-evaluation a vendor change can trigger. The events that fire an update, and their gates, are on [[apps-google-shopping-auto-sync]].

## Where to find it

The checklist sits next to the **"Automatic product updates"** switch in the `settings_update` box on [[apps-google-shopping-settings]]; it has no screen of its own.

## What the merchant can do here

### The field checklist

The `update_columns` multi-select (**Select columns to update**, visible only when `update_products = 1`) lists 8 fields:

- `name` (product name / title)
- `description`
- `images`
- `price`
- `promo_price` (discount / sale price)
- `availability`
- `vendor` (brand)
- `category`

The checklist is still saved, but it does not narrow what is sent: every update sends the full product (below), including the Google category, item group, GTIN, condition, adult flag, custom attributes, dimensions and weight.

## Settings & fields

### `update_columns` allowlist

Google Shopping runs on the **Merchant API** only. The Merchant API replaces the whole stored product on every write, so every update (a product or variant save, a stock change, **Update product**, a destination change) sends the **full product**, whatever is flagged here. The product's own destination choice is kept.

Until 16.11.2026, updates sent only the flagged fields, which replaced each edited product in Merchant Center with a stub without its link, item group and category; Google could not serve those, and a store's catalogue could vanish from Merchant Center product by product as it was edited. A product stripped that way is complete again after its next update or a re-send ([[apps-google-shopping-batch-upload]]).

## Business rules

### A vendor change triggers Google's "brand" re-evaluation

When a product's vendor / brand changes, the next update sends the new brand (whether or not `vendor` is flagged) and Google re-evaluates the product against brand-restricted policies. This can flip a previously-approved product into Disapproved if the new brand is on Google's restricted list — surfaced as a disapproval reason on [[apps-google-shopping-products]].

## Related

- [[apps-google-shopping]] — hub.
- [[apps-google-shopping-auto-sync]] — the events that trigger an update, and their gates.
- [[apps-google-shopping-settings]] — `update_products` and the checklist.
- [[apps-google-shopping-feed-formatter]] — the full payload a product is built from.
- [[apps-google-shopping-products]] — delete and re-upload; disapproval reasons.

## Open questions

None specific to this aspect; see [[apps-google-shopping-auto-sync]].
