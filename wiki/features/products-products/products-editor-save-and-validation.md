---
type: feature
nav_path: "Products → Products → Editor"
route_name: products-edit
route_path: /admin/products/edit/:id
aliases: ["Save and publish", "Product validation", "You have not selected a main category", "Product URL handle", "Product slug", "Product image upload limit", "Only images are allowed", "Default variant", "Price From", "Price To", "Запази промените", "Отхвърляне на промените", "Имате незапазени промени", "Unexpected error. Please, try again later", "Server error", "Product save error"]
tags: [catalog, products, editor, save, validation, url-handle, images]
plan_gates: ["products"]
created: 2026-11-17
updated: 2026-12-11
source_count: 4
---

> Part of [[products-editor]] (in [[products-products]]).

# Products — Editor: save, validation, URLs and images

## Purpose

What happens when the merchant saves the product **Edit view**: the save bar and the **Published** switch, the validation messages, how the URL handle and storefront address are built, the image upload limits, and the automatic default variant.

## Where to find it

Sidebar → Products → **Products** → click a product's name → bottom save bar (*"You have unsaved changes"*).

## What the merchant can do here

- Save and publish, or discard changes, from the bottom bar; the rules below decide what the save does.

## Settings & fields

### Save and publish behaviour

The bottom bar (*"You have unsaved changes"*, in Bulgarian «Имате незапазени промени») carries **Save and publish** (on this screen the Bulgarian admin labels it «Запази промените»), which commits in one action — no separate "Save as draft" — and **Discard changes** («Отхвърляне на промените»). Leaving unsaved asks *"Do you want to save your changes first?"* with **Stay on page**, **Leave without saving** and **Save changes**.

The product's state follows the **Published** switch: with it on, the save publishes the product and clears Draft; with it off, the save leaves the product unpublished, and a draft stays a draft. A product opened from the create popup starts with the switch on, so turn it off before the first save to keep it unpublished.

### What one save sends, and how it ends

- **One request, the whole product.** A save sends the product with all its cards and every variant row, changed or not. Nothing is sent before that: edits in the variants window stay in the form.
- **All or nothing.** The product, its variants, tabs, dimensions, extra categories, linked products and collections are written in one step. If anything fails inside it, nothing of the save is kept.
- **A check fails** → nothing is saved and the message names the field (the list below).
- **A server error** → the page shows only a toast: *"Unexpected error. Please, try again later"*, or *"Server error"* when the answer was a time-out. On this screen both toasts are in English in every admin language.
- **A server error does not say whether the product was saved.** The answer is sent after the write and after the follow-up work (the change-log entry, the prices of bundles that contain the product, the default variant, reading the product back). An error in that follow-up, or an answer that never reaches the browser, shows the toast although the product is already saved.
- **What to do:** reload the product page and look. If the changes are there, the save went through; if not, make them again and save. The admin never repeats a failed save by itself.

For a product with hundreds of variants see [[products-variants-matrix-many-variants]].

### Validation on save — what's enforced

- **Mandatory:** every editor save needs a main category, with the **Published** switch on or off (a product without one exists only as a draft made by the Add product popup, a copy or an import), otherwise *"You have not selected a main category for the product. Please select a main category for the product"* and the page scrolls to the Categories card; products with variants need at least one parameter and one combination, with duplicate (`v1`, `v2`, `v3`) combinations rejected and at most 500 rows (*"The maximum allowed variants for a product is 500"*); shipping-required physical products need a positive weight (max 10,000,000 units).
- **Stock-tracking guards:** *"Continue selling when sold out"* and the low-stock threshold can be set only with stock tracking on; the threshold must be a positive integer.
- **Length / pricing limits:** `sku`, `barcode`, and variant parameter name max 191 chars each (parameter name min 1 char); per-variant price is a currency amount up to 10 decimal places, and an empty price falls back to the base price.
- **Digital products:** cannot have variants — blocked at save with a *"digital file cannot have multiple variants"* error; **Downloadable files** ones need at least one file on every save, otherwise *"The type digital field is required for digital products"*.

### URL handle generation rules

With no URL handle supplied, it is slugified from the product name, trimmed to 180 characters, and suffixed `-1`, `-2`, ... on duplicates (a 6-digit random number for very large catalogs). The **old URL handle is automatically saved to the redirect history** — editing a slug on a published product 301-redirects the old slug for **30 days**, with no row on [[marketing-seo-301-redirects]].

### Product image upload

An uploaded image appears immediately in the admin; the first becomes the primary thumbnail. Renditions are generated on demand at `/image/product/{product_id}/{size}` when the storefront first requests each size (not at upload), then CDN-cached; the dimensions cap is platform-managed.

- **Maximum upload size**: 1024 MB per file (`files_max_size = 1024 MB`).
- **Allowed image formats**: `gif`, `png`, `jpg`, `jpe`, `jpeg`, `svg`, `webp`. Another file shows *"Only images are allowed"*.
- **Storage full**: the Media card shows *"Storage space at 100%, you cannot upload any more files"* with **Upgrade storage space**.

**Bulk-upload from URL** — images added by URL (ERP imports, migrations) download in the background, so they appear a little after the save.

### Storefront URL pattern

The storefront URL is `/product/{slug}/{cart_key?}`. The `/product/` prefix is **fixed** — no URL-prefix setting, so the merchant CANNOT change it to `/p/`. The plural address `/products/{id}` (numeric ID) 301-redirects to `/product/{slug}`, even for inactive products.

## Business rules

### Default-variant auto-assignment and Price From / Price To

For a multi-variant product every save makes the **cheapest variant** the *"default"*; there is no picker. When all variants share one price and at least two have different sale prices, the one with the lowest sale price wins instead. **Price From** (cheapest) and **Price To** (most expensive) are recalculated with it.

## Related

- [[products-editor]] — the editor's main area.
- [[products-editor-aside-and-actions]] — aside, Publish later window and header actions.
- [[products-products]] — hub.
- [[products-variants-matrix]] — variants, parameters and combinations.
- [[products-variants-matrix-many-variants]] — products with hundreds of variants.
- [[products-digital]] — digital products and their files.
- [[marketing-seo-301-redirects]] — the redirects screen (old URL handles do not appear there).
- [[settings-cart]] — `order_status_for_quantity_decrease`, `product_threshold` (drive the stock-tracking guards).

## Open questions

None.
