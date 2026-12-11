---
type: feature
nav_path: "Apps → BoxNow"
route_name: apps.boxnow.overview
route_path: /admin/shipping/boxnow, /admin/shipping/boxnow/settings, /admin/shipping/boxnow/shipments, /admin/shipping/boxnow/shipments-return
aliases: ["BoxNow not appearing at checkout", "lockers not showing at checkout", "локърите не се показват", "why must COD be enabled for lockers", "BoxNow rate table", "BoxNow locker list", "The selected parcel locker was not found", "BoxNow COD", "Activate cash on delivery", "Активиране на наложен платеж", "BOX NOW липсва в чекаута"]
tags: [apps, shipping, locker, omniship, checkout, cod]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 5
---

> Part of [[apps-boxnow]].

# BoxNow — checkout availability: rate tables, lockers and COD

## Purpose

Why BoxNow is or is not offered at checkout for a given cart, and with which price and payment options: the rate-table rules (BoxNow has no calculator, so a table row is the price), locker selection and fit, the locker list, real-time locker capacity, and the cash-on-delivery gates — including the `cd` toggle that decides whether BoxNow appears at all in a COD-only store.

## Where to find it

Sidebar → **Apps** → install → **BoxNow** → **Settings** (`/admin/shipping/boxnow/settings`): the rate card under Services and the **Enable cash on delivery** (`cd`) switch in Additional settings → `general_settings`. Hub: [[apps-boxnow]].

## What the merchant can do here

- Check whether the cart matches a row of the BoxNow rate table (no matching row = BOX NOW not offered).
- Check whether the cart fits a locker and whether the customer's locker is still in the list.
- Turn **Enable cash on delivery** (`cd`) on so BoxNow stays offered in a store whose only payment method is Cash on delivery.

## Settings & fields

> **Rate-table rules (avoid a common false diagnosis):** both bounds are **inclusive**, and a blank upper bound (`до` / `to`) means **no upper limit**, so one row with a blank `до` covers every cart and is never why BOX NOW is missing. Overlapping rows: the **cheapest** matching row wins. A cart that matches **no row** (below the lowest `from`, in a gap between rows, or above a closed top row) gets no price, and BOX NOW is **not offered**. A row with amount **0** prices delivery at 0, shown in the method's row as a zero amount (e.g. 0.00 €), not as "Free". With the **per-category** table on, a category row is matched against the **whole cart's** subtotal or weight (not the products of that category alone); a matching row for the category of any product in the cart prices the **whole parcel** (the cheapest such row); otherwise the base table applies; nothing is summed. So a category row with amount 0 that matches makes BOX NOW delivery 0.00 for the whole order, mixed cart included. Arithmetic: [[shipping-calc-rate-models]].

## Business rules

- **Locker selection at checkout.** The customer picks a nearby locker from BoxNow's list; the locker data is stored on the order. A locker takes up to 20 kg in compartments of 8 / 17 / 36 × 45 × 60 cm, and is offered only when the cart fits one: [[shipping-provider-mech-locker-fit]].
- **The locker list.** CloudCart keeps its own copy of BoxNow's lockers (Bulgaria, Greece and Cyprus come from CloudCart's own BoxNow account) and syncs it from BoxNow's API in the background once a day, updating changed lockers, adding new ones and removing the ones BoxNow no longer lists ([[shipping-provider-mech-pickup-points-stale]]). Since 16.11.2026 a refresh replaces only the countries it actually received; before, a refresh in which one country's request failed left that country with no lockers until the next good refresh, and customers there got *"The selected parcel locker was not found…"* at checkout ([[checkout-step-shipping-pickup]]).
- **Locker capacity is real-time.** If a chosen locker fills before the waybill is generated, BoxNow's API may reject at generation time — the merchant picks a different locker or asks the customer to re-choose.
- **COD is contract-driven**, gated by three checks: (1) the OmniShip base check (BoxNow's contract allows COD), (2) the merchant's COD-enabled flag (`cd`) is true, (3) the order's COD amount is within BoxNow's market-specific server-side limit. The platform cap is **10000 BGN** per order, but only when the store currency is the literal `BGN` (legacy) — a store on `EUR` (the new Bulgarian norm) gets no platform cap, only BoxNow's server-side limit. The merchant can lower it with a per-courier cap setting. Above the cap, COD is silently hidden. When COD is supported and the order uses a non-default currency, the COD amount is converted to the destination currency at waybill generation.
- **Shipping recalculation on payment-method change** is supported only when COD is supported (switching off COD removes the COD fee).
- **No Payments tab.** Unlike Econt / Speedy, BoxNow's Settings mounts no Payments sub-page in the modern Vue — visibility is controlled by the integration's `supports.cod_payment` flag, which is false when BoxNow's market does not enable COD.
- **COD support is gated by BoxNow's own "Enable cash on delivery" (`cd`) toggle.** BoxNow accepts COD only when **"Активиране на наложен платеж" / "Enable cash on delivery" (`cd`) is ON** (Apps → BoxNow → Settings → *general settings*, inline edit) and the order is within the COD cap. A store whose only active payment method is Cash on delivery shows only COD-capable shipping methods at checkout (see [[shipping-calc-cascade]] → Step 6 special case), so in that case BoxNow with its `cd` toggle off does not appear — its locker selector included. Not BoxNow-specific: every courier has the same `cd` toggle (see [[shipping-provider-mech-cod]]); BoxNow is just the most visible because it is locker-only.

## Related

- [[apps-boxnow]] — BoxNow hub: credentials, sender data, pricing models, return settings.
- [[shipping-calc-rate-models]] — rate-table arithmetic.
- [[shipping-calc-rate-card-fields]] — rate-card field reference.
- [[shipping-provider-mech-locker-fit]] — whether a cart fits a locker.
- [[checkout-step-shipping-pickup]] — the storefront locker picker and its messages.
- [[shipping-calc-cascade]] — Step 6 special case (COD-only store).
- [[shipping-provider-mech-cod]] — the per-courier `cd` toggle and COD rules.
- [[orders-sync-cod]] — COD sync (when supported).

## Open questions

None.
