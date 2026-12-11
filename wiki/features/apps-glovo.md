---
type: feature
nav_path: "Apps → Glovo"
route_name: apps.glovo.overview
route_path: /admin/shipping/glovo, /admin/shipping/glovo/settings, /admin/shipping/glovo/stores
aliases: ["Glovo", "Glovo delivery", "On-demand delivery", "Глово", "Доставка с Glovo"]
tags: [apps, shipping, on-demand, last-mile, omniship]
plan_gates: []
created: 2026-05-22
updated: 2026-12-11
source_count: 10
---
# Glovo (on-demand delivery)

## Purpose

**Glovo** integration — last-mile / on-demand delivery via Glovo's couriers. Different from traditional couriers: Glovo delivers within HOURS (not days). Used by merchants offering same-day or instant delivery — typically restaurants, grocery stores, pharmacies, urgent retail.

The Glovo integration is **per-location**: the merchant configures Glovo separately for EACH physical location (from the Stores app). Each location has its own pricelist (per-km tariff) and working hours. On **v2 (Legacy)** it also has its own API Key + Secret Key; on **ODR**, the default, one set of credentials covers the store ([[apps-glovo-odr]]).

## Where to find it

Sidebar → Apps → install → **Glovo** OR direct routes. Standard OmniShip sub-pages.

## Prerequisites

🚨 Glovo requires TWO other apps to be installed/configured first:

1. **Stores app** must be installed — Glovo orders are dispatched per physical location (each location = one Glovo store).
2. **Google Maps API key** must be configured, in Settings → Cart and checkout ([[settings-cart-google-maps]]) — used to geocode addresses + calculate distance. Without it, installing the app is refused: *"You need to have a Google API key entered to use this app."*

If either is missing, the Glovo settings page shows an inline warning and is non-functional until fixed.

## What the merchant can do here

- Install / activate / deactivate the integration.
- Connect the store's Glovo ODR client, or on v2 (Legacy) one API Key + Secret per location.
- Set per-location pricelist (tariff per-km bracket).
- Configure order-execution mode (auto on new order vs. manual fulfillment).
- On ODR, follow Glovo's delivery status on the order and let a delivery mark the order paid or completed ([[apps-glovo-odr-delivery-status]]).

### What the merchant CANNOT do here
- Use Glovo without the Stores app + Google Maps API key.
- Use Glovo for destinations outside the 100 km straight-line radius of any configured store. On ODR with the checkout check or Glovo live price, also not outside Glovo's own delivery area ([[apps-glovo-odr-orders]]).
- Use Glovo when all in-range stores are closed at the moment of checkout.

## Settings & fields

### Per-location credentials, price list and Stores table

Each Glovo store (a Stores-app location) has its own **Public API Key** / **Secret API Key** on v2 (Legacy) (one set per store on ODR, [[apps-glovo-odr]]) and its own per-km price list (`from` / `to` km → price). The **Stores** sub-page lists the locations with error badges that block activation, and opens the Connect Account, Price List and Location Details modals. Details: [[apps-glovo-locations]].

### Parent app Additional Settings box (apply to all Glovo stores)

| Field | Effect |
|-------|--------|
| **API Version** (`api_version`) | Select: **ODR (Glovo On-Demand, new)** (default) / **v2 (Legacy)** — required. A store that still had the removed `v1` saved runs as ODR. ODR adds its own fields, including the two delivered-order switches: [[apps-glovo-odr]]. |
| **Enable cash on delivery** (`cd`) | Switch. |
| **Default weight for one item** (`default_weight`) | Number, required. |
| **Order Execution** (`execution_order`) | Select: `On new order` (auto-dispatch to Glovo immediately) OR `Manual order execution` (merchant processes first) — required. |
| **Shipment type** (`contentType`) | Select: `FOOD` / `FOOD WL` / `GENERIC PARCEL`. |
| **Type of vehicle** (`type_vehicle`) | Select: `Any vehicle` / `Car` / `Big car`. |

