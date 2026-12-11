---
type: feature
nav_path: "Apps → Microinvest → Settings & tabs"
route_name: apps.microinvest.settings
route_path: /admin/apps/microinvest/settings
aliases: ["Microinvest settings", "Microinvest price field", "Microinvest updates", "disable_missings", "Microinvest debug_mode", "Microinvest tabs", "Microinvest units field"]
tags: [apps, erp, microinvest, settings, configuration]
plan_gates: []
created: 2026-06-25
updated: 2026-12-11
source_count: 3
---

> Part of [[apps-microinvest]]. See the hub for the other aspects (sync model, product matching, reset import, sync debug).

# Microinvest — settings & tabs

## Purpose

The Settings-tab configuration fields and the app's tab layout — how the merchant tells the integration which direction to sync, which field to match products by, which price slot and which product fields Microinvest may overwrite, and the defaults for new imports.

## Where to find it

Sidebar → Apps → **Microinvest** → **Settings** tab.

## What the merchant can do here

Configure the product match field, the price slot, the overwrite-allowlist, and new-product defaults — then Save.

## Settings & fields

The Settings tab persists, all under `settings.<key>`:

- **Credentials** — `identifier` (Microinvest license / account ID, required) and `password` (API access password, required). Entered on the Settings tab, not the `credentials.*` wrapper most other ERPs use. There is no separate "Validate & connect" step: the integration is always considered configured, so the merchant just clicks Save. CloudCart never connects to Microinvest with them: the Microinvest program must send the same pair with every call, and a call with another pair is answered *"Invalid credentials"*. Changing them therefore needs the same change in the Microinvest program; the product links and origin tags stay as they are.
- **Compare by** (`compare_by`) — how to match an existing CloudCart product to a Microinvest record: SKU / EAN / Barcode (or `nothing`). The full matching behaviour is on [[apps-microinvest-product-matching]].
- **Price field** (`price_field`) — which of Microinvest's 10 price slots `PriceOut1`…`PriceOut10` flows to CloudCart (default `PriceOut2`). A merchant can keep retail price in `PriceOut1` and online price in `PriceOut2`; CloudCart only reads the selected slot.
- **Updates** multi-select (`updates`) — the 7 product fields the merchant lets Microinvest overwrite on each sync: `name`, `short_description`, `description`, `category_id`, `track_inventory`, `continue_selling`, `shipping`. Fields left out stay CloudCart-controlled. Quantity, per-store quantity and the selected price are written on every push regardless of this list. Useful for hybrid setups ("Microinvest is authoritative for stock + price but I control names / descriptions in CloudCart").
- **Publish as** triplet — `publish_as_active` / `publish_as_featured` / `publish_as_new`, defaults applied to new imports.
- **Require shipping** (`require_shipping`, *"All imported products require shipping"*), **Quantity tracking** (`quantity_tracking`), **Continue sell** (`continue_sell`) — boolean defaults for new imports. With **Require shipping** on, an imported product takes its weight from Microinvest's `NormalQtty` field, read in the store's weight unit (kg or lb); with it off, the product is imported without a weight and without shipping. The `shipping` entry of **Updates** (*Require shipping*) rewrites only the product's requires-shipping flag from this switch on each sync.
- **Weight to Microinvest** — when Microinvest asks for the store's products, each variant's weight is sent in the same `NormalQtty` field, in the store's weight unit.
- **Disable missings** (`disable_missings`) — when ON, products that disappear from Microinvest's feed are set inactive on CloudCart; when OFF they stay active. Interacts with deletion detection — see [[apps-microinvest-product-matching]].
- **Discount** (`discount_id`) — a Fixed discount to hold Microinvest's sale prices. When a store-quantities upload gives an item a `DiscountPrice` above 0 and below its price, that price becomes the item's fixed price under this discount ([[marketing-discounts-fixed]]). Without a chosen discount, `DiscountPrice` is not used.
- **Units** (`units`) — appears ONLY when the **Grocery Store** optional app ([[apps-grocery-store-settings]]) is installed; switching it ON tells the import to skip product grouping, so each Microinvest unit (weight / package size) becomes its own CloudCart product instead of merging into a variant product.

## Business rules

### Tab layout

Visible tabs, in order: **Overview**, **Status**, **Settings**, **Processed products**, **Tasks** (Microinvest-specific), **Import history** (with drilldown). Microinvest does **NOT** have a Categories mapping tab — import keeps the Microinvest category structure verbatim, with no per-category routing.

### Tasks tab

Route `apps.microinvest.tasks/:taskId?` — one row per upload received from Microinvest: its kind (**product** for a products upload, **variant** for a store-quantities upload) and when it arrived. There is no status column; how the import went shows on the Status tab and in Import history. Order exports and the order numbers sent back are not listed.

## Related

- [[apps-microinvest]] — hub.
- [[apps-microinvest-product-matching]] — the `compare_by` field's matching behaviour and `disable_missings` deletion detection.
- [[apps-microinvest-sync-model]] — which side is master and the calls Microinvest makes.
- [[apps-grocery-store-settings]] — the Grocery Store app that exposes the `units` field.

## Open questions

(none)
