---
type: feature
nav_path: "Apps → DHL"
route_name: apps.dhl.overview
route_path: /admin/shipping/dhl, /admin/shipping/dhl/settings
aliases: ["DHL settings", "DHL settings page", "DHL credentials card", "DHL service-type calculator", "DHL rate card", "DHL delivery price calculation", "DHL Parcel settings"]
tags: [apps, shipping, courier, international, omniship, settings, pricing]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 5
---

> Part of [[apps-dhl]].

# DHL — Settings page and per-channel pricing

## Purpose

The DHL **Settings** page section by section (credentials, visualization, service types, geo zones, payment providers, additional settings), the service-type calculator modal, and how each delivery channel's rate card prices delivery. Credentials, customs, DDP / DDU and label sizes are explained on the hub [[apps-dhl]].

## Where to find it

Sidebar → Apps → install → **DHL** OR direct routes → **Settings** sub-page (`/admin/shipping/dhl/settings`).

## What the merchant can do here

Everything on this page is configured on the Settings sub-page; the hub [[apps-dhl]] lists what the merchant can and cannot do with the integration.

## Settings & fields

The full Settings-page layout and the per-channel rate cards follow.

## Settings page — full layout (shared OmniShip form)

DHL uses the **shared `SettingsFormShippings` form** — same chrome as the other generic OmniShip couriers (single-section layout, no custom `senderData` slot). Sections appear in this order from top to bottom:

1. **Credentials card** — pencil icon toggles edit mode. Fields:
   - Username (text, required)
   - Password (text, required)
   - Shipper account number (text, required)
   - Billing account number (text, required)
   - Duty account number (text, optional — determines DDP vs DDU)

   A `Connect` button validates against DHL's API; on success the card collapses to a read-only summary and the rest of the page slides into view.

2. **Visualization card** — courier display name + logo upload (used in checkout + emails).

3. **Services / Service-types cards** — multi-select of DHL service tiers the merchant wants to expose (driven by what DHL's API returns for the contract). For each enabled delivery type (`to_address`), pencil icon opens the **Service-type calculator modal** (see below).

4. **Ships to (Geo Zones)** — geo-zone allow-list. Pickers from `geo_zones` input.

5. **Payment providers** — multi-select of payment methods. Toggle "Selected providers" / "All payment's".

6. **Additional Settings box** — generic OmniShip switches/dropdowns: COD toggle, insurance toggle, label size, default weight, default product dimensions, etc.

### Service-type calculator modal (XL)

Per service type (typically `address`), the merchant opens a side-modal with these tabs/sections:
- **Pricing model picker** — the 6 standard pricing modes (calculator, calculator + fee, calculator + free, fixed-price, fixed-weight, price+weight).
- **Rate rows** — only visible for fixed modes; weight-from / weight-to / price columns.
- **Allowed services** — sub-services within the picked DHL tier.
- **Available countries** — geo restriction for THIS rate row.
- **Categories** — restrict by product categories.

Save = persists the per-type pricing block to `dhl` settings.

## Per-channel delivery pricing

DHL delivers to **address** and to **office** — each of its **2** delivery channels (to **address** and to **office**) is a separate rate card with its own enable toggle (`to_address` / `to_office`) and a **Delivery price calculation** type. When the merchant picks a type, the rate card reveals these fields:

- `calculator` — the real-time DHL quote; **no extra field** of its own.
- `calculator_fixed` — the DHL quote **plus a fixed fee** you enter in the **Parcel processing Fee** field (`fixed_price_<channel>`).
- `free` — the DHL quote, but **free above a threshold** you set in **Minimum Order Value for Free Delivery** (`free_shipping_total_<channel>`); below it the customer pays the quote.
- `fixed_price` — a **Fixed value by price** rate table: rows keyed by **cart subtotal** (`from` / `to` / `amount`); the courier quote is ignored.
- `fixed_weight` — a **Fixed value by weight** rate table: rows keyed by **total weight**.
- `price_and_weight` — a combined table keyed by **both cart subtotal and weight**.

The calculator-based types also expose an optional **Fallback price** rate table, used only when the live quote can't return a price; the `fixed_*` types need no fallback (their table **is** the price). **Every** type also adds a **per-category** sub-table ("Set different pricing conditions for products in category/ies") for charging chosen categories differently. Full field mechanics + rate-row semantics: [[shipping-calc-rate-card-fields]] and [[shipping-calc-rate-models]].

## Business rules

The DHL business rules (customs for non-EU, who pays duties, sender-pays default, insurance opt-in, split-billing accounts, no country restriction) are on the hub [[apps-dhl]].

## Related

- [[apps-dhl]] — the hub: credentials, customs, DDP / DDU, label sizes.
- [[apps-dhlexpress]] — premium DHL Express tier.
- [[shipping-calc-rate-card-fields]] — rate-card field mechanics.
- [[shipping-calc-rate-models]] — rate-table semantics: an empty upper bound means no upper limit.
- [[orders-shipping-waybill]] — waybill flow.

## Open questions

None moved with this aspect; see [[apps-dhl]].
