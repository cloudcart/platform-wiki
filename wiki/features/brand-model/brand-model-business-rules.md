---
type: feature
nav_path: "Apps → Brand-Model"
route_name: apps.brand_model.overview
route_path: /admin/brand_model
aliases: ["Brand-Model rules", "Brand-Model storefront filter", "Brand-Model delete blocked", "Brand derived from model", "Device compatibility filter"]
tags: [apps, catalog, brands, models, compatibility, business-rules]
plan_gates: ["brand_model"]
created: 2026-11-17
updated: 2026-11-17
source_count: 12
---

> Part of [[brand-model]]. The rules behind the Brand-Model app: the two-level hierarchy, multi-assignment, the storefront filter, delete blocking, soft-disable, search-index sync and permissions.

# Brand-Model — business rules

## Purpose

Collects the non-obvious behaviour of the Brand-Model app that support needs when a brand or model filter, delete or rename does not behave as the merchant expects.

## Where to find it

Sidebar → Apps → install → **Brand-Model**. Route `/admin/brand_model`; brands on [[brand-model-brand]], models on [[brand-model-model]].

## What the merchant can do here

The actions themselves (create, edit, delete, toggle Active, tag products) are listed on [[brand-model]]; this page explains what each one does.

## Settings & fields

The brand and model fields (Title, Logo, Description, Active) are on [[brand-model]] and its two sub-pages.

## Business rules

### Two-level hierarchy

- **Brand** = manufacturer (Apple, Samsung, Toyota).
- **Model** = specific product line (iPhone 15 Pro, Galaxy S24, Camry 2024).

Each brand has many models; each model belongs to exactly one brand. There is no third level.

### Multi-assignment per product

A single product (e.g. a USB-C charger) can be tagged with many combinations — compatible with iPhone 15 Pro **and** Galaxy S24 **and** Pixel 8. This drives the storefront compatibility filter.

### Storefront filter

When the app is installed, category pages expose a **two-step** filter: customer picks brand (Apple) → picks model (iPhone 15 Pro) → listing narrows to compatible products. The filter scopes to **active** brands and models only — an inactive brand or model disappears from the public filter while its product links stay intact internally. Re-activation restores visibility immediately.

### Brand is derived from the model

Products link to **models**, not brands directly. On every product save the brand reference is silently set from the chosen model's parent brand — so the merchant only ever selects models; brands appear in the picker tree as parents for selection convenience.

### Product change history

Brand-model edits are recorded in the product's [[products-change-log|Change log]]: attached / detached entries formatted as "Apple: iPhone 15 Pro", so the merchant can see compatibility changes per row.

### Delete blocks when products attach

Deleting a brand or model that still has products linked is **blocked** (HTTP 422, with a message listing the blocked titles). The merchant must first reassign or remove those product links from [[products-products]]. A brand with **models but no products** deletes cleanly — child models and their product-link rows cascade away. Full mechanics on [[brand-model-brand]] / [[brand-model-model]].

### Soft-disable vs delete

Toggling **Active** to off keeps every model and product link intact and only hides the entry from the storefront filter. This is the recommended way to retire a brand or model (a manufacturer no longer carried, an end-of-life model) while preserving SEO URLs and product history.

### Distinct from Vendors

[[products-vendors]] is a **flat** taxonomy, one vendor per product, answering "made by X". Brand-Model is **hierarchical** (Brand → Model), many per product, answering "compatible with model X".

### Search index integration

Brand-model changes propagate to the storefront search index automatically: renaming a **model** re-syncs every linked product, and deleting a model removes it. **Brand** renames are not listened to (only model changes fire), so after a brand rename the merchant may need to nudge each model or wait for the next re-index. See [[apps-listing-engine]].

### Catalog-only, not order-lifecycle

Brand-Model is purely a catalog hierarchy: it runs only when a product is saved, never on the order timeline. It does not touch stock, fulfilment, or order status.

### Permission

All brand and model admin operations sit behind the generic `apps` permission **and** require the app to be **installed** — uninstalling blocks every operation even with data tables intact (install is the only exception).

## Related

- [[brand-model]] — the app hub, fields and plan gate.
- [[brand-model-brand]] / [[brand-model-model]] — the two list screens and their delete rules.
- [[products-products]] — where product links are reassigned or removed.
- [[products-change-log]] — the product's change log.
- [[products-vendors]] — the flat vendor taxonomy.
- [[apps-listing-engine]] — the search index.

## Open questions

None.
