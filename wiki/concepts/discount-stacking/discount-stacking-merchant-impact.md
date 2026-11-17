---
type: concept
nav_path: "Concept → Discount stacking → Merchant impact and contrasts"
aliases: ["Why discount stacking matters", "Discount stacking consequences", "Stacking vs cumulation", "Stacking vs priority", "Натрупване на отстъпки", "Комбиниране на отстъпки"]
tags: [marketing, discounts, stacking, concepts]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 6
---

> Part of [[discount-stacking]]. See the hub for the other aspects (amount by target, code_apply, evaluation order, cart code slots, uses counter, plan gating, Cart Rules interaction, per-variant rows).

# Discount stacking — merchant impact and contrasts

## Definition

The consequences of the stacking rules that merchants notice most, and the neighbouring ideas stacking is most often confused with. The rules themselves are defined on [[discount-stacking]] and its aspect pages.

## Why it matters to the merchant

Stacking is the silent multiplier on every promotion. Six high-impact consequences:

- **`code_apply` is off by default.** A 10%-off newsletter code for every product, left at `code_apply = 0`, comes off only the lines with no product discount; if every line holds one, nothing comes off and no message shows. An Orders-over code is refused outright. See [[discount-stacking-code-apply]].
- **A free-shipping code follows `code_apply` at entry.** With the switch off and a discounted line, it is refused. If the discounted product is added after the code is in the cart, free shipping stays. A no-code free-shipping discount has no switch.
- **No user-controllable Discount priority** — the chain is hard-coded. Cart Rules have `sort_order`; Discounts don't. See [[discount-stacking-evaluation-order]].
- **`uses` auto-decrements on cancel / refund** — recomputed (not incremented), so cancelled orders **free the slot back up**. A campaign that hit `max_uses` accepts fresh redemptions as soon as orders get cancelled. See [[discount-stacking-uses-counter]].
- **Container codes are the ONLY way to have several codes in one cart** — typing two stand-alone codes overwrites; Container codes accumulate. See [[discount-stacking-cart-code-slots]].
- **The Active switch takes effect immediately**, any number of times, on every discount type. It sends no webhook and starts no rebuild of per-variant rows. See [[discount-stacking-product-rows]].

## Scope

Covers the merchant-visible effects and the contrasts only; each links to the aspect page holding the mechanics.

## Contrasts

- **Stacking vs. cumulation** — "stacking" refers to whether multiple discounts apply to the same cart. On one line they compound: a 10% code on a line already 20% off takes 10% off the discounted price, unless `apply_regular_price` is on. Order-level discounts are calculated on the subtotal after line reductions and share that one base among themselves. See [[discount-stacking-evaluation-order]].
- **Stacking vs. priority** — stacking decides WHETHER; priority decides WHAT ORDER. See [[discount-stacking-evaluation-order]].
- **Stacking vs. Cart Rules** — Cart Rules evaluate after product discounts and line-level codes and see that total; order-level discounts come after them. See [[discount-stacking-cart-rules-interaction]].
- **Stacking vs. plan-gating per type** — plan checks decide whether a discount can be created; stacking is the runtime checkout decision. See [[discount-stacking-plan-gating]].
- **`force_save` vs. stacking** — `force_save` is a *persistence* switch (keep attached on order edit), not a stacking rule, and it is the merchant's own choice. See [[discount-stacking-product-rows]].

## Where it applies

Every Discount-attachment moment listed on [[discount-stacking]] (checkout, cart, order, admin "apply discount to order", order details, the JSON-API v2 endpoint).

## Related

- [[discount-stacking]] — concept hub.
- [[discount-stacking-code-apply]] — `code_apply` and `apply_regular_price`.
- [[discount-stacking-evaluation-order]] — the fixed chain; no Discount priority.
- [[discount-stacking-uses-counter]] — `uses` recomputed on status change.
- [[discount-stacking-cart-code-slots]] — Container codes vs stand-alone codes.
- [[discount-stacking-product-rows]] — the Active switch and `force_save`.
- [[discount-stacking-cart-rules-interaction]] — where Cart Rules sit.
- [[discount-stacking-plan-gating]] — create-time plan checks.

## Open Questions

None.
