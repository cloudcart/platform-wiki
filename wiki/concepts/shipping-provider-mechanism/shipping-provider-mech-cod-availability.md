---
type: concept
nav_path: "Concept → Shipping provider mechanism → Cash on delivery → COD availability at checkout"
aliases: ["COD availability at checkout", "COD missing at checkout", "10000 BGN cap", "COD cap", "cd_max", "Activate cash on delivery", "cd toggle", "courier missing at checkout", "courier disappeared from checkout", "COD-only store", "shipping method hidden when only COD", "COD account validation", "Лимит наложен платеж", "Наложен платеж липсва"]
tags: [shipping, couriers, providers, payments, cod, checkout, concepts]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 2
---

> Part of [[shipping-provider-mechanism]]; aspect of [[shipping-provider-mech-cod]].

# Shipping provider mechanism — COD availability at checkout

## Definition

Whether a courier offers cash on delivery at checkout is decided by four gates: the currency-aware COD cap (plus any per-courier lower cap), the courier's own "Activate cash on delivery" toggle, the COD-only-store filter, and the carrier-side validation of the configured COD account. Each fails silently. This page holds those gates and the "COD missing at checkout" checklist.

## Scope

Covered:

- The 10,000 BGN cap, its currency awareness and the per-courier `cd_max` cap.
- The per-provider COD toggle (`cd`).
- The COD-only store filter that hides whole couriers.
- Carrier-side COD-account validation and the "COD missing at checkout" checklist.

Not covered here: the COD surcharge, the paid-sync and the end-to-end pre-conditions — see [[shipping-provider-mech-cod]]; the collected COD amount — see [[shipping-provider-mech-cod-amount]].

## Contrasts

- **COD cap (BGN store) vs. no cap (non-BGN store)**: the 10,000 BGN cap is a platform-side rule applied only when the store currency is BGN. Non-BGN stores don't get a platform-side cap — the carrier's own server-side limits apply.
- **Losing COD vs. losing the whole courier**: a courier whose `cd` toggle is off only loses its COD option while the store also offers other payment methods; in a COD-only store it disappears from checkout entirely.

## Where it applies

### Currency-aware COD cap

A platform-side **10,000 BGN cap on COD per order** applies **only when the store currency is the literal `BGN`** (the `BG_MAX_COD` platform constant). The cap is checked against the **order subtotal** — so it is **per-order, not per-package** (verified: the comparison reads the order subtotal and hides the COD option when it exceeds the cap; multiple parcels / split shipments don't each get their own allowance). The customer must then pay online.

For **any other currency**, no platform-side cap applies (an "unlimited" sentinel; the carrier's own server-side limits apply). The condition keys on the literal currency string `site('currency') == 'BGN'`, so it is **legacy**: a Bulgarian store that has switched to **EUR** (the new norm after the euro adoption) falls on the no-cap side and gets **no** platform COD cap — only the carrier's own limit. (The platform constant has not been re-denominated to EUR — verify if/when it is.) See [[multi-currency]].

**Per-courier lower cap (`cd_max`):** each courier can set its own `cd_max` COD ceiling; when set above 0, the effective cap is `min(cd_max, platform-cap)` — so a courier can offer COD only up to a lower amount than the 10,000 BGN platform limit.

### The per-provider COD toggle (`cd`)

**Every carrier integration has its own "Activate cash on delivery" toggle.** A courier reports COD support only when its contract allows COD, the merchant has turned the **`cd`** toggle ON in *that* courier's settings (EuShipment / Sendcloud store it as `settings.cod`), AND the order is within the COD cap. Toggle OFF → no COD for that courier even if the contract allows it. Identical across all couriers (Econt, Speedy, DPD, Sameday, GLS, BoxNow, …).

### A COD-only store hides every non-COD method at checkout

When the store's **only** payment provider is Cash on delivery, checkout keeps only methods that currently support COD (see [[shipping-calc-cascade]] → Step 6 special case). A courier with its `cd` toggle **off** is then dropped **entirely** — the whole method plus any locker / office destinations, not just its COD option. This hits **every** courier; [[apps-boxnow|BoxNow]] is the most visible (locker-only → "my lockers vanished"). When the store also offers card / bank transfer, the filter doesn't run.

### Carrier-side COD-account validation

Econt and Speedy verify the configured COD account against the merchant's registered carrier-side clients before each quote. If the account number is invalid, expired, or doesn't match the carrier credentials, the COD option is **silently dropped at checkout** — the customer never sees it. This is intentional: better to lose a sale than to ship goods the carrier won't collect cash for. (verify — exact silent-drop behaviour for non-BG carriers.)

For "COD missing at checkout" support tickets, the answer is almost always one of: (a) cart total above 10,000 BGN in a BGN store, (b) COD account number not configured or invalid, (c) carrier didn't return a COD-capable rate for the destination, (d) Cart Rules ([[apps-cart-rules]]) explicitly hide the COD option for this cart, or (e) the courier's own **"Activate cash on delivery" (`cd`) toggle is OFF**. Note the knock-on effect of (e): if COD is the store's *only* payment method, a courier with its COD toggle off does not just lose COD — it disappears from checkout **entirely** (see "A COD-only store hides every non-COD method" above).

## Related

- [[shipping-provider-mech-cod]] — COD hub: surcharge, paid-sync, pre-conditions.
- [[shipping-provider-mechanism]] — hub.
- [[shipping-calc-cascade]] — Step 6 special case (COD-only store).
- [[shipping-calc-cod-surcharge]] — the cap from the shipping-calculation side.
- [[multi-currency]] — currency rules that make the 10,000 BGN cap currency-aware.
- [[apps-cart-rules]] — Cart Rules can hide the COD option.
- [[apps-boxnow|BoxNow]] / [[apps-econt]] / [[apps-dpdbulgaria-speedy|Speedy]] — couriers named above.

## Open Questions

- ✅ Resolved: the 10,000 BGN cap is checked against the **order subtotal** (converted to BGN), so it is **per-order**, not per-package — multiple parcels / split shipments share the one order-level allowance.
- ⏸️ Per-carrier behaviour on COD-account validation — Econt + Speedy verified; others not yet verified.
