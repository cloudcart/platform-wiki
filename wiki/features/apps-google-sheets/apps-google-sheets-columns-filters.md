---
type: feature
nav_path: "Apps → Google Sheets → Columns & filters"
route_name: apps.google_sheets.settings
route_path: /admin/apps/google_sheets/settings
aliases: ["Google Sheets columns", "Sheets column picker", "Sheets product filter", "Sheets allowed columns", "Sheets filter modes"]
tags: [apps, google, sheets, columns, filter, settings]
plan_gates: ["google_sheets"]
created: 2026-06-10
updated: 2026-12-11
source_count: 8
---
# Google Sheets → Columns & filters

> Part of [[apps-google-sheets]]. See the hub for related aspects (upload, download, sync pipeline, OAuth).

## Purpose

Documents **what data the sync moves** — which product attributes become spreadsheet columns and which products are included — plus the two important gotchas: the Discount column only supports one discount type, and the upload pipeline honours fewer filter modes than the Settings UI offers. The merchant controls both from the Settings tab.

## Where to find it

Sidebar → Apps → Google Sheets → **Settings tab** (`/admin/apps/google_sheets/settings`) → the **Allowed columns** and **Filter** boxes. The full field-level UI is on [[apps-google-sheets-settings]].

## What the merchant can do here

- Choose which product attributes appear as spreadsheet columns (`allowed_columns`).
- Choose which products are included (`filter_group` + `filter_group_value`).
- Optionally add a **Discount** column sourced from a fixed-type discount campaign.

### What the merchant CANNOT do here

- Reorder columns or transform values — the platform writes the raw column values in a fixed structure.
- Map an arbitrary CloudCart custom field as a column — only the built-in catalogue (+ the compact `Variations` column) is available.
- Effectively filter by `tag` or `selection` on Upload — those resolve for display only (below).

## Settings & fields

### The fixed column catalogue

The merchant picks any combination of these built-in columns:

- Product name
- Meta title
- Short description
- Description
- Meta description
- Brand
- Category
- Shipping — the product's **Requires shipping** switch, `yes` or `no`
- Track quantity
- Continue selling
- Sort order
- Minimum quantity
- Variations
- Tags
- Images
- Url — the product's full storefront address. It is written on Upload only: Download never reads it, so editing it in the sheet changes no product address and creates no redirect.
- Discount (only when a `discount_id` is also chosen)

**App-conditional columns** (only when the corresponding app is installed):

- **Units** — only when [[apps-grocery-store-overview-new]] is installed.
- **Suppliers** — only when the Suppliers app is installed.
- **Stores** — only when [[apps-stores]] is installed.

**Default-checked columns at first install:** Product name, Variations, Images, Url. `allowed_columns` is required — the merchant cannot save an empty selection (*"You have not selected any columns to export"*).

### The filter modes

`filter_group` offers six choices (only the first four narrow the Upload, see Business rules):

- `all` — all products.
- `category` — products in selected categories.
- `vendor` — products from selected vendors.
- `product` — specific products picked one-by-one.
- `tag` — products with specific tags.
- `selection` — products in smart collections (Product Selections).

The Settings UI shows each choice as chips with the names (category, vendor, product, tag, collection).

## Business rules

### The Discount column only supports `fixed`-type discounts

The Discount dropdown is populated **only with `fixed`-price discount campaigns**. Percent / bulk / quantity discounts never appear — so a merchant who only runs percent discounts has nothing to pick. If the Discount column is selected, a `discount_id` is required at save (*"You have not selected a discount"*); without a chosen discount, the Discount column is dropped from the allowed-columns list at save time. The chosen discount's discounted price fills the column on Upload.

### Upload honours only `all`, `category`, `vendor` and `product`

The Settings screen **accepts** `tag` and `selection` and shows their chips, but the **upload job only branches on `category`, `vendor`, and `product`**. If the merchant picks `tag` or `selection`, the upload silently falls through to **"all products"** — the filter is effectively ignored. So in practice only **category, vendor, and the individual product picker** actually narrow the upload set.

### No column ordering or value transforms

The column picker is a multi-select against the fixed catalogue above. There is no UI to reorder columns in the spreadsheet or to transform values (uppercase, regex-replace, etc.) — the platform writes whatever each column's value is. Choosing **Variations** adds one row per variant, with Variant ID, SKU, Barcode, Variety 1–3 name and value, Price, Quantity, Minimum quantity and Weight columns. **Featured**, **Active**, **New** and **Hidden** are always added, whatever is picked.

### Prices, weight and barcode live in the Variations rows

There is no product-level Price, Weight or Barcode column: these are per variant, so they reach the sheet only when **Variations** is chosen. A product without variant options still has its one variant, so it gets exactly one row, with its price, SKU, barcode, quantity and weight. The Weight is written in the store's weight unit (kg or lb, up to 3 decimals), the same value the product form shows. Without Variations the sheet carries no prices at all.

### Stores column

With [[apps-stores]] installed, **Stores** adds the columns Store ID and Store name. The Upload leaves both empty: it writes no per-store quantities. On Download, a variant row that carries a Store ID sets that store's quantity of the row's Variant ID to the row's **Quantity**; 0 is saved as 0 and the store's row is kept. A Store ID that is not one of the store's stores makes that product fail to save ([[apps-google-sheets-download]]).

## Related

- [[apps-google-sheets]] — hub.
- [[apps-google-sheets-settings]] — the Settings tab UI for these fields.
- [[apps-google-sheets-upload]] — where the column set + filter are applied on push.
- [[apps-google-sheets-download]] — where these same columns are read back in.
- [[apps-grocery-store-overview-new]] — gates the Units column.
- [[apps-stores]] — gates the Stores column.

## Open questions

(None currently outstanding for this page.)
