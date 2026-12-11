---
type: feature
nav_path: "Apps → Local Pickup → Settings"
route_name: apps.stores.config
route_path: /admin/apps/stores/settings
aliases: ["Stores Settings", "Local Pickup Settings", "Sum the store quantities into the product quantity", "Sum the quantities in the product", "Store quantities sum"]
tags: [apps, administration, stores, local-pickup, settings, inventory]
plan_gates: ["stores"]
created: 2026-05-21
updated: 2026-12-11
source_count: 2
---
# Local Pickup → Settings

## Purpose

The **Settings** tab of [[apps-stores]] (Local Pickup). It holds the app's one store-wide setting: whether each product's quantity is kept equal to the sum of its quantities in the merchant's physical stores. Everything else in the app is per store, on the **Stores** tab ([[apps-stores-main-locations]]).

## Where to find it

Sidebar → Apps → **Local Pickup** → **Settings** tab. Address: `/admin/apps/stores/settings` (route `apps.stores.config`). The app's tabs are **Overview**, **Stores** and **Settings**.

## What the merchant can do here

- Turn **Sum the store quantities into the product quantity** on or off. The switch saves at once (*"Settings saved successfully"*); there is no Save button.

## Settings & fields

| Field | What it controls |
|---|---|
| **Quantities** card → **Sum the store quantities into the product quantity** (switch, off by default) | Helper text: *"When on, the quantity of each product variant is kept equal to the sum of its quantities in your stores. Turning it on recalculates them at once."* |

## Business rules

### Turning it on recalculates at once

Switching it on sets, right away, the quantity of every variant that has store quantities to the sum of those store quantities. Variants with no store quantity keep their own quantity.

### While it is on, the sum follows the stores

While the switch is on, adding, changing or removing a variant's quantity in a store recalculates that variant's quantity. A whole-product quantity on a product with options is not tied to one variant, so it is not summed. Turning the switch off stops the recalculation; the quantities stay as they are. See [[apps-stores-main-stock]] for where store quantities come from.

### The only store-wide setting

Unlike other apps' Settings tabs, this one has no translations, API keys or display options. Store names, addresses, hours and per-store products are set per store on the **Stores** tab.

### Permission

Installing and uninstalling the app needs the **Apps** permission. The Stores and Settings tabs need **Settings** or its **Stores** row ([[settings-staff-permissions-tree]]); the same row shows **Settings → Stores** in the menu.

## Related

- [[apps-stores]] — Local Pickup hub.
- [[apps-stores-main-stock]] — per-store products and quantities.
- [[apps-stores-main-locations]] — the Stores tab.
- [[inventory-variant-model]] — the variant quantity this setting writes.
- [[apps-store-locations]] — distinct concept (multi-warehouse inventory).

## Open questions

- Bulgarian labels of the Vue screens are in the production translation table (verify).