Glovo skips the global GeoZones section. The platform automatically picks the closest open Glovo store within 100 km (straight line) of the customer at quote time.

### Pricing model (storefront price)

Three pricing types only — **Fixed price for delivery per km** (`calculator`), **Fixed price per km + processing fee** (`calculator_fixed`), **Fixed price per km + free shipping** (`free`). Details under Per-channel delivery pricing below.

## Business rules

### Hourly delivery vs daily

Glovo's value: same-day / within-hours delivery. Limited to specific cities where Glovo operates. Quote → waybill → tracking follows the standard OmniShip pattern via [[orders-shipping-waybill]].

### Address-only

Supported delivery channel is `['address']` — Glovo is door-to-door only (no locker / office channels).

### Auto-routes to closest in-range open store

At quote time the closest **currently open** Glovo store within **100 km** in a straight line quotes; outside every radius, or with every in-range store closed, Glovo does not appear at checkout. Details, the ODR delivery check and the closed-store / invalid-credentials dispatch messages: [[apps-glovo-locations]].

### COD supported with cap

COD is offered when the merchant's COD switch is on AND the order is within the COD cap (10000 BGN for BGN stores).

### Tracking URL fallback

The tracking link opens Glovo's own tracking page by default. On ODR, Glovo gives its link only after the delivery is created, so CloudCart saves it from Glovo's first status report that carries it ([[apps-glovo-odr-delivery-status]]). When the app's `tracking` value is `cloudcart`, CloudCart's `/tracking/{waybill_id}` page is used instead; that value has no field on the settings screen.

## Per-channel delivery pricing

Glovo delivers to **address** — the single **address** channel is a separate rate card with its own enable toggle (`to_address`) and a **Delivery price calculation** type. When the merchant picks a type, the rate card reveals these fields:

- `calculator` — the price from the matching location's per-km price list (on ODR with **Glovo live price**, Glovo's quoted fee, with the price list as the backup: [[apps-glovo-odr-orders]]); **no extra field** of its own.
- `calculator_fixed` — that price **plus a fixed fee** you enter in the **Parcel processing Fee** field (`fixed_price_<channel>`).
- `free` — that price, but **free above a threshold** you set in **Minimum Order Value for Free Delivery** (`free_shipping_total_<channel>`); below it the customer pays it.

The calculator-based types also expose an optional **Fallback price** rate table, used only when the live quote can't return a price. **Every** type also adds a **per-category** sub-table ("Set different pricing conditions for products in category/ies") for charging chosen categories differently. Full field mechanics + rate-row semantics: [[shipping-calc-rate-card-fields]] and [[shipping-calc-rate-models]].

## Aspect pages

- [[apps-glovo-locations]] — per-location credentials and price lists, the Stores table and its modals, routing to the closest open in-range store, and closed-store / invalid-credentials dispatch handling.
- [[apps-glovo-odr]] — the ODR API: store credentials, stage and production, connection details for Glovo, price source, checkout check, delivered-order switches.
- [[apps-glovo-odr-outlets]] — each location's Glovo outlet (list or ID) and pickup instructions, and a location's own Glovo client.
- [[apps-glovo-odr-orders]] — orders on ODR: checkout delivery check and Glovo live price, what the courier is told, cancel messages.
- [[apps-glovo-odr-delivery-status]] — Glovo's status updates on the order, the tracking link, and the switches that mark a delivered order paid or completed.

## Related

- [[shipping-calc-rate-models]] — rate-table semantics.
- [[shipping-provider-mech-delivered-order]] — the delivered-order switches Glovo shares with Wolt and GLS.
- [[apps]] — App Store.
- [[apps-stores]] — Stores app (REQUIRED prerequisite).
- [[settings-cart-google-maps]] — Google Maps API key setting (REQUIRED prerequisite).
- [[shipping]] — shipping landing.
- [[orders-shipping-waybill]] — waybill flow.
- [[shipping-provider-mechanism]] — common shipping pattern.

## Open questions

None.
