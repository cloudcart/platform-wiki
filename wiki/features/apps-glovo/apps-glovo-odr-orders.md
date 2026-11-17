---
type: feature
nav_path: "Apps → Glovo → Settings → Additional Settings → API Version → ODR (checkout and order behaviour)"
route_name: apps.glovo.settings
route_path: /admin/shipping/glovo/settings
aliases: ["Glovo ODR orders", "Glovo status updates", "Glovo delivery status on the order", "Glovo cancelled the delivery", "Glovo returned the delivery", "Glovo delivery time at checkout", "Glovo hidden at checkout", "Glovo live price", "Check Glovo delivery at checkout", "Glovo courier notes", "Glovo pickup code", "Glovo cannot cancel this delivery", "Glovo is still processing this delivery", "Доставка за около", "Взета от куриера на Glovo", "Доставена от Glovo", "Glovo отказа доставката", "Glovo върна доставката в обекта", "Инструкции за вземане за куриера", "Инструкции за доставка за куриера", "Glovo не може да откаже тази доставка"]
tags: [apps, shipping, on-demand, glovo, checkout, order-history, waybill]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 7
---

> Part of [[apps-glovo]]. The ODR settings themselves are on [[apps-glovo-odr]].

# Glovo ODR — checkout, courier notes and status updates

## Purpose

What changes for orders once a store runs Glovo on the **ODR** API: how checkout can ask Glovo about the customer's address and price, what the courier is told, how Glovo's delivery status reaches the order by itself, and how cancelling answers.

## Where to find it

- The two checkout switches: **Apps → Glovo → Settings**, **Additional Settings** → **Glovo price source** and **Check Glovo delivery at checkout** (with **API Version** on ODR, [[apps-glovo-odr]]).
- The courier notes: the Glovo waybill form on the order page ([[orders-shipping-waybill]]), and each location's **Pickup instructions for the courier** on the **Stores** tab.
- The status updates: the order's history ([[orders-details-history]]) and the admin alerts.

## What the merchant can do here

- Hide Glovo at checkout for addresses Glovo does not serve, and show its delivery time.
- Charge Glovo's own quoted fee instead of the price list.
- Give the courier pickup and delivery instructions.
- Follow pickup, delivery, cancellation and return on the order without opening Glovo.
- Send an order again after Glovo cancelled it.

## Settings & fields

| Field | Options | Effect |
|---|---|---|
| **Glovo price source** | **Your price list** (default) / **Glovo live price** | Glovo live price charges the fee Glovo quotes for the address and hides Glovo outside its delivery area. |
| **Check Glovo delivery at checkout** | Switch, off by default | Hides Glovo outside its delivery area and shows the delivery time. It does not change the price. |
| **Pickup instructions for the courier** (waybill form, Инструкции за вземане за куриера) | Text | Empty uses the location's saved instructions. |
| **Delivery instructions for the courier** (waybill form, Инструкции за доставка за куриера) | Text | Filled in from the customer's address and note (below). |

## Business rules

### Checkout: delivery check and Glovo live price

With **Check Glovo delivery at checkout** on, or with **Glovo live price**, checkout asks Glovo about the customer's address before showing Glovo:

- **Outside Glovo's delivery area**: Glovo is hidden.
- **Glovo answers**: with the check on, the method shows *"Delivery in about {min}-{max} minutes"* (Доставка за около {min}-{max} минути).
- **Glovo does not answer, or answers with any other error**: Glovo stays available, at the price-list price. An outage never blocks the checkout.
- **Glovo live price**: Glovo's estimated fee replaces the price-list price when it comes in the store's currency and is above zero; otherwise the price list is used. Keep the price list filled in. The fee takes the price-list price's place before the rate card is applied, so the rate card works on it the same way: **Parcel processing Fee** is added to it, and **Minimum Order Value for Free Delivery** makes it free from that order value on ([[apps-glovo]]).

Only addresses with a map position are checked. Answers are remembered for about 5 minutes per address (1 minute after a failure), because checkout recalculates often. The 100-unit range and opening-hours rules of [[apps-glovo]] still apply first.

### What the courier is told

- **Address**: the customer's address as entered (street or quarter, number, post code, city). The map's address line is used only when no street or quarter was entered. The map position goes with it.
- **Delivery notes**: the customer's "Apt, suite" line, then building, entrance, floor and apartment (бл., вх., ет., ап.), the address note and the customer's order note.
- **Pickup notes**: the location's **Pickup instructions for the courier**; when there are none, *"Order #N"*.
- **Pickup code**: the order number, which couriers name at the store to collect the right order.

The order number sent is the internal one, which differs from the displayed number when the store shows hashed order numbers ([[settings-cart-limits-and-decrement]]). The waybill form fills the two instruction fields with these notes; automatic dispatch (**On new order**) sends the same notes.

### Status updates from Glovo

Once Glovo has the store's **Status callback URL** ([[apps-glovo-odr]]), each delivery's progress reaches the order by itself. CloudCart reads the status back from Glovo before changing anything, so a forged or repeated call cannot change an order. A call signed with a wrong secret is refused.

| Glovo status | What the order gets |
|---|---|
| Picked up | History: *"Picked up by the Glovo courier"* (Взета от куриера на Glovo); the shipment's sent date. |
| Delivered | History: *"Delivered by Glovo"* (Доставена от Glovo); the shipment's delivery date. |
| Cancelled by Glovo | History: *"Glovo cancelled the delivery: {reason}"* (Glovo отказа доставката: {reason}), with Glovo's order number. A fulfilled order goes back to **not fulfilled** so it can be sent again, and an admin alert, also by email, says *"Glovo cancelled the delivery of order #N (reason). You can send the order again from the order page."* |
| Returned to the pickup point | History: *"Glovo returned the delivery to the pickup point: {reason}"* (Glovo върна доставката в обекта: {reason}), and an admin alert ([[notification-delivery]]). |

Sending the order to Glovo again starts afresh: the new delivery's updates are applied, whatever the previous one ended with. Updates for a waybill that was already replaced or cancelled are ignored. Without the callback URL at Glovo none of this happens, and the merchant follows the delivery at Glovo.

### Cancelling from the order

A delivery can be cancelled until a courier accepts it. A delivery Glovo had already cancelled counts as cancelled. Otherwise:

| Situation | Message |
|---|---|
| Glovo is still processing the delivery | *"Glovo is still processing this delivery. Try again in a few seconds."* (Glovo все още обработва тази доставка. Опитайте отново след няколко секунди.) |
| A courier has accepted it | *"Glovo cannot cancel this delivery: a courier has already accepted it. Contact Glovo to stop it."* (Glovo не може да откаже тази доставка: куриер вече я е приел. Свържете се с Glovo, за да я спрете.) |

Cancelling uses the API the waybill was booked on, so a waybill made before the switch to ODR is cancelled the old way.

## Related

- [[apps-glovo]] — hub: locations, range, opening hours, price list.
- [[apps-glovo-odr]] — the ODR settings, connection details and outlets.
- [[orders-shipping-waybill]] — the waybill flow on the order page.
- [[orders-details-history]] — where the status entries appear.
- [[notification-delivery]] — admin alerts and their emails.
- [[checkout-step-shipping-method]] — the checkout step where Glovo is shown or hidden.

## Open questions

- None.
