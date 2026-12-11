---
type: feature
nav_path: "Orders → Details → Shipping → Fulfill products"
route_name: admin.orders.details
route_path: /admin/orders/details/:order_id
aliases: ["Fulfill products", "Подготви за изпращане", "Generate waybill", "Why can't I generate the waybill", "Fulfill products button missing", "BGN waybill error", "Waybill EUR hard-error"]
tags: [orders, order-details, shipping, fulfillment, waybill, eur-conversion]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 5
---

> Part of [[orders-details]]. Aspect of [[orders-details-shipping]] (the Shipping row).

# Order details — Fulfill products & waybill

## Purpose

The **Fulfill products** button in the order's Shipping row: the conditions under which it is shown, what it does for a courier with an integration versus any other shipping method, the hard error for BGN orders after 01.01.2026, and the three situations that hide it.

## Where to find it

Main column of `/admin/orders/details/<order_id>`, below the **Payment** row — the single **Shipping** row. It is hidden entirely for digital-only orders. On a draft order the row shows the shipping-method dropdown but no **Fulfill products** button; the button appears once the draft is committed.

## What the merchant can do here

### Fulfill products / waybill flow

The **Fulfill products** button is visible when ALL of the following are true:

- `quantity_enough` (stock is sufficient).
- The order is not already fulfilled.
- `allow_make_waybill_by_status` — the order status is `pending`, `paid`, `authorized` or one of the merchant's custom statuses. `completed` and the negative statuses (cancelled, refunded, voided, failed, timeouted, chargebacked, disputed) never show the button. A custom status replaces the order's status, so an order moved to a custom status such as "Ready to ship" still gets the button.
- The order has **no pending return** (see below).
- Payment authorisation isn't blocking.

For a shipping method without a courier integration, clicking opens the manual **Fulfill products** form instead — **Fulfillment** (dispatch date, *Дата на изпращане*), **Delivery date** (*Дата на доставка*), **Tracking #** (*Номер товарителница*) and **Optional tracking URL**; no waybill is created, and saving records the fulfilment and marks the order fulfilled. In the Admin GraphQL API the two paths are separate operations: `createShippingWaybill` creates the courier waybill, `fulfillOrder` records the manual fulfilment and refuses what this button refuses ([[orders-status-change-admin-graphql]]).

For a courier with an integration, clicking opens that courier's waybill flow, which either:

- Generates the waybill silently + shows a **Print** button + tracking number, OR
- Opens an inline panel asking for waybill-specific fields (parcel count, weight, COD amount, insurance — varies per courier).

Full per-courier field catalogue: [[orders-shipping-waybill]].

A courier waybill fills the fulfilment's dates from the courier's reply: the dispatch date is the waybill's shipment date, and the **Delivery date** is the expected delivery date the courier returns with the waybill. Econt and DPD Bulgaria (Speedy) both return one; a courier that returns none leaves the delivery date empty. This is the date the order emails' `{$delivery_date}` and the order print show.

### EUR-variant waybill (Bulgarian BGN→EUR transition)

The Bulgarian BGN→EUR transition routes orders in `BGN` currency through `admin.eur.waybill` instead of the standard route. This route is hard-coded to throw an error *"Orders in BGN cannot be shipped after 01.01.2026. Please convert the order to EUR."*

This applies only to couriers with an integration: for a BGN order, **Fulfill products** leads to this error instead of the courier's waybill flow. The manual **Fulfill products** form (shipping methods without a courier integration) is not blocked for BGN orders. The conversion itself is done via the **Convert to EUR** sidebar button (see [[orders-details-actions]]).

## Settings & fields

The button has no settings of its own; the full per-courier waybill field catalogue is on [[orders-shipping-waybill]].

## Business rules

### An OPEN RETURN replaces the Fulfill-products button

The most common *"why can't I generate the waybill?"* cause after out-of-stock. If the order has **any return still in `pending`**, the button is not rendered at all — in its place sits a yellow warning telling the merchant to complete or cancel the open returns first (otherwise the fiscal receipt and the cash-on-delivery amount would be wrong). One pending return is enough; `returned` / `cancelled` returns never block. Resolve it from the **Returns & exchanges** box in the sidebar and the button comes back on its own — see [[orders-details-returns]].

### Incomplete shipping address replaces the whole row

When the order's shipping address is incomplete, the Shipping row (provider, button and all) is replaced by a yellow warning: *"You have to fill in the shipping address in order to be able to prepare this order for shipment"* (*"Преди да подготвите тази поръчката за изпращане, е нужно да въведете адрес за доставка или да проверите дали адреса е точен и пълен"*). For a Fast order the text says the order came through the Quick Order app and the administrator must enter a delivery address. An address counts as incomplete when:

- an office or locker address has no country or no city;
- a marketplace pickup has no marketplace name;
- any other address lacks the country or the city (or the state, where the country requires one), or has no house locator — no street number, no block (also read from the additional-information line, e.g. "бл. 224") and no number at the end of the street line.

Editing the address ([[orders-details-addresses]]) brings the row back.

### Fulfill products hidden when stock is insufficient

If `quantity_enough` returns false (i.e., the order's line items exceed current stock), the button is hidden and an out-of-stock message is shown instead. The merchant cannot generate a waybill for an order whose stock would go negative on decrement — see [[inventory-oversell]] for the clamping rule.

### Fulfill products hidden when authorization is outstanding

If the payment is in `authorized` state (capture hold) and the gateway requires capture-before-fulfilment, the button is hidden until the merchant captures the authorisation via [[orders-payment-capture]].

## Related

- [[orders-details]] — hub.
- [[orders-details-shipping]] — the Shipping row.
- [[orders-shipping-waybill]] — canonical waybill flow + per-courier field catalogue.
- [[orders-status-change-admin-graphql]] — `createShippingWaybill` vs `fulfillOrder`.
- [[orders-details-actions]] — Convert-to-EUR sidebar button (used before BGN waybill).
- [[orders-details-returns]] — the open-return block on Fulfill products.
- [[inventory-oversell]] — why `quantity_enough` gates the Fulfill-products button.
- [[orders-payment-capture]] — capture-authorisation flow (gates Fulfill products when the payment is in `authorized` state).

## Open questions

None.
