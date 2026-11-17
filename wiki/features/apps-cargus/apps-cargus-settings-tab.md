---
type: feature
nav_path: "Apps → Cargus"
route_name: apps.cargus.overview
route_path: /admin/shipping/cargus, /admin/shipping/cargus/settings
aliases: ["Cargus settings", "Cargus settings tab", "Cargus rate card", "Cargus delivery price calculation", "Cargus additional settings", "Cargus Saturday delivery", "Cargus shipment inspection", "Urgent Cargus settings"]
tags: [apps, shipping, courier, romania, omniship, settings, pricing]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 3
---

> Part of [[apps-cargus]].

# Cargus — Settings tab and per-channel pricing

## Purpose

The Cargus **Settings** tab box by box (credentials, sender data, the two additional-settings boxes, the sticky save footer) and how each delivery channel's rate card prices delivery. Credentials, coverage, COD, insurance and defaults are on the hub [[apps-cargus]].

## Where to find it

Sidebar → Apps → install → **Cargus** OR direct routes → **Settings** sub-page (`/admin/shipping/cargus/settings`).

## What the merchant can do here

Everything on this page is configured on the Settings sub-page; the hub [[apps-cargus]] lists what the merchant can and cannot do with the integration.

## Settings & fields

The full Settings-tab layout and the per-channel rate cards follow.

## Settings tab — full layout (deep audit 2026-05-27)

Cargus has the SIMPLEST shipping provider Vue: just two routes (Overview + Settings) and NO custom Sender / Credentials components — uses the shared defaults.

### 1. Credentials box
- **Username** + **Password** (`UsernamePasswordCredentials` — shared default).

### 2. Name & logo (Visualization)

### 3. Sender data box
- No custom `SenderDataSection` — the shared `PickupData` placeholder is used; sender data is configured via the additional-settings boxes (not via a slide-down editor). Cargus's Vue intentionally omits this slot.

### 4. Services / 5. Per-channel rate cards
Standard per-channel modals. Cargus exposes `address` only (door-to-door); no office/locker channel cards.

### 6. Geo zones / 7. Payment providers — standard.

### 8. Additional settings — two boxes (backend-driven `SettingsBox`)

#### Box 1 — `general_settings`
- **Who pay the shipping cost** (`side`) — radio (sender / receiver / other).
- **Default weight for one item** (`default_weight`).
- **Default width / length / height** (mm).
- **Choose a content description** (`order_content`) — Product name / SKU / barcode.

#### Box 2 — `parcel_and_waybill_settings`
- **Enable cash on delivery** (`cd`) — switch.
- **Declared value of the shipment** (`declared`) — switch.
- **Delivery on Saturday** (`saturday`) — switch.
- **Shipment inspection** (`open_package`) — switch (allows recipient to open before paying, contract-permitting).

### 9. Submit-changes sticky footer

## Per-channel delivery pricing

Cargus delivers to **address** and to **office** — each of its **2** delivery channels (to **address** and to **office**) is a separate rate card with its own enable toggle (`to_address` / `to_office`) and a **Delivery price calculation** type. When the merchant picks a type, the rate card reveals these fields:

- `calculator` — the real-time Cargus quote; **no extra field** of its own.
- `calculator_fixed` — the Cargus quote **plus a fixed fee** you enter in the **Parcel processing Fee** field (`fixed_price_<channel>`).
- `free` — the Cargus quote, but **free above a threshold** you set in **Minimum Order Value for Free Delivery** (`free_shipping_total_<channel>`); below it the customer pays the quote.
- `fixed_price` — a **Fixed value by price** rate table: rows keyed by **cart subtotal** (`from` / `to` / `amount`); the courier quote is ignored.
- `fixed_weight` — a **Fixed value by weight** rate table: rows keyed by **total weight**.
- `price_and_weight` — a combined table keyed by **both cart subtotal and weight**.

The calculator-based types also expose an optional **Fallback price** rate table, used only when the live quote can't return a price; the `fixed_*` types need no fallback (their table **is** the price). **Every** type also adds a **per-category** sub-table ("Set different pricing conditions for products in category/ies") for charging chosen categories differently. Full field mechanics + rate-row semantics: [[shipping-calc-rate-card-fields]] and [[shipping-calc-rate-models]].

## Business rules

The Cargus business rules (Romania-only coverage, receiver-pays default, COD cap, insurance gating, service tiers from Cargus's API) are on the hub [[apps-cargus]].

## Related

- [[apps-cargus]] — the hub: credentials, coverage, COD, defaults.
- [[shipping-calc-rate-card-fields]] — rate-card field mechanics.
- [[shipping-calc-rate-models]] — rate-table semantics: an empty upper bound means no upper limit.
- [[orders-shipping-waybill]] — waybill flow.
- [[settings-payment-providers]] — COD configuration.

## Open questions

None moved with this aspect; see [[apps-cargus]].
