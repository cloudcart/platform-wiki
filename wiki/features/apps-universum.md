---
type: feature
nav_path: "Apps → Universum"
route_name: apps.universum.overview
route_path: /admin/apps/universum, /admin/apps/universum/settings, /admin/apps/universum/category-mapping, /admin/apps/universum/status, /admin/apps/universum/products, /admin/apps/universum/import-history, /admin/apps/universum/import-history/:id
aliases: ["Universum", "Universum ERP", "Universum order not sent", "Грешка при изпращане на поръчка към ERP", "enable disable button", "app active toggle", "missing enable button"]
tags: [apps, erp, accounting]
plan_gates: []
created: 2026-05-22
updated: 2026-11-17
source_count: 3
---
# Universum (ERP)

## Purpose

**Universum** integration — accounting / ERP system synchronisation. Pushes orders + customer data from CloudCart to Universum; may sync product / stock data in return.

The integration has its own dedicated Orders controller (the backend manager) — likely for handling Universum-specific order export / status sync logic.

> **On/off control appears only once the saved credentials validate against Universum.** Unlike the other ERP integrations, this one is treated as configured only after the stored credentials are accepted by the Universum service; until then the **Enable / Disable** button (and the enabled / disabled indicator next to the app name) stays hidden — so a missing button is not a fault. Correct the credentials on the **Settings** tab and save until they are accepted.

### Aspect pages

- [[apps-universum-admin-tabs]] — the admin tabs, the Settings tab's fields and the integration's flags.

## Where to find it

Sidebar → Apps → install → **Universum**.

## What the merchant can do here
- Configure Universum credentials.
- Sync orders / customers / products bi-directionally.
- See sync history + errors per order in [[orders-history]] (entries `send_erp_success` / `send_erp_error`).

### What the merchant CANNOT do here
- Use without Universum license.

## Settings & fields

Manager (the backend manager) — standard event-driven ERP integration.

## Business rules

### Order push fires on creation

Order export fires **on order creation** (`OrderCreated`), not on later status changes — the trigger is hardwired because the selector is commented out in the UI (see "Order export trigger" below). Failed sends are recorded and retried (below).

### Failed sends are recorded and retried

A failed send appears in [[orders-history]] as **Грешка при изпращане на поръчка към ERP** / `send_erp_error` with Universum's message, once when it first fails and once when it gives up. A successful send is **Успешно изпратена поръчка към ERP** / `send_erp_success`. Until 2026-11-02 a failed send was still recorded as a success, so an older order with a success entry may never have reached Universum.

- **Temporary failures** (no connection, an invalid or expired certificate, a server error, HTTP 408 or 429) retry after 5, 15 and 30 minutes, 1, 3, 6 and 12 hours, then daily for 3 days: about 4 days. Any other 4xx is a rejection and is not retried.
- **The order page** shows the error under **Universum ERP** with its **Изпрати поръчката** / **Send order** button until a send succeeds. A retry stops if another send already cleared the error.
- **A failed product run** stops without moving the sync point, so the next scheduled run picks up everything it missed (before, a failed run looked like a run with no changes).
- **Failed order sends and product runs** raise one admin alert, *„Приложение [app name] върна следната грешка: …"* / *"Application [app name] has error: …"* with Universum's message, updated on repeat and removed by the next successful call.

### Permission
Standard apps scope.

## How it works (verified against backend)

### Vertical
**Integrated business ERP.** From the in-app description: *"Universum is an integrated ERP system that allows you to get the information you need in real time and optimize your business processes."* Targeted at multi-website / multi-store businesses (the integration has a "Website ID" concept).

### Credentials
- **Sync address** — Universum server URL.
- **Username** + **Password** — Universum account credentials.
- **Website ID** — the merchant's website ID inside Universum (required, lets Universum partition data between multiple online stores).

### Product matching identifier
The merchant picks how products are matched between Universum and CloudCart (`compare_by`):
- **SKU code**.
- **Barcode**.
- **Nothing** (no field match).

Once linked, the platform stores it in the shared external-record mapping (`ExternalMetaData`, `integration = universum`) plus the `app_import = 'universum-<id>'` origin tag — see [[external-record-mapping]]. On later syncs the variant is found by the stored id; **Reset import** (below) does not touch this mapping — it only clears the `last_sync` watermark.

### Order export trigger — fixed, NOT selectable
Orders are pushed to Universum **automatically on creation** (`OrderCreated`). The backend keeps three trigger keys (`new_order` / `complete` / `payorship`), but the selector is **commented out in the UI** — so the merchant cannot choose a different trigger; every order pushes on creation. (A manual re-send is still available — see below.)

### Manual send-order
On any order, the merchant can use **Send order** to manually trigger the push to Universum. Success: *"Order sent successfully."* Failure: *"Universum: Error while sending the order."*

### Discount mapping
A CloudCart **discount** can be selected to group all Universum-discounted products.

### Category property mapping
The merchant can map Universum category properties to CloudCart product properties (`category_properties_mapping`) so attributes carry over.

### Product import status
The merchant can choose **with which status** newly imported products are created (active / inactive).

### Order export trigger is NOT selectable
The integration runs only the **`new_order`** trigger (the default in `default_settings`): orders are pushed at order-creation time.

### Reset import supported
The integration supports a **Reset import** action (`supportResetImport = true`) — it clears the `last_sync` timestamp, forcing the next sync to pull the full Universum catalogue again rather than only changes since the last run.

### Manual ERP actions not supported
Per-order ERP actions are not exposed. The triggers are the order-created event and the **Send order** quick button.

### Credential validation hits Universum API on every isConfigured check
The `isConfigured` method calls `validateCredentials` which makes a live API request against the Universum sync URL with the saved username/password. If Universum's server is down, the integration is reported as "not configured" even when settings are fully populated.

### Settings persisted
The exact persisted keys are: `sync_url`, `username`, `password`, `send_order`, `compare_by`, `discount_id`, `product_status`, `category_properties_mapping`. The `compare_by` field accepts `sku` / `barcode` / `nothing` (the universal ERP-core comparison values).

## Vue tab structure (admin UI)

Universum has the usual ERP tabs (Overview, Settings, Category mapping, Status, Products, Import history) plus a **Category properties mapping** tab. The tab table, the Settings tab's credential and box-one fields, and the integration's flags are on [[apps-universum-admin-tabs]].

## Related
- [[erp-integrations]] — ERP & accounting integrations hub.
- [[external-record-mapping]] — the shared `ExternalMetaData` mapping (`integration = universum`) + the internal read queries.
- [[apps-universum-admin-tabs]] — the admin tabs and Settings fields.
- [[apps]] — App Store.
- [[orders-history]] — sync events visible here.
- [[apps-microinvest]] / [[apps-posmaster]] — alternative ERP apps.

## Open questions

_None — all questions answered above._
