---
type: feature
nav_path: "Apps → Cart Rules → Actions"
route_name: ""
route_path: ""
aliases: ["Cart rule modifications on orders", "Remove order modifications", "Cart rule discounted amount stat", "Cart rule on invoice", "Cart rule on credit note"]
tags: [apps, cart-rules, marketing, promotions, actions, discounts, orders, invoices]
plan_gates: ["cart_rules_actions"]
created: 2026-11-17
updated: 2026-12-11
source_count: 4
---

> Part of [[cart-rules-actions]] (itself part of [[apps-cart-rules]]).

# Cart Rules — Actions on placed orders

## Purpose

What happens to a Cart Rule action once the order is placed: how its real money effect is counted, how it shows on the order and its PDFs, and how the merchant removes it. How the action itself is configured is on [[cart-rules-actions]].

## Where to find it

Inside the **rule editor** ([[apps-cart-rules-rules-editor]]), each row's **Then** block, below its **When** conditions: the discount type, its value, and the **On** target with its **Where** filters.

Applied modifications then show on the placed order's detail screen ([[orders-details]]) and its invoice / credit-note PDFs.

## What the merchant can do here

- Read the per-rule *Discounted amount* stat for a date range.
- Remove one modification from a product line, or all cart-level modifications from the order.

## Settings & fields

No settings: the PDF rendering and the stat have no merchant toggle. The two removal flows are in the table below.

## Business rules

### Action stats — real money math, not estimates

The per-rule "Discounted amount" stat is the **real money** lost to the rule, computed from modifications actually applied to placed orders (not an estimate); for `free_shipping` rules it counts the actual shipping cost waived. Scoped by the page's date-range picker.

### How applied modifications surface on the order detail screen

On [[orders-details]], a product-level modification shows under the line as *"−{amount} ({rule title})"*, and a cart-level one as a negative totals line named after the rule. A **free shipping** action is the exception: its row is labelled *"Free Shipping"* with the rule's name beside it, and takes the shipping amount off. Nothing distinguishes them visually from regular [[marketing-discounts|Discounts]] except the name; the webhook payload does (`group: discount` vs `group: modification`).

### Removing applied modifications from a placed order

| Flow | Where | What it does |
|---|---|---|
| **Per-line removal** | Each product row's cog (⚙) dropdown → *"Remove order modifications"*, shown only when that line has modifications. | Removes ONE per click (the first by default; a picker appears when a line has several). |
| **Bulk order-level removal** | The order's top *"+"* actions dropdown → *"Remove order modifications"*, shown when the order has cart-level modifications. | Removes ALL cart-level modifications at once. |

Both flows are **blocked on archived orders** (error *"order.err.cannot_perform_this_operation_on_archived_order"* — un-archive first) and both trigger the `order.updated` webhook. The success toast reuses the discount-removal key, so the merchant sees *"order.succ.order_product_discount_removed"* even for a cart-rule modification.

### How modifications render on invoice and credit-note PDFs

On product line rows the line subtotal already reflects the modification — **no separate sub-row** appears. In the totals breakdown each modification gets ONE negative row labeled with the rule's name (for percent, the percentage shows in brackets, e.g. *"Промоция (-10%)"*) — again visually identical to a manual order discount; credit-notes render the same way. Cart-rule modifications are NOT `hide_in_invoice`-flagged, so they always render; there is no merchant toggle to suppress them.

## Related

- [[cart-rules-actions]] — actions hub (types, value, target, action-triggers).
- [[orders-details]] — where applied cart-rule modifications surface on placed orders.
- [[marketing-discounts]] — regular Discounts, shown the same way except for the name.
- [[apps-cart-rules]] — Cart Rules hub.

## Open questions

None.
