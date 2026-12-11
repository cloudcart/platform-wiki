---
type: feature
nav_path: "Apps → XML Import → Mapping fields"
route_name: apps.xml_import
route_path: /admin/apps/xml_import (Step 2 + Step 3 mapping configuration)
aliases: ["XML Import — mappable fields", "XML Import — variant patterns", "XML Import — category auto-creation", "XML Import — custom fields", "XML Import — Update checkbox", "XML Import — image download", "XML Import — base64 image rejection", "XML Import — HTML sanitisation", "XML Import — tags / brand / supplier mapping", "XML Import image update deletes existing", "XML Import broken image leaves product without image", "XML Import don't update images"]
tags: [apps, imports, xml, mapping, variants, categories]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 3
---

> Part of [[apps-xml-import]]. See the hub for the other aspects (wizard, job pipeline, fetch transport, plan gates, side effects).

# XML Import — mappable fields

## Purpose

The wizard turns raw XML tags into CloudCart product fields. This page lists what can be mapped, the three variant patterns, category placement, and what is transformed on the way (HTML sanitisation, dropped rows).

For the wizard flow that surfaces these mappings see [[apps-xml-import-wizard]]; for how mapped values flow into the catalog see [[apps-xml-import-side-effects]].

### Aspect pages

- [[apps-xml-import-mapping-images]] — how mapped images are downloaded and updated, and why base64 rows are dropped.

## Where to find it

Apps → XML Import → Step 2 (tag mapping, fixed category / manufacturer) + Step 3 (per-field operations).

## What the merchant can do here

- Map the repeating "product" XML tag (each occurrence becomes a CloudCart product row).
- Map per-product tags to CloudCart fields: name, price, SKU, description, image URL, category path, quantity, weight, Brand-Model brand and models, tags, supplier data.
- Choose ONE of three variant structural patterns and apply uniformly to every row.
- Tick **Update for existing** per row: ticked rows overwrite existing products on re-parse; unticked rows are written only when a product is created.
- Set a fixed category that overrides the XML's category mapping.

What the merchant CANNOT do here:

- Map arbitrary "custom fields" — only the explicit category-property + description-tab slots.
- Import inline base64-encoded images (these rows are silently dropped).
- Bypass HTML sanitisation on description / SEO fields.

## Settings & fields

Step 2 rows, by label: *XML Product ID*, *Title*, *Short description*, *Description*, *SEO page title*, *SEO meta description*, *Old URL address*, *Price*, *Discounted price*, *SKU*, *Barcode*, *Quantity*, *Minimum order qty*, *Weight*, *New*, *Category*, *Tab group* (*Tab name*, *Tab description*), *Category property* (*Property name*, *Property value*), *Manufacture*, *Tags*, *Variant* (three tabs, below) and *Image manager*. Installed apps add groups: *Brand group* (Brand-Model), *Store group* and per-variant store quantities (Stores), unit rows (Grocery Store) and supplier rows (Suppliers).

Mappable groups:

| Group | Examples | Notes |
|-------|----------|-------|
| Identity | name, SKU, barcode | — |
| Brand group | Brand, Model/s | Shown only with the Brand-Model app installed: assigns Brand-Model brands and models (several models comma-separated), not the manufacturer ([[brand-model]]). |
| Pricing | price, discounted price | Text is read as a number (`12,50` → 12.50). Stored as given; the store's VAT rule decides whether it includes VAT ([[settings-taxes-pricing-display]]). |
| Inventory | quantity | Written only when `track_inventory` is ON. Only digits and the decimal separator are kept (`5+` → 5, `in stock` → 0); a missing or negative quantity is 0 ([[apps-xml-import-wizard]]). |
| Description | description, short description, SEO title, SEO description | All run through `xss_clean`. |
| Images | image URL (main + gallery) | Downloaded into CloudCart media library; base64 inline data is dropped. |
| Category | category path | One category per product: a `>` path (first 6 levels kept), or several mapped values joined as one path's levels. Auto-created when missing. |
| Variants | parameter / option / variant tags | Three structural patterns — see below. |
| Tags | tag list (comma-separated) | Maps to product tags. |
| Custom data | category properties, description tabs, supplier data | Structured extras only — no arbitrary fields. |

