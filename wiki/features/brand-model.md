---
type: feature
nav_path: "Apps → Brand-Model"
route_name: apps.brand_model.overview
route_path: /admin/brand_model
aliases: ["Brand Model", "Brand-Model catalog", "Device compatibility", "Brand & Model", "no enable disable button", "app has no active toggle", "Марка и модел", "Група марки"]
tags: [apps, administration, catalog, brands, models, compatibility]
plan_gates: ["brand_model"]
created: 2026-05-22
updated: 2026-12-11
source_count: 12
---

# Brand-Model (device compatibility catalog)

## Purpose

**Brand-Model** is an installable app that adds a **two-level brand + model catalog**, used by merchants who sell by device compatibility. Classic use case: a phone-accessories shop where each product (case, screen protector, charger) is filtered by phone brand (Apple / Samsung) → specific model (iPhone 15 Pro / Galaxy S24). The same pattern fits car parts, laptop accessories, photography gear — anything compatibility-driven.

When installed, the merchant manages a Brand → Model taxonomy and products gain a "Brand-Model" assignment field; the storefront then exposes a brand-then-model filter on category pages.

This page is the **hub**. The two list screens live on their own pages — drill into the one that matches the question.

> **No on/off control — this app has no "active / inactive" state.** Once it is installed it simply works; there is no Enable / Disable button and no "Activate application" switch on its screen. So *"the app is disabled"* is never the explanation for it not working — check its own settings, credentials, or plan access instead, and use **Uninstall** if the merchant genuinely wants it off.
>
> What *can* be switched off is an individual **brand or model** — each row has its own Active toggle in the list grid, and an inactive entry drops out of the storefront filter while its product links stay intact.

## Where to find it

Sidebar → Apps → install → **Brand-Model**. Route `/admin/brand_model`. Two sub-pages:

- [[brand-model-brand]] — manage the top-level brand catalog (Apple, Samsung, Toyota).
- [[brand-model-model]] — manage models per brand (iPhone 15 Pro, Galaxy S24); reached by clicking a brand row.

## What the merchant can do here

- Create / edit / delete brands — see [[brand-model-brand]] for the grid, filters, and modal fields.
- Create / edit / delete models per brand — see [[brand-model-model]].
- Tag products with brand + model combinations via a multi-select picker on the product editor (see [[products-products]] "Brand-Model" section). The picker is really a **model-picker** — the brand is derived from the chosen model.
- Soft-disable a brand or model via its **Active status** toggle (retire without losing product-link history).
- Bulk-assign brands and models to products with [[apps-xml-import]]: while the app is installed, the import's mapping offers a **Brand group** (Група марки) with **Brand** (Марка) and **Model/s** fields; a brand or model not yet in the app is created, and the product is linked to each model. The CSV import has no Brand-Model field. For export, the CloudCart XML feed ([[apps-xml-feed-cloudcart]]) writes each product's brands with their models; there is no separate Brand-Model file export in the admin.

### What the merchant CANNOT do here

- Use Brand-Model and [[products-vendors]] interchangeably — vendors are a flat list (single vendor per product); Brand-Model is hierarchical (brand → model) and allows multi-assignment.
- Auto-detect compatibility from product data — mapping is manual.
- Nest a third level. Brand → Model is the cap; finer distinctions (iPhone 15 Pro 128GB vs 256GB) use product variants — see [[products-variants-options]].

## Settings & fields

The brand and model edit forms share the **same three fields** (see [[brand-model-brand]] / [[brand-model-model]] for the full per-field tables):

- **Title** (required, ≤ 191 chars, unique store-wide) — labelled "Brand name" or "Model name".
- **Logo** — single image upload.
- **Description** — rich-text editor; its content is also written into `seo_description` on save.
- **Active** toggle — set from the list grid, not from the modal.

Both brand and model carry their own SEO metadata (`seo_title`, `seo_description`, `url_handle`), producing storefront URLs `/brand/<handle>/` and `/model/<handle>/` with independent meta tags. **`url_handle` and `seo_title` are auto-derived from Title** — the modal does not expose them for editing; they can be set through the [[admin-graphql-api]] (`createBrand` / `updateBrand`, `createBrandModel` / `updateBrandModel`, fields `url_handle`, `seo_title`, `seo_description`).

There are **no** fields for parent-brand nesting, sort priority, year, or category mapping — earlier wiki claims to that effect were incorrect; the schema is flat (Brand → Model only). Models also carry an optional `background` hex colour column that no admin field surfaces — see [[brand-model-model]].

## Business rules

Brand → Model is a two-level hierarchy; a product links to many models and its brand is derived from the model. Inactive brands and models drop out of the storefront filter while their product links stay; deleting an entry that still has linked products is blocked (HTTP 422). Every operation needs the `apps` permission and the app installed.

Aspect pages:

- [[brand-model-business-rules]] — hierarchy, multi-assignment, the storefront filter, brand derivation, change history, delete blocking, soft-disable vs delete, vendors, search-index sync, catalog-only scope and permission.

## Plan gates

This app is gated by the plan-feature below (see [[plan-gates]], [[plan-vs-feature-pack]], [[plan-features]]):

| Mapping | Shape | What it controls |
|---|---|---|
| `brand_model` | Access gate (install URL) | The install URL `/admin/apps/brand_model/install` is blocked when the plan lacks the feature, and the app is hidden from the Apps catalog for those plans. |

Lower plans cannot install the app. Existing installs keep working on plan downgrade until the merchant cancels — see [[plan-vs-feature-pack]] for downgrade rules.

## Related

- [[product-compatibility]] — the compatibility / fitment concept this app powers.
- [[apps]] — App Store.
- [[brand-model-brand]] — brands sub-page (grid, filters, modal, delete rules).
- [[brand-model-model]] — models sub-page (grid, filters, per-model SEO).
- [[brand-model-business-rules]] — the app's business rules.
- [[products-products]] — products tagged with brand-model.
- [[products-variants-options]] — sub-model distinctions like storage / colour.
- [[products-vendors]] — distinct flat vendor taxonomy.
- [[products-categories]] — products are still categorised separately.
- [[apps-listing-engine]] — search index that brand-model changes propagate to.
- [[apps-xml-import]] — bulk brand/model assignment (**Brand group** mapping).
- [[apps-xml-feed-cloudcart]] — feed that carries each product's brands and models.

## Open questions

- Whether any current theme reads the per-model `background` hex colour column.
