---
type: feature
nav_path: "Orders → Order details → History → Action codes → Sub-templates"
route_name: admin.orders.history
route_path: /admin/orders/action/history/:order_id
aliases: ["History sub-templates", "Expandable history entry", "Order history entry details", "History action_string templates", "Кодове на действия — история"]
tags: [orders, history, audit, action-codes, smarty]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 5
---

> Part of [[orders-history]]. Aspect of [[orders-history-action-codes]] (the numbered action-code map).

# Order history — expandable sub-templates

## Purpose

The list of named sub-templates that render the expandable detail panel of an order-history row — what each one shows when the merchant expands the entry. The numeric action codes these rows carry are on [[orders-history-action-codes]].

## Where to find it

Inside the History panel on [[orders-details]] — expand an entry. See [[orders-history-timeline-ui]] for the rendering. There is no separate screen; this page documents the underlying taxonomy.

## What the merchant can do here

The merchant reads and (for `action_string` rows) expands entries. They cannot add, edit, or remap the templates — the taxonomy is platform-defined.

## Settings & fields

### Expandable sub-templates (34)

When a row has an `action_string`, the expanded body renders the matching sub-template (`history/<action_string>.tpl`):

| Action sub-template | What it details |
|---|---|
| `order_add` | Initial order creation. |
| `order_address_add` / `order_address_add_shipping` / `order_address_change` | Address added / swapped (no current flow writes these rows). |
| `order_address_edit` | Shipping address: old → new, only the filled fields; plus **Общо / Total: before → after** when the change moved the order total. |
| `order_payment_change` | Payment method: old method and amount → new method and amount. |
| `order_shipping_courier_price` | DPD COD waybill: charged shipping vs the courier's price. |
| `order_return_waybill` | Return waybill number and code, or the courier's refusal, with the logged request and response. |
| `wallet_refunded` | The amount returned to the customer's wallet. |
| `order_address_reposition` | Address geo-coordinate change. |
| `order_currency_convert` | Currency conversion event (BGN→EUR, etc.). |
| `order_customer_edit` | Customer info changed on the order. |
| `order_discount_add` / `order_discount_remove` | Order-level discount changes. |
| `order_fulfillment_add` | A fulfillment was generated. |
| `order_notes_edit` | Note text changed. |
| `order_payment_paid` | Payment marked as paid (amount, status, date). |
| `order_product_added` / `order_product_edit` / `order_product_removed` | Product line changes. |
| `order_product_discount_add` / `order_product_discount_remove` | Line-level discount changes. |
| `order_product_modification_remove` | Line modification removed. |
| `order_receipt_sent` | Receipt sent to customer. |
| `order_shipping_change` | Shipping provider changed. |
| `pick_and_pack` | Pick-and-pack app event. |
| `return_issued` / `return_received` / `return_credit_note` / `return_cancelled` / `return_refunded` | The stages of an order return — see [[orders-details-returns]]. |
| `exchange_created` | A return was settled as an exchange; links to the replacement order. |
| `send_erp_error` / `send_erp_success` | ERP integration dispatch result. |

Note that the lock / unlock codes (54 / 55) have **no** sub-template — they render as a plain line with no expandable detail.

## Business rules

- Apps extend the catalogue by adding their own sub-template and action type — see [[orders-history-action-codes]].

## Related

- [[orders-history]] — hub.
- [[orders-history-action-codes]] — the numbered action-code map.
- [[orders-history-timeline-ui]] — how these entries render in the timeline.
- [[orders-history-enrichment]] — live lookups behind some entries.
- [[orders-address-edit-history-webhook]] — the shipping-address entry and what address changes are not logged.
- [[orders-details-returns]] — the returns stages behind the `return_*` templates.
- [[virtual-wallet-order-lifecycle]] — the wallet refund entry.

## Open questions

- None.
