---
type: feature
nav_path: "Apps → DPD Bulgaria (Speedy) → Shipments / Shipments return"
route_name: apps.dpdbulgaria.shipments
route_path: /admin/shipping/dpdbulgaria/shipments, /admin/shipping/dpdbulgaria/shipments-return
aliases: ["Speedy Shipments tab", "DPD shipments list", "Speedy tracking link", "Tracking shipment", "In your store", "On courier site", "DPD tracking page", "Speedy office list refresh", "DPD offices update", "Speedy return shipments"]
tags: [apps, shipping, courier, bulgaria, tracking, print]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 3
---

> Part of [[apps-dpdbulgaria-speedy]]. See the hub for credentials, rate cards and the waybill.

# DPD Bulgaria (Speedy) — Shipments tabs, tracking and DPD's office list

## Purpose

What the **Shipments** and **Shipments return** tabs of the DPD Bulgaria (Speedy) app list, where the customer's tracking link points, and how DPD's offices, lockers and places are kept current.

## Where to find it

Sidebar → Apps → **DPD Bulgaria** → **Shipments** (`/admin/shipping/dpdbulgaria/shipments`) or **Shipments return** (`/admin/shipping/dpdbulgaria/shipments-return`). The **Tracking shipment** setting is in the last box of **Settings** ([[apps-dpdbulgaria-speedy-settings]]).

## What the merchant can do here

- Browse the DPD Bulgaria orders that have a waybill, filtered by shipping day.
- Open a parcel's tracking link.
- Print one label from its row, or tick several rows and use **Print labels**.

A waybill is not created on these tabs: it is generated on the order ([[orders-shipping-waybill]]). The tabs list orders after that.

## Settings & fields

### The list

Both tabs show the store's orders shipped with DPD Bulgaria whose fulfilment is done (a waybill exists). **Shipments return** shows only those whose waybill carries a return voucher.

| Column | What it shows |
|---|---|
| **Order ID** | The order, opening it. |
| **Date added** | When the order was placed. |
| **Shipping date** | The shipping date of the waybill. |
| **Shipping date Delivery** | The delivery date DPD gave when the waybill was made. |
| **Tracking number** | The waybill number, linked to its tracking page (new tab). |
| **Payment provider** | How the order was paid. |
| **Total price** | The order total. |
| (print icon) | Prints that waybill's label. |

There is no courier-status column: the list does not show where the parcel is. The parcel's progress is on its tracking page.

Quick buttons above the list pick the shipping day (Yesterday / Today / Tomorrow); the filters take a **Shipping date** (*is / before / after / before or equals / after or equals*) and a **Date added** (*before / after / before or equals / after or equals*).

### Printing

**Print labels** prints the ticked rows. With **Print paper size** (`speedy_print_size`) set to A4 or A6, the labels print in that size; with **All**, a window asks A4 or A6 first. The PDF comes from DPD and opens in a new tab. Printing several couriers together: [[apps-bulk-print]].

### Tracking shipment

| Value | Where the tracking link points |
|---|---|
| **In your store** (`cloudcart`, the default) | The store's own tracking page, `/tracking/{waybill number}`. It reads DPD's events for the parcel when it is opened and shows them with the latest as the current status, the waybill and the order number. |
| **On courier site** (`provider`) | DPD's own tracking page for the waybill number. |

The link is saved with the waybill when it is generated, so changing the setting affects waybills generated afterwards; earlier waybills keep their link.

## Business rules

### DPD's offices, lockers and places

The offices and lockers offered at checkout and in the admin, and DPD's countries, places and post codes, come from one copy of DPD's lists shared by all stores. A daily background check refreshes each list when it is due: offices and lockers about every 7 days, places and post codes about every 30 to 40 days, countries about monthly. A point DPD opens or closes in between appears or disappears with the next refresh of the offices list. **Renew client information** on the settings re-reads only the store's own contract, sender addresses and services ([[apps-dpdbulgaria-speedy-credentials]]), not these lists.

## Related

- [[apps-dpdbulgaria-speedy]] — hub.
- [[apps-dpdbulgaria-speedy-settings]] — the Tracking shipment and Print paper size settings.
- [[orders-shipping-waybill]] — generating the waybill on the order.
- [[apps-bulk-print]] — printing labels of several couriers together.
- [[econt-shipments]] — the same list for Econt.

## Open questions

None.
