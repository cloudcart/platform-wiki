---
type: feature
nav_path: "Apps → Sendcloud"
route_name: apps.sendcloud.overview
route_path: /admin/shipping/sendcloud, /admin/shipping/sendcloud/settings, /admin/shipping/sendcloud/external/:id
aliases: ["Sendcloud courier settings", "Sendcloud per-courier settings", "Sendcloud external page", "Sendcloud pricing modes", "Sendcloud rate card", "Sendcloud courier enable disable", "Send cloud courier settings"]
tags: [apps, shipping, aggregator, multi-carrier, europe, omniship, settings, pricing]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 7
---

> Part of [[apps-sendcloud]].

# Sendcloud — per-courier settings and pricing

## Purpose

What each installed Sendcloud courier's own settings page holds, the pricing modes available per courier, and how its rate card prices delivery. Connecting Sendcloud, installing couriers and the aggregator business rules are on the hub [[apps-sendcloud]].

## Where to find it

Sidebar → Apps → install → **Sendcloud** → parent Settings → **Settings** button on an installed courier, which opens the per-courier page (`/admin/shipping/sendcloud/external/:id`).

## What the merchant can do here

Configure each installed courier independently, switch it on or off, and price it; the hub [[apps-sendcloud]] lists everything the merchant can and cannot do with the integration.

## Settings & fields

### Per-courier settings (one shipping provider each)

The parent page holds NO per-courier fields — only the Connect card + the courier picker. Each installed courier's External page exposes the standard shipping-provider settings independently (values do NOT cascade from the parent):

- **Visualization** — name + logo upload + show-in-store toggle.
- **Pickup (Sender address)** — `sender_id` picker sourced from `/admin/api/sendcloud/sender-addresses`.
- **Return address** — return-address fields (`return_address.from_name`, etc.).
- **Company / Service** — one service card per supported channel (see "Office / service-point support" on [[apps-sendcloud]]).
- **Geo Zones** — geo-zone allow-list. **Payment providers** — payment-method allow-list.
- **Additional Settings** — two boxes:
  - `general_settings`: **Default weight** (`default_weight`, kg) + **width/length/height** (`default_width`, `default_length`, `default_height`, all mm).
  - `parcel_and_waybill_settings`: **Enable cash on delivery** (`cod`) switch + **Insurance** (`insurance`) switch.

Status toggle (Enable / Disable) sits in the top-right toolbar; the submit bar POSTs to `/admin/api/sendcloud/settings/:id`.

### Pricing models per installed courier

A pricing-mode picker (the same 6 modes as the rest of the OmniShip family, mirroring EuShipment) is available per courier, with rate rows, allowed services, countries and categories:

- **calculator** — live API quote from Sendcloud (aggregated prices).
- **calculator_fixed** — live quote + fixed processing fee added by the merchant.
- **free** — quote zeroed for the customer (merchant absorbs cost).
- **fixed_price** — flat tier per order subtotal.
- **fixed_weight** — flat tier per package weight.
- **price_and_weight** — combined matrix.

## Per-channel delivery pricing

SendCloud delivers to **address** — the single **address** channel is a separate rate card with its own enable toggle (`to_address`) and a **Delivery price calculation** type. When the merchant picks a type, the rate card reveals these fields:

- `calculator` — the real-time SendCloud quote; **no extra field** of its own.
- `calculator_fixed` — the SendCloud quote **plus a fixed fee** you enter in the **Parcel processing Fee** field (`fixed_price_<channel>`).
- `free` — the SendCloud quote, but **free above a threshold** you set in **Minimum Order Value for Free Delivery** (`free_shipping_total_<channel>`); below it the customer pays the quote.
- `fixed_price` — a **Fixed value by price** rate table: rows keyed by **cart subtotal** (`from` / `to` / `amount`); the courier quote is ignored.
- `fixed_weight` — a **Fixed value by weight** rate table: rows keyed by **total weight**.
- `price_and_weight` — a combined table keyed by **both cart subtotal and weight**.

The calculator-based types also expose an optional **Fallback price** rate table, used only when the live quote can't return a price; the `fixed_*` types need no fallback (their table **is** the price). **Every** type also adds a **per-category** sub-table ("Set different pricing conditions for products in category/ies") for charging chosen categories differently. Full field mechanics + rate-row semantics: [[shipping-calc-rate-card-fields]] and [[shipping-calc-rate-models]].

## Business rules

The aggregator rules (one Sendcloud invoice, each carrier a separate option, office / service-point support, no country restriction, COD cap, waybill PDF on demand) are on the hub [[apps-sendcloud]].

## Related

- [[apps-sendcloud]] — the hub: connecting, available couriers, installation, business rules.
- [[settings-shipping]] — standard shipping-provider settings each installed courier inherits.
- [[shipping-calc-rate-card-fields]] — rate-card field mechanics.
- [[shipping-calc-rate-models]] — rate-table semantics: an empty upper bound means no upper limit.
- [[orders-shipping-waybill]] — waybill flow.

## Open questions

None moved with this aspect; see [[apps-sendcloud]].
