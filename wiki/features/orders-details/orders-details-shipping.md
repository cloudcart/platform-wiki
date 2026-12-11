---
type: feature
nav_path: "Orders → Details → Shipping"
route_name: admin.orders.details
route_path: /admin/orders/details/:order_id
aliases: ["Order shipping row", "Shipping action row", "Order fulfillment row", "Waybill", "Generate waybill", "Fulfill products", "Подготви за изпращане", "Mark as unfulfilled", "Маркирай като неизпратена", "Change provider after waybill", "Print label", "Shipping Hours expected delivery", "Доставка"]
tags: [orders, order-details, shipping, fulfillment, waybill, courier]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 5
---

> Part of [[orders-details]]. See the hub for the other aspects (header, products, addresses, payment, history, actions, known issues).

# Order details — Shipping + Fulfillment

## Purpose

The **Shipping action row** in the main column of the order details page — surfaces the shipping provider, the **Fulfill products** button that generates the waybill (or, for a shipping method without a courier integration, records the dispatch manually), the **Print** action for the printed label, **Mark as unfulfilled**, the tracking number, the per-line fulfilment badges, and the expected-delivery picker (for the Shipping Hours app). Courier-specific app rows (Glovo shop, Store Locations geo-zone) layer additional read-only metadata here.

The full waybill flow + per-courier field catalogue is on [[orders-shipping-waybill]].

## Where to find it

Main column of `/admin/orders/details/<order_id>`, below the **Payment** row. It is hidden entirely for digital-only orders, and replaced by a warning when the shipping address is incomplete (wording and what counts as incomplete: [[orders-details-shipping-fulfill]]). On a draft order the shipping-method dropdown is there (it is how the courier is chosen for the draft) but the buttons are not; they appear once the draft is committed.

## Aspect pages

- [[orders-details-shipping-fulfill]] — the **Fulfill products** button: when it shows, the courier vs manual flow, the BGN→EUR waybill error, what hides it.
- [[orders-details-shipping-fulfilment-state]] — per-line fulfilment badges, the popover, how cancellation and fulfilment affect the status badge and **Mark as completed**.
- [[orders-details-shipping-provider-change]] — what **Change provider** does to quote, totals, address and payer side.
- [[orders-details-shipping-price]] — where the shipping price is shown, what recalculates it, the padlock that keeps it; no field to type a shipping amount and no "Recalculate shipping" button.

## What the merchant can do here

### Shipping row — there is only ONE row

There is no separate "Fulfillment row". Everything to do with dispatch lives in the single **Shipping** row:

- Shipping provider icon + name, and a **Change provider** dropdown while the order is not fulfilled and stock suffices; a fulfilled order shows the provider name read-only, so **Mark as unfulfilled** comes first.
- **Fulfill products** (**Подготви за изпращане**) primary button — for a courier with an integration, creates the courier waybill; for any other shipping method, opens a form to record the dispatch date, delivery date, tracking number and an optional tracking link, and saving it marks the order fulfilled.
- **Print** — the label PDF, shown once a waybill exists and the order is fulfilled.
- **Mark as unfulfilled** (**Маркирай като неизпратена**) — the un-fulfil path (see below), shown only once the order IS fulfilled.
- For Econt, a yellow box **"Съобщение от Еконт: …"** with the warning Econt returned with the waybill ([[econt-waybill-save]]).
- The row itself has no payer or insurance button and does not show the order's shipping price. The payer (**Платец**) is changed inside the courier's waybill form ([[waybill-payer-side]]), insurance is a field of a courier's waybill form (the manual dispatch form has none), and the shipping price is in the totals ([[orders-details-shipping-price]]).
- Tracking number (plus the return waybill number, when one exists).
- Situational messages instead of the button: out-of-stock, outstanding card authorisation, or an open return (see below).

Per-line fulfilment state is shown as a **badge on each line of the products table**, not as a separate row — see Business rules.

### Mark as unfulfilled — the only un-fulfil path

Once the order is fulfilled, a red **Mark as unfulfilled** button appears in the Shipping row. It is the only un-fulfil button — there is no bulk equivalent on the [[orders]] list; for a shipping method without a courier integration the order's status menu also offers **Not fulfilled**, and a fulfilled order moved to a negative status is reset automatically (see Business rules). It fires **immediately, with no confirmation dialog**. It drops the fulfillment record, returns the order to `not_fulfilled` and asks the courier to cancel the stored waybill; a failed cancellation is not reported ([[waybill-remove-void]]). It does **not** re-open line-item editing on an invoiced order — that block keys on the invoice, not on fulfilment ([[orders-details-known-issues]]).

### Fulfill products and the EUR waybill

**Fulfill products** shows only when stock suffices, the order is not fulfilled, the status allows a waybill, no return is pending and no authorisation blocks it. With a courier integration it runs the courier's waybill flow; without one it opens the manual dispatch form. A BGN order hits a hard error with courier waybills after 01.01.2026. Detail on [[orders-details-shipping-fulfill]].

### Shipping-Hours expected-delivery panel

Visible only when the **Shipping Hours** app is installed AND the order has delivery dates AND `status_fulfillment != 'fulfilled'`. Triggered by the pencil icon next to the expected-delivery section in the Totals box. Opens a side-panel (medium) that lets the merchant pick a specific delivery date + time window. Route: `sitecp.order.shipping_hours.list`.

### Courier-specific app rows

When specific apps are installed and active, additional read-only or read-and-action rows appear:

| App | Row / Action |
|---|---|
| **Glovo** | Shipping row → **Location:** (Локация:) followed by the Glovo shop that fulfils this order (read-only, uses `glovo_shop_info` meta). |
| **Store Locations** | Shipping row → geo-zone label (read-only — uses `geo_zone_name` meta). |

## Settings & fields

The Shipping row reads from the order's shipping snapshot (provider + waybill tracking number + per-courier metadata). **Print** shows once the order has a label to print.

The **Change provider** dropdown is gated by [[settings-shipping]] (installed + enabled couriers for the store).

## Business rules

- What hides **Fulfill products** (an open return, insufficient stock, an outstanding authorisation) — [[orders-details-shipping-fulfill]].
- Per-line fulfilment badges, the read-only popover, cancellation reversing fulfilment, the **Fulfilled** badge and **Mark as completed** — [[orders-details-shipping-fulfilment-state]].
- What changing the shipping method does — [[orders-details-shipping-provider-change]].
- What recalculates the shipping price and what the padlock keeps — [[orders-details-shipping-price]].

### Waybill side effects

A successful waybill stores the courier's number and marks the order fulfilled; a failure shows the courier's error and leaves it not fulfilled. Per courier: [[orders-shipping-waybill]].

## Related

- [[orders-details]] — hub.
- [[orders-shipping-waybill]] — canonical waybill flow + per-courier field catalogue.
- [[orders-payment-capture]] — capture-authorisation flow (gates Fulfill products when the payment is in `authorized` state).
- [[shipping]] — shipping integrations + capability flags.
- [[settings-shipping]] — courier catalogue.
- [[apps-econt]] / [[apps-dpdbulgaria-speedy|Speedy]] / [[apps-eushipment]] / [[apps-boxnow]] / [[apps-sameday]] — major couriers.
- [[apps-shipping-hours]] — expected-delivery date / time picker.
- [[apps-store-locations]] — geo-zone label on the row.
- [[apps-glovo]] — Glovo shop label on the row.
- [[orders-details-returns]] — the open-return block on Fulfill products.
- [[orders-details-header]] — the "Fulfilled" status badge.
- [[fulfillment-and-warehouse]] — the fulfilment model + apps that do per-line dispatch.

## Open questions

None.
