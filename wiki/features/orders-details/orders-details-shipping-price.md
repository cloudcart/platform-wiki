---
type: feature
nav_path: "Orders → Details → Totals → Shipping price and its lock"
route_name: admin.orders.details
route_path: /admin/orders/details/:order_id
aliases: ["Shipping price on a placed order", "Change shipping price on order", "Manual shipping price", "Shipping price lock", "Recalculation lock", "Allow recalculation of shipping price", "Disallow recalculation of shipping price", "Разреши преизчисляване на цената за доставка", "Забрани преизчисляване на цената за доставка", "Цената за доставка на поръчката е заключена", "Цената за доставка на поръчката е отключена", "Платец"]
tags: [orders, order-details, shipping, totals, recalculation, lock]
plan_gates: []
created: 2026-11-18
updated: 2026-11-18
source_count: 6
---

> Part of [[orders-details]]. Aspect of [[orders-details-shipping]] (the Shipping row).

# Order details — the shipping price of a placed order and its lock

## Purpose

Where the shipping price of a placed order is shown, what can change it, how the padlock next to it keeps it, and what the page does not offer: a field to type a shipping amount, or a "Recalculate shipping" button.

## Where to find it

`/admin/orders/details/<order_id>` → the totals under the products table → the row **Shipping: <method name>** (**Доставка:**). Under it, in small print: **Weight** (**Тегло**) and, when known, **Payer** (**Платец**). The padlock sits right after the shipping amount.

## What the merchant can do here

- Read the shipping price, the delivery service, the weight and who pays the courier.
- Click the padlock to keep the current shipping price, or to let it be recalculated again.

## What the merchant cannot do here

- **Type a shipping amount.** No screen of a placed order has a field for the shipping price: not the totals, not the Shipping row, not the manual dispatch form (it holds the dispatch date, delivery date, tracking number and tracking link), not a courier's waybill form. To reach a wanted amount: pick, in **Change provider**, a shipping method whose own rate is that amount (methods without a courier integration show their amount in brackets in the list), or leave the shipping as it is and correct the total with **Add order discount** ([[orders-details-products-line-actions]]) or a line price ([[orders-products-edit]]).
- **Press "Recalculate shipping".** The order page has no such button. The price is recalculated by the actions below, on their own.

## Settings & fields

| Control | Label (EN / BG) | What it does |
|---|---|---|
| Closed red padlock | tooltip *Allow recalculation of shipping price* / *Разреши преизчисляване на цената за доставка* | The price is locked. A click unlocks it. |
| Open green padlock | tooltip *Disallow recalculation of shipping price* / *Забрани преизчисляване на цената за доставка* | The price is not locked. A click locks it. |

The click acts at once, with no confirmation, and the totals reload. The order history gets *The shipping price of the order is locked* / *Цената за доставка на поръчката е заключена*, or *Order shipping price unlocked* / *Цената за доставка на поръчката е отключена* ([[orders-details-history]]).

**Default.** Closed once the order's payment is completed; open before that. Either state can be switched by hand. Closing it on an order not yet paid keeps that order's shipping price. Opening it on an order whose payment is completed does not bring recalculation back: such an order keeps its shipping price through every action below, padlock open or closed.

## Business rules

### What recalculates the shipping price

On an order whose payment is not completed and whose padlock is open, each of these asks for a new price (a live courier quote, or the method's own rates) and replaces the shipping line without asking:

- adding, editing or removing a product line ([[orders-products-courier-requote]]);
- **Change provider** in the Shipping row ([[orders-details-shipping-provider-change]]);
- editing the shipping address with the pencil, or changing the courier office or locker ([[orders-details-addresses]]);
- changing the payment method ([[order-pipeline-recalculation-payment-method]]);
- changing the payer in a courier's waybill form ([[waybill-payer-side]]).

### What the lock keeps, and what it does not

With the padlock closed, or the payment completed, the same actions keep the stored shipping price and its VAT part exactly as they are, also when the provider, the address or the payer changes. The courier is still asked for a price, so a courier error can still stop the action.

The lock covers the shipping price only. Lines, discounts, fees, VAT and the order total are still recomputed on every edit.

### The one thing that replaces a locked price

When a courier waybill is generated on an order that is not paid or completed, the form asks **Do you want to sync the prices?** (**Искаш ли да синхронизираш цените?**). **Yes** replaces the order's shipping price with the waybill's price, even with the padlock closed; each courier has its own conditions for it. Econt: [[econt-waybill-save]]; Sameday: [[apps-sameday-waybill-price]]. On a paid or completed order the question is not asked.

### "Recalculate" inside a waybill form

The waybill forms of most couriers (not Econt's) have a **Recalculate** (**Рекалкулирай**) button. It asks the courier again for the price of the shipment as the form now describes it (service, weight, options). It is part of preparing the waybill, not a way to set the order's shipping price.

## Related

- [[orders-details]] — hub.
- [[orders-details-shipping]] — the Shipping row.
- [[order-pipeline-recalculation]] — what an order edit recomputes and what stays.
- [[shipping-calc-persistence]] — how the price chosen at checkout reaches the order.
- [[orders-details-actions]] — the other controls around the totals.

## Open questions

None.
