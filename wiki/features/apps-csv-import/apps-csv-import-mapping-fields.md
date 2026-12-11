---
type: feature
nav_path: "Apps → CSV Import → Mapping fields"
route_name: apps.csv_import.create
route_path: /admin/apps/csv_import (mapping step)
aliases: ["CSV Import mapping", "CSV Import — product fields", "CSV Import — variant fields", "CSV Import — variant.parent_id", "CSV Import — image URLs", "CSV Import — multi-column mapping", "CSV Import — import types", "CSV Import — products / customers / subscribers / redirects / blog"]
tags: [apps, imports, csv, mapping, fields]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 2
---

> Part of [[apps-csv-import]]. See the hub for the other aspects (wizard, task detail, row pipeline, final statuses, side effects, plan gates).

# CSV Import — mappable fields

## Purpose

One upload + map + run flow handles five import types (products, customers, subscribers, redirects, blog), each with its own mappable fields and required fields. Capturing the mapping: [[apps-csv-import-wizard]]; the saved mapping: [[apps-csv-import-task-detail]].

## Where to find it

The mapping step of the import wizard (for products: **Products → Import → Import with CSV file**, step 3; [[apps-csv-import-wizard]]). The field picker follows the import type.

## What the merchant can do here

- Map any CSV column index to any platform field allowed by the import type.
- Map **multiple CSV columns into one field** (e.g. `properties.name = [3, 5, 7]`) — the values get joined when the row is processed. See [[apps-csv-import-task-detail]].
- Leave a field **unmapped** to fall back to the import-time publish defaults (for products — see [[apps-csv-import-wizard]]).
- Map variant-only columns (for `products` type) to attach variant rows to the same parent product.

## Settings & fields

### Import types and their required fields

Without the required fields mapped, the mapping step does not save:

| Type | Imports | Required mapped fields |
|---|---|---|
| `products` | Product catalogue | `product.id` + `product.name`; variant rows also `variant.parent_id`. |
| `customers` | Customer accounts (optional default group) | The e-mail / identifier field ([[customers-import]]). |
| `subscribers` | Newsletter subscribers | E-mail. |
| `redirects` | URL redirects | `redirect.old_url` + `redirect.new_url`. |
| `blog` | Blog articles | See [[apps-blog-csv-import]]. |

### Product fields

The complete list the mapper offers for `products`:

- **Product**: `product.id`, `product.name`, short description, description, image URLs (`product_images.src`), **SEO title** (`product.seo_title`, up to 191 characters), **SEO description** (`product.seo_description`, up to 2000), **old URL** (`product.old_url`: a 301 redirect from that address to the imported product), the on-sale, new, active, featured, quantity-tracking, requires-shipping and continue-selling flags, width / depth / height, and **Not for parcel lockers** (`product.meta_no_locker`, see [[shipping-provider-mech-locker-fit]]).
- **Category** (`category.name`, `category.description`), **Other categories** (`categories.name`), **Vendor** (`vendor.name`), **Tags** (`tag.tags`, comma-separated), **Properties** (`properties.name` / `properties_options.value`), and the variant fields below.

There is no column for the URL handle (it is made from the name, see [[products-editor-save-and-validation]]), for metafields (written in the product editor or through the API, [[metafields-metaobjects]]) or for a product status other than the active flag and the publish defaults. A description cell is stored as written, HTML tags and inline styles included.

**Category cell**: without a category separator the whole cell is one main category name, commas included. With the separator set in the wizard, the cell is split on commas first, then each part on the separator (`Dogs > Food, Sale` with `>`): the first is the main category, the rest additional. So with a separator a comma always starts a new category and cannot be kept inside a name (quoting the cell only keeps it in one column). A row with no category is imported as a **draft**, so the import raises no category error. A product other than a bundle leaves draft only with a main category: the products list's bulk publish skips drafts without one, and a save of such a product as published is refused with *"Категорията е задължителна!"* (*"Category required!"*) ([[products-editor-save-and-validation]]).

