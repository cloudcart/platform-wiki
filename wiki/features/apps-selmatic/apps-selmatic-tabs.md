---
type: feature
nav_path: "Apps → Selmatic"
route_name: apps.selmatic.overview
route_path: /admin/apps/selmatic, /admin/apps/selmatic/settings, /admin/apps/selmatic/status, /admin/apps/selmatic/products, /admin/apps/selmatic/categories-mapping, /admin/apps/selmatic/drive-list, /admin/apps/selmatic/import-history, /admin/apps/selmatic/import-history/:id
aliases: ["Selmatic tabs", "Selmatic settings tab", "Selmatic credentials", "Selmatic database structure", "Selmatic images base url", "Selmatic Google Drive folder", "Selmatic categories mapping", "Selmatic no tasks tab"]
tags: [apps, erp, accounting, bulgaria, ui]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 4
---

> Part of [[apps-selmatic]].

# Selmatic — tabs and settings screen

## Purpose

The Selmatic app's screen, tab by tab: the four credential fields, the image-source (DatabaseStructure) modal, the flags and view-ID fields, the Status, Processed products and Import history tabs, and the order-details module.

## Where to find it

Sidebar → Apps → install → **Selmatic** (`/admin/apps/selmatic`).

## What the merchant can do here

- Enter the Selmatic connection credentials and the image source.
- Set the sync flags and the 15 database view IDs.
- Follow the import on Status, Processed products and Import history.

## Settings & fields

The fields, tab by tab, follow.

## UI structure — tabs + sub-flows

ErpMain shell. Visible tabs (in order): **Overview** (the app's description), **Status**, **Settings**, **Processed products**, **Import history** (+ drilldown per run). Status, Processed products and Import history show once the credentials are saved. There is no **Categories mapping** tab: SelMatic categories are imported with the catalogue, and no mapping is required before the other tabs unlock.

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

### Status tab

The shared ERP status card: the import task's state (with *"{name} is disabled. Please enable it to allow start task"* while the app is disabled), the plan's product-import limit (*"Your product import limit is {current} products. Currently imported products: {used}"*, with **Purchase an additional bundle of products.**), the import's progress by stage — **Getting information for the products**, **Products for creating and updating**, **Create and update products**, **Update variants** — with **Last update** / **Next update**, and *"The import is completed. It will be restarted in a few minutes."* at the end of a run. The **reset import** box sits below ([[apps-selmatic]]).

### Processed products tab

The SelMatic items the import has handled, one row per item: product, SelMatic ID, SKU, barcode and the action taken (**Create**, **Update**, **No action** or **Error**), filterable by these columns.

### Import history tab

One row per import run of this app: **Date**, then counts of **Created**, **Updated**, **No action**, **Errors**, **Total**, **Pending** and **Processed**. Opening a run lists its products with their change log.

### No Tasks tab

Unlike Microinvest, Selmatic does not expose a Tasks tab — its sync runs on the recurring stock-and-price run (every 4 hours) and the categories run (every 8 hours) that starts the product import ([[apps-selmatic]]).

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
