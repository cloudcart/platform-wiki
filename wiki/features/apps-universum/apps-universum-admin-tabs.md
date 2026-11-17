---
type: feature
nav_path: "Apps → Universum"
route_name: apps.universum.overview
route_path: /admin/apps/universum, /admin/apps/universum/settings, /admin/apps/universum/category-mapping, /admin/apps/universum/status, /admin/apps/universum/products, /admin/apps/universum/import-history, /admin/apps/universum/import-history/:id
aliases: ["Universum tabs", "Universum settings fields", "Universum category mapping", "Universum category properties mapping", "Universum Invalid credentials", "Universum sync address", "Universum настройки"]
tags: [apps, erp, accounting, settings]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 3
---

> Part of [[apps-universum]]. See the hub for the order push, failed sends and the sync rules.

# Universum — admin tabs and Settings fields

## Purpose

The tabs of the Universum app in the admin panel (Universum is the only ERP with an extra **Category properties mapping** tab), the fields of the Settings tab's credentials and first box, and what the integration's three behaviour flags mean for the merchant.

## Where to find it

Sidebar → Apps → install → **Universum** → the tabs below.

## What the merchant can do here

- Enter the credentials and the matching / discount / status options on **Settings**.
- Map Universum categories and category properties to CloudCart's.
- Start or stop the task and reset the import on **Status**; review imported products and the import history.

## Settings & fields

The tables below list every tab and field.

## Vue tab structure (admin UI)

Universum is the only ERP with an EXTRA tab — **Category Properties Mapping** — for mapping Universum's attribute schema. Per `router/index.js`:

| Tab | Route name | Component | What's there |
|---|---|---|---|
| **Overview** | `apps.universum.overview` | `ErpOverview` | Install card. |
| **Settings** | `apps.universum.settings` | `Universum/Tabs/Settings` | Credentials + BoxOne. |
| **Category mapping** | `apps.universum.categoryMapping` | `Universum/Tabs/CategoriesMapping` | Universum categories ↔ CloudCart categories (route is `categoryMapping`, singular — unique among ERPs). |
| **Category properties mapping** | (sub-route) | `Universum/Tabs/CategoryPropertiesMapping.vue` | Maps Universum attribute properties to CloudCart product properties. |
| **Status** | `apps.universum.status` | `ErpStatus` | Start/stop task. |
| **Products** | `apps.universum.products` | `ErpProducts` | Universum-imported products + ProductConnectModal. |
| **Import history** | `apps.universum.importLog` | `ErpImportLog` | Per-run log. |

### Settings tab — Credentials helper (`Credentials.vue`)

| Field | Input | Required | Error |
|---|---|---|---|
| **Sync address** (`sync_url`) | text | yes | "Invalid credentials" |
| **Username** (`username`) | text | yes | "Invalid credentials" |
| **Password** (`password`) | password (masked) | yes | "Invalid credentials" |

(NOTE: the `Website ID` field mentioned on [[apps-universum]] does NOT appear in `Credentials.vue` — it's part of older docs. Current required credentials are just 3 fields.) The save handler calls the platform code against Universum.

### Settings tab — Box one fields (the platform code)

| Field | Type | Required | Notes |
|---|---|---|---|
| `compare_by` | SKU / Barcode / Nothing select | yes | inherits shared `compareBy`. |
| `discount_id` | discount picker | no | groups discounted products. |
| `product_status` | switch | no | "Publish imported products". |
| `send_order` | select | commented out | The trigger selector is HIDDEN in current code — Universum runs only the `new_order` default. |

### `supportActions = false`, `getCompareDepends = null`, `supportResetImport = true`

These three flags mean: no per-order ERP action menu; the `compare_by` field has no dependent visibility logic; the merchant CAN trigger a full reset via the Status tab's Reset action.

## Business rules

The behaviour behind these fields (order push on creation, failed sends and retries, reset import, credential validation) is on [[apps-universum]].

## Related

- [[apps-universum]] — hub.
- [[erp-integrations]] — ERP & accounting integrations hub.
- [[external-record-mapping]] — how matched products are linked.

## Open questions

_None._
