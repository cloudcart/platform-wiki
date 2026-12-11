---
type: feature
nav_path: "Apps → Local Pickup (Stores) → Stores"
route_name: apps.stores.settings
route_path: /admin/apps/stores/list, /admin/apps/stores/create, /admin/apps/stores/edit/{id}
aliases: ["Local Pickup locations", "Physical store locations", "Pickup points", "Stores list", "Store address editor", "Working hours editor", "Add store", "Edit store", "Working hours note", "Stores are not offered at checkout", "Settings → Stores"]
tags: [apps, stores, local-pickup, physical-location, seo, working-hours]
plan_gates: ["stores"]
created: 2026-06-10
updated: 2026-12-11
source_count: 3
---
# Local Pickup — physical store locations

## Purpose

> Part of [[apps-stores]]. See the hub for the other aspects (shipping + payment methods, per-store stock).

Lets the merchant create and manage the **physical store locations** that power Local Pickup. Each location has a title, a friendly URL, a physical address (with GPS coordinates for the map embed), contact details, and per-day working hours. Locations are listed on an auto-generated public storefront page and become selectable pickup points at checkout.

## Where to find it

Sidebar → Apps → **Local Pickup** → **Stores** tab, or **Settings → Stores** in the menu once the app is installed.

- The list: `/admin/apps/stores/list` (route `apps.stores.settings`).
- **Add store**: `/admin/apps/stores/create` (route `apps.stores.create`).
- **Edit**: `/admin/apps/stores/edit/{id}` (route `apps.stores.edit`).

The old addresses under `/admin/stores` redirect here.

## What the merchant can do here

- **Add store** and **Edit** a store.
- Switch a store **Active** on or off from the list (*"Activated successfully"* / *"Deactivated successfully"*).
- **Drag** the rows to set the storefront order (*"Sorted successfully"*).
- **Delete** a store, after *"Are you sure you want to delete this store? Its product quantities are deleted with it."* (*"Store deleted successfully"*).
- Open a store's products from the **Products** count ([[apps-stores-main-stock]]).

## Settings & fields

### The list

Columns: **Store** (name and address), **Products** (how many products the store holds), **Total quantity** (the sum of its quantities), **Active**, **Edit**, delete. Empty list: *"You have no stores yet"* — *"Add your physical stores: their address and opening hours show on the storefront and at Local Pickup."*

When the store has no Local Pickup shipping method, a notice above the list reads *"Stores are not offered at checkout"* — *"Add a Local Pickup shipping method so customers can collect their orders from your stores."*, with **Add Local Pickup**, which opens the shipping methods page ([[apps-stores-main-shipping-payment]]).

### The add / edit form

| Card | Field | Notes |
|---|---|---|
| **Store** | **Name** (required) | *"E.g. Downtown store"*. Up to 191 characters. |
| | **Email** | Must be a valid e-mail (*"Please enter a valid email"*). |
| | **Phone** | Up to 64 characters. |
| **Address** | Address search (*"Enter city and address here"*) and map | Picking a place fills the fields below and sets the map marker. The marker can be **dragged**; dragging fills the address from the new point. |
| | **Country** (required), **State**, **City** (required), **Street**, **Street number**, **City postal code**, **Additional address info** | Editable by hand. |
| **Working hours** | One row per day, Monday to Sunday: open/closed, **From**, **To** | A new store starts with every day closed, 10:00–22:00 filled in. |
| | **Working hours note** | Free text, e.g. *"E.g. Closed on public holidays"*. |
| **Search engine listing** | Title, description, URL handle | The store page's address is `/store/{handle}`. |

The map needs a Google Maps API key; without one the form says *"To see Google Map, you need to set up a Google Maps Api Key"* and links to the setting. The address can still be typed into the fields.

Saving uses the bar at the bottom of the page, which shows the saved message. A new store then opens as **Edit store**.

### Messages

| Message | When |
|---|---|
| *"Field is required"* | Name, country or city left empty; or an open day without a time. |
| *"Time format is invalid"* | A time that is not HH:MM. |
| *"The closing time must be after the opening time"* | An open day whose **To** is not later than **From** (00:00 as **To** is accepted as midnight). |

## Business rules

### Unlimited locations

There is no cap on the number of stores.

### A new store is active

A store is active when created. An inactive store is left off the public stores page and the Local Pickup picker but stays in the admin. The Storefront API follows the flag too: an inactive store is left out of `storeLocations` and `stockByStore`, and refused as the pickup store ([[headless-catalogue-reads]]).

### Order is the merchant's

The list and the storefront follow the dragged order; a new store goes to the end.

### Store page and URL handle

Each store has its own storefront page at `/store/{handle}` (route `stores.view`); the list of all stores is `/stores` (route `stores.list`). An empty handle is made from the name, and a handle already in use gets a number added, so every store's address is unique.

The **Theme section** list of the menu editor has no stores entry. A menu item to the list of stores is a **Web link** with the full address, for example `https://<store domain>/stores` ([[design-navigation-item-types]]).

### Address line and map

When the address search is not used, the one-line address is built from the fields as "street and number, city, country". The saved point on the map is what the public store page shows.

### Working hours

A closing time of 00:00 is saved as 23:59, the end of the day. There are no date-specific hours (holidays); a day is marked closed or the **Working hours note** explains the exception.

### Stores listed by city

The storefront's stores listing groups active stores by city, so customers can filter by city.

### Delete removes what belongs to the store

Deleting a store deletes its address, its working hours, its product quantities and the per-location shipping settings tied to it.

## Related

- [[apps-stores]] — hub.
- [[apps-stores-settings]] — the Settings tab.
- [[apps-store-locations]] — multi-warehouse inventory (separate, uncoupled app with a different data model).
- [[shipping]] — per-location shipping rates are keyed on the store id.
- [[api-stores]] — JSON-API v2 read surface for these locations (read-only).

## Open questions

- Bulgarian labels of the Vue screens are in the production translation table (verify).
