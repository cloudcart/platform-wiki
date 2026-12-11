---
type: concept
nav_path: "Concept → Order status workflow → Negative-status semantics → Auto-created return & reversal lock"
aliases: ["Auto-created return", "Reversal lock", "Order locked after cancellation", "The order is locked after a cancellation/refund", "Cannot reopen cancelled paid order", "Credit note locks order status", "Поръчката е заключена след анулиране", "Автоматично създадено връщане"]
tags: [orders, statuses, negative, returns, credit-note, concepts]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 3
---

> Part of [[order-status-workflow]] — split from [[order-status-negative-semantics]], which lists the 7 negative statuses and why custom statuses don't share these rules.

# Order status — negative statuses: auto-created return and reversal lock

## Definition

What `cancelled` and `refunded` — and only those two of the seven — do beyond the shared rules: on a committed sale they auto-record a system return, and once a return record or an issued credit number exists the order's status is locked to a `cancelled` ↔ `refunded` toggle.

## Scope

Covered: rule 7 (auto-recorded return on a committed sale); rule 8 (the reversal lock, and what it is not); the credit-note interaction.

Not covered here: the 7 negative statuses and their sources — see [[order-status-negative-semantics]]; the cascade ALL transitions fire — see [[order-status-side-effects]].

## Contrasts

- **Credit-eligible (`cancelled` / `refunded`) vs other negatives** — only `cancelled` / `refunded` open the credit-note gate, auto-record a return, and arm the reversal lock; the other 5 negatives don't.
- **Reversal lock vs archived lock** — the archived lock lifts on unarchive; the reversal lock does not (see [[order-status-workflow]]).

## Where it applies

### Rules 7–8 — `cancelled` / `refunded` only

#### 7. `cancelled` / `refunded` on a committed sale auto-records a return

Only these two of the seven do this. When the order was a **committed sale** — already invoiced, or coming from a positive / committed status such as `paid` — moving it to `cancelled` or `refunded` makes the platform record a return for it automatically: created straight as **`returned`**, with source `refund` and created by the system, covering the whole (or the remaining) quantity. No credit note is required for this to happen, and it is idempotent — toggling the status back and forth does not pile up returns.

A plain cancel of a never-committed order (an unpaid, uninvoiced `pending` one) creates no return.

**Merchant-visible consequence:** those auto-created returns are real return records, so a merchant who cancels paid orders sees them in the *Returns over time* reporting even though no goods came back and no credit note was issued. See [[orders-returns-lifecycle]].

#### 8. The reversal lock — a committed cancellation is one-way

Once a `cancelled` / `refunded` order carries a **return record or an issued credit number**, its status is **locked**. From then on the only status change accepted is a toggle between `cancelled` and `refunded` (so the merchant can correct "cancelled" to "refunded" once the money actually goes back, or vice versa). Anything else — re-opening the order to `paid`, `pending`, a custom status — is refused with *"The order is locked after a cancellation/refund — its status can no longer be changed."*

The reason is fiscal: reversing an issued credit note requires a debit note, not a status flip.

Two things this is **not**:

- It is not a lock on a plain cancellation. A `pending` order cancelled by mistake has no return record and no credit number, so it still moves back to `pending` normally.
- It does not lock the order's **payments** — the actual money refund can still be processed. A delayed gateway notification can also still correct a spurious cancel, because the system's own recovery path does not go through this check.

### Credit-note interaction

The whole-order credit note on [[orders-credit]] is gated by status being `cancelled` OR `refunded` (two of the 7 negatives) AND an invoice number already populated; a partial return's note needs only the invoice number. Common workflow: merchant issues invoice while `paid` → refunds the order (moves to `refunded`) → issues credit note (gate now open). The credit note gets its own number from the credit-note series, a counter separate from invoice numbers, and refers to the invoice it corrects — see [[orders-credit-numbering]].

Once that credit number exists, the reversal lock above is armed — the order can no longer be moved back to `paid`.

## Related

- [[order-status-negative-semantics]] — the 7 negative statuses.
- [[order-status-workflow]] — hub.
- [[orders-returns-lifecycle]] — the auto-created system return and how it shows in return reporting.
- [[orders-credit]] — credit-note flow gated by `cancelled` / `refunded`.
- [[orders-credit-numbering]] — the credit-note number series.
- [[orders-history]] — audit trail of negative transitions.

## Open Questions

None.
