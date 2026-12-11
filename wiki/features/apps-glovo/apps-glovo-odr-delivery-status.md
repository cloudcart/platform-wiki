---
type: feature
nav_path: "Apps → Glovo → Settings → Additional Settings → API Version → ODR (delivery status on the order)"
route_name: apps.glovo.settings
route_path: /admin/shipping/glovo/settings
aliases: ["Glovo status updates", "Glovo delivery status on the order", "Glovo tracking link", "Glovo cancelled the delivery", "Glovo returned the delivery", "A Glovo courier accepted the delivery", "The Glovo courier is near the pickup point", "Mark the order as completed when Glovo delivers it", "Mark cash on delivery orders as paid when Glovo delivers them", "Куриер на Glovo прие доставката", "Куриерът на Glovo е близо до обекта", "Взета от куриера на Glovo", "Доставена от Glovo", "Glovo отказа доставката", "Glovo върна доставката в обекта"]
tags: [apps, shipping, on-demand, glovo, order-history, tracking, order-status]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 4
---

> Part of [[apps-glovo]]. The ODR settings are on [[apps-glovo-odr]]; checkout and cancelling on [[apps-glovo-odr-orders]].

# Glovo ODR — delivery status, tracking link and delivered orders

## Purpose

On the **ODR** API, Glovo reports each delivery's progress to the store by itself. This page covers what the order gets from those reports: history lines, dates, the tracking link, what happens when Glovo cancels or returns a delivery, and the two switches that let a Glovo delivery mark the order paid and completed.

## Where to find it

- The switches: **Apps → Glovo → Settings** (`/admin/shipping/glovo/settings`), **Additional Settings**, shown with **API Version** on ODR.
- The reports: the order's history ([[orders-details-history]]), its shipment and the admin alerts.

## What the merchant can do here

- Follow acceptance, pickup, delivery, cancellation and return on the order without opening Glovo.
- Give the customer Glovo's own tracking link.
- Let a delivery mark a cash-on-delivery order paid and a paid order completed.
- Send an order again after Glovo cancelled it.

## Settings & fields

| Field | Key | Default |
|---|---|---|
| **Mark the order as completed when Glovo delivers it** | `complete_on_delivery` | Off |
| **Mark cash on delivery orders as paid when Glovo delivers them** | `cod_paid_on_delivery` | Off; a **Paid service** that uses the plan's payment-sync allowance |

Glovo reports deliveries only on ODR, so the switches are shown only with ODR selected.

## Business rules

### The reports need the callback URL

Once Glovo has the store's **Status callback URL** ([[apps-glovo-odr]]), each delivery's progress reaches the order by itself. While a courier is on the way Glovo repeats its status often; repeats change nothing, and each status is applied once. Without the callback URL at Glovo none of this happens, and the merchant follows the delivery at Glovo.

### What the order gets

| Glovo status | What the order gets |
|---|---|
| Courier accepted | History: *"A Glovo courier accepted the delivery: {name, phone}"* (Куриер на Glovo прие доставката: …), once per Glovo order. |
| Courier near the pickup point | History: *"The Glovo courier is near the pickup point"* (Куриерът на Glovo е близо до обекта), once per Glovo order. |
| Picked up | History: *"Picked up by the Glovo courier"* (Взета от куриера на Glovo); the shipment's sent date. |
| Delivered | History: *"Delivered by Glovo"* (Доставена от Glovo); the shipment's delivery date; then the delivered-order switches (below). |
| Cancelled by Glovo | History: *"Glovo cancelled the delivery: {reason}"* (Glovo отказа доставката: {reason}), with Glovo's order number. A fulfilled order goes back to **not fulfilled** so it can be sent again, and an admin alert, also by email, says *"Glovo cancelled the delivery of order #N (reason). You can send the order again from the order page."* |
| Returned to the pickup point | History: *"Glovo returned the delivery to the pickup point: {reason}"* (Glovo върна доставката в обекта: {reason}), and an admin alert ([[notification-delivery]]). |

Sending the order to Glovo again starts afresh: the new delivery's updates are applied, and its courier gets its own history lines, whatever the previous delivery ended with. Updates for a waybill that was already replaced or cancelled are ignored.

### Tracking link

Glovo gives its tracking link only after the delivery is created, so CloudCart saves it on the shipment from Glovo's first report that carries it. The customer's tracking link then opens Glovo's own page, unless the Glovo app is set to CloudCart's own tracking page (a value with no field on the settings screen, [[apps-glovo]]).

### Delivered orders

When Glovo reports the delivery delivered:

- with **Mark cash on delivery orders as paid when Glovo delivers them** on, a pending cash-on-delivery order gets its payment completed and becomes paid, within the plan's payment-sync allowance;
- with **Mark the order as completed when Glovo delivers it** on, a paid order (including one just marked paid) becomes completed.

Full rules, shared with Wolt and GLS: [[shipping-provider-mech-delivered-order]].

## Related

- [[apps-glovo]] — hub.
- [[shipping-provider-mech-delivered-order]] — the delivered-order switches.
- [[orders-details-history]] — where the entries appear.
- [[notification-delivery]] — admin alerts and their emails.

## Open questions

- None.