## Business rules

### Field-mapping persists per task

The mapping skeleton and operation rules are stored on the task record. **Once configured, the same mapping is reused on every re-parse** — the merchant doesn't re-map every 12 hours. Editing any field resets the mapping (forcing re-parse). See [[apps-xml-import-wizard]] for the edit-clears-hash flow.

### Update strategy — "Update for existing"

Only rows ticked **Update for existing** overwrite on later runs; unticked rows (e.g. description) keep the existing values. With it ticked on the **Variant** row, the product's variants are rebuilt from the feed: a variant no longer in the feed is deleted from the product, and the others keep their identity. Product matching is on [[apps-xml-import-wizard]].

### Images — download, delete-first update, base64

Image URLs are downloaded into CloudCart's media library, not hot-linked. With **Images** marked updatable, a changed URL deletes the existing images first, so a broken URL leaves the product without an image; inline base64 images are dropped with their rows. Details and how to avoid it: [[apps-xml-import-mapping-images]].

### Category auto-creation from XML path

When the XML references a category not in CloudCart, **the platform auto-creates it**. Multi-level paths (e.g., `Electronics > Phones > Smartphones`) are split on `>` and each level is created in order. A fixed category on Step 2 (**Import all products in one category**) overrides it. Each level is matched by name (case-insensitive) under its parent, so a bare name matches only top-level categories. XML Import sets the main category only, never additional ones. With **Update for existing** ticked on the Category row, each run also removes the additional categories added in the admin.

### Variant import — 3 structural patterns supported

The merchant chooses ONE of three XML structure patterns in Step 2, as tabs of the Variant row:

- **Multiple variants** (`multilevel`) — each XML product has nested `<option>` elements with `name + value` pairs (up to 3 option groups: p1/v1, p2/v2, p3/v3). For variants nested inside the product tag.
- **Single variant** (`singlelevel`) — flat per-product variant fields. Used when the supplier exposes one row per variant (no nesting).
- **Our template** (`template`) — CloudCart's native template format. Used when the feed was generated by CloudCart or follows the platform's template shape.

The chosen pattern is stored on the task as a `singlelevel` / `multilevel` / `template` flag and applied uniformly to every row in the feed. In the first two tabs the variant rows are *Variant > Name*, *Value name*, *Value SKU*, *Value barcode*, *Value price*, *Value price discounted*, *Value weight*, *Value quantity*, *Minimum order qty* and *Value image*. The Template row takes a JSON object per variant with the keys `p1`/`v1`, `p2`/`v2`, `p3`/`v3` (option group and value, up to three), `sku`, `barcode`, `weight`, `quantity`, `minimum`, `image` (comma-separated), `price` and `discounted_price`. See [[variants-model]] for what Parameter / Option / Variant mean in CloudCart.

### HTML sanitised through `xss_clean` on every imported value

Every imported text value (name, description, SEO fields) has its HTML entities decoded and is cleaned before storage: script tags, event handlers and `javascript:` links in supplier feeds are removed silently.

### Preview-window `lines` is NOT a cap on import size

The `lines` field (rows to scan in the structure-detection preview) is validated `min:20`, `max:1500`. This is **NOT a cap on the import itself** — it's how many XML rows the platform reads to discover the structure before showing the mapping wizard. The full import processes every record in the feed.

## Related

- [[apps-xml-import]] — hub.
- [[apps-xml-import-mapping-images]] — image download, delete-first update, base64 rows.
- [[apps-xml-import-wizard]] — the flow that surfaces these mappings.
- [[apps-xml-import-job-pipeline]] — how mapped data flows through Parse → Insert.
- [[apps-xml-import-side-effects]] — what fires after mapped data is written.
- [[apps-xml-import-step2]] / [[apps-xml-import-step3]] — screen-level documentation for the mapping screens.
- [[variants-model]] — Parameter / Option / Variant hierarchy.
- [[inventory-variant-model]] — what `quantity` means on a Variant.
- [[products-products]] — the product editor where mapped data shows up.

## Open questions

_None._
