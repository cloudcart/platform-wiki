---
type: feature
nav_path: "Orders → Order details → Address → Side effects on save → History, reloads & webhook"
route_name: admin.orders.address.shipping.update
route_path: /admin/orders/address/{shipping|billing}/{order_id}/update
aliases: ["Address history actions", "Order address edited history entry", "Редактиран адрес", "order.updated webhook on address edit", "Address edit API access", "Address panel reload"]
tags: [orders, address, side-effects, history, webhook, api]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 6
---

> Part of [[orders-address-edit]]. Aspect of [[orders-address-edit-side-effects]] (tax + shipping re-quote, courier validation, waybill pitfall, paid amount).

# Order address — history entry, panel reloads & webhook

## Purpose

After an address Save, besides recalculating tax and shipping, the platform records and broadcasts the change: it writes a history entry (for shipping-address edits only), reloads the affected panels in place, and fires the `order.updated` webhook. This page covers those records and notifications, and why address mutation is admin-only.

## Where to find it

Side effects happen on the POST submission of any of the address routes — see [[orders-address-edit-flows]] for the full route table. The merchant sees them as a new entry in [[orders-history]] (shipping address only), the refreshed sidebar address card and summary in [[orders-details]], and a real-time `order.updated` webhook to any receiver subscribed per [[settings-hooks]].

## What the merchant can do here

Nothing extra — the cascade is automatic on Save. To see what changed, the merchant expands the address entry in [[orders-history]].

## Settings & fields

This page has no field inputs of its own. [[settings-hooks]] holds the receivers for the `order.updated` webhook.

## Business rules

### History entry — shipping address edits only

A change to the **shipping** address writes one entry in [[orders-history]]: **Order address edited** / **Редактиран адрес** (code 10). It is written when the merchant:

- edits the shipping address in place (**Edit**);
- switches the delivery to a courier office or locker, or picks another pickup point (the courier's office / locker picker, also when changing the shipping method to one that needs a point);
- changes the shipping address through the Admin GraphQL API.

Expanding the entry shows the **old address → new address** (only the filled fields: street, city, postcode, country, phone, names, company, VAT number) and, when the edit changed the order total, a line **Общо / Total: old total → new total**. That line shows the price effect of an address that moves the order into or out of a VAT zone. No entry is written when nothing changed. When the shipping line is re-quoted, its own shipping-change entry is written as well.

**Not logged:** a billing-address edit, picking another saved customer address with **Change**, and adding an address to an order that had none. The other address codes (9, 11–15) are in the catalogue, but no current flow writes them ([[orders-history-action-codes]]). Until 2026-11-09 a shipping address edit left only the shipping-change entry, often showing the same courier and price, so older orders have no address entry.

### AJAX panel reloads after save

The platform triggers a chain of `cc.ajax.reload` calls on success:

- `#order_preview` — the side-panel preview.
- `#order_{shipping|billing}_address` — the address card itself.
- `#order_summary` — the products + totals table (in case taxes / shipping cost changed).
- `#order_history` — the timeline picks up the new entry.

The merchant sees the side panel close and the underlying sidebar / summary refresh in place, without a full-page reload.

### `order.updated` webhook fires

Every address save fires the `order.updated` webhook to any subscribed receiver per [[settings-hooks]]. The webhook payload is the full updated order resource — receivers should be idempotent because address edits can fire multiple updates in quick succession (Edit → Office → Edit again, etc.). Receivers integrating with ERP / WMS should match on the order's ID and overwrite, not append.

### Programmatic access — read-only API, admin-only mutation

Order addresses are exposed as the **read-only** [[api-order-shipping-address]] and [[api-order-billing-address]] resources on JSON-API v2. Address mutation (Add / Edit / Change / Office / Locker) is admin-panel-only — the API does NOT expose endpoints to edit addresses, swap saved addresses, or pick courier offices / lockers. All the rich side-effect behaviour above (tax + shipping re-quote, courier validation, propagation, history entry, webhook fire) lives in admin code only. The platform requires these flows to run through validated admin paths so that tax, shipping, courier-mapping, and customer-profile invariants hold. See [[json-api-v2]] for the read-vs-mutate principle.

## Related

- [[orders-address-edit]] — hub.
- [[orders-address-edit-side-effects]] — the rest of the save cascade (tax + shipping re-quote, validation, waybill, paid amount).
- [[orders-address-edit-flows]] — which route triggers each side-effect chain.
- [[orders-history]] — the history list where the action codes show up.
- [[orders-history-action-codes]] — the address codes (9–15) in the catalogue.
- [[settings-hooks]] — `order.updated` webhook receivers.
- [[api-order-shipping-address]] — read-only API resource.
- [[api-order-billing-address]] — read-only API resource.
- [[json-api-v2]] — API overview.

## Open questions

- **Verify** the exact action code for `order_address_add_billing` — likely a code between 11 and 15 paired with action 15 for shipping.
- **Verify** — does the `order.updated` webhook fire on a Change operation where no underlying field changed (customer picked the same saved address)? Likely yes (the platform fires unconditionally), but worth confirming.
