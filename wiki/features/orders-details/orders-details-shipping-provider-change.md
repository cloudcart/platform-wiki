---
type: feature
nav_path: "Orders → Details → Shipping → Change provider"
route_name: admin.orders.details
route_path: /admin/orders/details/:order_id
aliases: ["Change provider after waybill", "Change shipping method on order", "Shipping re-quote on provider change", "Change side", "Converted shipping amount", "Shipping amount in two currencies"]
tags: [orders, order-details, shipping, courier, multi-currency, recalculation]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 5
---

> Part of [[orders-details]]. Aspect of [[orders-details-shipping]] (the Shipping row).

# Order details — Changing the shipping provider & shipping amount

## Purpose

What happens when the merchant picks a different provider in the Shipping row's **Change provider** dropdown (re-quote, totals, address re-keying, payer side, history, webhook), and why the row can show a converted amount next to the original one.

## Where to find it

Main column of `/admin/orders/details/<order_id>`, below the **Payment** row — the single **Shipping** row. It is hidden entirely for digital-only orders. **A draft order has no shipping (or payment) buttons** — they appear only once the draft is committed.

## What the merchant can do here

Pick another provider in **Change provider** while the order is not fulfilled and stock suffices (a fulfilled order needs **Mark as unfulfilled** first — see [[orders-details-shipping]]).

## Settings & fields

The **Change provider** dropdown is gated by [[settings-shipping]] (installed + enabled couriers for the store).

## Business rules

### Shipping amount display — converted / original (multi-currency)

When the order was placed in a **currency different from the store currency**, or the order's stored total no longer matches the shipping's recorded amount, the Shipping row shows the figure **converted to the store currency** plus the **original total** in the order's currency — rather than a single number. So a EUR order in a BGN store (or an order whose total moved after the shipping amount was recorded) surfaces both the converted/current value and the original. See [[multi-currency-order-snapshot]] for the frozen order-currency amounts. (verify the exact divergence trigger.)

### What changing the shipping method actually does

Picking a different provider in the **Change provider** dropdown is not a label swap — in one transaction it:

- **re-quotes** shipping for the new provider (live carrier quote or rate-table lookup) and **recomputes the order totals**;
- **re-keys the shipping address to the new courier's integration** — so office / locker addresses bind to the new courier's network; a previously-chosen office / locker may need re-picking if the new courier doesn't recognise it;
- re-derives the **payer side** for the new provider (see [[order-pipeline-recalculation]]);
- writes a `shippingChange` history entry and fires an **`order.updated`** webhook.

On a **paid (recalc-locked) order** the shipping price is kept rather than re-quoted (the lock — see [[order-pipeline-recalculation]]), unless the change forces a re-quote. **Changing the payer side** (sender ↔ receiver) **does force a re-quote** — it bypasses the lock, because who-pays-shipping changes the collected amount; it re-syncs the courier and recomputes totals. Downstream, switching to a **local-pickup (marketplace)** method re-filters the payment dropdown (Cash on delivery is then hidden) — see [[orders-details-payment]].

## Related

- [[orders-details]] — hub.
- [[orders-details-shipping]] — the Shipping row.
- [[order-pipeline-recalculation]] — the recalc lock and payer-side derivation.
- [[orders-details-payment]] — payment dropdown re-filtering for local pickup.
- [[multi-currency-order-snapshot]] — the frozen order-currency amounts.
- [[settings-shipping]] — courier catalogue.
- [[shipping]] — shipping integrations + capability flags.

## Open questions

None.
