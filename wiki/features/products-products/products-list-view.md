---
type: feature
nav_path: "Products → Products → List view"
route_name: products-index
route_path: /admin/products
aliases: ["Products list", "Product list view", "Product table", "Product filters", "Search and Filter", "Product list columns", "Списък с продукти"]
tags: [catalog, products, list, filters, table]
plan_gates: ["products"]
created: 2026-06-10
updated: 2026-12-11
source_count: 4
---

> Part of [[products-products]]. See the hub for the other aspects (editor, variants matrix, bulk actions, etc.).

# Products — List view

## Purpose

The default mode of [[products-products]] is the **List view** — a paginated, filterable, multi-select table of every product, and where merchants spend most of their catalog time: finding a product, filtering to a slice (e.g. *"every Draft without a vendor"*), running a bulk action, and entering the editor.

## Where to find it

Sidebar → Products → **Products**. URL `/admin/products` (the default route renders the List). Clicking a product's name opens `/admin/products/edit/:id` — see [[products-editor]].

## Aspect pages

- [[products-list-view-create-and-import]] — the **Add product** type-picker popup, the **Import products** popup, the 3-step CSV import wizard, and the plan cap that blocks both.

## What the merchant can do here

### Header

The header shows the **counts** (*"Products: `<count>` / `<plan-allowed-max>`"*, *"Variants: `<count>`"*; tooltip *"Number of products you can create"*) with a green progress bar when the plan has a hard limit. Only the products figure is a plan limit; the variants figure is a count with no cap of its own, and variants never use up the products allowance. **Add product** and **Import** (cloud-upload icon) open their popups (see [[products-list-view-create-and-import]]).

### Search and filters

Above the table, the **Search and Filter** box takes a keyword (Enter) and opens a **Filters** list: pick a filter, set it, **Apply filter**. Applied filters show as tags in the box, and **All results** clears them. A combination can be kept with **Save filter**; it then sits under **Saved filters** and can be pinned as a tab.

**Yes / No flags:** **New**, **Draft** (unpublished work-in-progress), **Published** (visible to customers), **Featured**, **Hidden** (hidden from storefront, still in admin), **Tracking** (stock tracking enabled), **Digital** (vs physical), **Imported** (came in via an importer), **Has image**, **Has variants**.

**Other filters:**

| Filter | Options |
|--------|---------|
| **Quantity** / **Price** | Numeric / currency: Exactly / Not equal to / More than / Less than. **Price** compares the product's lowest regular variant price; discounts are not taken into account, and no filter finds products on sale |
| **SKU** / **Barcode** | Free-text contains |
| **Tagged with** | Tag search, one tag |
| **Manufacturer** | Multi-select, Includes / Does not include — searches [[products-vendors]] |
| **Variant** | Single-select of a variant parameter (e.g. "Color") |
| **Variant with parameter** | Pair: parameter + option (e.g. "Color" + "Red") — finds a specific variant value |
| **Category** | Multi-select, Includes / Does not include — searches [[products-categories]]; a category also matches its subcategories |
| **Product** | Single-product search (Includes / Does not include) |
| **Brand** + **Brand model** | Brand-Model app — pair search for brand + model |
| **Suppliers** | Suppliers app — single-select from supplier list |
| **Category property** + **Category property option** | For category-bound properties ([[products-property]]) — property + option |
| **Imported with** | Multi-select of import sources (CSV / apps), Includes / Does not include |

Filters combine; the table reloads when one is applied.

### List columns

| Column | What it shows |
|--------|---------------|
| **Product** | Thumbnail, name (opens the editor), *By `<vendor>`* (click to filter the list by that vendor), star rating with review count linking to the reviews (Product Reviews app), and a badge with the import source for imported products. The thumbnail of a published product opens its storefront page in a new tab (tooltip *"View in store"*). |
| **Variants** | A button with the number of combinations; it opens a read-only list of the parameters and their values. |
| **Qty** | With tracking on, the quantity across variants, with the unit when all variants share one. With tracking off, an infinity sign. |
| **Sort** | The product's sort number. |
| **Added** / **Updated at** | Dates. |
| **Actions** | Inline per-row quick actions (see below). |

The list opens newest first, 25 rows per page; **Product**, **Qty**, **Sort**, **Added** and **Updated at** sort on click. **Modify columns** shows or hides the listed columns (Variants, Qty, Sort, Added, Updated at; **Product** and **Actions** always stay) — there is no column for weight, status, price, banners or labels. The page size can be set to 10, 15, 20, 25, 50 or 100 rows. Selecting rows via the checkboxes enables the **Tools** button with the bulk actions; the header checkbox selects the rows of the current page only — see [[products-bulk-actions]]. No filter lists products by their custom status ([[products-statuses]]).

### Per-row inline actions

The actions cell gives quick toggles without entering Edit mode, as icons with tooltips. On screens from 769 to 1350 px wide they fold into a **⋯** menu.

- **Hide product / Show product** (eye) — flips Hidden.
- **Mark as featured / Unmark as featured** (thumbs-up) and **Mark as new / Unmark as new** (flame).
- **Publish / Unpublish** (arrow) — flips Published. On a draft the icon is a pen, labelled **Draft**.
- **Change log** — opens the modal on [[products-change-log]]; the icon is purple when there's an entry, greyed and not clickable when empty. See [[products-change-log-link]].
- **Delete** (trash) — small confirmation *"Delete row?"*. Permanent (no soft-delete or trash); see [[products-known-issues]] for the cascade. Until 16.11.2026 deleting a single row this way failed with an *"ids required"*-type error (the request went out empty) and nothing was deleted. Fixed since then.

## Settings & fields

### Add product and Import popups

**Add product** walks through product type → name + category → **Create**; **Import** offers CSV, XML Import app, XML Sync app or API import. Both, with the CSV wizard steps, are on [[products-list-view-create-and-import]].

### "Imported" and "Imported with" — origin tracking

Products created via imports (CSV, XML, JSON, ERP) carry an Imported flag plus an import-source identifier, shown as a badge in the **Product** column. The **Imported with** filter finds all products from a specific import (e.g. from Szamlazz) — useful for reversing a bad import.

## Business rules

### Moderator restrictions

A moderator with restricted access (per [[settings-staff]] → Access permissions / Restrictions) may only edit products in certain categories. The list view filters their visible products automatically; they cannot reach hidden categories' products via the search bar either.

## Related

- [[products-products]] — hub.
- [[products-list-view-create-and-import]] — Add product and Import popups, CSV wizard.
- [[products-categories]] — Category filter + create-product category picker.
- [[products-vendors]] — Vendor filter.
- [[products-property]] — Category-property filter pair.
- [[apps-csv-import]] — backend for the CSV wizard launched here.
- [[apps-xml-import]] / [[apps-xml-sync]] — the other two Import-popup destinations.
- [[settings-staff]] — moderator restrictions that filter the visible list.

## Open questions

None.
