---
type: feature
nav_path: "Apps → IT4Profit"
route_name: apps.it4profit.overview
route_path: /admin/apps/it4profit, /admin/apps/it4profit/settings, /admin/apps/it4profit/status, /admin/apps/it4profit/products, /admin/apps/it4profit/categories-mapping, /admin/apps/it4profit/import-history, /admin/apps/it4profit/import-history/:id
aliases: ["IT4Profit", "IT4Profit ERP", "ASBIS", "ASBIS IT4Profit", "enable disable button", "app active toggle", "missing enable button"]
tags: [apps, erp]
plan_gates: ["it4profit", "it4profit_total_products"]
created: 2026-05-22
updated: 2026-12-11
source_count: 20 20 12 61 79 80 81 98 101 33 100 204 250 395 398 399 400 333 701(2+1))
---
# IT4Profit (ERP)

## Purpose

**IT4Profit** integration — connects CloudCart to **ASBIS Bulgaria's B2B IT4Profit** IT distributor platform (computers, components, software). The app imports the ASBIS catalogue into the store and keeps prices and stock current.

> **On/off control appears only when the integration is configured.** The **Enable / Disable** button and the indicator next to the app name stay hidden until the credentials are saved on the **Settings** tab.

## Where to find it
Sidebar → Apps → install → **IT4Profit**.

## What the merchant can do here
- Enter the ASBIS IT4Profit account credentials.
- Map ASBIS categories to store categories, each with an optional markup.
- Set a store-wide markup on the ASBIS prices.
- Watch the runs on the Status tab and see the imported products on **Processed products**.

### What the merchant CANNOT do here
- Use it without an ASBIS IT4Profit account.
- Send orders, customers or stock to ASBIS: the integration only reads the ASBIS catalogue.
- Start a product run by hand: no control starts one; the run is scheduled.
- Choose which fields a re-run updates, or attach a discount: neither control exists for this app.

## Settings & fields
App key: **it4profit**. Settings: the two credentials and the markup (**Increase the pricing with percentage**, whole number, `%`). Category mappings are rows of their own (see below).

## Business rules
The catalogue is pulled from ASBIS into the store; nothing is sent back. The rules for matching, pricing, categories and missing products are under "How it works" below.

### Permission
Standard apps permission scope.

## How it works (verified against backend)

### Matching: the ASBIS product code
Every ASBIS product is tied to one store product through its ASBIS **product code**: the product is tagged `it4profit-<product code>` ([[external-record-mapping]]) and the code is also written as its SKU. A run updates the product carrying that tag and creates a new one when none does; there is no compare-by choice. ASBIS products with no entry in the ASBIS price list are skipped.

### Category mapping
Mapping is **required**: the Status tab stays hidden until at least one mapping exists, and deleting the last mapping marks the app not working, which stops the runs. Each ASBIS product sits in exactly one ASBIS category and product type, and that pair is the ASBIS category picked in the mapping, so a product never belongs to two mapped categories.

- One mapping row per ASBIS category: a second row for the same one is refused with *"{app} category is already mapped"*. Several ASBIS categories may point to the same store category.
- Once mappings exist, only products of mapped ASBIS categories are imported; products of unmapped ones are skipped.
- The store category is set when the product is created. A re-run does not move existing products, so re-mapping a category affects only products created after the change.

### Pricing markup
The ASBIS price is converted into the store currency and raised by the markup: price × (1 + markup / 100), rounded to cents. A category's **Percent** (0 to 500), when above 0, **replaces** the store-wide markup for that category's products; the two are not added. Each run rewrites the price of every imported product, so a changed markup or Percent reaches existing products on the next run.

### What a re-run updates
On products that already exist, a run rewrites the price, quantity, SKU and barcode, the warranty and the product's properties (the ASBIS attribute list). Name, description, images, brand and category stay as they were created. Stock tracking is switched on when ASBIS gives a quantity. A product created with no stock is created inactive, one with no price as a draft.

### Products that leave the ASBIS feed
At the start of each run, active products tagged `it4profit-…` that are no longer in the run's list are disabled (not deleted). Products of a category whose mapping was removed drop out of the list too, so they are disabled as well.

### Sync frequency
The catalogue import (`it4profit_parse`) runs every **24 hours** (86400 s). The category tree refresh (`it4profit_categories`) runs every **3 hours** (10800 s). Saving valid credentials starts a one-off category fetch (`it4profit_categories_fetch`). A run does nothing while the app is disabled or its connection is marked not working; when ASBIS refuses the credentials, the app is marked not working and the admin gets a notification. The plan's product cap (below) limits how many products a run creates and updates.

### Sync direction is PULL ONLY
Like Also, IT4Profit is a distributor-catalogue integration. Products flow from ASBIS IT4Profit → CloudCart only. CloudCart does NOT push orders or stock back to IT4Profit.


## Plan gates

This app is gated by these plan-features (see [[plan-gates]], [[plan-vs-feature-pack]], [[plan-features]]):

| Mapping | Shape | What it controls |
|---|---|---|
| `it4profit` | Access gate (install URL) | The install URL `/admin/apps/it4profit/install` is blocked when the plan lacks the feature. The app is hidden from the Apps catalog for those plans. |
| `it4profit_total_products` | Numeric (global cap) | App-specific cross-task cap on imported products from the ASBIS IT4Profit catalogue. When the cap is hit, additional products are skipped. |

Behaviour: lower plans cannot install the app. Existing installs continue working on plan downgrade until the merchant cancels — see [[plan-vs-feature-pack]] for downgrade rules.

## UI structure — tabs + sub-flows

Visible tabs: **Overview**, **Status**, **Settings**, **Categories mapping**, **Processed products**, **Import history** (+ drilldown).

### Settings tab — Asbis credentials

Two required fields: **Access username** (`username`) and **Access password** (`password`) — the ASBIS portal login (*"Access username is required"* / *"Access password is required"*). Saving checks them with ASBIS; a rejection shows ASBIS's error on the field. Below them, a progress panel follows the category fetch that a successful save starts.

After validation: the configuration panel shows the markup field **Increase the pricing with percentage**.

### Categories mapping modal

The mapping table with a side panel for each row — three fields:
- **IT4Profit category** select (searchable, required) — server-fed from ASBIS category list.
- **CloudCart category** select (searchable, required).
- **Percent** (whole number, 0–500, optional) — replaces the store-wide markup for this category when above 0.

### Processed products tab

Lists the store products the app imported: image, name, SKU, barcode, the ASBIS product code, the last update time and the last action, with a link to the product's change history. Prices are not shown there; the product's own page has them.

## Related
- [[erp-integrations]] — ERP & accounting integrations hub.
- [[external-record-mapping]] — the import-origin tagging (app_import = 'it4profit-<id>') the integration uses to track and re-find its imported products + the internal read queries.
- [[apps]] — App Store.
- [[apps-microinvest]] / [[apps-posmaster]] — alternative ERP integrations.

## Open questions

_None — all questions answered above._
