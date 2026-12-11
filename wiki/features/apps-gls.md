---
type: feature
nav_path: "Apps → GLS"
route_name: apps.gls.overview
route_path: /admin/shipping/gls, /admin/shipping/gls/settings
aliases: ["GLS", "General Logistics Systems", "GLS Europe", "GLS courier", "GLS Hungary", "GLS ParcelShop", "GLS parcel locker", "GLS Connect", "GLS credentials", "Incorrect username or password", "Невалидни потребителското име и/или парола", "ГЛС"]
tags: [apps, shipping, courier, europe, omniship]
plan_gates: []
created: 2026-05-22
updated: 2026-12-11
source_count: 7
---
# GLS (European courier)

## Purpose

**GLS (General Logistics Systems)** integration — a pan-European parcel network. CloudCart's GLS app handles waybills and labels, delivery to an address, to a GLS ParcelShop or to a GLS parcel locker, parcel tracking, and cross-border shipments. GLS's strength is **international parcel delivery** between European countries — useful for merchants who ship across the EU.

Each merchant configures GLS for ONE country (their contract country) but can ship FROM that country to ANY European GLS-served destination.

## Where to find it

Sidebar → Apps → install → **GLS**, or direct routes. GLS has two sub-pages:

| Sub-page | Route name | Path |
|----------|------------|------|
| Overview | `apps.gls.overview` | `/admin/shipping/gls/` |
| Settings | `apps.gls.settings` | `/admin/shipping/gls/settings` |

Waybills are made from the order ([[orders-shipping-waybill]]).

## What the merchant can do here

Configure credentials + country endpoint, set the sender address, define rate cards, and toggle GLS add-on services (see Settings & fields). Delivery channels, each with its own toggle and rate card:

- **To address** — home / office delivery.
- **To ParcelShop** (the **to office** card) — GLS's staffed pickup points in shops and petrol stations; the customer picks one at checkout.
- **To parcel locker** (the **to locker** card) — GLS's lockers; the customer picks one at checkout.

Point delivery details: [[apps-gls-pickup-points]]. Choose where the tracking link opens and let a delivery mark the order paid or completed: [[apps-gls-tracking]].

## Settings & fields

### Credentials box

Five fields, read-only after a successful Connect until the pencil re-opens them.

**Connect** checks the login against GLS: the test system with **Mode** `test`, the live system with `production`. An account that has no parcels yet is accepted. When the check fails, one message shows below the credentials:

- *"Incorrect username or password"* (Невалидни потребителското име и/или парола) — GLS refused the login.
- GLS's own error text, as GLS wrote it — for example when GLS has locked the login.
- *"Unable to connect to the service"* (Невъзможно свързване към услугата) — GLS did not answer.

| Field (key) | Notes |
|-------|-------|
| **GLS Username** (`username`) | required. |
| **GLS Password** (`password`) | masked; required. |
| **GLS Client ID** (`client_id`) | GLS account ID; required. |
| **Select country** (`endpoint_id`) | searchable select, required. See list below. |
| **Mode** (`test_mode`) | select: `test` \| `production`. |

**Select country** picks the GLS country office of the contract:

1. Croatia (HR) · 2. Czechia (CZ) · 3. Hungary (HU) · 4. Romania (RO) · 5. Slovenia (SI) · 6. Slovakia (SK) · 7. Serbia (RS)

### Sender data box — slide-down editor

TEN fields, in two groups:

