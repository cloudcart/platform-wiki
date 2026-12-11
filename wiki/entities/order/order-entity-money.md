---
type: entity
nav_path: "Entity → Order → Money & accounting documents"
aliases: ["Order totals", "price_subtotal", "price_products_subtotal", "price_total", "Order weight", "Order VAT included", "Invoice number on order", "Credit number on order", "Receipt number on order", "Mark paid", "Payment record on order"]
tags: [entity, orders, money, payments, invoices, accounting]
created: 2026-06-10
updated: 2026-12-11
source_count: 5
---

> Part of [[order]]. See the hub for the other aspects (identifiers, lifecycle, side-effects, API access).

# Order — Money & accounting documents

## Identity

Every Order carries the **money picture** for a single sale: the totals (subtotal, products subtotal, shipping, tax, discount, grand total), the **VAT-included** flag that decides gross-vs-net display, the linked **payment records** (one or more, each with its own status — see [[payment-status]]), and the issued **accounting documents** (invoice number, credit number, receipt number). The money picture is **partially independent of the order lifecycle**: order status answers "where is this order in the workflow?", payment status answers "where is the money?", and they move independently.

This page covers the order-side of money. The 14-value money lifecycle taxonomy lives on [[payment-status]]; refund / capture / mark-paid actions live on their feature pages.

## Aliases

- **Order totals** — `price_subtotal`, `price_products_subtotal`, `price_total` (+ shipping / tax / discount breakdown).
- **Money in cents** — all monetary fields stored as integers in cents.
- **VAT included** — `vat_included` flag, gross-vs-net pricing model.
- **Issued documents** — invoice / credit note / receipt with numbers + dates.
- **Mark paid** — informal label for the manual `paid` transition (offline payments only).

## Aspect pages

- [[order-entity-money-payments-documents]] — payment records, manual "Mark paid", independent payment status, issued invoice / credit / receipt numbers, credit-note gating and the credit-note lock.

## Key Attributes

### Totals (computed from line items)

| Attribute | What it represents | Notes |
|-----------|--------------------|-------|
| `price_subtotal` | The order's subtotal row: the sum of line totals after per-line discounts, before order-level discounts, shipping and taxes | Integer in cents. Written with the same value as `price_products_subtotal` at checkout and on every recalculation of the order's totals. |
| `price_products_subtotal` | Same amount as `price_subtotal` | Integer in cents. The value behind the admin's subtotal row and the invoice's `{$sub_total}`. |
| `price_total` | Grand total the customer pays | Integer in cents. |
| `quantity` | Total units (sum of line-item quantities) | Shown in the [[orders]] list. |
| `weight` | Sum of line-item weights | Drives shipping. Pairs with `unit_system` (`metric` / `imperial` — frozen per order; see [[order-entity-identifiers]]). |

The exact per-line arithmetic — discount stacking, tax inclusion, free-line behaviour — lives on [[orders-details-products]] and [[apps-cart-rules]].

### VAT-included flag

| Attribute | Source | Effect |
|-----------|--------|--------|
| `vat_included` | Set when the order is created, from the VAT rule that matches the order's address: `yes` when that rule's prices include VAT (or no VAT rule applies), `no` otherwise. An order built in the admin gets it when its VAT is applied. A later change of the VAT rule does not touch existing orders ([[tax-order-snapshot]]) | Whether displayed line prices include VAT (gross-priced store) or not (net-priced store). Selects the invoice template variant and how line totals are itemised on the customer-facing invoice. |

### Payment records and accounting documents

The order carries zero or more payment records (each with its own [[payment-status]], independent of the order status) and three optional accounting-document number pairs (invoice, credit note, receipt). An issued invoice number freezes the order. Full detail — payment amount after an edit, manual **Mark paid**, credit-note gating and the credit-note lock — is on [[order-entity-money-payments-documents]].

### Currency and locale locked at create time

The order's `currency` and `locale` are **frozen at create time** (see [[order-entity-identifiers]]). Even if the store later changes its default currency or language, historical totals stay in the original currency, and downloadable invoices plus customer-facing emails stay in the original locale.

The BGN→EUR transition is the one deliberate exception: the **Convert prices to EUR** button on [[orders-details]] permanently rewrites the order's stored amounts at the fixed rate and sets its currency to EUR. It is one-way, and it is refused once the order has an invoice number — see [[orders-details-actions]].

### Discount uses count toward the cap on counted statuses

When an order using a [[discount]] reaches one of the **counted statuses** (per the `discounts_used_statuses` setting — default `paid`, `completed`, `fulfilled` — verify against [[settings-cart]]), the discount's `uses` counter and the per-customer cap counter both increment. Cancelled / refunded orders do **NOT** consume a slot. Full counted-status rule on [[marketing-discounts]]; mechanics on [[order-status-side-effects]].

### Source attribution for revenue

| Attribute | Used for |
|-----------|----------|
| `cart_id` | Cart-to-order conversion analytics. |
| `campaign_id` / `campaign_action_id` | Campaign attribution — [[analytics-orders-by-social-source]] aggregates these. |
| `subscriber_id` | Newsletter-driven revenue attribution. |
| `abandoned` + `restore_source` meta | Abandoned-cart recovery — [[orders-abandoned]]. |

## Where it appears

- [[orders]] — list shows `price_total` per row + aggregated totals at the top.
- [[orders-details]] — totals breakdown, payment row, "Edit payment", invoice / credit / receipt rows.
- [[orders-payment-mark-paid]] — manual paid transition for offline payments.
- [[orders-payment-capture]] — capture-style gateways (Borica Way4, DSK Bank and others).
- [[orders-payment-refund]] — refund flow.
- [[orders-payment-manual]] — manual payment record entry.
- [[orders-invoice]] — invoice issuance.
- [[orders-invoices]] / [[orders-invoices-download]] / [[orders-invoices-export]] — invoice listing + export.
- [[orders-credit]] — credit-note issuance (gated by `status IN (cancelled, refunded)` + `invoice_number`).
- [[orders-receipt]] — cash receipt issuance.
- [[orders-discount-add]] — add order-level discount.
- [[orders-export]] — exports include totals.
- [[settings-invoicing]] — numbering scheme + template.
- [[settings-cart]] — `order_complete`, `order_status_for_quantity_decrease`, `discounts_used_statuses` (verify the exact key).
- [[analytics-average-order-value]] / [[analytics-percentage-of-orders]] — totals aggregation.

## Related

- [[order]] — hub.
- [[payment-status]] — the independent payment-side 14-value enum.
- [[payment-provider]] — every payment record carries one provider.
- [[invoice]] — accounting document issued against the order.
- [[credit-note]] — accounting document for refunds / reversals.
- [[discount]] — order-level + per-line discounts; uses-counter rule.
- [[tax]] — per-line tax breakdown carried on the order.
- [[order-entity-lifecycle]] — negative-status transitions that affect the money picture.
- [[order-entity-identifiers]] — `currency` / `locale` / `unit_system` snapshot.
- [[order-status-action-gates]] — gating matrix for refund / credit / mark-paid.
- [[order-status-side-effects]] — discount uses-counter + revenue-exclusion semantics.
- [[settings-invoicing]] — numbering scheme + invoice template.

## Open Questions

- Exact setting key for "discount uses counted statuses" — `discounts_used_statuses` (verify against [[settings-cart]]).
