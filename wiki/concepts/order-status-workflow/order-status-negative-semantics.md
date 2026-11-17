---
type: concept
nav_path: "Concept → Order status workflow → Negative-status semantics"
aliases: ["Negative order statuses", "Revenue exclusion", "Fulfillment reset on negative", "Reversal lock", "Order locked after cancellation", "Payment authorisation release", "Stock restore on negative", "Auto-created return"]
tags: [orders, statuses, negative, revenue, fulfillment, concepts]
plan_gates: []
created: 2026-06-10
updated: 2026-11-17
source_count: 3
---

> Part of [[order-status-workflow]]. See the hub for the other aspects (taxonomy, custom statuses, transitions, auto-transitions, side-effects, action gates).

# Order status — negative-status semantics

## Definition

Seven of the 11 built-in order statuses are classified as **negative**: `voided`, `timeouted`, `cancelled`, `failed`, `refunded`, `chargebacked`, `disputed`. The grouping is fixed. When an order transitions INTO any of the 7, several **shared rules** apply on top of the standard side-effect cascade ([[order-status-side-effects]]): revenue exclusion, fulfillment reset, stock restore, a lower discount-uses recount, and payment-authorisation release. Two of the seven — `cancelled` and `refunded` — go further: on a committed sale they auto-record a **system return** and then **lock the order's status**.

This page documents what makes "negative" different — the shared semantics that custom statuses ([[order-status-custom]]) do NOT inherit even when the merchant intends them as negative-equivalents.

## Scope

Covered:

- The 7 negative statuses and their shared rules.
- Revenue / income / segment exclusion.
- Fulfillment reset on the same save.
- Stock restore + the lower discount-uses recount.
- The auto-created system return on `cancelled` / `refunded`.
- The reversal lock that follows it.
- Payment-authorisation release at the gateway.

Not covered here:

- The full cascade that ALL transitions fire — see [[order-status-side-effects]].
- What each negative status means individually — see [[order-status-taxonomy]].
- The credit-note issuance flow itself — see [[orders-credit]].
- Negative transitions driven by payments — see [[order-status-auto-transitions]].

## Contrasts

- **Negative vs positive flow** — the 4 positive statuses are counted in revenue / fulfillment; the 7 negative are excluded. The "negative" classification drives every shared rule on this page.
- **Negative status vs custom "negative-like" status** — a custom status named "Lost in shipping" looks negative to the merchant but the platform does not treat it as negative. It does NOT trigger revenue exclusion, fulfillment reset, stock restore, or auth release. See [[order-status-custom]].
- **Merchant-pickable negative (`cancelled` / `refunded`) vs not pickable (`failed`, `timeouted`, `chargebacked`, `disputed`, `voided`)** — same shared rules apply, different entry points.
- **Credit-eligible (`cancelled` / `refunded`) vs other negatives** — only `cancelled` / `refunded` open the credit-note gate, auto-record a return, and arm the reversal lock; the other 5 negatives don't.
- **Stock restore vs `tracking = no`** — restore runs only if the product still participates in inventory tracking; deleted-product or `tracking = no` cases skip the restore silently.

## Where it applies

The shared rules apply on every transition INTO one of the 7 negative statuses; the auto-created return and the reversal lock apply to `cancelled` and `refunded` only. The surface spans accounting, stock, fulfillment, returns, and payment-gateway integrations.

### The 7 negative statuses

| Status | Source | Manually settable? |
|--------|--------|-------------------|
| `voided` | Gateway (auth released) | No (filtered out of dropdown) |
| `timeouted` | Older orders only (a timed-out payment now gives `cancelled`) | No |
| `cancelled` | Merchant action, banned-IP auto-rule, or a declined, cancelled or timed-out payment | **Yes** |
| `failed` | Older orders only (a declined payment now gives `cancelled`) | No |
| `refunded` | Merchant refund or gateway event | **Yes** |
| `chargebacked` | Bank-initiated | No |
| `disputed` | Merchant flag or gateway event | No |

Only `cancelled` and `refunded` are reachable from the merchant's dropdown ([[order-status-transitions]]). For what the payments produce, see [[order-status-auto-transitions]].

### Shared rules — aspect pages

- [[order-status-negative-shared-rules]] — rules 1–6, applied on a move into any of the 7: excluded from revenue / income / segment reports and from "fulfilled but not completed" counts, the discount usage figure falls, stock is restored, fulfillment resets to `not_fulfilled` in the same save, and a pre-auth hold is released at the gateway.
- [[order-status-negative-return-and-reversal-lock]] — rules 7–8, `cancelled` / `refunded` only: a committed sale auto-records a system return, and a return record or issued credit number then locks the status to a `cancelled` ↔ `refunded` toggle; plus the credit-note interaction.

### Custom statuses don't get any of this

A custom status ([[order-status-custom]]) — even one the merchant names "Lost in shipping" or "Returned to warehouse" — does NOT participate in these rules. It will:

- Count in revenue reports.
- NOT trigger stock restore.
- NOT drop out of the discount-uses recount.
- NOT reset fulfillment.
- NOT release the payment authorisation at the gateway.
- NOT record a return.

If the merchant wants the order excluded from revenue / treated as a "real" cancellation, they must move it to one of the 7 built-in negative statuses (typically `cancelled` or `refunded`).

## Related

- [[order-status-negative-shared-rules]] / [[order-status-negative-return-and-reversal-lock]] — the shared rules, the auto-created return and the reversal lock in detail.
- [[order-status-workflow]] — hub.
- [[order-status-taxonomy]] — full taxonomy including positive statuses.
- [[order-status-side-effects]] — the standard cascade that ALL transitions fire.
- [[order-status-custom]] — why custom statuses don't participate.
- [[order-status-auto-transitions]] — gateway-driven negative transitions.
- [[orders-credit]] — credit-note flow gated by `cancelled` / `refunded`.
- [[orders-returns-lifecycle]] — the auto-created system return and how it shows in return reporting.
- [[orders-history]] — audit trail of negative transitions.
- [[inventory-restock]] — the stock-restore mechanism.
- [[marketing-discounts]] — the `uses` figure recounted lower on transition into negative.
- [[settings-cart]] — `order_status_for_quantity_decrease` (controls whether stock was decremented to begin with).
- [[settings-invoicing]] — credit-note numbering scheme.
- [[payment-status]] — separate field tracking money lifecycle.

## Open Questions

None.
