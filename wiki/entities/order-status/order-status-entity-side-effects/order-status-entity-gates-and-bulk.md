---
type: entity
nav_path: "Entity → Order Status → Side-effects → Hard gates & bulk changes"
aliases: ["Hard gates", "Status change refused", "Only open orders can be canceled", "Cannot change status of archived order", "Bulk status change", "Bulk complete sends emails", "Масова смяна на статус", "Статусът на архивирана поръчка не може да бъде променен"]
tags: [entity, orders, statuses, gates, bulk]
created: 2026-11-17
updated: 2026-11-17
source_count: 3
---

> Part of [[order-status]] — split from [[order-status-entity-side-effects]], which keeps the cascade order, per-order notification suppression, stock timing and the `manual` marker.

# Order Status — Hard gates & bulk changes

## Identity

The transitions the platform refuses outright, with the exact error each shows, and how bulk status changes behave: `completed` is the only bulk status in the UI, the batch is all-or-nothing, and bulk-completing N orders can send N customer emails.

## Aliases

- **Hard gates** — transitions the platform rejects with an error message.
- **Bulk status change** — the [[orders]] list action.

## Key Attributes

### Hard gates the platform enforces

| Rule | Effect |
|------|--------|
| **Archived order's status cannot change.** | Error: *"Статусът на архивирана поръчка не може да бъде променен. Първо разархивирай."* / *"The status of an archived order cannot be changed. Unarchive first."* The merchant must unarchive via [[orders-archive]] first. |
| **Some shipping integrations lock fulfillment status.** | Error: *"Моля, генерирайте товарителница за тази поръчка. Смяната на статуса от тук, не е възможен."* — the merchant must trigger the courier's waybill flow ([[orders-shipping-waybill]]) instead of editing fulfillment directly. |
| **`completed` needs `paid` OR `fulfilled`.** | Refused only when the order is neither. Error: *"Only paid and/or fulfilled orders can be marked as Completed"*. A `paid` but unshipped order completes fine. |
| **`cancelled` refused from `paid` / `completed`.** | Error: *"Only open orders can be canceled."* Refund the order instead. |
| **Reversal lock.** | A cancelled / refunded order carrying a return record or an issued credit number can only toggle between `cancelled` and `refunded`. Error: *"The order is locked after a cancellation/refund — its status can no longer be changed."* |
| **Under-authorised order: no status change at all.** | When the payment authorisation is smaller than the order total, every status change is refused with *"The order amount is `<total>` and cannot exceed the authorized payment `<amount>`."* The check runs BEFORE the target status is looked at, so such an order cannot even be cancelled from the pill. |
| **Draft orders can ONLY transition to Cancelled** via the dropdown — other statuses require the merchant to "Create order" first. | |

### Bulk status change is currently `completed` only

The [[orders]] list bulk action only exposes **Mark as completed** as a bulk status change. For other bulk transitions (bulk-cancel, bulk-refund, bulk-mark-paid), the merchant must per-order each one via [[orders-details]]. The endpoint behind the bulk action validates the requested status against the same merchant-pickable set the dropdown offers — the 5 gateway-driven statuses are rejected as invalid. Bulk operations process inside a DB transaction with fail-fast behavior: if ANY order fails, the whole transaction aborts and NONE are updated.

### Bulk-completing N orders fires N customer emails

A common gotcha: bulk-completing 100 orders may send 100 emails. There is no per-status notification toggle to switch off — the mitigations are to flip `notify_customer = no` on the selected orders first, or to deactivate the status-change email template in [[marketing-omnichannel-mails-list]] for the duration.

## Where it appears

- [[orders]] — the bulk action.
- [[orders-details]] — per-order status changes.
- [[orders-archive]] — unarchive before a status change.
- [[orders-shipping-waybill]] — the courier waybill flow.
- [[marketing-omnichannel-mails-list]] — the status-change email template.

## Related

- [[order-status-entity-side-effects]] — the side-effect cascade.
- [[order-status]] — hub.
- [[order-status-transitions]] — concept page on transitions and enforced rules.
- [[order-status-entity-auto-transitions]] — the automatic transitions.

## Open Questions

None.
