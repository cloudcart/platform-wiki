---
type: feature
nav_path: "Apps → Selmatic"
route_name: apps.selmatic.overview
route_path: /admin/apps/selmatic, /admin/apps/selmatic/settings, /admin/apps/selmatic/status, /admin/apps/selmatic/products, /admin/apps/selmatic/categories-mapping, /admin/apps/selmatic/drive-list, /admin/apps/selmatic/import-history, /admin/apps/selmatic/import-history/:id
aliases: ["Selmatic", "Selmatic ERP", "Selmatic Bulgaria", "enable disable button", "app active toggle", "missing enable button"]
tags: [apps, erp, accounting, bulgaria]
plan_gates: []
created: 2026-05-22
updated: 2026-12-11
source_count: 4
---
# Selmatic (Bulgarian ERP)

## Purpose

**Selmatic** integration — Bulgarian retail / accounting ERP. Used by Bulgarian merchants who run their accounting in Selmatic and want CloudCart orders / customers synced for unified bookkeeping.

> **On/off control appears only when the integration is configured.** Every ERP that uses this shared screen supports being switched on and off, but the **Enable / Disable** button (and the enabled / disabled indicator next to the app name) stays hidden until the connection credentials are filled in and saved — so a missing button on a fresh install is not a fault. Fill in the credentials on the **Settings** tab, save, and the button appears.

## Where to find it

Sidebar → Apps → install → **Selmatic**.

## What the merchant can do here
- Configure Selmatic credentials.
- Sync customers to Selmatic, and **manually** push individual orders. (Automatic order push is currently **disabled** in code — see Business rules.)
- See the Selmatic module on the order details page.

### What the merchant CANNOT do here
- Use without Selmatic license + network module.

## Settings & fields

Manager (the backend manager) — standard ERP integration pattern.

## Business rules

Standard event-driven sync model. Bulgarian local deployment typical.

### Permission
Standard apps scope.

## Related
- [[erp-integrations]] — ERP & accounting integrations hub.
- [[apps]] — App Store.
- [[apps-microinvest]] / [[apps-posmaster]] — alternative BG ERPs.
- [[orders-details]] — Selmatic order module may appear in the sidebar.
- [[apps-selmatic-tabs]] — the screen tab by tab.

## How it works (verified against backend)

### 4 credentials: host + port + username + password

Required credentials are `host`, `port`, `username`, `password`. The merchant configures Selmatic's local server endpoint (host + port) + auth. Confirms **Selmatic is a LOCAL / SELF-HOSTED ERP** (not a cloud service), with the merchant exposing a specific host:port to CloudCart.

### Order-details module IS active

The integration renders a per-order sidebar module on [[orders-details]]. **Answers the order-details module question**: YES, the module is active. It shows Selmatic-specific data (e.g., the order's status in Selmatic's system).

### resetImport via `resetViews`

The reset-import action instructs Selmatic to drop / reset its database views used for sync. Simpler than Microinvest's full meta cleanup; relies on Selmatic-side cleanup.

### No compare-nothing mode, no per-action toggles

SelMatic offers neither the "compare nothing" sync mode nor per-action toggling: products are always matched by the configured `compare_by` (default SKU). Microinvest differs here.

### Bi-directional sync confirmed

The integration has both directions:
- **Selmatic → CloudCart**: `selmatic_load_quantities_and_prices`, `selmatic_load_products`, `selmatic_load_images`, `selmatic_load_external_data`, `selmatic_import_products`, `selmatic_remove_missing_products`.
- **CloudCart → Selmatic**: `selmatic_send_order` (orders pushed to Selmatic).
- `selmatic_set_quantities_and_prices` writes the loaded SelMatic quantities and prices onto the linked CloudCart products (in batches of 500).

Products + stock + prices flow from Selmatic to CloudCart. Order push in the other direction (CloudCart → Selmatic) exists but its **automatic listener is currently disabled** (see "Order push is currently DISABLED in the listener" below) — orders reach Selmatic only via the manual send-order action.

### Database-view based integration

Selmatic exposes 15 named database views that the integration reads: items, prices, quantities, vendors, attributes and their values, categories, item-to-category, customers, addresses, the three order views and a reset log.

