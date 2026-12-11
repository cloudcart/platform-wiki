---
type: feature
nav_path: "Apps → Local Pickup (Stores)"
route_name: apps.stores.overview
route_path: /admin/apps/stores
aliases: ["Stores", "Local Pickup", "Магазини", "Physical stores", "Pickup locations", "no enable disable button", "app has no active toggle"]
tags: [apps, stores, local-pickup, shipping, payment, physical-location]
plan_gates: ["stores"]
created: 2026-05-22
updated: 2026-12-11
source_count: 3
---
# Local Pickup (Stores)

## Purpose

**Local Pickup** (also titled "Stores" / "CloudCart Local Pickup") — adds **physical store locations** to the merchant's CloudCart store, enabling customers to:

1. See all physical store locations on a public storefront page (with working hours, address, phone, email, Google Map).
2. Pick one of the stores at checkout through the **Local Pickup** shipping method, which the merchant creates in Settings → Shipping ([[apps-stores-main-shipping-payment]]).

This is the **hub page** for the Local Pickup cluster. The detail lives in the sub-pages listed below — drill into the one that matches the question rather than reading all of them.

Different from [[apps-store-locations]] (which is multi-warehouse INVENTORY with geo-zone routing). This app is customer-facing pickup points. Both can be installed together — they solve different problems and are not coupled (uninstalling one does not affect the other).

> **No on/off control — this app has no "active / inactive" state.** Once it is installed it simply works; there is no Enable / Disable button and no "Activate application" switch on its screen. **Uninstall** is the way to turn it off; it deletes no stores, quantities or shipping method, and a reinstall brings them back ([[apps-stores-main-shipping-payment]]).
>
> What *can* be switched off is an individual **store location** — every location has its own active flag (an inactive location drops off the public stores page and the pickup picker), see [[apps-stores-main-locations]].

## Where to find it

Sidebar → Apps → install → **Local Pickup**. Once installed, the stores list is also in the menu as **Settings → Stores**. The app has three tabs:

| Tab | Address | Route | Page |
|---|---|---|---|
| **Overview** | `/admin/apps/stores` | `apps.stores.overview` | Install, description, uninstall. |
| **Stores** | `/admin/apps/stores/list` | `apps.stores.settings` | The stores list; **Add store** (`/admin/apps/stores/create`), **Edit** (`/admin/apps/stores/edit/{id}`) — see [[apps-stores-main-locations]]. A store's products are at `/admin/apps/stores/products/{id}` — see [[apps-stores-main-stock]]. |
| **Settings** | `/admin/apps/stores/settings` | `apps.stores.config` | The sum-of-store-quantities switch — see [[apps-stores-settings]]. |

Since 24.11.2026 all of these are Vue screens. The old addresses `/admin/stores`, `/admin/stores/create`, `/admin/stores/edit/{id}` and `/admin/stores/products/{id}` redirect to them.

## What the merchant can do here

- Add **unlimited** physical store locations (title, URL handle, address, email, phone, working hours) — see [[apps-stores-main-locations]].
- Manage per-store product lists + quantities — see [[apps-stores-main-stock]] — and the **Sum the store quantities into the product quantity** switch — see [[apps-stores-settings]].
- Offer the stores at checkout through one **Local Pickup** shipping method — see [[apps-stores-main-shipping-payment]].
- Get an auto-generated public stores page listing every active location with a Google Map.

### What the merchant CANNOT do here
- Configure courier-based shipping from this page — this is for pickup at the merchant's own physical locations only.
- Edit the public stores page layout from this app — it's auto-generated.
- Set per-location prices (one price per product across all stores) — see [[apps-stores-main-stock]].

## Settings & fields

The cluster's fields and settings are documented on the aspect pages:

- **Per-store location fields** (Title, URL handle, Store Address, Email, Phone, Work time, active flag, sort order, GPS coordinates) — see [[apps-stores-main-locations]].
- **Per-store products + quantity window** — see [[apps-stores-main-stock]].
- **Sum the store quantities into the product quantity** — see [[apps-stores-settings]].
- **The Local Pickup shipping method** (stores offered, Check warehouse availability) — see [[apps-stores-main-shipping-payment]].

## Business rules

The defining cluster-level rules (each detailed on the aspect pages):

- Installing the app adds the public stores pages (`/stores`, `/store/{handle}`); the **Local Pickup** shipping method is created by the merchant, and the Stores list warns while it is missing — see [[apps-stores-main-shipping-payment]].
- Stock is tracked **per store** in addition to the product quantity; with **Check warehouse availability** on, checkout offers only the stores holding the whole cart — see [[apps-stores-main-stock]].
- There is **no per-store pricing** — one price + one discount per product across all stores — see [[apps-stores-main-stock]].
- Deleting a store also deletes its address, working hours, product quantities and per-location shipping rates — see [[apps-stores-main-locations]].

### Permission
Installing needs the **Apps** permission; the Stores and Settings tabs need **Settings** or its **Stores** row ([[settings-staff-permissions-tree]]).

### Plan gates

This app is gated by these plan-features (see [[plan-gates]], [[plan-vs-feature-pack]], [[plan-features]]):

| Mapping | Shape | What it controls |
|---|---|---|
| `stores` | Access gate (install URL) | The install URL `/admin/apps/stores/install` is blocked when the plan lacks the feature. The app is hidden from the Apps catalog for those plans. |

Behaviour: lower plans cannot install the app. Existing installs continue working on plan downgrade until the merchant cancels — see [[plan-vs-feature-pack]] for downgrade rules.

### Programmatic access

Physical store locations can be **read** via **JSON-API v2** — see [[api-stores]] for the endpoint and field map. The endpoint is **APP-GATED**: it returns 404 when the Stores (Local Pickup) app is not installed. Per-store stock is exposed through a SEPARATE resource — see [[api-store-quantity]] and [[apps-stores-main-stock]]. See [[json-api-v2]] for authentication, rate limit, and the side-effects principle.

## Sub-pages (in this cluster)

- [[apps-stores-main-locations]] — the Stores tab: the list, the add/edit form (name, contacts, address with map, working hours, search engine listing), active switch, drag-to-reorder, delete.
- [[apps-stores-main-shipping-payment]] — the Local Pickup shipping method, payment for pickup orders, uninstall / reinstall, and the public stores page.
- [[apps-stores-main-stock]] — a store's products page and quantity window, out-of-stock pickup blocking, no per-store pricing, other sources of store quantities, and the JSON-API per-store stock surface.

## Related

- [[apps]] — App Store hub.
- [[apps-stores-settings]] — the Settings tab (sum of store quantities).
- [[apps-store-locations]] — multi-warehouse inventory (different concept).
- [[shipping]] — Local Pickup appears as a shipping method.
- [[settings-payment-providers]] — the payment methods a pickup order can use.
- [[apps-stores-sync]] — multi-store catalog sync (different concept).
- [[products-products]] — products linked to stores.
- [[api-stores]] / [[api-store-quantity]] — JSON-API v2 read surface for stores + per-store stock.

## Open questions

None.
