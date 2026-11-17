---
type: feature
nav_path: "Apps → Speedex"
route_name: apps.speedex.overview
route_path: /admin/shipping/speedex, /admin/shipping/speedex/settings, /admin/shipping/speedex/shipments, /admin/shipping/speedex/shipments-return
aliases: ["Speedex pricing", "Speedex price calculation", "Speedex based on other delivery method", "Speedex fixed price", "Speedex no live rates", "Speedex цена за доставка", "Speedex фиксирана цена"]
tags: [apps, shipping, courier, greece, omniship, pricing]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 5
---

> Part of [[apps-speedex]]. See the hub for credentials, coverage, COD and insurance.

# Speedex — pricing model and delivery price calculation

## Purpose

How a Speedex delivery is priced: the merchant picks one of four pricing models (Speedex returns no live quotes in this integration), and the **address** channel's rate card holds the delivery price calculation type and its tables.

## Where to find it

Sidebar → Apps → **Speedex** → Settings → the **address** service-type card → the pencil, which opens the **Service-type calculator modal**.

## What the merchant can do here

- Choose ONE pricing model for the **address** channel.
- Fill in the rate tables (by price, by weight, or both), the optional fallback price table and the per-category sub-table.

## Settings & fields

The fields of the rate card are listed under *Per-channel delivery pricing* below; the rate-row mechanics are on [[shipping-calc-rate-card-fields]].

## Business rules

### Pricing model — no live quotes from Speedex
This is the key difference from other OmniShip couriers. Speedex offers four pricing models the merchant picks ONE of:

- **Based on other delivery method** (`calculator`) — Speedex's quote = the quote of OTHER shipping methods the merchant has set up. The merchant picks WHICH source methods (`Select shipping methods`); Speedex piggy-backs on each one's calculation. Common pattern: mirror an internal flat-rate table.
- **Fixed price without Speedex calculator** (`fixed_price`) — one flat price per cart-value tier.
- **Fixed value by weight without Speedex calculator** (`fixed_weight`) — flat price per weight tier.
- **Fixed value by price and weight** (`price_and_weight`) — combined flat rules.

Fixed modes use rate rows (weight from/to → price, or price from/to → price). The calculator modal also offers allowed-countries / allowed-categories restrictions. Speedex's API IS still called for waybill creation / credential validation — just not for pricing.

## Per-channel delivery pricing

Speedex delivers to **address** — the single **address** channel is a separate rate card with its own enable toggle (`to_address`) and a **Delivery price calculation** type. When the merchant picks a type, the rate card reveals these fields:

- `calculator` — the real-time Speedex quote; **no extra field** of its own.
- `fixed_price` — a **Fixed value by price** rate table: rows keyed by **cart subtotal** (`from` / `to` / `amount`); the courier quote is ignored.
- `fixed_weight` — a **Fixed value by weight** rate table: rows keyed by **total weight**.
- `price_and_weight` — a combined table keyed by **both cart subtotal and weight**.

The calculator-based types also expose an optional **Fallback price** rate table, used only when the live quote can't return a price; the `fixed_*` types need no fallback (their table **is** the price). **Every** type also adds a **per-category** sub-table ("Set different pricing conditions for products in category/ies") for charging chosen categories differently. Full field mechanics + rate-row semantics: [[shipping-calc-rate-card-fields]] and [[shipping-calc-rate-models]].

## Related

- [[apps-speedex]] — hub.
- [[shipping-calc-rate-models]] — rate-table semantics (an empty upper bound means no upper limit).
- [[shipping-calc-rate-card-fields]] — rate-card field mechanics.
- [[apps-speedex-validation-messages]] — the "Select shipping methods" message for the first model.

## Open questions

_None._
