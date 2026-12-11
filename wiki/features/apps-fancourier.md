---
type: feature
nav_path: "Apps → FanCourier"
route_name: apps.fancourier.overview
route_path: /admin/shipping/fancourier, /admin/shipping/fancourier/settings, /admin/shipping/fancourier/shipments, /admin/shipping/fancourier/shipments-return
aliases: ["FanCourier", "Fan Courier", "Fan Courier Romania", "FanCourier post code", "cod poștal FanCourier", "FanCourier county", "județ", "Адресът за доставка няма окръг", "The shipping address has no county"]
tags: [apps, shipping, courier, romania, omniship]
plan_gates: []
created: 2026-05-22
updated: 2026-12-11
source_count: 6
---
# FanCourier (Romania)

## Purpose

**FanCourier** integration — another major Romanian courier alongside [[apps-sameday]], [[apps-cargus]], and [[apps-dpdromania]]. Strong nationwide RO coverage with home delivery + pickup-point network.

## Where to find it

Sidebar → Apps → install → **FanCourier** OR direct routes.

FanCourier exposes FOUR sub-pages (no Payments tab — different from Econt / DPD):

| Sub-page | Route name | Path |
|----------|------------|------|
| Overview | `apps.fancourier.overview` | `/admin/shipping/fancourier/` |
| Settings | `apps.fancourier.settings` | `/admin/shipping/fancourier/settings` |
| Shipments | `apps.fancourier.shipments` | `/admin/shipping/fancourier/shipments` |
| Shipments return | `apps.fancourier.shipments-return` | `/admin/shipping/fancourier/shipments-return` |

## What the merchant can do here

- Install / activate / deactivate the integration.
- Configure credentials in the Settings sub-page.
- View generated waybills / shipments in the Shipments sub-page.
- Manage returns in the Shipments return sub-page.
- See real-time quotes at checkout once credentials are validated.

### What the merchant CANNOT do here
- Use the integration without an active courier contract + valid API credentials.
- Generate waybills for destinations the courier does not serve.

## Settings & fields

| Field | Notes |
|-------|-------|
| **Username** | FanCourier API username. |
| **Password** | FanCourier API password. |
| **Client ID** | FanCourier customer ID. |

## Business rules

### RO-focused

Single-country (Romania). Quotes in RON.

### COD supported

Standard COD flow via [[orders-sync-cod]].

### Same OmniShip pattern

Real-time quotes → bill-of-lading → tracking.

## Per-channel delivery pricing

FAN Courier delivers to **address**, to **office** and to **locker** — each of its **3** delivery channels (to **address**, to **office** and to **locker**) is a separate rate card with its own enable toggle (`to_address` / `to_office` / `to_locker`) and a **Delivery price calculation** type. When the merchant picks a type, the rate card reveals these fields:

- `calculator` — the real-time Fan Courier quote; **no extra field** of its own.
- `calculator_fixed` — the Fan Courier quote **plus a fixed fee** you enter in the **Parcel processing Fee** field (`fixed_price_<channel>`).
- `free` — the Fan Courier quote, but **free above a threshold** you set in **Minimum Order Value for Free Delivery** (`free_shipping_total_<channel>`); below it the customer pays the quote. It also adds **Free Delivery Service within the City** and **Intercity** selects that pick which Fan Courier service fulfils the free leg.
- `fixed_price` — a **Fixed value by price** rate table: rows keyed by **cart subtotal** (`from` / `to` / `amount`); the courier quote is ignored.
- `fixed_weight` — a **Fixed value by weight** rate table: rows keyed by **total weight**.
- `price_and_weight` — a combined table keyed by **both cart subtotal and weight**.

Calculator-based types add an optional **Fallback price** table for when the live quote returns no price; every type adds a **per-category** sub-table. Field mechanics: [[shipping-calc-rate-card-fields]] and [[shipping-calc-rate-models]].

## Related

- [[shipping-calc-rate-models]] — rate-table semantics; an empty upper bound (`до` / `to`) means no upper limit.
- [[apps]] — App Store.
- [[apps-sameday]] / [[apps-cargus]] / [[apps-dpdromania]] — alternative RO couriers.
- [[shipping]] — shipping landing.
- [[orders-shipping-waybill]] — waybill flow.
- [[orders-sync-cod]] — COD sync.

