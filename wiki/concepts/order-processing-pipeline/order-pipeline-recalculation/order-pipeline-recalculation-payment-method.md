---
type: concept
nav_path: "Concept → Order processing pipeline → Recalculation & freeze → Payment-method change"
aliases: ["Payment method change recalculation", "COD fee on payment change", "Per-provider payment discount", "Payment-tied free shipping", "payer side", "is_seller_payer_shipping", "Who pays shipping", "Смяна на метод на плащане преизчисление", "Наложен платеж такса при смяна на плащането"]
tags: [orders, lifecycle, recalculation, payment, shipping, cod, concepts]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 7
---

> Part of [[order-processing-pipeline]] — split from [[order-pipeline-recalculation]], which covers the recalculation lock, the triggers and what stays frozen.

# Order pipeline — Recalculation on a payment-method change

## Definition

Changing the payment method on a placed order is **not** an inert provider swap: it re-derives a bundle of payment-inherited conditions from the *new* provider. This page lists those conditions and explains why the visible effect differs from one provider to the next.

## Scope

Covered: the five payment-inherited conditions and what a payment-method change does to each; why the visible effect of the change varies.

Not covered here: the recalculation lock, the trigger table and what stays frozen — see [[order-pipeline-recalculation]]; the per-edit side-effect matrix — see [[order-pipeline-stage-5-edit]]; where they are set — the payment-method fee on [[settings-taxes-fees]], the method's discount on its settings page ([[settings-payment-providers-credentials-shell]]); the seller-payer side is not a setting (true for online payments and bank transfer).

## Contrasts

- **Payment-method change vs shipping-method change** — a shipping change re-quotes only shipping; a **payment** change re-derives the fee, the payer side and COD mode, settles the method's money discount after asking the admin, AND re-quotes shipping.
- **Lock vs payment-inherited conditions** — the `recalculate_locked` lock freezes only the shipping-price re-quote; the payment-linked fee, the method's discount and the payer side are handled regardless of it (see [[order-pipeline-recalculation]]).

## Where it applies

### What the payment method carries into the recalculation

Switching the payment method handles these from the *new* provider:

1. **Payment-linked fee (COD surcharge).** Fees tied to the *old* provider are removed; fees configured for the *new* provider (matched to the order's geo-zone) are re-added. So a COD surcharge re-appears **only if** a COD fee is configured for that zone + payment. See [[shipping-provider-mech-cod]] / [[tax-fees-vs-vat]].
2. **The method's money discount (flat or percent).** When the new method has one, or the order carries one from the old method, the admin is asked first, under **Payment method discount** (Отстъпка на метод на плащане): *"The selected payment method has a discount (…). Apply it to the order?"*, *"… Replace the order's current payment discount?"* or *"The selected payment method has no discount. Remove the current payment discount from the order?"*. **Yes** applies, replaces or removes it as asked (an order discount in the `payment` group, type `payment-{type}-{provider}`); **No** leaves the order's discounts as they are. In the totals it sits in the before-shipping discount stage ([[order-totals-pipeline]]), worked out on the subtotal and applied after the order-amount ("Orders over") discount, the code or container discount and the countdown discount; each of these is trimmed to what the ones before it left of the subtotal, so the payment discount is cut first when they together would exceed it.
3. **Payment-tied free shipping.** A method can carry free shipping, added at checkout as an order discount of type `payment-shipping-{provider}`; while it is on the order it affects the shipping line and forces the payer side to **sender**. A payment-method change in the admin neither removes such a row nor adds one for the new method: a free-shipping row from the old method stays on the order.
4. **Payer side — who pays shipping.** Driven by the provider's `is_seller_payer_shipping` flag. The side is forced to **sender (seller pays)** when *any* hold: the provider is seller-payer, the order is `paid`/`completed`, the order has free shipping, or the method uses a fixed-price shipping model (`fixed_price` / `fixed_weight` / `calculator_fixed` / `price_and_weight`). The side sets the **cash collected at the door** and the **waybill payer side** — see [[shipping-provider-mech-waybill]].
5. **Cash-on-delivery mode.** `provider == cod` flips the order into COD mode — the COD amount on the waybill and eligibility for the automatic COD paid-sync ([[orders-sync-cod]]).

### Why the visible effect of a payment-method change varies

What actually moves when the merchant switches the payment method depends on what the *new* provider carries: whether a COD fee is configured for the zone, whether a payment discount is applied, replaced or removed at the admin's answer, its `is_seller_payer_shipping` flag, and whether the order is already paid (locked). When the new provider carries none of these, the change is limited to the provider name and a reset payment status — the totals look unchanged even though the recalculation did run.

## Related

- [[order-pipeline-recalculation]] — the recalculation lock, triggers and frozen values.
- [[order-processing-pipeline]] — hub.
- [[shipping-provider-mech-cod]] — COD fee + per-provider COD toggle.
- [[tax-fees-vs-vat]] — how payment-linked fees stack (the COD surcharge).
- [[shipping-provider-mech-waybill]] — the payer side on the waybill.
- [[apps-cart-rules]] — Cart Rules; their conditions are cart, product and customer ones, none on the payment method, so the per-provider discount (2) is the only discount a payment change switches.
- [[orders-sync-cod]] — automatic COD paid-sync.
- [[discount-stacking]] — how the payment discount stacks with other discounts.
- [[order-totals-pipeline]] — the stage the payment discount lands in.
- [[settings-payment-providers]] — where the per-provider fee / discount / seller-payer flag are configured.

## Open Questions

None.
