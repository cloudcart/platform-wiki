---
type: feature
nav_path: "Settings → Shipping → Add shipping method → Local Pickup"
route_name: apps.stores.settings
route_path: /admin/apps/stores/list
aliases: ["Local Pickup shipping method", "Взимане на място", "Add Local Pickup", "Stores are not offered at checkout", "You have to install the app Stores to configure this shipping method.", "Click-and-Collect", "Pickup payment", "Public stores page"]
tags: [apps, stores, local-pickup, shipping, payment, click-and-collect, storefront]
plan_gates: ["stores"]
created: 2026-06-10
updated: 2026-12-11
source_count: 2
---
# Local Pickup — shipping method and public stores page

## Purpose

> Part of [[apps-stores]]. See the hub for the other aspects (managing locations, per-store stock).

How the stores of the Local Pickup app reach checkout and the storefront: the **Local Pickup** shipping method that offers them at checkout, how payment works for a pickup order, and the public stores page.

## Where to find it

- **Settings → Shipping → Add shipping method → Local Pickup** creates the method ([[settings-shipping-list-and-add]]); once created it is edited like any other method ([[settings-shipping-edit-panel]]).
- **Apps → Local Pickup → Stores** (`/admin/apps/stores/list`): while no Local Pickup method exists, the list shows the warning **Stores are not offered at checkout** — *"Add a Local Pickup shipping method so customers can collect their orders from your stores."* — with the button **Add Local Pickup**, which opens the add-method window on the Shipping page.
- The storefront pages are `/stores` (all active stores) and `/store/{handle}` (one store).

## What the merchant can do here

- Create the Local Pickup shipping method and choose which stores it offers.
- Switch **Check warehouse availability** on, so checkout offers only the stores holding every product of the cart ([[apps-stores-main-stock]]).
- Combine Local Pickup with any of the store's payment methods (Click-and-Collect).

## Settings & fields

The Local Pickup method has the usual name and active settings of a shipping method plus:

| Field | What it does |
|---|---|
| **Marketplaces** (the stores) | The stores offered at checkout. Only active stores with an address can be chosen. |
| **Check warehouse availability** | Off by default. On: only stores holding every cart product are offered ([[apps-stores-main-stock]]). |
| **Add stores** | Opens the new-store form of the Stores app ([[apps-stores-main-locations]]). |

Without the Stores app installed the method's settings show *"You have to install the app Stores to configure this shipping method."* with **Install Stores**.

## Business rules

### The method is created by the merchant

Installing Local Pickup adds the stores list, the stores pages and the per-store stock; it does not create a shipping method. The merchant creates it from the **Local Pickup** card in the **Custom** section of the add-method window. Checkout offers the stores of one active Local Pickup method.

### Uninstall and reinstall

The app has no uninstall step of its own: uninstalling it deletes neither the stores, their addresses and working hours, nor their per-store quantities, nor the Local Pickup shipping method. The method stays in Settings → Shipping with its active switch as it was; while the app is uninstalled its store settings show the install message above. A reinstall brings the same stores and quantities back, and the existing Local Pickup method is used again; nothing is created anew.

### Payment for a pickup order

The app adds no payment method. A Local Pickup order is paid with the store's own payment methods ([[settings-payment-providers]]), online or offline. There is no separate "pay online, pick up in store" mode: Click-and-Collect is Local Pickup shipping with an online payment method.

### The public stores page

`/stores` lists every **active** store with its working hours, address, phone, email and a Google Map from its GPS coordinates; `/store/{handle}` shows one store ([[apps-stores-main-locations]]). The pages are generated; their layout is not edited in the app.

## Related

- [[apps-stores]] — hub.
- [[settings-shipping-edit-panel]] — the Marketplaces field of the Local Pickup method.
- [[settings-payment-providers]] — the payment methods a pickup order can use.
- [[checkout-step-shipping]] — how the customer picks a store at checkout.

## Open questions

None.
