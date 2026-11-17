---
type: concept
nav_path: "Concept → Order status workflow → Transitions → Enforced rules"
aliases: ["Order status transition rules", "Only paid and/or fulfilled orders can be marked as Completed", "Only open orders can be canceled", "Cannot change the status of archived order", "Archived order lock", "Under-authorised order status", "Генерирайте товарителница смяна на статуса", "Статусът на архивирана поръчка не може да бъде променен"]
tags: [orders, statuses, transitions, validation, concepts]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 3
---

> Part of [[order-status-workflow]] — split from [[order-status-transitions]], which keeps the dropdown-vs-full-list rule and the rename guarantee.

# Order status — transitions: enforced rules

## Definition

The validation rules that refuse a status transition outright, with the exact error each one shows: the `completed` and `cancelled` gates, the reversal lock, the archived-order lock, the shipping-integration lock, and the under-authorised-order check.

## Scope

Covered: the enforced-rules table; the archived-order status lock.

Not covered here: the dropdown subset and status renames — see [[order-status-transitions]]; automatic transitions — see [[order-status-auto-transitions]]; what fires after a transition — see [[order-status-side-effects]].

## Contrasts

- **Validation rule vs side-effect** — rules BLOCK a transition (the `completed` / `cancelled` gates, archived lock, reversal lock, shipping lock); side-effects ([[order-status-side-effects]]) fire AFTER a rule-passed transition succeeds.
- **Archived lock vs reversal lock** — the archived lock lifts on unarchive; the reversal lock does not (see [[order-status-negative-semantics]]).

## Where it applies

### Enforced rules — what the platform DOES block

| Rule | Effect |
|------|--------|
| **`completed` needs `paid` OR `fulfilled`.** | Refused only when the order is **neither** `paid` **nor** `fulfilled`. Error: *"Only paid and/or fulfilled orders can be marked as Completed"*. A `paid` but unshipped order therefore completes fine. |
| **`cancelled` is refused from `paid` / `completed`.** | Error: *"Only open orders can be canceled."* Refund such an order instead. |
| **A cancelled / refunded order with a reversal on it is locked.** | Once the order carries a return record or an issued credit number, its status can only toggle between `cancelled` and `refunded`. Any other target is refused: *"The order is locked after a cancellation/refund — its status can no longer be changed."* A plain cancel of a never-committed order has no reversal record and stays reversible. See [[order-status-negative-semantics]]. |
| **Archived order's status cannot change.** | Error: *"Cannot change the status of archived order. Unarchive first."* / *"Статусът на архивирана поръчка не може да бъде променен. Първо разархивирай."* The merchant must unarchive via [[orders-archive]] first. |
| **Some shipping integrations lock fulfillment status.** | Error: *"Моля, генерирайте товарителница за тази поръчка. Смяната на статуса от тук, не е възможен."* — the merchant must trigger the courier's waybill flow ([[orders-shipping-waybill]]) instead of picking `fulfilled` from the dropdown. |
| **Under-authorised order: no status change at all.** | When the order carries a payment authorisation and the **authorised amount is lower than the order total**, every status change from the pill / bulk action / API is refused with *"The order amount is `<total>` and cannot exceed the authorized payment `<amount>`."* This check runs **before** the target status is even looked at, so such an order cannot be `cancelled` from the pill either — the merchant must first edit the order down to the authorised amount. |

### Archived orders are status-locked

An order in the Archived state (`date_archived` populated) returns an error if the merchant tries to change its status. The merchant must first unarchive via [[orders-archive]], then change the status, then optionally re-archive. This protects archival as the canonical "frozen" state for accounting (verify).

## Related

- [[order-status-transitions]] — parent page.
- [[order-status-workflow]] — hub.
- [[orders-archive]] — archive state preventing status changes.
- [[orders-shipping-waybill]] — courier waybill flow that locks direct fulfillment edit.
- [[order-status-negative-semantics]] — the reversal lock that permanently closes a committed cancellation / refund.
- [[order-status-action-gates]] — per-status action availability.

## Open Questions

None.
