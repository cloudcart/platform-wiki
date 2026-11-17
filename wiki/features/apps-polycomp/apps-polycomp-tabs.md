---
type: feature
nav_path: "Apps → Polycomp"
route_name: apps.polycomp.overview
route_path: /admin/apps/polycomp, /admin/apps/polycomp/settings, /admin/apps/polycomp/status, /admin/apps/polycomp/products, /admin/apps/polycomp/categories-mapping, /admin/apps/polycomp/import-history, /admin/apps/polycomp/import-history/:id
aliases: ["Polycomp tabs", "Polycomp settings tab", "Polycomp credentials", "Polycomp categories mapping modal", "Polycomp product connect", "Polycomp External ID", "Polycomp price type box"]
tags: [apps, erp, ui]
plan_gates: ["polycomp_total_products"]
created: 2026-11-17
updated: 2026-11-17
source_count: 3
---

> Part of [[apps-polycomp]].

# Polycomp — tabs and modals

## Purpose

The Polycomp app's admin screen tab by tab: the tab list, the Settings tab's credentials and three setting boxes, the categories-mapping modal and the product-connect modal.

## Where to find it

Sidebar → Apps → install → **Polycomp** (`/admin/apps/polycomp`).

## What the merchant can do here

- Enter credentials and the price, inventory and import settings.
- Add Polycomp → CloudCart category mappings with a markup percent.
- Manually link a CloudCart product to a Polycomp ID.

## Settings & fields

The fields, tab by tab, follow.

## Vue tab structure (admin UI)

The Polycomp admin UI uses the shared **ERP Core** layout with these tabs (per `vuejs-sitecp/.../ErpSystems/Polycomp/router/index.js`):

| Tab | Route name | Vue component | What's there |
|---|---|---|---|
| **Overview** | `apps.polycomp.overview` | `Core/.../ErpOverview` → `Apps/Install` | Install / uninstall card; activation toggle. |
| **Settings** | `apps.polycomp.settings` | `Polycomp/Tabs/Settings` → `Core/.../ErpSettings` | Credentials + 3 setting boxes (see below). |
| **Categories mapping** | `apps.polycomp.categoriesMapping` | `Polycomp/Tabs/CategoriesMapping` → `Core/.../ErpCategoriesMapping` | Paginated table of Polycomp → CloudCart category mappings + Add modal. |
| **Status** | `apps.polycomp.status` | `Polycomp/Tabs/Status` → `Core/.../ErpStatus` | Start / Stop task button + progress / plan-feature CTAs. |
| **Products** | `apps.polycomp.products` | `Polycomp/Tabs/Products` → `Core/.../ErpProducts` | Paginated products table (Polycomp ID, name, action, status) + ProductConnectModal. |
| **Import history** | `apps.polycomp.importLog` | `Core/.../ErpImportLog` | Per-run log with Created / Updated / Errors counts. |
| **Import list (per run)** | `apps.polycomp.importList` | `Core/.../ErpImportList` | Drill-down for one import run. |

### Settings tab — Credentials helper

Per `Polycomp/Tabs/Helpers/Credentials.vue`, three required inputs:

| Field | Input type | Required | Error label |
|---|---|---|---|
| **Username** | text | yes | "Invalid credentials" |
| **Password** | password (masked) | yes | "Invalid credentials" |
| **API Code** | text | yes | "Invalid credentials" |

On Save the form runs a single live API call (the platform code); empty array → all three fields display "Invalid credentials".

### Settings tab — 3 box accordion (`getAdditionalSettings`)

| Box | Key | Fields |
|---|---|---|
| **Box one** | `price_and_status` | `price_type` (select, required, 9 options from the platform code); `product_status` (multi-select, required — options: All / In stock / On the road / Limited quantity / With an order). |
| **Box two** | `polycomp_inventory` | 5 required number inputs — `availability_quantity.in_stock`, `on_the_road`, `limited_quantity`, `with_an_order`, `pending`. Defaults 5 / 1 / 1 / 0 / 0. |
| **Box three** | `import_settings` | 4 switches — `status` (Publish imported products), `track_inventory`, `continue_selling`, `delete_missing_products` (default ON). |

### Categories mapping modal (shared `MappingModal.vue`)

The "Add new mapping" button opens a **right-side slide modal** (size lg, no close on backdrop/esc, no footer). Three required fields:

| Field | Input | Validation |
|---|---|---|
| **Polycomp category** | searchable select | required; "Polycomp category is already mapped" if duplicate. |
| **CloudCart category** | searchable select | required; live check against current categories. |
| **Percent** | numeric, step 1, min 0, max **500** | optional; defaults 0 (no markup). |

Header has "Cancel" + "Save" buttons; spinner on Save. Success toast: "Record was created successfully" / "Record was updated successfully".

### Products tab — Product connect modal

The "Products connect" button opens a right-side modal with:
- **Product** picker (`SelectWithAjax` against `/admin/api/core/products` filtered to active, non-digital).
- **External ID** free-text input.

This lets the merchant manually link an existing CloudCart product to a Polycomp ID (overrides automatic matching by SKU/barcode). The entered External ID is written to the shared external-record mapping (`integration = polycomp`, see [[external-record-mapping]]); imported products also carry the `app_import = 'polycomp-<id>'` origin tag that the collect job and missing-product cleanup match on.

## Business rules

Sync schedule, pull-only direction, defaults and validation are on the hub [[apps-polycomp]].

## Related

- [[apps-polycomp]] — the hub: pricing, quantities, sync, plan gate.
- [[external-record-mapping]] — the shared mapping the connect modal writes to.
- [[erp-integrations]] — ERP & accounting integrations hub.

## Open questions

_None — see the hub._
