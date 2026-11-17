---
type: feature
nav_path: "Apps → Econt → COD & insurance"
route_name: apps.econt.settings
route_path: /admin/shipping/econt/settings
aliases: ["Econt COD", "Econt cash on delivery", "Econt insurance", "Econt declared value", "sync_payments", "cd_agreement_num", "Econt agreement", "Econt НП", "Econt НПИП", "Наложен платеж Еконт", "department_agreement", "Econt опис", "Online sales without cash register", "Договор по департамент", "Онлайн продажби без касов апарат"]
tags: [apps, shipping, courier, bulgaria, econt, cod, insurance, declared-value, plan-gate]
plan_gates: [SHIPPING_PAYMENT_SYNC]
created: 2026-06-10
updated: 2026-11-17
source_count: 4
---

> Part of [[apps-econt]]. See the hub for the other aspects (Settings, addresses, shipments, waybill mapping, pallet, coverage / caches).

# Econt — COD, declared value, insurance

## Purpose

This page documents the cash-on-delivery (COD) configuration for Econt — the cap on COD amounts, how the Econt-side payment agreement is verified against the merchant's registered Econt clients, the auto-paid-status side-effect that syncs incoming COD payments back to CloudCart, and the three-condition gate for offering shipment insurance. These rules are critical because they govern when merchants are actually paid for their goods — and getting one wrong silently rejects orders at quote time.

## Where to find it

Sidebar → Apps → Econt → **Settings** tab → **Additional settings** → **Box 2 — `parcel_and_waybill_settings`**. See [[econt-settings-tab]] for the full Settings layout. The actual COD-back-sync flow is on [[orders-sync-cod]].

## What the merchant can do here

- Enable / disable cash on delivery for Econt orders.
- Bind an Econt CD agreement (`cd_agreement_num`) so Econt knows where to deposit COD takings.
- Pick a payout method (Cash / Credit) — only when a `key_word` (Client number) is selected.
- Enable a Declared Value flag and set the minimum amount over which it applies.
- Enable `sync_payments` so that COD collected by Econt marks the payment completed and the order **Completed** (despite the label, never "Paid"; PAID PLAN-FEATURE GATED).
- Enable Payment after receiving (`pay_after_accept`) OR Payment after testing (`pay_after_test`) — mutually exclusive.

## Settings & fields

| Field | Notes |
|---|---|
| **Enable cash on delivery** (`cd`) | Switch. Master gate for everything below. |
| **Will an agreement be used for cash on delivery?** (`cd_agreement`) | Switch; depends on `cd = 1`. |
| **Agreement** (`cd_agreement_num`) | Select against `/admin/api/econt/clients`. Depends on `cd_agreement = 1`. **Required when shown.** The selected agreement number is sent to Econt as the COD account on each shipment. |
| **Client number** (`key_word`) | Select against `/admin/api/econt/key_word/autocomplete`. Can be cleared. |
| **Payout method** (`payment_method`) | Select: Cash / Credit. Depends on `key_word` being set; help-text: *"this would be taken into account when the delivery is paid by the sender"*. |
| **Declared Value** (`oc`) | Switch. |
| **Declared Value over** (`oc_total`) | Currency; depends on `oc = 1`. The shipment's declared value flag is set only when the order total exceeds this threshold. |
| **Automatically set order status to paid** (`sync_payments`) | Switch. **PAID PLAN-FEATURE GATED** (`SHIPPING_PAYMENT_SYNC`); shows a yellow alert if plan doesn't include it. When ON, collected COD sets the payment completed and the order straight to **Completed** ([[orders-sync-cod-status-flip]]). |
| **Payment after receiving** (`pay_after_accept`) | Switch. Mutually exclusive with `pay_after_test`. |
| **Payment after testing** (`pay_after_test`) | Switch. Mutually exclusive with `pay_after_accept`. |
| **I have an "Online sales without cash register" agreement with Econt** (`department_agreement`) | Switch shown with the shipment-inventory (опис) feature (`packing_list`, on [[econt-settings-tab]]). Controls how a cart-wide discount appears in the опис — see [[econt-opis-department-agreement]]. Enable **only** with a signed department contract. |

## Business rules

### COD account selection cache (1-hour)

When the order has a cash-on-delivery amount:
1. The platform sets the COD account to the merchant's CD agreement number with Econt (`cd_agreement_num`).
2. The platform fetches the merchant's registered Econt clients — **cached for 1 hour**.
3. If the configured CD account is NOT in the merchant's client list (e.g., outdated config), it is silently dropped from the request.

So the COD account is **verified against the merchant's Econt-registered clients before each quote**.

### COD amount cap: 10000 BGN (legacy — BGN-currency stores only)

The platform enforces a **maximum COD amount of 10000 BGN per order only when the store currency is the literal `BGN`** (`BG_MAX_COD`). If the merchant also configured a custom `cd_max` (lower cap), the LOWER of the two applies. **A store on `EUR` — the new Bulgarian norm after the euro adoption — gets NO platform cap** (the condition still keys on the legacy `BGN` string); only Econt's server-side limit applies.

**Effect:** when the order subtotal exceeds the allowed cap, the COD option is hidden / payment must be online.

### Inventory (опис) discount handling — `department_agreement`

Econt's опис has no order-level discount field, so a cart-wide discount is either spread across the products (`department_agreement` OFF, the safe default) or sent as a negative line (ON, accepted only under the separate "Online sales without cash register" department agreement; ON without it makes Econt reject the waybill). Full rules and both Econt messages: [[econt-opis-department-agreement]].

### Insurance gated on COD config (three conditions)

Insurance is offered only when **all THREE** conditions hold:
1. The OmniShip base supports insurance for this provider.
2. The merchant enabled the "insurance" toggle in settings.
3. The order amount is within the COD cap (same cap check as above).

So insurance is per-shipment opt-in (per the order's settings), and Econt requires the order be within the COD-amount band.

### COD sync via separate flow

When the customer pays cash on delivery, Econt reports the payment back to CloudCart via the [[orders-sync-cod]] flow (separate per-plan-quota'd subscription). The `sync_payments` switch on this page is what turns the incoming COD-paid event into an automatic move to "Completed".

### `sync_payments` is plan-feature gated

The `SHIPPING_PAYMENT_SYNC` plan feature key gates `sync_payments`. If the merchant's plan does NOT include this feature, the switch shows a yellow alert and the auto-paid behavior is not available. Without the feature, the merchant marks COD orders paid manually.

### `pay_after_accept` and `pay_after_test` are mutually exclusive

These two switches cannot both be ON for the same shipment. The UI enforces the mutex.

## Aspect pages

- [[econt-opis-department-agreement]] — how a cart-wide discount appears in the опис (`department_agreement` OFF vs. ON), the department-agreement requirement and the Econt rejection / rounding messages.

## Related

- [[apps-econt]] — hub.
- [[econt-settings-tab]] — Settings tab Box 2 hosts these fields; see for the full Settings layout.
- [[econt-coverage-and-caches]] — the 10000 BGN cap is BGN-store-specific; covers the multi-currency rules.
- [[orders-sync-cod]] — the COD-back-sync subscription that delivers the "customer paid" event that `sync_payments` reacts to.
- [[settings-payment-providers]] — payment provider configurations that combine with Econt for COD.

## Open questions

None.
