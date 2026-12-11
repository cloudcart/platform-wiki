---
type: concept
nav_path: "Concept → Order totals pipeline"
aliases: ["Order totals", "Order total order of operations", "How the total is calculated", "Money pipeline", "Cart total composition", "Subtotal discount shipping tax total", "Why is my total this amount", "Order of operations totals", "Изчисляване на общата сума", "Ред на изчисление", "Как се формира тоталът"]
tags: [orders, totals, money, discount, shipping, tax, pricing, concepts]
plan_gates: []
created: 2026-06-13
updated: 2026-12-11
source_count: 4
---

# Order totals pipeline (order of operations)

## Definition

Every cart / order total is built by a **fixed sequence of stages**, each computing against the running result of the previous one. This concept answers *"in what order are discounts, shipping, fees and VAT combined — and what does a percent discount or the VAT compute against?"* — the question behind most *"why is my total this amount?"* tickets.

The verified stage order is:

1. **Subtotal** — the line items: catalogue/variant price × quantity.
2. **Discounts (before shipping)** — order-, line- and code-level discounts applied to the **goods**, before shipping and before VAT. The per-provider **payment discount** lands here too (see [[order-pipeline-recalculation]]).
3. **Fees (taxes before shipping)** — the fees (taxes that are not VAT), computed on the *discounted* goods, shipping not included. A cash-on-delivery or other payment fee is such a fee (a tax rule without VAT, targeted at the payment method, [[tax-fees-vs-vat]]), so it lands here. No VAT is worked out here.
4. **Shipping** — the shipping quote. A courier's own COD charge, when its quote includes one, is part of this price ([[shipping-calc-cod-surcharge]]).
5. **VAT (taxes after shipping)** — all VAT, in one line per VAT rule: on the discounted goods, the fees and, when the store charges it, the shipping ([[settings-taxes-pricing-display]]).
6. **Total** — the grand total the customer pays.

A separate **"discounts after shipping" stage exists in the engine but is currently disabled** — so all discounts apply in the *before-shipping* stage, and shipping itself is not cut by a regular discount (free shipping is a shipping-type / `order_over` discount handled at the Shipping stage, not a post-shipping price reduction).

## Scope

Covered:

- The stage sequence and what each stage computes against.
- Where the payment discount and COD/payment fees land in the sequence.
- The disabled after-shipping discount stage.
- Rounding, and discounts on an order whose VAT is zeroed by reverse charge.

Not covered here:

- *Which* discounts attach and in what priority **within** the discount stage — see [[discount-stacking]] + [[discount-stacking-evaluation-order]].
- VAT rate selection and the include-/exclude-VAT pricing models — see [[tax-computation]] + [[tax-pricing-models]].
- The shipping-quote arithmetic — see [[shipping-calculation]].
- Fee-vs-VAT stacking detail — see [[tax-fees-vs-vat]].
- Currency conversion — see [[multi-currency]].

## Contrasts

- **Before-shipping vs after-shipping discounts** — goods discounts apply *before* shipping and VAT; the after-shipping discount stage is disabled, so a regular discount never reduces the shipping line. Free shipping is modelled separately (a `shipping` / `order_over` discount at the Shipping stage).
- **Fees before shipping, VAT after** — fees are computed before shipping; VAT is computed once, after shipping, so goods VAT and shipping VAT form a single VAT line, not two.
- **Line level compounds, order level shares one base** — on one line a code is taken off the price the product discount left (20% then 10% is 28% off), unless the code's `apply_regular_price` is on; order-level discounts are each worked out on the same subtotal after the line reductions, not on each other's result. See [[discount-stacking-evaluation-order]].

## Where it applies

The total is recomputed whenever the order/cart changes — at checkout and on every qualifying order edit (see [[order-pipeline-recalculation]] for the triggers and the freeze rules). The stage map that produces it:

| # | Stage | Computes |
|---|-------|----------|
| 1 | Subtotal | Σ (line price × quantity) |
| 2 | Discounts (before shipping) | goods discounts incl. the payment-method discount |
| 3 | Fees | fees on the discounted goods, COD/payment fees included |
| 4 | Shipping | shipping quote |
| 5 | VAT | VAT on goods, fees and store-charged shipping |
| 6 | Total | grand total |

The breakdown is what renders on [[orders-details]] and the invoice ([[orders-invoices]]); the same composition is frozen onto the order at placement (the tax portion as a snapshot — see [[tax-order-snapshot]]).

### Rounding

Amounts are kept in whole cents of the store's one currency. Each line is rounded to the cent on its own — its price × quantity and its discount (how a percentage or a code is split over units and lines is on [[discount-stacking-evaluation-order]]). VAT is then worked out **once per VAT rate**, on the sum of the discounted line totals at that rate, and rounded to the cent; it is not rounded line by line and then added up. The order total is the sum of these already-rounded figures. No currency conversion enters the totals: the order is calculated and kept in the store currency ([[multi-currency-order-snapshot]]); a second currency shown by [[apps-bgn2eur]] is a display figure only.

### Discounts when VAT is zeroed (reverse charge)

When an order's VAT is left out because the buyer qualifies for reverse charge ([[tax-oss-semantics]]), stage 2 still applies the same discounts — a customer-group percentage included — and stage 5 produces no VAT:

- **Prices entered without VAT** — the net line prices are discounted as usual; no VAT is added on top.
- **Prices entered with VAT** ([[tax-pricing-models]]) — the VAT part is first taken out of each line price, so the buyer is charged the net price. A percentage discount then applies to that net price; a flat or fixed discount amount has its VAT part taken out the same way before it is applied.

## Related

- [[order-pipeline-recalculation]] — when the total is recomputed vs frozen, and what a payment-method change re-derives.
- [[tax-computation]] — VAT rate selection; [[tax-pricing-models]] — include/exclude VAT; [[tax-fees-vs-vat]] — fees vs VAT; [[tax-order-snapshot]] — the frozen tax snapshot.
- [[discount-stacking]] — which discounts attach; [[discount-stacking-evaluation-order]] — priority within the discount stage.
- [[shipping-calculation]] — the shipping quote that feeds stage 4.
- [[multi-currency]] — the store's single currency; [[tax-oss-semantics]] — when reverse charge leaves VAT out.
- [[orders-details]] / [[orders-invoices]] — where the breakdown is shown.

## Open Questions

- Whether the after-shipping discount stage is permanently retired or feature-flagged for re-enablement (verify).
