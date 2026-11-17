---
type: concept
nav_path: "Concept → Order processing pipeline → Stage 5 Edit → Product-line edits"
aliases: ["Add product to existing order", "not enough quantity order edit", "Change quantity on placed order", "Order line discount recompute", "productAdd productEdit", "Добавяне на продукт към поръчка", "Няма достатъчно количество"]
tags: [orders, lifecycle, edits, products, stock, concepts]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 3
---

> Part of [[order-processing-pipeline]] — split from [[order-pipeline-stage-5-edit]], which keeps the edit-to-side-effect matrix.

# Order pipeline — Stage 5: adding or changing a product line

## Definition

What happens when the merchant adds a product to, or changes a product line on, an already-placed order from [[orders-products]]: the stock check that can reject the change, the catalogue discount applied automatically, the line-discount recompute, and when the event and webhook fire.

## Scope

Covered: adding a product (`+ Add`); changing a product line (quantity / price / options).

Not covered here: the full edit-to-side-effect matrix and the payment-method recalculation path — see [[order-pipeline-stage-5-edit]] and [[order-pipeline-recalculation]].

## Contrasts

- **Add vs change** — adding auto-applies the variant's active catalogue discount and always fires; changing re-computes the line discount and fires only if a field actually changed.
- **Synchronous total recalc vs queued lifetime-spend** — the order's total is recalculated synchronously on every line-item or discount edit, so the merchant sees the new total immediately on [[orders-details]]. The customer's lifetime spend is queued (cascades when the next status change runs).

## Where it applies

### What fires on adding / changing a product line

**Adding a product** (`+ Add`):

- **Stock check (can block the add).** If the variant is stock-tracked and not oversell-enabled (`tracking = yes`, `continue_selling = no`) and the on-hand quantity is below the requested quantity, the add is **rejected** with *"not enough quantity"* — the line is not created. (Stock-location stores check the quantity in the order's zone shops.)
- **Auto-applies the variant's active catalogue discount** — if the product currently has an active discount whose price beats the line price, it is attached to the new line automatically, and the applicable order-product discounts are (re)created for the line.
- Fires the product-add chain (decrement per [[inventory-decrement-timing]], the `productAdd` history row, the *"product added"* email when `notify_customer`) **and** the `order.updated` webhook, inline on save.

**Changing a product line** (quantity / price / options):

- **Stock check on a quantity increase** — same rule: a larger quantity is rejected if on-hand can't cover the *additional* amount (and the line isn't oversell-enabled).
- **Re-computes the line discount** for the new quantity / price (percent / fixed).
- Saves only the changed fields and fires the edit event (before / after / dirty snapshot) **and** the `order.updated` webhook **only if something actually changed** — a no-op save fires nothing.

## Related

- [[order-pipeline-stage-5-edit]] — the edit-to-side-effect matrix.
- [[order-processing-pipeline]] — hub.
- [[orders-products]] — line-item edit screen.
- [[inventory-decrement-timing]] — decrement on product-add.
- [[orders-notify-customer]] — `notify_customer` gating for the "product added" email.
- [[discount-stacking]] — how per-line discounts interact with order-level discounts.

## Open Questions

None.
