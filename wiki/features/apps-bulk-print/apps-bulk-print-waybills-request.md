---
type: feature
nav_path: "Orders → Enable Bulk print → Waybills print"
route_name: orders.bulk-print.list
route_path: /admin/orders/bulk-print?tab=waybills
aliases: ["Bulk waybill contents", "What bulk generation sends to the courier", "bulk waybill defaults", "bulk waybill one parcel", "bulk waybill COD amount", "Sameday bulk return service", "Какво се изпраща на куриера при масово генериране"]
tags: [apps, bulk-print, orders, waybills, shipping, couriers]
plan_gates: ["bulk_print_daily_orders"]
created: 2026-11-17
updated: 2026-12-11
source_count: 15
---

> Part of [[apps-bulk-print]]; aspect of [[apps-bulk-print-waybills]].

# Bulk print — what Generate waybills sends to the courier

## Purpose

What **Generate waybills** fills in for each order without asking — parcel, contents, send date, payer, cash on delivery, insurance, service and the courier app's switched-on options — and how DPD Bulgaria, BoxNow, Sameday, Evropat and euShipments follow their order-page waybill window.

## Where to find it

**Orders → Enable Bulk print → Waybills print** (Печат на товарителници), at `/admin/orders/bulk-print?tab=waybills` ([[apps-bulk-print-mode]]) → tick orders → **Generate waybills**.

## What the merchant can do here

- Know in advance what each bulk-generated shipment will contain, per courier.
- Spot the orders that need other choices and issue them from the order page instead ([[waybill-generate-flow]]).

## Settings & fields

Bulk generation has no per-order form; the values come from the order and the courier app's settings, as listed below.

## Business rules

### What is sent to the courier

Bulk generation fills in what the order page's waybill form would have, without asking:

- **One parcel**: the products' total weight (the courier's default weight where a product has none), the courier's default dimensions.
- **Contents**, as each courier's waybill form on the order page fills them:
  - **Econt, ACS, Berry, Cargus, FAN Courier**: *"Поръчка: <number>"* (*"Order: <number>"*, in the store's language) followed by the order's products. With Econt's fixed contents text set, that text replaces the products.
  - **D Express, DHL Express, DPD Romania, GLS, Glovo**: the order's products; *"#<number>"* when there are none.
  - **DHL**: *"Order: <number>"* in the courier app's language.
  - **Next Level, Pigeon Express**: *"Order #<number>"*.
  - Every other courier: *"#<number>"*.
- **Econt inventory (опис)**: sent when the app's **Inventory Enable** switch is on, as the order page's form opens with it; its lines carry the fixed text only with **Use the fixed text in the inventory too** on ([[econt-settings-additional]]).
- **Send date**: today.
- **Who pays** the courier: as for the order.
- **Cash on delivery**: none for **Paid** or **Completed** orders. Otherwise a manually set amount on the order wins, else the courier's own calculation from the order total.
- **Insurance**: if the order has it.
- **Service**: the one the customer chose at checkout. If the courier app no longer allows it, the first allowed service.
- **Options switched on in the courier app's settings** (SMS, return documents, pay after inspection or test, and similar), as the order page pre-ticks them. For delivery to a **parcel machine**, the open-or-test-before-paying options are not sent.

**DPD Bulgaria, BoxNow, Sameday, Evropat and euShipments** use the values their waybill window on the order page opens with, so the same order comes out as the same shipment from either place:

- **DPD Bulgaria and BoxNow:** contents are the order's content when it has one, otherwise *"#order number"*.
- **DPD Bulgaria:** the window's weight, send date, insurance and fragile defaults; the app's option before payment (none for a parcel machine), Saturday delivery, return documents and fiscal receipt settings, and, with an option before payment, its return on refusal and return voucher settings. When the app collects from an address, the app's sender address, name and phone.
- **BoxNow:** the first parcel size and the account's first pickup point.
- **Sameday:** the app's content description, package type and number of parcels (with **Submit product sizes** on, one per item); the checkout service while it is still offered for the destination, otherwise the first that is; open before payment, insurance, return documents (only on the services that allow them) and the return waybill with its days, COD, insurance and return service, all from the app's settings. The pickup point is the app's **Choose a sender address**, otherwise the account's first. One difference from the order page: there the return service follows the order's country (in-country **Locker Return** or **Crossborder Locker return**), while bulk printing takes the app's **Select return service** (otherwise the first of the two), so a cross-border order printed in bulk with the in-country return set may have its return refused by Sameday, which cancels the outbound waybill too; issue such orders from the order page ([[apps-sameday]]). Either way, a home-delivered order's return names the easybox nearest the customer's address.
- **Evropat:** one package per item, the app's return shipment, accompanying documents, shipment check, breakable, return receipt and POS terminal payment settings, and the app's address, otherwise the account's first.
- **euShipments** (and the couriers behind it, e.g. Pigeon): one parcel; the sender company the window preselects (the app's default company while it is still on the account, otherwise the first); the open-before-paying, fragile and Saturday settings where the courier offers them; cash on delivery and insurance as the window counts them. The contents are left for the app to list the products. Without a sender company on the account the order fails with *"Please select a sender company."* ([[apps-eushipment]]).

A shipment that needs other choices has to be issued from the order page ([[waybill-generate-flow]]).

## Related

- [[apps-bulk-print-waybills]] — the Waybills print tab, the run and Cancel waybill.
- [[apps-bulk-print]] — hub.
- [[waybill-generate-flow]] — the one-order flow and its waybill form.
- [[apps-dpdbulgaria-speedy|DPD Bulgaria]] / [[apps-boxnow]] / [[apps-sameday]] / [[apps-evropat]] / [[apps-eushipment]] — couriers whose order-page window defaults are used.

## Open questions

None.
