---
type: concept
nav_path: "Concept → Order processing pipeline → Recalculation & freeze"
aliases: ["Order recalculation", "Paid amount after order edit", "Payment amount after edit", "Order totals recalculation", "recalculate_locked", "Order freeze model", "What recalculates on order edit", "Frozen vs live order totals", "Payment method change recalculation", "COD fee on payment change", "payer side", "is_seller_payer_shipping", "Преизчисляване на поръчка", "Заключване на преизчислението", "Смяна на метод на плащане преизчисление"]
tags: [orders, lifecycle, recalculation, totals, payment, shipping, freeze, concepts]
plan_gates: []
created: 2026-06-13
updated: 2026-12-11
source_count: 7
---

> Part of [[order-processing-pipeline]]. See the hub for the other aspects (placement, status transitions, payment sync, fulfillment, manual edits, edge cases).

# Order pipeline — Recalculation & freeze model

## Definition

When the merchant edits an **already-placed** order, the platform re-derives the order's lines, discounts, fees, shipping quote, **payer side**, and totals from the order's current state — **unless recalculation is locked**. This page answers the recurring question *"I changed X on the order — why did (or didn't) the total / fee / shipping change?"*

The part that surprises merchants most: **changing the payment method is NOT an inert provider swap** — it re-derives payment-inherited conditions (the fee, the payer side and cash-on-delivery mode) and asks the admin what to do with the method's own discount ([[order-pipeline-recalculation-payment-method]]). The tax *rate*, by contrast, is snapshotted at placement and never re-derived — see [[tax-order-snapshot]].

## Scope

Covered:

- The recalculation lock (`recalculate_locked`) and what it freezes.
- Which edits trigger a recalculation.
- The full set of conditions the **payment method** carries into the order total.
- What stays frozen (the snapshot discipline).

Not covered here:

- The per-edit side-effect matrix (history rows / stock / emails / webhooks) — see [[order-pipeline-stage-5-edit]].
- Discount math — see [[discount-stacking]]; tax math — see [[tax-computation]]; shipping-rate arithmetic — see [[shipping-calc-cascade]].
- Where the per-provider fee / discount / seller-payer flag are configured — see [[settings-payment-providers]].

## Contrasts

- **Recalculated vs frozen-snapshot** — lines, discounts, fees, shipping (when unlocked) and the payer side are re-derived on edit; the **tax rate** is a frozen snapshot ([[tax-order-snapshot]]) and never moves.
- **Payment-method change vs shipping-method change** — a shipping change re-quotes only shipping; a **payment** change re-derives the fee, payer side and COD mode, settles the method's discount at the admin's answer, AND re-quotes shipping.
- **Locked vs unlocked** — an unpaid order recalculates freely; a paid order is frozen by default (shipping price kept), overridable via the `recalculate_locked` meta.

## Where it applies

### The recalculation lock (`recalculate_locked`)

- **Default:** locked once the order's payment status is `completed` (paid); unlocked before that. An unpaid order recalculates freely; a paid order is frozen by default.
- **Override:** the merchant can flip the `recalculate_locked` order meta from [[orders-details]] to force-lock an unpaid order or force-unlock a paid one.
- **What it gates:** **only the shipping-price re-quote.** When locked, the courier integrations keep the order's **stored shipping / courier amount** (`provider_amount`, the figure that goes on the waybill) instead of asking the carrier for a fresh quote. Everything else still re-derives — line/discount edits recompute the totals, and a payment-method change still re-derives the payment-linked fee and the payer side, and settles the method's discount, **regardless of the lock**; only the shipping price stays frozen. One exception: manually **changing the payer side** force-re-quotes shipping even on a locked order, because who-pays-shipping changes the collected amount.
- **Auditable + toggleable:** flipping the lock writes a `lock_order` entry to the order History, so the change is visible on [[orders-history]].

### When a recalculation runs (triggers)

| Edit on [[orders-details]] | What is re-derived |
|---|---|
| Add / edit / remove a product line | line totals, order total, shipping re-quote (lock applies) — see [[orders-products-courier-requote]] |
| Add / remove a discount | order total |
| Change shipping method / address (`admin.orders.shipping.change`) | re-quotes shipping for the new method/address — subject to the lock |
| **Change payment method (`admin.orders.payment.change`)** | re-derives every payment-inherited condition below + re-quotes shipping (subject to the lock) + recomputes totals |
| Status change to `paid` / `completed` | engages the lock by default; while the payment covered the delivery, the waybill form no longer offers **Receiver** ([[waybill-payer-side]]) |

### What the payment method carries into the recalculation

Switching the payment method re-derives the fee, the payer side and COD mode from the *new* provider, applies, replaces or removes the method's discount at the admin's answer, and leaves a payment-tied free-shipping row as it was — the full list, and why the visible effect varies, is on [[order-pipeline-recalculation-payment-method]].

### What does NOT recalculate (frozen)

- **The tax rate** — snapshotted at placement; later tax-setting changes don't move historical orders ([[tax-order-snapshot]]).
- **Shipping price on a paid order** — frozen by the lock until force-unlocked.
- **The amount of a settled payment.** After a recalculation the platform moves the order's latest payment to the new amount due, but only while that payment is still open: cash on delivery not yet collected, a bank transfer, an unpaid online attempt, an authorization hold. A payment already **completed** or **refunded** keeps the amount that was actually paid, so an edit that raises or lowers the total (for example a shipping address moved into a VAT zone after payment) shows as a gap between the order total and the paid amount, not as a paid amount nobody paid. Until 2026-11-09 such an edit rewrote the paid amount to the new total.
- This keeps historical orders accurate after later rate, fee or shipping changes.

## Aspect pages

- [[order-pipeline-recalculation-payment-method]] — the six conditions a payment-method change re-derives from the new provider, and why the visible effect varies.

## Related

- [[order-pipeline-recalculation-payment-method]] — what a payment-method change re-derives.
- [[order-processing-pipeline]] — hub.
- [[order-pipeline-stage-5-edit]] — the per-edit side-effect matrix (line / discount / shipping / note / archive).
- [[order-pipeline-stage-2-status]] — status change engages the lock.
- [[tax-order-snapshot]] — the frozen-at-placement tax snapshot.
- [[tax-fees-vs-vat]] — how payment-linked fees stack (the COD surcharge).
- [[shipping-provider-mech-cod]] — COD fee + per-provider COD toggle + COD-only checkout filter.
- [[shipping-provider-mech-waybill]] — the payer side on the waybill.
- [[shipping-calc-cascade]] — how a shipping quote is produced when re-quoted.
- [[discount-stacking]] — how the payment discount stacks with other discounts.
- [[order-totals-pipeline]] — the stage order that places the payment discount in the before-shipping stage (before shipping & VAT).
- [[orders-details]] — the edit surface + the `recalculate_locked` control.
- [[settings-payment-providers]] — where the per-provider fee / discount / seller-payer flag are configured.

## Open Questions

- The open question on the payment discount's position in the discount chain lives on [[order-pipeline-recalculation-payment-method]].
