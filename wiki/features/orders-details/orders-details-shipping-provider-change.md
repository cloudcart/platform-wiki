---
type: feature
nav_path: "Orders → Details → Shipping → Change provider"
route_name: admin.orders.details
route_path: /admin/orders/details/:order_id
aliases: ["Change provider after waybill", "Change shipping method on order", "Shipping re-quote on provider change", "Methods list with prices in brackets", "Методът за доставка е променен успешно"]
tags: [orders, order-details, shipping, courier, multi-currency, recalculation]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 5
---

> Part of [[orders-details]]. Aspect of [[orders-details-shipping]] (the Shipping row).

# Order details — Changing the shipping provider & shipping amount

## Purpose

What happens when the merchant picks a different provider in the Shipping row's **Change provider** dropdown: the pickup choice it may ask for, the re-quote, totals, address re-keying, payer side, history and webhook.

## Where to find it

Main column of `/admin/orders/details/<order_id>`, below the **Payment** row — the single **Shipping** row. It is hidden entirely for digital-only orders. On a draft order the shipping-method dropdown is there (it is how the courier is chosen for the draft) but the buttons are not; they appear once the draft is committed.

## What the merchant can do here

**Change provider** is the merchant's name for the shipping-method dropdown in the row; it has no label of its own, only the row's label **Shipping** (**Доставка**) and the placeholder **Select** when no method is set. Pick another provider in it while the order is not fulfilled and stock suffices (a fulfilled order needs **Mark as unfulfilled** first — see [[orders-details-shipping]]). A method without a courier integration shows its amount for this order in brackets after its name. Success message: *Shipping provided successfully changed* / *Методът за доставка е променен успешно*.

## Settings & fields

The **Change provider** dropdown is gated by [[settings-shipping]] (installed + enabled couriers for the store).

## Business rules

### Where the amounts are shown

The Shipping row shows no price of its own. The order's shipping price is the **Shipping** row of the totals ([[orders-details-shipping-price]]). When a waybill's price differs from the order's shipping price (the merchant answered **No** to the price-sync question), the order page keeps showing the order's price; the waybill's own price is not shown on it.

### A pickup choice may come first

When the new provider delivers in a way the order's address does not fit, a side panel opens before anything is changed, and the provider is switched only when that panel is saved:

- the new provider is a local-pickup method: its pickup point is chosen;
- the order goes to a courier office: an office of the new courier is chosen (or, when it has none, an address, then a locker);
- the order goes to a locker: a locker of the new courier (or an address, then an office);
- the order goes to an address and the new provider does not deliver to addresses: an office, else a locker.

An address order moved to a courier that delivers to addresses needs no panel.

### An issued invoice is not changed

Changing the provider has no invoice gate: it is offered on an invoiced order too, as long as the order is not fulfilled and stock suffices. It changes the order's shipping line and totals; the invoice keeps its number and date, and the platform's own invoice PDF is generated from the order each time it is opened, so it then shows the new shipping line (see [[orders-invoice]]). A correction of an already-issued invoice is done with a credit note or a return ([[orders-details-returns]]).

### What changing the shipping method actually does

Picking a different provider in the **Change provider** dropdown is not a label swap — in one transaction it:

- **re-quotes** shipping for the new provider (live carrier quote or rate-table lookup) and **recomputes the order totals**;
- **re-keys the shipping address to the new courier's integration** — so office / locker addresses bind to the new courier's network; a previously-chosen office / locker may need re-picking if the new courier doesn't recognise it;
- re-derives the **payer side** for the new provider (see [[order-pipeline-recalculation]]);
- writes a `shippingChange` history entry and fires an **`order.updated`** webhook.

On an order whose **shipping price is locked** (the padlock in the totals), and on any order whose payment is completed, the stored shipping price is kept under the new provider's name: the new provider is still asked for a price, so its error can stop the change, but the amount does not move ([[orders-details-shipping-price]]). **Changing the payer** (sender ↔ receiver) in a waybill form asks the courier for a new price and recomputes the totals; on a locked order the stored shipping price is kept there too. Downstream, switching to a **local-pickup (marketplace)** method re-filters the payment dropdown (Cash on delivery is then hidden) — see [[orders-details-payment]].

## Related

- [[orders-details]] — hub.
- [[orders-details-shipping]] — the Shipping row.
- [[orders-details-shipping-price]] — the shipping price in the totals and its padlock.
- [[order-pipeline-recalculation]] — the recalc lock and payer-side derivation.
- [[orders-details-payment]] — payment dropdown re-filtering for local pickup.
- [[settings-shipping]] — courier catalogue.
- [[shipping]] — shipping integrations + capability flags.

## Open questions

None.
