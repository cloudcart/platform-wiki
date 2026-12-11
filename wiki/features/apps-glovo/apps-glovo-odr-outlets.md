---
type: feature
nav_path: "Apps → Glovo → Stores → Location Details (ODR: Glovo outlet, Glovo client)"
route_name: apps.glovo.stores
route_path: /admin/shipping/glovo/stores
aliases: ["Glovo outlet", "Glovo outlet ID", "Choose an outlet", "Outlet in use", "Glovo outlet not connected", "Pickup instructions for the courier", "Инструкции за вземане за куриера", "Glovo client", "This shop has its own Glovo client", "Glovo client per shop", "Glovo ODR ClientID per shop", "Glovo did not return the outlet list"]
tags: [apps, shipping, on-demand, glovo, locations, credentials]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 3
---

> Part of [[apps-glovo]]. The store-wide ODR settings are on [[apps-glovo-odr]].

# Glovo ODR — outlets and a shop's own Glovo client

## Purpose

On the **ODR** API, Glovo collects every order from a Glovo **outlet** near the pickup point. This page covers the two ODR cards in each location's **Location Details** modal: the **Glovo outlet** card, which ties the location to its outlet and holds the courier's pickup instructions, and the **Glovo client** card, for a location that belongs to a different Glovo account than the rest of the store.

## Where to find it

Sidebar → **Apps → Glovo → Stores** (`/admin/shipping/glovo/stores`) → a location's **Location Details** modal ([[apps-glovo-locations]]). Both cards appear with **API Version** on ODR.

## What the merchant can do here

- Pick the location's outlet from the list Glovo returns, or type the outlet ID Glovo gave.
- See whether Glovo accepted the outlet, and why not.
- Write the pickup instructions couriers see on every order from the location ([[apps-glovo-odr-orders]]).
- Give a location its own Glovo ClientID, KeyID and Scope.

## Settings & fields

### Card "Glovo outlet"

| Element | Behaviour |
|---|---|
| Badge | **Connected** when the location has an outlet and Glovo accepted it, otherwise **Not connected**. |
| **Glovo outlet** (list) | Shown when the store's ODR settings hold its own **Glovo ODR ClientID**, or the location has its own Glovo client, and Glovo returns that client's outlets: *"Choose the outlet Glovo created for this shop."* Each option shows the outlet's name, address and ID. An ID saved earlier that Glovo no longer lists stays selectable as *"{id} (not in the Glovo list)"*. |
| **Glovo outlet ID** (text) | Shown otherwise, for example when the store's ODR settings have no ClientID of their own: *"Enter the outlet ID Glovo gave you for this shop."* Leave it empty when Glovo gave none: CloudCart then creates its own outlet. Up to 191 characters. When Glovo could not return the list: *"Glovo did not return the outlet list ({error}). Enter the outlet ID Glovo gave you for this shop."* |
| *"Outlet in use: {id}"* | The outlet the location ships from, CloudCart's own or Glovo's. |
| Red line | Glovo's reason for refusing the outlet. The same line shows on the location's row in the list. |
| **Pickup instructions for the courier** | *"Floor, door and where to wait, for example: 2nd floor, door B, enter via the main door. Couriers see this on every order from this shop."* Up to 500 characters. |

### Card "Glovo client"

| Field | Key | Rule |
|---|---|---|
| **This shop has its own Glovo client** | `odr_own_client` | Switch. Help: *"Turn on when Glovo gave this shop its own ClientID and KeyID, because it belongs to a different Glovo account than the rest of the store. Otherwise the shop uses the store's Glovo client."* |
| **Glovo ODR ClientID** | `odr_own_client_id` | Required with the switch on: *"Glovo ODR ClientID is required"*. |
| **Glovo ODR KeyID** | `odr_own_key_id` | Required with the switch on: *"Glovo ODR KeyID is required"*. |
| **Glovo ODR Scope** | `odr_own_scope` | Optional: *"Leave empty to use the store's scope."* |

## Business rules

### Outlets: Glovo needs one near every pickup point

Glovo ODR refuses an order whose pickup point has no Glovo outlet nearby (about 300 m). CloudCart keeps one for each **active** location:

- It creates or updates the location's own outlet, with the location's name, address, map position and phone, when the ODR settings are saved, when an active location is edited, and when a location is switched on.
- An outlet that Glovo gave and the merchant chose or entered is used as it is. Glovo manages that outlet; CloudCart only checks that it exists. CloudCart's own outlets are left out of the list.
- When Glovo refuses an outlet, its reason shows on the location and the badge reads **Not connected**. Without an outlet ID, Glovo matches the pickup point to a nearby outlet of its own, if it has one.
- Outlets belong to one Glovo client and one environment. After switching from **Stage (test)** to **Production**, or to new credentials, saving the settings creates them there.

### A location with its own Glovo client

- Saving the location asks Glovo for access with the location's ClientID and KeyID. If Glovo refuses, the save is blocked: *"Glovo did not accept the ODR ClientID / KeyID / Scope. Check them with Glovo — the store stays on the current API until they work."*
- The location's client is used for everything about its orders: the checkout delivery check, sending and cancelling the delivery, the tracking link, the outlet list and Glovo's status updates.
- The location's Scope falls back to the store's when left empty. The store's ODR country and environment apply to every location.

## Related

- [[apps-glovo]] — hub.
- [[apps-stores]] — the locations themselves.

## Open questions

- None.