The merchant's Selmatic admin / consultant creates these database views in Selmatic; the merchant then enters each view's ID into the Settings tab. Selmatic's database must be reachable over the network for CloudCart to read it.

### Settings persisted (per `keySettings`)

The integration persists: `host`, `port`, `username`, `password` (Selmatic database credentials), `images_path_id` + `drive_owner_email` (product images are loaded from a **Google Drive shared folder** — `images_path_id` is the shared-folder ID, `drive_owner_email` the Drive owner's email for access), `show_selmatic_id` (display Selmatic IDs in product short description), `merge_additional_info`, `updates` (fields to overwrite on ERP change — 9 options: name, short_description, description, category_id, vendor_id, stock_status, category_properties, track_inventory, status), `discount_id`, `publish_as_active` / `publish_as_featured` / `publish_as_new`, `require_shipping`, `quantity_tracking`, `continue_sell`, `compare_by` (SKU/EAN/etc.), `delete_missing_products` (default ON), and the 15 view IDs above.

### Product mapping — the shared `ExternalMetaData` store

Once a Selmatic item is linked it is stored in the shared [[external-record-mapping]] store: an `ExternalMetaData` row with `integration = selmatic`, `external_record_key = <Selmatic item ID>` → the CloudCart variant, plus the `app_import = 'selmatic-<ID>'` origin tag (the quantity/price jobs find Selmatic products by this `selmatic-%` tag). The first link is made by `compare_by` (SKU default / EAN / barcode); read the rows with the `externalMetaData` query on [[external-record-mapping]]. `delete_missing_products` (default ON) removes products that the Selmatic views stop returning.

### Selmatic ID as visible reference

Toggle `show_selmatic_id` (when ON): CloudCart prepends Selmatic's product ID into the short description — useful for the merchant to cross-reference with Selmatic's records.

### Sync frequency
Two recurring jobs:
- **Quantities + prices** (`selmatic_load_quantities_and_prices`) — every **4 hours** (14400 s). This is the high-frequency stock / price sync.
- **Categories** (`selmatic_categories`) — every **8 hours** (28800 s). The category-tree refresh.

The product import has no schedule of its own: it runs as a chain after each categories run — external data, then images (when a Google Drive folder is set), then products are loaded and imported, then products SelMatic no longer returns are removed (with `delete_missing_products` on). The first chain follows the first categories run after the app is set up. `selmatic_send_order` runs per order.

### The stock and price run

Every 4 hours the integration loads SelMatic's quantities and prices, then updates the CloudCart products carrying a `selmatic-` origin tag. While no product is linked yet, nothing is written. Quantity and price are always written for linked products — the **Fields to be updated on change in the ERP** list does not govern them. A linked product SelMatic returns no quantity for gets 0 when it tracks stock; with `discount_id` set, a SelMatic discounted price goes into that discount.

### Sync direction — automatic catalogue pull only; automatic order push is off

In practice Selmatic syncs **one direction automatically**: Selmatic → CloudCart (products, categories, prices, quantities, images, external data). The automatic **order push (CloudCart → Selmatic) does not fire** — the order-create listener is short-circuited off (`if (0 && …)` in `onOrderCreate`). Orders reach Selmatic only via the manual `send-order/{order_id}` route, or if CC support re-enables the listener. So an order placed on the storefront is **not** sent to Selmatic automatically today.

### `compare_by` per import
The integration supports comparison by SKU (default), EAN, or barcode — chosen per integration setup. Once chosen, all imports use the same identifier. The merchant can't mix identifiers within one Selmatic configuration.

## UI structure — tabs + sub-flows

Visible tabs (in order): **Overview**, **Status**, **Settings**, **Processed products**, **Import history** (+ drilldown); there is no Categories mapping or Tasks tab. Each tab, the credential fields, the image-source modal and the order-details module are on [[apps-selmatic-tabs]].

## Aspect pages

- [[apps-selmatic-tabs]] — the screen tab by tab: credentials, the DatabaseStructure (images) modal, flags and view IDs, category mapping, no Tasks tab.

## Open questions

(none — questions about merchant-facing behaviour have been resolved against backend)
