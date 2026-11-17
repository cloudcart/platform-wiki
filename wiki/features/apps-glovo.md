---
type: feature
nav_path: "Apps → Glovo"
route_name: apps.glovo.overview
route_path: /admin/shipping/glovo, /admin/shipping/glovo/settings, /admin/shipping/glovo/stores
aliases: ["Glovo", "Glovo delivery", "On-demand delivery", "Глово", "Доставка с Glovo"]
tags: [apps, shipping, on-demand, last-mile, omniship]
plan_gates: []
created: 2026-05-22
updated: 2026-11-17
source_count: 10
---
# Glovo (on-demand delivery)

## Purpose

**Glovo** integration — last-mile / on-demand delivery via Glovo's couriers. Different from traditional couriers: Glovo delivers within HOURS (not days). Used by merchants offering same-day or instant delivery — typically restaurants, grocery stores, pharmacies, urgent retail.

The Glovo integration is **per-location**: the merchant configures Glovo separately for EACH physical location (from the Stores app). Each location has its own pricelist (per-km tariff) and working hours. On API versions `v1` and `v2` it also has its own API Key + Secret Key; on **ODR** one set of credentials covers the store ([[apps-glovo-odr]]).

## Where to find it

Sidebar → Apps → install → **Glovo** OR direct routes. Standard OmniShip sub-pages.

## Prerequisites

🚨 Glovo requires TWO other apps to be installed/configured first:

1. **Stores app** must be installed — Glovo orders are dispatched per physical location (each location = one Glovo store).
2. **Google Maps API key** must be configured ([[settings-general]] section) — used to geocode addresses + calculate distance.

If either is missing, the Glovo settings page shows an inline warning and is non-functional until fixed.

## What the merchant can do here

- Install / activate / deactivate the integration.
- Configure Glovo credentials per location (one API Key + Secret per Stores-app location).
- Set per-location pricelist (tariff per-km bracket).
- Configure order-execution mode (auto on new order vs. manual fulfillment).
- View generated waybills / shipments in the Shipments sub-page.

### What the merchant CANNOT do here
- Use Glovo without the Stores app + Google Maps API key.
- Use Glovo for destinations outside the 100-distance-unit radius of any configured store. On ODR with the checkout check or Glovo live price, also not outside Glovo's own delivery area ([[apps-glovo-odr-orders]]).
- Use Glovo when all in-range stores are closed at the moment of checkout.

## Settings & fields

### Per-location credentials, price list and Stores table

Each Glovo store (a Stores-app location) has its own **Public API Key** / **Secret API Key** on `v1` / `v2` (one set per store on ODR, [[apps-glovo-odr]]) and its own per-km price list (`from` / `to` km → price). The **Stores** sub-page lists the locations with error badges that block activation, and opens the Connect Account, Price List and Location Details modals. Details: [[apps-glovo-locations]].

### Parent app Additional Settings box (apply to all Glovo stores)

| Field | Effect |
|-------|--------|
| **API Version** (`api_version`) | Select: `v1 (Legacy)` / `v2 (New)` / `ODR (Glovo On-Demand, new)` — required. ODR adds its own fields: [[apps-glovo-odr]]. |
| **Enable cash on delivery** (`cd`) | Switch. |
| **Default weight for one item** (`default_weight`) | Number, required. |
| **Order Execution** (`execution_order`) | Select: `On new order` (auto-dispatch to Glovo immediately) OR `Manual order execution` (merchant processes first) — required. |
| **Shipment type** (`contentType`) | Select: `FOOD` / `FOOD WL` / `GENERIC PARCEL`. |
| **Type of vehicle** (`type_vehicle`) | Select: `Any vehicle` / `Car` / `Big car`. |

Glovo skips the global GeoZones section. The platform automatically picks the closest open Glovo store within 100 distance-units of the customer at quote time.

### Pricing model (storefront price)

Three pricing types only — `calculator`, `calculator_fixed`, `free`. No fixed-price-only or weight-only modes. This matches Glovo's per-distance nature:

- **Fixed price for delivery per km** — uses the per-km pricelist for the matching store.
- **Fixed price per km + processing fee** — per-km pricelist plus a flat merchant surcharge.
- **Fixed price per km + free shipping** — per-km pricelist BUT zeroed for the customer (merchant absorbs).

## Business rules

### Hourly delivery vs daily

Glovo's value: same-day / within-hours delivery. Limited to specific cities where Glovo operates. Quote → waybill → tracking follows the standard OmniShip pattern via [[orders-shipping-waybill]].

### Address-only

Supported delivery channel is `['address']` — Glovo is door-to-door only (no locker / office channels).

### Auto-routes to closest in-range open store

At quote time the closest **currently open** Glovo store within the **100-distance-unit cap** quotes; outside every radius, or with every in-range store closed, Glovo does not appear at checkout. Details, the ODR delivery check and the closed-store / invalid-credentials dispatch messages: [[apps-glovo-locations]].

### COD supported with cap

COD is offered when the merchant's COD switch is on AND the order is within the COD cap (10000 BGN for BGN stores).

### Tracking URL fallback

The waybill response uses Glovo's tracking URL by default; when the backend `tracking` setting equals `cloudcart`, the response uses CloudCart's `/tracking/{waybill_id}` page instead. This setting is NOT exposed in the merchant Settings UI — it is a backend-only value.

## Per-channel delivery pricing

Glovo delivers to **address** — the single **address** channel is a separate rate card with its own enable toggle (`to_address`) and a **Delivery price calculation** type. When the merchant picks a type, the rate card reveals these fields:

- `calculator` — the price from the matching location's per-km price list (on ODR with **Glovo live price**, Glovo's quoted fee, with the price list as the backup: [[apps-glovo-odr-orders]]); **no extra field** of its own.
- `calculator_fixed` — that price **plus a fixed fee** you enter in the **Parcel processing Fee** field (`fixed_price_<channel>`).
- `free` — that price, but **free above a threshold** you set in **Minimum Order Value for Free Delivery** (`free_shipping_total_<channel>`); below it the customer pays it.

The calculator-based types also expose an optional **Fallback price** rate table, used only when the live quote can't return a price. **Every** type also adds a **per-category** sub-table ("Set different pricing conditions for products in category/ies") for charging chosen categories differently. Full field mechanics + rate-row semantics: [[shipping-calc-rate-card-fields]] and [[shipping-calc-rate-models]].

## Aspect pages

- [[apps-glovo-locations]] — per-location credentials and price lists, the Stores table and its modals, routing to the closest open in-range store, and closed-store / invalid-credentials dispatch handling.

## Related

- [[shipping-calc-rate-models]] — rate-table semantics: when a method uses a from/to rate table (по тегло / по цена), an **empty upper bound (`до` / `to`) means no upper limit — the bracket runs to infinity** (both bounds inclusive). A blank top row is intended, not invalid, and never hides the method at checkout.
- [[apps-glovo-odr]] — ODR API mode: per-store credentials, stage and production, connection details for Glovo (public key, status callback URL, callback secret), outlets per location.
- [[apps-glovo-odr-orders]] — orders on ODR: checkout delivery check and Glovo live price, what the courier is told, Glovo's status updates on the order, cancel messages.
- [[apps]] — App Store.
- [[apps-stores]] — Stores app (REQUIRED prerequisite).
- [[settings-general]] — Google Maps API key setting (REQUIRED prerequisite).
- [[shipping]] — shipping landing.
- [[orders-shipping-waybill]] — waybill flow.
- [[shipping-provider-mechanism]] — common shipping pattern.

## Open questions

None.