**Other categories** ("Други категории", `categories.name`): comma-separated names, or paths when the separator is set. Extra categories in the main Category cell replace this column.

**Missing categories are created**, in both cells: each level matches an existing category by name under its parent (a bare name: top level only), and a level with no match is created there. A category name that does not exist is therefore never a row error.

### Variant fields — `variant.parent_id` links variants to parents

- `variant.parent_id` — **required** on variant rows; rows sharing it collapse into one product with several variants.
- `variant.external_record_key`, `variant.sku`, `variant.barcode`, `variant.price`, `variant.discount_price`, `variant.quantity` (per-variant stock, [[inventory-variant-model]]), `variant.weight` — optional.
- `variant.v1` / `variant.v1_value`, `v2` / `v2_value`, `v3` / `v3_value` — up to **three option groups** (e.g. `Size: M`, `Color: Red`).

### `product.id` is the file's identifier, not the CloudCart product ID

The mapped `product.id` groups the file's rows into products (rows sharing a `product.id` / `variant.parent_id` become one product with variants) and is stored as the product's import key (`csv-…`). It does not point at an existing product: a CloudCart ID there, or re-running an import for products already in the store, **creates new products** (duplicates). CSV Import never updates or adds to an existing product, its categories included; mass edits of existing products go through [[apps-google-sheets]], the product editor or bulk actions ([[apps-csv-import]]).

### Image URLs — comma-separated, downloaded into CloudCart media library

Image URLs go in `product_images.src` (one or many, **comma-separated in a single cell**); the header name is free (no fixed template). In a comma-delimited file that cell must be wrapped in double quotes, as spreadsheet exports do. Each image is copied into CloudCart's storage, **not hot-linked**; formats and failed downloads: [[apps-csv-import-row-pipeline]].

Variant-specific image URLs (rows where `variant.parent_id` is set) are attached to the variant; parent-product images appear on the parent.

### Multi-column mapping — N CSV columns into one field

A field can take several source columns (e.g. `properties.name = [3, 5, 7]`); their values are joined per row. The task-detail page shows them as `3, 5, 7` with samples joined by ` | ` ([[apps-csv-import-task-detail]]).

## Business rules

- **Variant rollup**: rows sharing a `variant.parent_id` collapse into one product, so `total` can be lower than the CSV's row count ([[apps-csv-import-final-statuses]]).
- **Unmapped fields fall back to the publish defaults** set in the wizard (`publish_as_active`, `publish_as_featured`, `publish_as_new`, `require_shipping`, `quantity_tracking`, `continue_sell`); to vary per row, map a column ([[apps-csv-import-wizard]]).
- **Rows with an empty `product.id` are dropped** before records are created; when every row is dropped (mis-mapped column) the task ends `total = 0` ([[apps-csv-import-final-statuses]]).
- **The mapping belongs to its task** and cannot be reused for another task.
- **Every created product is tagged** `app_import = 'csv-{taskId}-<source>'`, the basis of the products-list cleanup filter ([[apps-csv-import-side-effects]]).

## Related

- [[apps-csv-import]] — hub.
- [[apps-csv-import-wizard]] — captures the mapping; sets the publish defaults fallback.
- [[apps-csv-import-task-detail]] — surfaces the saved mapping on the task page.
- [[apps-csv-import-final-statuses]] — `total = 0` and variant-rollup outcomes are driven by this mapping.
- [[apps-csv-import-side-effects]] — `app_import` tag schema for filter-and-delete cleanup.
- [[apps-blog-csv-import]] — the `blog` type's separate manager.
- [[customers-import]] — the `customers` type's separate flow.
- [[inventory-variant-model]] — what `variant.quantity` and per-Variant SKU mean post-import.
- [[products-products]] — the product editor where imported fields land.

## Open questions

_None._
