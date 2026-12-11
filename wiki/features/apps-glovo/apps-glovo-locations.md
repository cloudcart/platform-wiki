---
type: feature
nav_path: "Apps → Glovo"
route_name: apps.glovo.overview
route_path: /admin/shipping/glovo, /admin/shipping/glovo/settings, /admin/shipping/glovo/stores
aliases: ["Glovo locations", "Glovo stores table", "Glovo per-location credentials", "Glovo price list", "Glovo per-km pricelist", "Connect Account modal", "Location Details modal", "No shop work time entered", "No location price list entered", "No credentials is entered", "glovo_store_is_closed", "Glovo not showing at checkout", "Glovo магазини", "Ценоразпис Glovo"]
tags: [apps, shipping, on-demand, last-mile, omniship, locations]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 10
---

> Part of [[apps-glovo]].

# Glovo — locations: credentials, price lists, Stores table and routing

## Purpose

Glovo is configured per physical location from the Stores app. This page covers each location's credentials (on **v2 (Legacy)**), its per-km price list, the **Stores** sub-page with its error badges and three side-modals, and how checkout routes to the closest open in-range location — plus what happens at dispatch when that store is closed or its credentials are invalid.

## Where to find it

Sidebar → Apps → install → **Glovo** → **Stores** (`/admin/shipping/glovo/stores`). Hub: [[apps-glovo]].

## What the merchant can do here

- On v2 (Legacy), enter each location's Public / Secret API Key (Connect Account modal).
- Define each location's per-km price list (Price List modal).
- Set the location's address, working hours, contacts and SEO (Location Details modal), and activate it once no error badge remains.

## Settings & fields

### Per-location credentials

On **v2 (Legacy)**, each Glovo store (configured under the Stores app) has its own credentials, entered separately. On ODR the credentials are per store ([[apps-glovo-odr]]), and a single location can have its own Glovo client ([[apps-glovo-odr-outlets]]).

| Field | Notes |
|-------|-------|
| **Public API Key** (`public_key`) | Public API key for THIS specific Glovo store. |
| **Secret API Key** (`private_key`) | Private API secret for THIS specific Glovo store. |

The merchant adds a location, then opens its Glovo configuration panel (Connect Account modal) and enters that location's keys. Repeat per Glovo store.

### Per-location pricelist

For each store, the merchant defines a per-km pricelist: distance brackets (`from` / `to` km) each mapped to a price. Example: 0-5km = 4.99, 5-10km = 7.99, 10-100km = 9.99. The platform looks up the matching bracket based on the customer's distance from the store at checkout. Brackets that meet at the same kilometre, as in this example, save normally. The **last** row may leave `to` empty, meaning "and above": a single row from 0 with no upper bound is one price for every distance.

### Per-location modals (Stores table)

The Stores sub-page lists every Glovo-enabled location. Each row shows the title + address plus configuration-error badges ("No shop address entered", "No shop work time entered", "No location price list entered", "No credentials is entered") and an Active/Inactive toggle that is **blocked while any error exists** — a location that loses required configuration auto-deactivates. Three action buttons per row open side-modals:

- **Connect Account modal** ("Connect with Glovo! ON DEMAND") — the per-location Public API Key + Secret API Key fields (see credentials table above). Saving clears the "No credentials is entered" badge. The button is hidden in ODR mode, where there is nothing to connect per location.
- **Price List modal** — the per-km distance rows (`from` km / `to` km / `price`). Validation: "Field is required", "You have not entered delivery prices for all selected distances", and an overlap check `{from_one} is in range {from_second} and {to_one} for row {row}`.
- **Location Details modal** — store display name + URL handle (slug at `/store/<handle>`), full address fields, per-day **Working Hours** (active toggle + open/close pickers, used to gate availability at checkout), Email + Phone contacts (format-validated), and SEO title/description that cascade into the storefront. On ODR it also has a **Glovo outlet** card (connection badge, the outlet list or **Glovo outlet ID**, **Pickup instructions for the courier**) and a **Glovo client** card ([[apps-glovo-odr-outlets]]). Glovo's refusal of a location's outlet shows in red on its row.

## Business rules

### Auto-routes to closest in-range open store

At quote time the platform measures the distance from the customer's address to every configured Glovo store, filters to those within **100 km** in a straight line (measured between the store's and the customer's map coordinates, not along roads) that are **currently open**, and exposes the closest one as the quote. This answers the range question: if the customer is outside every location's radius — or every in-range store is closed at that moment — Glovo simply does not appear at checkout. Availability therefore depends on **real-time store hours** (configured per-location in the Stores app, read in the store's time zone), not just geography. There is no merchant-facing toggle controlling this routing. On the ODR API, **Check Glovo delivery at checkout** can additionally ask Glovo whether it delivers to the address, hide Glovo outside its area and show *"Delivery in about {min}-{max} minutes"* ([[apps-glovo-odr-orders]]).

### Closed-store / invalid-credentials handling

When the platform tries to dispatch but the chosen store is closed at that moment, the order history gets a `glovo_store_is_closed` message and dispatch is skipped. If the store's credentials are invalid, the history gets `glovo_invlid_credentials` and dispatch is skipped. The merchant must intervene manually in both cases.

## Related

- [[apps-glovo]] — Glovo hub: prerequisites, Additional Settings, pricing, COD.
- [[apps-glovo-odr]] — ODR per-store credentials.
- [[apps-glovo-odr-outlets]] — Glovo outlets and a location's own Glovo client.
- [[apps-glovo-odr-orders]] — ODR checkout delivery check and live price.
- [[apps-stores]] — Stores app (the locations).
- [[settings-cart-google-maps]] — Google Maps API key used for distance.

## Open questions

None.
