---
type: feature
nav_path: "Apps → Selmatic"
route_name: apps.selmatic.overview
route_path: /admin/apps/selmatic, /admin/apps/selmatic/settings, /admin/apps/selmatic/status, /admin/apps/selmatic/products, /admin/apps/selmatic/categories-mapping, /admin/apps/selmatic/drive-list, /admin/apps/selmatic/import-history, /admin/apps/selmatic/import-history/:id
aliases: ["Selmatic tabs", "Selmatic settings tab", "Selmatic credentials", "Selmatic database structure", "Selmatic images base url", "Selmatic Google Drive folder", "Selmatic categories mapping", "Selmatic no tasks tab"]
tags: [apps, erp, accounting, bulgaria, ui]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 4
---

> Part of [[apps-selmatic]].

# Selmatic — tabs and settings screen

## Purpose

The Selmatic app's screen, tab by tab: the four credential fields, the image-source (DatabaseStructure) modal, the flags and view-ID fields, category mapping, the missing Tasks tab, and the order-details module.

## Where to find it

Sidebar → Apps → install → **Selmatic** (`/admin/apps/selmatic`).

## What the merchant can do here

- Enter the Selmatic connection credentials and the image source.
- Set the sync flags and the 15 database view IDs.
- Map Selmatic categories to CloudCart categories.

## Settings & fields

The fields, tab by tab, follow.

## UI structure — tabs + sub-flows

ErpMain shell. Visible tabs (in order): **Overview**, **Status**, **Settings**, **Categories mapping**, **Processed products**, **Import history** (+ drilldown).

### Settings tab — credentials + DatabaseStructure modal

The `Credentials.vue` exposes **four required fields** (Selmatic exposes a local MS-SQL-style endpoint):
- **Host** (string, required) — error "Invalid credentials" surfaces on failure.
- **Port** (string, required) — validated as integer-parseable ("Port must be an integer", "Port is required").
- **Username** (string, required).
- **Password** (`PasswordInputComponent`, required).

The Settings tab also exposes a custom **DatabaseStructure** sub-modal (`Selmatic/components/Tabs/Helpers/DatabaseStructure.vue`) — visible as a separate `SettingModalRow` with a Preview/Edit pattern:

- **Preview**: shows the saved **Images base url** and **Id of the folder containing the images in Google Drive** (label-and-value rows).
- **Edit** (clicking the row opens a side-sheet modal, size `lg`): two inputs:
  - **Images base url** (string, error surfaces if `images_base_url` field returns a validation message).
  - **Id of the folder containing the images in Google Drive** (string).

These two fields are required because Selmatic does not embed images; CloudCart fetches them from a merchant-controlled Google Drive folder. The merchant configures the base URL pattern + the Drive folder ID.

Below the database-structure block, the rest of the Settings tab renders the merchant-controlled flags (`compare_by`, `updates` multi-select of 9 fields, `publish_as_active` / `publish_as_featured` / `publish_as_new`, `require_shipping`, `quantity_tracking`, `continue_sell`, `delete_missing_products` default ON, `show_selmatic_id` toggle, etc.) plus the 15 named **database view ID** fields the Selmatic admin must supply (ITEMS_VIEW_ID, PRICES_VIEW_ID, etc.).

### Categories mapping tab + modal

Standard CategoryMap table + side-sheet MappingModal (Selmatic-category select, CloudCart-category select, Percent 0–500). Required before Status / Products / Tasks unlock when `categoryMapping` is required.

### No Tasks tab

Unlike Microinvest, Selmatic does not expose a Tasks tab — its sync runs purely via the recurring queue mappings (`selmatic_load_quantities_and_prices` every 4 hours, `selmatic_categories` every 8 hours) without per-task drill-down.

### Order-details module

Per the Manager's `orderDetails` method, Selmatic renders a per-order sidebar module on the order details page showing Selmatic-side data (typically the Selmatic order status). See [[orders-details]].

## Business rules

The sync schedule, direction and product mapping are on the hub [[apps-selmatic]].

## Related

- [[apps-selmatic]] — the hub: sync direction, schedule, persisted settings, product mapping.
- [[external-record-mapping]] — how linked Selmatic items are stored.
- [[orders-details]] — where the Selmatic order module appears.
- [[apps-microinvest]] — the ERP with a Tasks tab, for contrast.

## Open questions

_None — see the hub._
