---
type: feature
nav_path: "Orders → Order details → History → Action codes"
route_name: admin.orders.history
route_path: /admin/orders/action/history/:order_id
aliases: ["Order history action codes", "History action types", "Order audit action map", "History sub-templates", "Кодове на действия — история"]
tags: [orders, history, audit, action-codes, smarty]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 5
---

> Part of [[orders-history]]. See the hub for the other aspects (timeline UI, record model, synthetic entries, enrichment, acting party, API & triggers).

# Order history — action codes & sub-templates

## Purpose

The catalogue of **action types** the audit log records — both the numeric `action` code stored on each row and the named sub-template that renders the expandable detail panel. This is the reference a support agent uses to decode *"what does this entry mean?"* and *"why does this row show a product name?"*.

## Where to find it

These codes / templates surface inside the History panel on [[orders-details]] — see [[orders-history-timeline-ui]] for the rendering. There is no separate screen; this page documents the underlying taxonomy.

## Aspect pages

- [[orders-history-action-sub-templates]] — the 34 expandable sub-templates and what each one details.

## What the merchant can do here

The merchant reads and (for `action_string` rows) expands entries. They cannot add, edit, or remap action codes — the taxonomy is platform-defined. Apps can register **new** action types (the pick_and_pack app does), which is the only way the catalogue grows; see Business rules.

## Settings & fields

### Action code map (verified — numbered up to 66)

The platform defines numbered action codes covering the full order lifecycle. The highest number in use is **66**; **code 23 is not assigned to anything** (it is the one gap in the sequence), and **code 64 is shared by two actions** (below). Notable ranges (verbatim):

- **1–8:** order add / close / cancel / reopen / open / fulfilled / archive / unarchive
- **9–15:** address changes (change / edit / reposition / add, shipping and billing). Only **10, Order address edited / Редактиран адрес** (a shipping address edit) is written today; billing edits, **Change** and **Add** write nothing. See [[orders-address-edit-side-effects]].
- **12–17:** billing address + customer changes
- **18:** reserved for a confirmation-email-sent entry but never written: the order history does not record that the order confirmation email went out, was refused or failed.
- **19–22:** payment events (paid / refunded / partial refund / voided)
- **24–29:** product CRUD + note edits + fulfillment events
- **30–33:** discount adds / removes (per-product and order-level)
- **34–49:** order status transitions (new / cancelled / abandoned / completed / shipping / pending / voided / timeouted / failed / refunded / chargebacked / paid / disputed / fulfillment-remove / receipt-sent / authorized). **48 (receipt sent) is not stored**: it is built when the history is shown, from the receipt's number and date ([[orders-history-synthetic-entries]]). `abandoned` (36) is listed but never written: `abandoned` is a flag on the order, not a status — see [[order-status-transitions-paths]].
- **50–57:** app + order-level events (ERP send success / error, pick-and-pack, custom status, lock / unlock, modification remove, currency convert)
- **58–63:** the **returns** block, added with the returns feature — return issued (58), return received (59), return credit note (60), return cancelled (61), exchange created (62), return refunded (63). See [[orders-details-returns]] and [[orders-returns]].
- **64:** the order's payment method changed (`order_payment_change`). The same number is also given to **Money refunded to wallet** / **Възстановена сума в портфейл** (`wallet_refunded`, see [[virtual-wallet-order-lifecycle]]). The number is mapped back to the first action that has it, so an expanded **Money refunded to wallet** row opens the payment-change panel: **Payment method change** (Промени метод за плащане) **N/A** (Не е налично), **Changed to** (Променено на) empty. The row's title is only the label, so the refunded amount does not show in the history; the panel made for it (the label with the amount) is never used. The Admin GraphQL API likewise names such an entry's action `order_payment_change`.
- **65:** on a DPD Bulgaria waybill with a COD, the courier's price differs from the charged shipping (`order_shipping_courier_price`): shows both amounts and the waybill number. See [[apps-dpdbulgaria-speedy-waybill-price]].
- **66:** Sameday's return waybill made with the outbound one (`order_return_waybill`): **Създадена товарителница за връщане** / **Return waybill created**, or **Неуспешна товарителница за връщане** / **Return waybill failed** with the courier's answer.

### What is NOT logged

Several things a merchant might look for have **no action code at all**, so they never appear in the timeline:

- **Notify-customer toggle** — flipping the switch is silent, so "who turned emails off?" is unanswerable from the log. See [[orders-notify-customer-toggle]].
- **Waybill generation** on its own — the fulfillment-add entry (code 27) is the closest proxy.
- **Invoice-number generation** and standalone **credit-note creation** — visible only indirectly, via the return entries.

### Expandable sub-templates (34)

A row with an `action_string` expands into the matching sub-template (34 of them — order, address, payment, discount, product-line, fulfilment, return, ERP and app events). The full table, and the note that the lock / unlock codes (54 / 55) have no sub-template, are on [[orders-history-action-sub-templates]].

## Business rules

### Codes 21 + 22 are PAYMENT events, not products (verified — corrects an earlier claim)

The wiki originally documented codes 21 + 22 as *product added / removed*. **Verified:** code **21 = `order_payment_partially_refunded`** and **22 = `order_payment_voided`**. The template special-case that appends a product name to these rows exists because a partial-refund / void can be scoped to a **specific product line** — the template renders that line's product name (from `message_data.order_product.name`) so the merchant immediately sees **which** item was refunded / voided:

> `<message>` : *"Product Name"*

**Product add / remove are codes 24 and 25** respectively — they have **no** name-appending special-case in the template.

### Custom status uses code 53 with a live name lookup

Code **53** (custom status applied) stores the status KEY in `message` and resolves the display name from the merchant's status taxonomy at view time — so renaming or deleting a custom status changes how old entries read. The full live-lookup behaviour is documented in [[orders-history-enrichment]].

### Apps extend the catalogue

Adding a new action type requires adding a sub-template file and setting `action_string` on the row's data. This is an extensible audit-log pattern — apps (e.g., pick_and_pack, ERP connectors via [[apps]]) register their own action types using their app namespace.

### Side effects

None — reading codes is a pure read.

## Related

- [[orders-history]] — hub.
- [[orders-history-timeline-ui]] — how these codes render in the timeline.
- [[orders-history-enrichment]] — code 53 live status-name lookup + action 27 waybill join.
- [[orders-history-record-model]] — where the `action` code is stored.
- [[orders-details-returns]] — the returns surface behind codes 58–63.
- [[orders-notify-customer-toggle]] — an action deliberately NOT logged.
- [[apps]] — apps that register custom action types.
- [[orders-address-edit-side-effects]] — the shipping-address entry (code 10) and what address changes are not logged.

## Open questions

- None.
