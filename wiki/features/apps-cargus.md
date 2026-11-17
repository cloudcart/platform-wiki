---
type: feature
nav_path: "Apps → Cargus"
route_name: apps.cargus.overview
route_path: /admin/shipping/cargus, /admin/shipping/cargus/settings
aliases: ["Cargus", "Urgent Cargus", "Cargus courier", "Cargus Romania"]
tags: [apps, shipping, courier, romania, omniship]
plan_gates: []
created: 2026-05-22
updated: 2026-11-17
source_count: 3
---
# Cargus (Romanian courier)

## Purpose

**Urgent Cargus** integration — one of Romania's major courier services (alongside [[apps-sameday]] and the country-specific [[apps-dpdromania]]). Cargus focuses on traditional courier delivery (home + office), with strong nationwide RO coverage. Through CloudCart's OmniShip layer the Cargus app provides real-time quotes, bill-of-lading generation, sender configuration, and COD support.

Romanian merchants typically run Cargus alongside Sameday and / or DPD Romania — providing customers multiple courier options.

## Where to find it

Sidebar → Apps → install → **Cargus** OR direct routes.

Cargus exposes only TWO sub-pages (the LEANEST router among the Romanian couriers — no Shipments / Payments tabs):

| Sub-page | Route name | Path |
|----------|------------|------|
| Overview | `apps.cargus.overview` | `/admin/shipping/cargus/` |
| Settings | `apps.cargus.settings` | `/admin/shipping/cargus/settings` |

Generated waybills appear in the global [[orders]] list filtered by shipping provider — not under the Cargus app.

## Aspect pages

- [[apps-cargus-settings-tab]] — the Settings tab box by box, and how each delivery channel's rate card is priced.

## What the merchant can do here

### Settings

| Field | Notes |
|-------|-------|
| **Username** | Cargus API username (from Cargus's courier portal). |
| **Password** | Cargus API password. |

Plus shared OmniShip configuration (sender data, allowed methods, defaults, insurance, COD).

The Cargus integration is **simpler than Sameday** — only two credentials, single-country (Romania) by default.

### Allowed methods

Cargus is primarily home delivery (door-to-door). No locker channel exposed via this integration.

### What the merchant CANNOT do here
- Use Cargus outside Romania — single-country focus.
- Generate waybills without a Cargus contract.

## Settings & fields

Cargus uses a simpler two-credential pattern (Username + Password). All other configuration follows the standard shipping-provider pattern — sender address, allowed methods, defaults, insurance, COD configuration.

### Pricing models

The merchant picks ONE pricing model per shipping rate:

- **Cargus calculator** — live API quote.
- **Cargus calculator + processing fee** — API quote plus a fixed processing fee.
- **Cargus calculator + free shipping** — API quote zeroed out for the customer.
- **Fixed value at price without Cargus calculator** — flat price tier per order subtotal.
- **Fixed value by weight without Cargus calculator** — flat price tier per weight.
- **Fixed value for price and weight without Cargus calculator** — combined matrix.

## Business rules

### Romania-focused

Cargus operates primarily in Romania. The platform's geo lookups focus on Romanian cities and post-code structure.

### COD supported

COD is supported. The COD amount is synced via [[orders-sync-cod]].

### Recalculation on payment-method change

Switching the payment method on an order (per [[orders-payment-manual]]) triggers shipping cost recalculation when COD is currently active. The Cargus COD fee is added or removed depending on the new payment method.

### Same OmniShip integration patterns

As with all OmniShip couriers, Cargus follows: real-time quotes → bill-of-lading generation → tracking sync. See [[orders-shipping-waybill]] for the unified flow.

### Side effects

Standard OmniShip side effects on save / waybill / etc.

### Permission

Standard apps permission scope.

## Related

- [[shipping-calc-rate-models]] — rate-table semantics: when a method uses a from/to rate table (по тегло / по цена), an **empty upper bound (`до` / `to`) means no upper limit — the bracket runs to infinity** (both bounds inclusive). A blank top row is intended, not invalid, and never hides the method at checkout.
- [[apps]] — App Store.
- [[apps-sameday]] — sister RO courier (locker network EasyBox).
- [[apps-dpdromania]] — DPD's Romanian branch (third major RO courier).
- [[apps-fancourier]] — also operates in Romania.
- [[shipping]] — shipping landing.
- [[orders-shipping-waybill]] — waybill flow.
- [[orders-sync-cod]] — COD sync.
- [[settings-payment-providers]] — COD configuration.
- [[apps-cargus-settings-tab]] — Settings tab layout and per-channel rate cards.

## How it works (verified against backend)

### Romanian-only

Fallback allowed countries is just Romania — explicit Romanian-only courier. Cross-border international shipments are NOT supported via this integration; merchants needing RO ↔ HU / BG / EU need a different courier.

### Door-to-door only

Supported delivery channel is address (door delivery) only. **NO locker network exposed** via this integration. For locker delivery in Romania, use [[apps-sameday]] (EasyBox).

### Two credentials

Cargus uses a simpler two-credential setup (Username + Password) than BoxNow's three-credential (`client_id + client_secret + partner_id`) or DHL's five-account structure.

### Default: receiver pays

Default settings:
- **Side** = receiver pays — customer pays the courier.
- **To address** = on — door delivery.
- **Pricing model** = calculator — live rate quote.
- **Default weight** = 100g fallback.

**Key difference from BoxNow**: Cargus defaults to receiver-pays (customer pays the courier) — typical for the Romanian COD-heavy market where the customer pays cash on delivery. BoxNow defaults to sender-pays.

### Six pricing models

Same set as Speedy / Sameday — calculator, calculator + processing fee, calculator + free shipping, fixed price, fixed weight, and price+weight. The merchant picks the model that matches their Cargus contract structure.

### COD supported per OmniShip family

COD is enabled when the OmniShip base allows it, the merchant's COD setting is on, AND the order is within the COD cap. For BGN stores the cap is 10000; for RON stores there's no platform-side cap (Cargus's server-side limit applies).

### Service tiers come from Cargus's API

The Cargus integration doesn't hardcode a list of service tiers (Standard / Express / etc.). Available services are fetched from Cargus's API after the merchant saves credentials, and shown in the "Allowed methods" picker. The merchant enables the tiers their contract includes; only those appear to customers at checkout.

### Insurance gated on COD-band and merchant toggle

Insurance follows the OmniShip pattern: available only when (a) the merchant turned on the insurance toggle in Settings, and (b) the order amount is within the COD cap. Insurance value is converted to BGN before being sent to Cargus's API.

## Settings tab and per-channel pricing

The Settings tab uses the shared defaults (no custom Sender / Credentials components) plus two backend-driven additional-settings boxes, and each delivery channel is its own rate card with six price-calculation types. Box-by-box layout and the rate-card fields: [[apps-cargus-settings-tab]].

## No Shipments / Shipments-return / Payments tabs
Cargus's Vue router does NOT mount Shipments, Shipments-return, or Payments sub-pages. Generated waybills appear in the global Orders list (filtered by shipping provider), not under the Cargus app.

## Overview tab — standard.

## Open questions
