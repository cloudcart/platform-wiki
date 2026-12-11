---
type: feature
nav_path: "Apps → Speedex"
route_name: apps.speedex.overview
route_path: /admin/shipping/speedex, /admin/shipping/speedex/settings, /admin/shipping/speedex/shipments, /admin/shipping/speedex/shipments-return
aliases: ["Speedex", "Speedex Greece", "Speedex courier"]
tags: [apps, shipping, courier, greece, omniship]
plan_gates: []
created: 2026-05-22
updated: 2026-12-11
source_count: 5
---
# Speedex (Greece)

## Purpose

**Speedex** integration — Greek courier alongside [[apps-acscourier]]. Used by Greek merchants for domestic delivery (and Cyprus via the same contract). The integration connects to Speedex's Greek API (`spdxws.gr`).

Unlike the carrier-priced OmniShip couriers (Econt, Speedy), Speedex does **NOT** quote rates from its API. The merchant configures pricing themselves — either as fixed price tiers, or by mirroring the price of OTHER shipping methods already set up in the store ("based on other delivery method").

### Aspect pages

- [[apps-speedex-pricing]] — the four pricing models and the address channel's rate card.
- [[apps-speedex-validation-messages]] — every settings and waybill message, verbatim.

## Where to find it

Sidebar → Apps → install → **Speedex** OR direct routes. Standard OmniShip sub-pages.

Four sub-pages:

| Sub-page | Route name |
|----------|------------|
| Overview | `apps.speedex.overview` |
| Settings | `apps.speedex.settings` |
| Shipments | `apps.speedex.shipments` |
| Shipments return | `apps.speedex.shipments-return` |

## What the merchant can do here

- Install / activate / deactivate the integration.
- Configure credentials in the Settings sub-page.
- Choose a pricing model (Speedex does NOT return live rates — see below).
- Generate waybills + print labels from each order.
- View / manage generated waybills in the Shipments sub-page.
- Manage returns in the Shipments return sub-page.

### What the merchant CANNOT do here
- Get a real-time price from Speedex's API — Speedex has no rate calculator endpoint in this integration; pricing is merchant-defined.
- Use locker / Speedex office channels — door-to-door (`address`) is the only supported channel.
- Use the integration without an active Speedex contract (four credentials must be valid).
- Quote shipments for destinations outside Greece (the API only returns a quote when the receiver country is `GR`).

## Settings & fields

### Credentials card

| Field | Input | Notes |
|-------|-------|-------|
| **Username** (`username`) | Text | Required. Error on bad login: "Invalid credentials". |
| **Password** (`password`) | Masked (eye toggle) | Required. Error on bad login: "Invalid credentials". |
| **Customer ID** (`customer_id`) | Text | Required. |
| **Agreement ID** (`agreement_id`) | Text | Required. |
| **Account type** (`test_mode`) | Select | `Test Account` (1) / `Real Account` (0). Routes credential validation to `devspdxws.gr` vs `spdxws.gr`. |

A **Connect** button validates the credentials. On success the card collapses and the rest of the form slides into view.

### Other shared form sections
- **Visualization** — courier display name + logo upload.
- **Service-type cards** — only the `address` channel. The pencil opens the **Service-type calculator modal**, where the pricing model is configured ([[apps-speedex-pricing]]).
- **Ships to (Geo Zones)** — geo-zone allow-list.
- **Payment providers** — payment-method multi-select.

### Additional Settings box (`general_settings`)

| Field | Notes |
|-------|-------|
| **Default weight for one item** (`default_weight`) | Number, used when a product has no weight. Default `0.1` kg. |
| **Enable cash on delivery** (`cd`) | Switch — when ON, COD is offered for orders within the COD cap. |
| **Insurance** (`insurance`) | Switch — when ON, declared-value insurance can be added per shipment. |

Pricing model is configured per service-type via the service-type calculator modal ([[apps-speedex-pricing]]), not in the Additional Settings box. The Additional Settings box has only these three fields — there is NO payer-side selector here.

### Validation and waybill messages

The settings form requires all four credentials and, for **Based on other delivery method**, at least one source method; the waybill form checks weight, packages, COD and insurance amounts, and the order itself. Every message verbatim: [[apps-speedex-validation-messages]].

## Business rules

### Pricing model — no live quotes from Speedex

Speedex returns no live rates in this integration: the merchant picks one of four models (**Based on other delivery method**, **Fixed price without Speedex calculator**, **Fixed value by weight without Speedex calculator**, **Fixed value by price and weight**) in the service-type calculator modal. Speedex's API is still used for waybills and credential checks. The models and the rate card's fields: [[apps-speedex-pricing]].

### Greek + Cyprus coverage
The integration returns quotes only when the receiver address has country ISO `GR`. Cyprus is reached via the same Speedex contract — depending on contract setup, Cyprus shipments use the same API endpoint. Outside Greece (and Cyprus per contract), no Speedex option appears at checkout.

### Default RECEIVER pays — typical for Greek COD market
The default `side` setting is `PAYER_RECEIVER` — the customer pays the courier fee (common in Greece's COD-heavy retail). The merchant can override to `PAYER_SENDER` per shipment or globally.

### COD supported with the OmniShip-family cap check
COD is enabled when `cd` is ON AND the order is within the COD cap. EUR stores have no platform-side cap — Speedex's server-side limits apply.

### Address channel only
Supported delivery channels = `['address']`. No locker / office pickup. Speedex's own pickup-point network is not exposed by this integration.

### Insurance follows the COD cap
The "Amount of insurance" feature is gated by `insurance` setting AND the COD cap — same amount-range check as for COD.

### COD + recalculate-on-payment-change
When COD is enabled, switching the customer's payment method on the order (COD ↔ online) triggers a shipping cost recalculation.

### Side effects
Saving Settings validates credentials against `spdxws.gr` (or the test endpoint). Generating a waybill calls Speedex's API; failures surface as the API's error description on the waybill form.

### Permission
Standard apps permission scope.

## Related

- [[shipping-calc-rate-models]] — rate-table semantics: when a method uses a from/to rate table (по тегло / по цена), an **empty upper bound (`до` / `to`) means no upper limit — the bracket runs to infinity** (both bounds inclusive). A blank top row is intended, not invalid, and never hides the method at checkout.
- [[apps-speedex-pricing]] — pricing models and the delivery price calculation.
- [[apps-speedex-validation-messages]] — every settings and waybill message.
- [[apps]] — App Store.
- [[apps-acscourier]] — alternative Greek courier.
- [[shipping]] — shipping landing.
- [[orders-shipping-waybill]] — waybill flow.
- [[orders-sync-cod]] — COD reconciliation.

## Open questions

_None — pricing model + coverage clarified above._