## How it works (verified against backend)

### Romania-ONLY

The fallback allowed countries list is `['RO']` — Romanian-only courier.

### 3 required credentials

Three credential fields: Username, Password, Client ID (most other couriers use just username + password).

### Default — receiver pays

Default settings: receiver-pays, door delivery enabled, real-time calculator pricing, 0.1 kg default weight when products lack a configured weight.

### COD supported with same family rules

COD support is the standard OmniShip family check (merchant's COD toggle + amount cap). For non-BGN store currencies (typical for Romania), there's no platform-side cap on COD amount; FanCourier's server-side limits still apply.

### COD + recalculate-on-payment-change

When the merchant switches the customer's payment method on an order with FanCourier shipping, shipping cost recalculates — FanCourier's COD fee disappears when payment moves online.

### Place data and post codes

A background task refreshes FanCourier's cities, streets, offices and lockers **once a day**, updating changed points, adding new ones and removing the ones FanCourier no longer lists ([[shipping-provider-mech-pickup-points-stale]]). A Romanian map address without a post code gets one from this data: the street's (its first, if several), else the city's.

### The waybill needs the recipient's county

FanCourier needs the county (județ) of the recipient. A waybill for a shipping address without a county is not created; the form shows *"The shipping address has no county. Please edit the order's shipping address and choose its county."* / *"Адресът за доставка няма окръг (județ). Редактирайте адреса за доставка на поръчката и изберете окръга."* When the store's checkout does not require the county (the **State** field under Settings → Cart and checkout, [[settings-cart-checkout-fields]]), the message says so: *"The shipping address has no county, and your checkout does not ask for it (Settings → Cart: the county field is hidden or optional). FAN Courier needs the county: edit this order's shipping address, and make the county required in the checkout settings."* The order's address is edited from the order ([[orders-address-edit]]).

### Service tier list comes from FanCourier's API

The integration doesn't hardcode service tiers (Standard / Express). Available services are fetched from FanCourier's API and exposed in the "Allowed methods" picker; only the tiers the merchant's contract supports appear at checkout.

## Settings tab — full layout (deep audit 2026-05-27)

### 1. Credentials box
Three required fields:
- **Client ID** (`client_id`) — text input. Required.
- **Password** (`password`) — masked. Required.
- **Username** (`username`) — text input. Required.

On Save the platform validates credentials against FanCourier's API; failure shows "Invalid credentials" inline on all three fields. "Connect" button until validated.

### 2. Name & logo (Visualization)

### 3. Sender data box — slide-down editor
- **Sender name** (`sender_name`) — single input, full width. No phone/address/office fields exposed here — FanCourier doesn't surface a full sender form, just the sender label.

Pickup keys: `sender_name`.

### 4. Services
- Multi-tag select (FanCourier services); rendered only when the provider supports `services` AND providerKey ≠ sameday. Tier list comes from FanCourier's API.

### 5. Per-channel rate cards (address / office / locker)
Standard three-channel modals with full pricing-mode options. When `pricingType = free` the city / intercity / international service selectors appear (FanCourier is in the courier whitelist that exposes these).

### 6. Geo zones / 7. Payment providers — standard.

### 8. Additional settings — two boxes (backend-driven)

#### Box 1 — `general_settings`
- **Default weight for one item** (`default_weight`).
- **Default width / length / height** (mm).
- **Choose a content description** (`order_content`) — Product name / SKU / barcode.

#### Box 2 — `parcel_and_waybill_settings` (inline edit)
- **Who pay the shipping cost** (`side`) — radio.
- **Enable cash on delivery** (`cd`) — switch.
- **Declared value of the shipment** (`insurance`) — switch.
- **Saturday delivery** (`saturday_delivery`) — switch.
- **ePOD** (`epod`) — switch (electronic proof-of-delivery service).
- **Options before payment** (`option_before_payment`) — switch.

### 9. Submit-changes sticky footer.

## Shipments / Shipments return tabs
The shared shipments list. Bulk print asks for the label format (A4 / A6).

## Overview tab — standard.

## No Payments tab
FanCourier's Vue router does NOT mount a Payments sub-page.

## Open questions
