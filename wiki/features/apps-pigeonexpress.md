---
type: feature
nav_path: "Apps → Pigeon Express"
route_name: apps.pigeonexpress.overview
route_path: /admin/shipping/pigeonexpress, /admin/shipping/pigeonexpress/settings, /admin/shipping/pigeonexpress/payments, /admin/shipping/pigeonexpress/shipments
aliases: ["Pigeon Express", "Pigeonexpress", "Pigeon Express courier", "Пиджън Експрес", "Pigeon shipping", "Pigeon Express Shipments tab", "Pigeon Express Payments tab", "Pigeon Express test mode"]
tags: [apps, shipping, courier, bulgaria, cod, omniship]
plan_gates: []
created: 2026-06-11
updated: 2026-12-11
source_count: 2
---
# Pigeon Express (shipping courier)

## Purpose

**Pigeon Express** is a Bulgarian courier integration: Pigeon Express delivery at checkout and waybills from the order, on the merchant's own API credentials. Delivery goes to an **address**, a **Pigeon office** or a **locker**, with live quotes, cash on delivery, declared value and optional courier services.

It runs on the shared shipping framework (as [[apps-econt]] and [[apps-dpdbulgaria-speedy|DPD Bulgaria]] do), so the per-channel pricing and geo-zone gating follow the common pattern.

## Sub-pages

- [[apps-pigeonexpress-waybill]] — sender data, the waybill window, the messages that stop a waybill, locker services and the fiscal receipt lines of a COD waybill.

## Where to find it

Sidebar → **Apps** → install → **Pigeon Express**. The app has four tabs:

| Tab | Path | Contents |
|---|---|---|
| Overview | `/admin/shipping/pigeonexpress` | Description. |
| Settings | `/admin/shipping/pigeonexpress/settings` | Credentials, sender data, the two settings boxes and the delivery channels (below). |
| Payments | `/admin/shipping/pigeonexpress/payments` | Orders whose cash-on-delivery check has not gone through: **Order ID**, **Shipping provider**, **Sync attempts**, **Last try date**, **Error**, for the period shown ([[orders-sync-cod-errors]]). |
| Shipments | `/admin/shipping/pigeonexpress/shipments` | Orders with a Pigeon Express waybill: **Order ID**, **Date added**, **Shipping date**, **Shipping date Delivery**, **Tracking number**, **Payment provider**, **Total price**, with a filter by shipping day and **Print labels** for one or several waybills. |

There is no Shipments return tab: the integration has no return flow. The merchant first connects credentials, then configures delivery. Sender data and the waybill window: [[apps-pigeonexpress-waybill]].

## What the merchant can do here

- Connect with an **API Key** + **API Secret** and offer delivery to an **address**, an **office** or a **locker**, each with its own pricing.
- Set cash on delivery, declared value, the payer, default parcel data and the optional courier services.
- Create and print waybills from the order or the Shipments tab ([[apps-pigeonexpress-waybill]]).

### What the merchant CANNOT do here

- Use the app without valid API credentials — connecting fails with *"You have not entered an API key"* / *"You have not entered an API secret"*.
- Send from a locker: parcels are handed over at a Pigeon office or collected from an address ([[apps-pigeonexpress-waybill]]).
- Set an own maximum COD amount: the screen has no such field (see Cash on delivery).

## Settings & fields

### Credentials (Connect)

| Field | Notes |
|---|---|
| **Mode** (`test_mode`) | **Test** or **Production**. A live store always works against Pigeon Express's production API, whatever is selected. |
| **API Key** (`api_key`) | Required (*"You have not entered an API key"*). Bulgarian: *API ключ*. |
| **API Secret** (`api_secret`) | Required (*"You have not entered an API secret"*). Bulgarian: *API таен ключ*. |

The pair is checked against Pigeon's API; a wrong pair shows **Invalid credentials** on both fields.

### Box 1 — general settings

- **Default weight for one item** (`default_weight`) — weight unit.
- **Default width / depth / height for one item** (`default_width` / `default_depth` / `default_height`) — cm.
- **Choose a content description** (`order_content`) — Product name / SKU / barcode.
- **Submit product sizes** (`item_sizes`) — switch; when on, product dimensions are sent so Pigeon computes **volumetric weight** and each cart product is treated as a **separate package**.

