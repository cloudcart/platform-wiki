---
type: concept
nav_path: "Concept → Order status workflow → Negative-status semantics → Shared rules"
aliases: ["Revenue exclusion", "Negative status excluded from revenue", "Fulfillment reset on negative", "Stock restore on negative", "Payment authorisation release", "Discount slot recycled after refund", "Отрицателни статуси приходи", "Възстановяване на наличност при отказ"]
tags: [orders, statuses, negative, revenue, fulfillment, stock, concepts]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 3
---

> Part of [[order-status-workflow]] — split from [[order-status-negative-semantics]], which lists the 7 negative statuses and why custom statuses don't share these rules.

# Order status — negative statuses: shared rules 1–6

## Definition

The six rules that apply on top of the standard cascade whenever an order moves INTO any of the 7 negative statuses: revenue / income / segment exclusion, exclusion from "fulfilled but not completed" counts, a lower discount-uses recount, stock restore, fulfillment reset, and payment-authorisation release.

## Scope

Covered: shared rules 1–6.

Not covered here: the 7 negative statuses and their sources — see [[order-status-negative-semantics]]; the cascade ALL transitions fire — see [[order-status-side-effects]].

## Contrasts

- **Stock restore vs `tracking = no`** — restore runs only if the product still participates in inventory tracking; deleted-product or `tracking = no` cases skip the restore silently.
- **Negative status vs custom "negative-like" status** — a custom status named "Lost in shipping" looks negative to the merchant but the platform does not treat it as negative. It does NOT trigger revenue exclusion, fulfillment reset, stock restore, or auth release. See [[order-status-custom]].

## Where it applies

### Shared rules

#### 1. Excluded from revenue / income / segment reports

Customer LTV, segment counts, and "income" totals drop orders in any of the 7 negative statuses. The Analytics dashboard leaves them out under its default status selection; `cancelled` and `refunded` count there only if the merchant ticks them in the Analytics settings panel ([[analytics-total-sales-order-filter]]).

Reporting consequence: when a `paid` order is refunded, the revenue figure recomputes on the next report read (totals are not snapshot-frozen). Historical reports reflect the order's *current* status, not its status at report-render time.

#### 2. Excluded from "fulfilled but not completed" counts

If the order is `fulfilled` but its status is negative, it shows in a different bucket from `fulfilled` + positive-status. This matters for operational dashboards counting work-in-progress.

#### 3. The discount usage figure falls

When an order leaves the counted state (e.g., `paid → refunded`), the next recount of that discount's `uses` no longer counts it and the per-customer cap reopens — see the recount mechanism in [[order-status-side-effects]]. This is what lets a customer who refunded reuse the same one-time discount code: the slot is recycled.

#### 4. Trigger stock restore

If the order had decremented stock (per [[inventory-decrement-timing]]), transitioning into a negative status restores it. The restore tracks per-line whether decrement actually ran, so it won't double-credit — see [[inventory-restock]].

Restore is **blocked while the order's status is `paid`, `authorized` or `completed`** — those statuses always count as "stock is out". So the return of stock happens on the move into the negative status, not before.

If the product has been DELETED since the order was placed, or its `tracking` flag was toggled to `no` after the order decremented, the stock-restore step is skipped silently — the transition succeeds but no stock is added back.

#### 5. Fulfillment reset to `not_fulfilled`

When the merchant (or a gateway event) flips an order into a negative status, the platform also clears `status_fulfillment` from `fulfilled` back to `not_fulfilled` **in the same save**. The merchant sees both fields change with one click; this does **not** fire a separate webhook — the single `order.updated` carries both new values.

#### 6. Payment-authorisation release at the gateway

When a status change moves an order into ANY negative status AND the latest payment has a non-empty `authorize_amount` (an active pre-auth hold at the gateway), the platform calls the gateway to release the funds upstream — automatically, with no separate "release hold" button. If the gateway call fails, the order's status still changes locally but the hold may not release — the merchant must contact the gateway manually.

## Related

- [[order-status-negative-semantics]] — the 7 negative statuses.
- [[order-status-workflow]] — hub.
- [[inventory-decrement-timing]] — whether stock was decremented to begin with.
- [[inventory-restock]] — the stock-restore mechanism.
- [[marketing-discounts]] — the `uses` figure recounted lower on transition into negative.
- [[payment-status]] — separate field tracking money lifecycle.

## Open Questions

None.