**Address:** `sender_country` (required, can't be cleared), `sender_city`, `sender_zip_code`, `sender_street`, `sender_street_number` (all required), `sender_addition_info` (optional).

**Contact:** `sender_name` (sender / company name), `sender_contact_name`, `sender_phone` (phone input), `sender_email` — all required except phone.

### Additional settings — `parcel_and_waybill_settings` (one box, backend-driven)

Switches: **Enable cash on delivery** (`cd`), **Service guaranteed delivery shipment in 24Hours** (`24h`), **Insurance** (`ins`), **Declared parcel value** (`dpv`), **Shipment delivery after recipient verification** (`aos`), **Recipient phone notification** (`cs1`), **Recipient notification and delivery choice** (`fds`), **Recipient SMS notification and delivery choice** (`fss`), **Pickup from sender's address** (`pss`), **Compensation for CO₂ emissions caused by the shipment delivery** (`tgs`, GLS "ClimateProtect").

**Select print format** (`printer_layout`) — select with four options: **A4 2x2**, **A4 4x1**, **Thermo**, **Connect**. This drives GLS bulk label printing on the standard order-fulfilment flow.

**Tracking shipment** (`tracking`) — **In your store** or **On courier site** (default). Then two switches, off by default: **Mark the order as completed when GLS delivers it** (`complete_on_delivery`) and **Mark cash on delivery orders as paid when GLS delivers them** (`cod_paid_on_delivery`, a paid service). Details: [[apps-gls-tracking]].

Standard boxes also present: Name & logo (Visualization), Geo zones, Payment providers, and a submit-changes sticky footer.

## Business rules

### Open international — no hardcoded country list

GLS has no fixed list of destination countries, reflecting its pan-European nature. The merchant's GLS contract determines which countries they can ship to/from. ParcelShops and lockers are offered only in the GLS account's own country ([[apps-gls-pickup-points]]).

### COD supported

Cash on delivery is offered when the `cd` switch is on and the order is within the COD cap ([[shipping-provider-mech-cod-availability]]). A ParcelShop or locker that takes no payment gets no cash on delivery ([[apps-gls-pickup-points]]). Switching the payment method on an order recalculates shipping. A GLS delivery can mark the cash-on-delivery payment paid when **Mark cash on delivery orders as paid when GLS delivers them** is on ([[shipping-provider-mech-delivered-order]]).

### Test mode → GLS test system

**Mode** is saved with the credentials. `Test` sends the credentials check and the waybills to GLS's test system, so no real parcels are created. Pick `Production` to go live: Connect and waybills then use GLS's live system.

### One contract per install

One credential set and one country per store. A merchant with GLS contracts in two countries needs a store for each, or switches the credentials by hand.

### Where waybills appear

Waybills appear in the [[orders]] list filtered by shipping provider; the GLS app has no Shipments tab. Bulk label printing is driven by the `printer_layout` setting. The tracking link opens GLS's page for the account's country, or the store's own tracking page ([[apps-gls-tracking]]).

## Per-channel delivery pricing

GLS delivers to **address**, to **office** (ParcelShop) and to **locker** — each of its **3** delivery channels is a separate rate card with its own enable toggle (`to_address` / `to_office` / `to_locker`) and a **Delivery price calculation** type. When the merchant picks a type, the rate card reveals these fields:

- `fixed_price` — a **Fixed value by price** rate table: rows keyed by **cart subtotal** (`from` / `to` / `amount`); the courier quote is ignored.
- `fixed_weight` — a **Fixed value by weight** rate table: rows keyed by **total weight**.
- `price_and_weight` — a combined table keyed by **both cart subtotal and weight**.

Each table **is** the price: GLS gives no live quote, so there is no fallback, and GLS offers no service choice. **Every** type also adds a **per-category** sub-table ("Set different pricing conditions for products in category/ies") for charging chosen categories differently. Full field mechanics + rate-row semantics: [[shipping-calc-rate-card-fields]] and [[shipping-calc-rate-models]].

## Aspect pages

- [[apps-gls-pickup-points]] — delivery to GLS ParcelShops and parcel lockers: which points checkout offers, cash on delivery to a point, waybill rules and messages.
- [[apps-gls-tracking]] — **Tracking shipment**, GLS events on the store's tracking page and in the Storefront API, and the delivered-order switches.

## Related

- [[shipping-calc-rate-models]] — rate-table semantics: an empty upper bound (`до` / `to`) means no upper limit.
- [[apps]] — App Store.
- [[shipping]] — shipping landing.
- [[apps-dpdbulgaria-speedy]] / [[apps-dpdromania]] — alternative European couriers.
- [[apps-econt]] / [[apps-dpdbulgaria-speedy|Speedy]] — Bulgaria-focused alternatives.
- [[orders-shipping-waybill]] — waybill flow.
- [[shipping-provider-mech-delivered-order]] — the delivered-order switches GLS shares with Wolt and Glovo.
- [[shipping-provider-mech-pickup-points]] — the office / locker picker every courier shares.

## Open questions
