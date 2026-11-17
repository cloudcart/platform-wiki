---
type: feature
nav_path: "Apps → Vali Computers"
route_name: apps.vali_computers.overview
route_path: /admin/apps/vali_computers, /admin/apps/vali_computers/settings, /admin/apps/vali_computers/status, /admin/apps/vali_computers/products, /admin/apps/vali_computers/categories-mapping, /admin/apps/vali_computers/import-history, /admin/apps/vali_computers/import-history/:id
aliases: ["Vali Computers tabs", "Vali Computers API key", "Vali Computers categories mapping", "Vali Computers product import limit", "Purchase an additional bundle of products", "Vali Computers настройки"]
tags: [apps, erp, settings]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 3
---

> Part of [[apps-vali-computers]]. See the hub for the import, pricing and stock rules.

# Vali Computers — admin tabs

## Purpose

The tabs of the Vali Computers app in the admin panel, the Settings tab's single credential field, the categories mapping modal, and the plan-limit message on the Status tab.

## Where to find it

Sidebar → Apps → install → **Vali Computers** → the tabs below.

## What the merchant can do here

- Enter the **API KEY** on **Settings**.
- Map Vali categories to CloudCart categories (required), with a percent per mapping.
- Start or stop the task on **Status**, and buy an additional product bundle from there.

## Settings & fields

The tables below list every tab and field.

## Vue tab structure (admin UI)

Per `vuejs-sitecp/.../ErpSystems/ValiComputers/router/index.js`:

| Tab | Route name | Component | What's there |
|---|---|---|---|
| **Overview** | `apps.vali_computers.overview` | `ErpOverview` | Install / activation. |
| **Settings** | `apps.vali_computers.settings` | `ValiComputers/components/Settings.vue` | Credentials + Box settings. |
| **Categories mapping** | `apps.vali_computers.categoriesMapping` | `ValiComputers/components/CategoriesMapping.vue` | REQUIRED — Vali categories ↔ CloudCart categories (`requiredCategoryMapping = true`). |
| **Status** | `apps.vali_computers.status` | `ValiComputers/components/Status.vue` | Start / Stop task + product-import-limit upsell. |
| **Products** | `apps.vali_computers.products` | `ValiComputers/components/Products.vue` | Vali-imported products. |
| **Import history** | `apps.vali_computers.importLog` | `ErpImportLog` | Per-run log. |

(Two routes are COMMENTED OUT in the router source: `apps.vali_computers.notifications` and an older legacy variant. Merchants don't see those tabs.)

### Settings tab — Credentials helper

Single field:

| Field | Input | Required | Placeholder | Error |
|---|---|---|---|---|
| **API KEY** (`api_key`) | text | yes | `020cTPmGcQkVlSR2N2hzk42gDwa9r0pv6ep9FXnXnRl62uYHjjbBTp60JW` | "Invalid credentials" |

Save messages: success — *"Successfully connecting to Vali Computers."* / failure — *"Failed to connect to Vali Computers. Please check that you have entered the correct API key."*

### Categories mapping modal (specific to Vali)

The shared `MappingModal` is used; per-mapping fields are the same Vali category + CloudCart category + Percent (0–500). Because `requiredCategoryMapping = true`, the platform marks the Settings save as incomplete until at least one mapping exists.

### Status tab — plan-upsell CTA

When the merchant approaches the `vali_computers_import` plan limit, the Status tab's `appFeatures` block renders:
> *"Your product import limit is **{current}** products. Currently imported products: **{used}**"*

with an inline "Purchase an additional bundle of products" link that opens the plan-bundle purchase modal.

## Business rules

The behaviour behind these tabs (action mode, matching identifiers, price sources, stock per status, the plan limit, reset import) is on [[apps-vali-computers]].

## Related

- [[apps-vali-computers]] — hub.
- [[erp-integrations]] — ERP & accounting integrations hub.

## Open questions

_None._
