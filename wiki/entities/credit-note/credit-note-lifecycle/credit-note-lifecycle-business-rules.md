---
type: entity
nav_path: "Entity → Credit Note → Lifecycle → Business rules"
aliases: ["Credit Note business rules", "One credit note per order", "Partial credit note through return", "Issuing this credit note would exceed the order total", "Over-credit ceiling", "Order locked after credit note", "Cancel credit note", "Кредитно известие над сумата на поръчката", "Частично кредитно известие"]
tags: [entity, finance, invoicing, refund, credit-note, lifecycle, rules]
created: 2026-11-17
updated: 2026-12-11
source_count: 0
---

> Part of [[credit-note]] — split from [[credit-note-lifecycle]], which keeps the states and the step-by-step lifecycle.

# Credit Note — Lifecycle business rules

## Identity

The rules that bound the whole-order Credit Note lifecycle: what can be credited and how often, the ceiling on the total credited, the lock that issuing puts on the Order's status, the permanence of an issued number, the missing merchant-facing cancel, and the permissions and side effects of each action.

## Aliases

- **Over-credit** — a note that would push the credited total past the Order total.
- **Reversal lock** — the status lock a Credit Note or return puts on a cancelled / refunded Order.
- **No cancel, no debit note** — an issued Credit Note cannot be cancelled in the admin, and the platform issues no debit notes.

## Key Attributes

### Permission and side effects

- Standard orders permission scope; external invoicing Apps may add per-App permissions.
- **Create credit note** → consumes sequence number; may trigger external system creation; updates Order meta.
- **Send credit note** → queues a customer-notification job — see [[credit-note-send-flow]].
- **Download credit note** → no side effect (read-only).

## Business rules

### One WHOLE-ORDER Credit Note per Order — partial credits go through returns

The order's **Full return** row issues exactly one whole-order Credit Note, for the Order's totals as they stand at issuance; partial amounts are credited through partial returns, each with its own note ([[orders-credit-actions]]).

"Edit the Order down first, then credit the remainder" is **not** a workable sequence: a Credit Note requires an invoice number, and an invoiced Order can no longer be edited at all ([[orders-details-products]]). The intended path for a partial credit is a **return** — raise it for the affected lines and issue that return's own Credit Note ([[orders-returns-lifecycle]]). An Order can accumulate several of those over time.

Note that issuing a **partial** Credit Note closes off the whole-order route: once part of the Order is fiscally credited, it can no longer be reversed as a whole.

### The total credited can never exceed the Order total

Every non-cancelled Credit Note on an Order — whole-order and partial alike — counts toward one ceiling: the Order's own total. Issuing a note that would push the running sum past it is rejected with *"Issuing this credit note would exceed the order total."* (`order.return.err.over_credit`).

### Issuing a Credit Note LOCKS the Order's status

Once a cancelled or refunded Order carries a Credit Note **or** a return record, its status can no longer be moved back to a normal (non-reversal) status: *"The order is locked after a cancellation/refund — its status can no longer be changed."* (`order.err.locked_after_reversal`). Toggling between `cancelled` and `refunded` stays allowed. See [[orders-credit-numbering]].

Likewise, a **return** whose Credit Note has been issued can no longer be cancelled.

### Once issued, the number is permanent

After successful issuance, the Credit Note number is permanent — the audit trail keeps it even if the Order is later changed (line edits, status flips) or deleted (the cancelled Credit Note may remain as an orphan record for tax compliance). The platform does NOT typically allow re-issuing for the same Order.

### An issued Credit Note is not cancelled in the admin; no debit notes

The admin has no action that cancels an issued Credit Note: the order's credit-note menu offers viewing, downloading and sending only, and the platform's own invoicing does not implement a cancel. CloudCart also has **no debit-note document**: no screen, order action or API issues one. Where the admin refuses a change because a Credit Note is issued — *"A return with an issued credit note cannot be cancelled — reverse it with a debit note."*, or the order status lock above — the debit note it names is a document the merchant issues in their own accounting, outside CloudCart; the Credit Note and its number stay on the order.

## Where it appears

- [[orders-credit]] — the per-order Credit Note action where these rules apply.
- [[orders-returns-lifecycle]] — the partial-Credit-Note path.
- [[orders-details-products]] — the invoiced-order edit lock.

## Related

- [[credit-note-lifecycle]] — states and the step-by-step lifecycle.
- [[credit-note]] — hub.
- [[orders-credit-numbering]] — the over-credit ceiling and the post-reversal status lock in merchant terms.
- [[credit-note-send-flow]] — the send side effect.

## Open Questions

None.
