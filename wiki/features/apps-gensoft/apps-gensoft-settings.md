---
type: feature
nav_path: "Apps → Gensoft → Settings & tabs"
route_name: apps.gensoft.settings
route_path: /admin/apps/gensoft/settings
aliases: ["Gensoft settings", "Gensoft WSDL", "Gensoft credentials", "Gensoft works with", "Gensoft catalog", "Gensoft database structure", "Gensoft updates fields", "Gensoft send all products", "Gensoft tabs"]
tags: [apps, erp, gensoft, settings, soap]
plan_gates: []
created: 2026-06-25
updated: 2026-12-11
source_count: 3
---

> Part of [[apps-gensoft]]. See the hub for the other aspects (sync model, product matching, reset import, diagnostics).

# Gensoft — settings & tabs

## Purpose

The Settings-tab configuration — the SOAP connection, how the merchant's Gensoft data is structured, which catalogue is imported, the match field, and import/order defaults — plus the app's tab layout.

## Where to find it

Sidebar → Apps → **Gensoft** → **Settings** tab.

## What the merchant can do here

Enter the SOAP connection + credentials, validate them, pick the catalogue and the "Works with" data model, choose the product match field, set new-product / import defaults, and set the order-export options.

## Settings & fields

### Connection (SOAP)

Gensoft connects via a **SOAP web service**. The merchant supplies, with a **Validate credentials** step (unlike most ERPs):

- **WSDL url** (`wsdl_url`) — the Gensoft SOAP / WSDL endpoint (the connection target).
- **Access employee** (`identifier`) and **Access password** (`password`) — auth (a horizontal rule separates the WSDL from this pair). A bad value fails validation with *"Invalid credentials"*; an unreachable endpoint shows *"Could not connect to Gensoft."*

### Catalogue scope

- **Use Gensoft catalog** (`catalog_id`, with `catalog_name` stored alongside) — the single Gensoft catalogue whose articles are imported; the default option is **N/A** (no specific catalogue selected). The Settings tab lists the available catalogues from Gensoft. The configured catalogue is also what the [[apps-gensoft-diagnostics|Diagnostics]] check validates still exists.

### Data model — "Works with" (Database Structure modal)

How the merchant's Gensoft data is structured (`works_with`, default **Batches**):

- **Batches** — the default.
- **Characteristics** — the article's Gensoft characteristics are also imported as the product's category properties (the storefront filters), when the product has a category.
- **None of them** — as Batches.

In every mode an article's batches become the product's variants, and the stock comes from the article's warehouse quantities ([[apps-gensoft-sync-model]]).

### Matching + sync direction

- **Compare by** (`compare_by`, default **SKU**) — Product SKU / Product barcode / Gensoft official ID; the match-field behaviour is on [[apps-gensoft-product-matching]].
- **Action** (`action`, default **Import products and update**) — **Import products and update** (create new products and update matched ones), **Update variant** (only update matched products' variants, create nothing) or **Send orders only** (push orders, don't import the catalogue). See [[apps-gensoft-sync-model]].

### Import behaviour & new-product defaults

- **Fields to be updated on change in the ERP** (`updates`, empty by default) — which fields of an already-matched product Gensoft may overwrite. The list depends on **Action**:
  - With **Import products and update**: Name, Short description, Description, Category, Vendor, Stock status (in stock/out of stock), Category Properties, Track inventory, Product status. Price, quantity and weight are not in this list: in this mode they are always taken from Gensoft for every article in the run.
  - With **Update variant**: Price, Quantity, Weight. Only the ticked ones change; with none ticked, a run only links matched variants to their Gensoft article.
  Fields left out stay CloudCart-controlled.
- **Import images** (`images`) — import each product's images.
- An article with a single batch is imported as a product without variants; several batches become variants. There is no setting for this.
- **All imported products require shipping** (`require_shipping`) — marks imports as physical; it also gates the **weight** import — when ON the product's Gensoft weight is imported (else `0`), when OFF no weight is sent. There is **no** separate "default weight" setting.
- **The quantity of each imported product must be tracked** (`quantity_tracking`) and **Continue selling** (`continue_sell`) — inventory defaults for imports; both start off, as do the other switches on this tab.
- **Publish imported products** (`publish_as_active`) / **Publish products as featured** (`publish_as_featured`) / **Publish products as new** (`publish_as_new`) — visibility defaults applied to new imports.
- **Discount** (`discount_id`) — group all Gensoft-flagged products under a CloudCart discount.

### Send-order & sweep options

- **Send all products from the order** (`all_products`) — ON sends **every** order line to Gensoft; OFF sends only products originally imported from Gensoft. Either way, lines that can't be matched by the chosen **Compare by** identifier (missing SKU / barcode / Gensoft ID) are **skipped**, so the rest of the order can still be created in Gensoft (see [[apps-gensoft-product-matching]]).
- **Update in 10 minutes** (`ten_minute_update`, marked **Paid service**) — *"Changes made to Gensoft will be reflected in the store every 10 minutes"*; shown only when **Action** is Import products and update or Update variant. Saving it on needs the plan feature `gensoft_update`; without it the save is refused with a payment-required prompt (see [[apps-gensoft-sync-model]]).

## Business rules

### Tab layout

Gensoft is the richest ERP UI: **Overview**, **Settings**, **Status** (Start / Stop), **Diagnostics** (Gensoft-only — see [[apps-gensoft-diagnostics]]), **Products** (imported products + a **Connect** modal to map a product to a Gensoft id manually — see [[apps-gensoft-product-matching]]), **Orders** (a Gensoft-side order-tracking table — which orders pushed, status, errors), and **Import history**.

## Related

- [[apps-gensoft]] — hub.
- [[apps-gensoft-product-matching]] — the `compare_by` field + manual Connect modal.
- [[apps-gensoft-sync-model]] — what `Action`, `all_products`, and `ten_minute_update` drive.
- [[apps-gensoft-diagnostics]] — validates the configured catalogue + credentials.

## Open questions

(none)