### Box 2 — parcel & waybill settings

- **Who pays the shipping cost** (`side`) — radio: Receiver (default) / Sender.
- **Enable cash on delivery** (`cd`) — switch.
- **Declared value** (`declared_value`) — switch.
- **Tracking shipment** (`tracking`) — **In your store** or **On courier site**.
- **Additional services**, each a store default that the waybill window can change:
  - **Preview before payment** (`shipment_view`, *Преглед преди плащане*) — one choice of **No option**, **Review by the recipient** (`shipment_review`, *Преглед на пратка*) or **Review and test before payment** (`shipment_test_before_payment`, *Преглед и тестване*).
  - **Allow card payment of cash on delivery** (`cod_card_fee`, *Плащане на наложен платеж с карта*).
  - **Return receipt (electronic)** / **(paper)** (`return_receipt` / `paper_return_receipt`, *Обратна разписка (електронна)* / *(хартия)*).
  - **Return documents** (`service_return_documents`, *Обратни документи*).
  - **ID verification and signature** (`ID_verification_and_document_signature`, *Верни данни и подпис върху документ*).

Channel + geo-zone + payment-provider boxes follow the shared shipping form (same as [[apps-econt]] / [[apps-dpdbulgaria-speedy|Speedy]]).

## Business rules

### Reference data is cached

Pigeon's countries, cities, offices, and lockers are pulled from its API by a background task **once a day**; each run updates the points Pigeon changed, adds new ones and removes the ones it no longer lists ([[shipping-provider-mech-pickup-points-stale]]).

### Office / locker limits

A Pigeon **office** has a default maximum weight of **1000 kg**. A **locker** takes up to **30 kg**, in compartments of 8 / 20 / 34 × 44 × 61 cm unless Pigeon's own data gives the point's limits, and is offered only when the cart fits: [[shipping-provider-mech-locker-fit]].

### Cash-on-delivery limit

COD is offered at checkout only while the order is within the platform cap: 10,000 BGN per order when the store currency is BGN, no cap in any other currency ([[shipping-provider-mech-cod-availability]]). Pigeon's Settings screen has no field for a lower cap of its own. With `cd` on, the COD amount goes on the waybill in EUR and `cod_card_fee` lets the recipient pay it by card; a waybill with COD also carries the lines of the fiscal receipt Pigeon issues ([[apps-pigeonexpress-waybill]]).

### Marking COD orders as paid

Pigeon Express has no payout data, so the integration treats a COD parcel as collected once its tracking shows it delivered, and reports the order's amount. The automatic change of the order's status runs only for a courier whose **Automatically set order status to paid** setting is on ([[orders-sync-cod-eligibility]]); Pigeon's Settings screen does not show that switch. Orders whose check failed are listed on the Payments tab.

### Countries

The countries, cities, offices and lockers come from Pigeon's own data; when it is not loaded, Bulgaria is the country offered.

## Per-channel delivery pricing

Each of the 3 channels (to address, to office, to locker; `to_address` / `to_office` / `to_locker`) is a separate rate card with its own switch and a **Delivery price calculation** type: `calculator` (*Pigeon Express калкулатор*, the live quote), `calculator_fixed` (the quote plus the **Parcel processing Fee**), `free` (the quote, free above the **Minimum Order Value for Free Delivery**), `fixed_price`, `fixed_weight` and `price_and_weight` (rate tables by cart subtotal, by weight, or both, without the courier quote). Calculator types add an optional **Fallback price** table; every type adds a per-category sub-table. Field mechanics: [[shipping-calc-rate-card-fields]] and [[shipping-calc-rate-models]].

## Related

- [[shipping-calc-rate-models]] — rate-table semantics; an empty upper bound (`до` / `to`) means no upper limit.
- [[apps]] — App Store.
- [[apps-econt]] — Econt courier, same framework.
- [[apps-dpdbulgaria-speedy|DPD Bulgaria (Speedy)]] — another Bulgarian courier on the same engine.
- [[apps-pigeonexpress-waybill]] — sender data and the waybill.
- [[orders-sync-cod-eligibility]] — when COD orders are marked paid automatically.
- [[shipping]] — shipping concept hub.
- [[orders-shipping-waybill]] — generating the waybill on an order.
- [[settings-shipping]] — where shipping methods are enabled per store.

## Open questions

(none)
