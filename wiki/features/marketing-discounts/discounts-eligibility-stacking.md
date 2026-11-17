---
type: feature
nav_path: "Marketing → Discounts → Eligibility & stacking"
route_name: ""
route_path: ""
aliases: ["Discount stacking rules", "code_apply", "apply_regular_price", "Allow stacking on discounted products", "Several order-over discounts", "Highest threshold wins", "Cart Rules vs discounts order", "Стак на промо кодове", "Комбиниране на отстъпки"]
tags: [marketing, discounts, promotions, stacking, code_apply, cart-rules]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 3
---

# Discount stacking — `code_apply`, several Orders-over discounts, Cart Rules order

> Part of [[discounts-eligibility]], in the [[marketing-discounts]] cluster. The eligibility page covers customer groups, regions, registered-only, per-customer caps, `force_save` and the resolution order; this page covers how a discount composes with others.

## Purpose

How a discount composes with other discounts on the same cart: what the `code_apply` switch does to a promo code on a cart with product-discounted lines, the `apply_regular_price` comparison, which no-code Orders-over discount wins when several qualify, and where [[apps-cart-rules]] sit in the order.

## Where to find it

**Sidebar → Marketing → Discounts → Edit form**, inside the **Generate a discount code** block, which holds `code_apply` + `apply_regular_price` for code-types. The cross-type ladder is on [[discount-stacking]].

## What the merchant can do here

- Decide whether a promo code also applies to lines that already hold a product discount (`code_apply`) and whether it is worked out on the regular price instead (`apply_regular_price`).
- Plan several no-code Orders-over discounts knowing only one applies.

## Settings & fields

| Field / Control | Backend key | What it does | Validation |
|---|---|---|---|
| **The discount is applied even when the cart contains discounted products.** | `code_apply` | ON: the code also applies to lines holding a product discount. OFF (default): see "Stacking" below. | 1 / 0. "Discount" + "Fixed discount" only. |
| **Apply to the regular price of products, if this discount is greater** | `apply_regular_price` | Works the code out on the regular price and replaces the product discount on a line if that gives a lower price. | 1 / 0. Only visible when `code_apply = 1`. |

## Business rules

### Stacking — `code_apply` and lines with a product discount

**The most important merchant-facing rule.** Only product-level discounts count as "already discounted". With `code_apply = 0` (default), an Orders-over code or a free-shipping code with a threshold is **refused** at entry if any line holds a product discount, with *"This discount code can not be applied because you already have a discounted products at your cart"*. Free shipping for all orders and Code PRO are refused with *"Invalid discount code"*. A code for every product or a specific target is **accepted**: lines with a product discount are skipped, and if all are discounted nothing comes off and no message shows.

With the switch ON (`code_apply = 1`), the code also applies to those lines, on the already reduced amount. If `apply_regular_price = 1` is also ON, the code is worked out on the regular price and compared with the current discounted price: if the code's price is lower it replaces the product discount, otherwise the line keeps the product discount and no code. See [[discount-stacking-code-apply]].

No-code discounts have no such switch.

### One no-code `order_over` discount — highest threshold wins

When the cart qualifies for several **no-code `order_over`** Flat / Percent discounts, the highest threshold the subtotal passes wins, whatever it saves. Example: "10 EUR off over 50" vs "5 EUR off over 100" on a 150 EUR cart → 5 EUR off. "20 % off over 50" vs "10 EUR off over 100" on 150 EUR → 10 EUR off. If that one cannot apply, no other is tried. An Orders-over code can apply alongside it. Shipping discounts use a separate path (see [[discounts-known-issues]]).

### Cart Rules — after line-level discounts, before order-level discounts

[[apps-cart-rules]] are evaluated after product discounts and line-level codes, and before order-level discounts. A "Cart total > 100 EUR" condition sees the total after product discounts and line-level codes, not after an Orders-over discount, Countdown or payment discount. Those order-level discounts are calculated, and their thresholds checked, on the subtotal after product-level rule reductions. See [[discount-stacking-cart-rules-interaction]].

## Related

- [[discounts-eligibility]] — parent page: who a discount applies to, caps, `force_save`, resolution order (stacking is its last entry check).
- [[marketing-discounts]] — cluster hub.
- [[discount-stacking]] — cross-type stacking ladder.
- [[discount-stacking-code-apply]] — `code_apply` / `apply_regular_price` in depth.
- [[discount-stacking-cart-rules-interaction]] — Cart Rules ordering in depth.
- [[discounts-known-issues]] — free-shipping resolution path.
- [[apps-cart-rules]] — the more flexible composable engine.

## Open questions

None.
