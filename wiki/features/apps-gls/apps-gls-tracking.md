---
type: feature
nav_path: "Apps → GLS → Settings → Additional settings (Tracking shipment, delivered-order switches)"
route_name: apps.gls.settings
route_path: /admin/shipping/gls/settings
aliases: ["GLS tracking", "GLS parcel tracking", "GLS tracking link", "Tracking shipment", "In your store", "On courier site", "GLS delivered the parcel", "GLS достави пратката", "Mark the order as completed when GLS delivers it", "Mark cash on delivery orders as paid when GLS delivers them", "Проследяване на пратка GLS", "GLS статус на пратката"]
tags: [apps, shipping, courier, europe, omniship, tracking, order-status]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 2
---

> Part of [[apps-gls]]. See the hub for credentials, sender data, channels and additional services.

# GLS — parcel tracking and delivered orders

## Purpose

How a GLS parcel can be followed after the waybill: on GLS's own tracking page or on the store's tracking page, and in the Storefront API. Also how a GLS delivery can mark the order paid and completed by itself.

## Where to find it

Sidebar → **Apps → GLS → Settings** (`/admin/shipping/gls/settings`), box **Additional settings**: **Tracking shipment** and the two delivered-order switches. The tracking link is on the order's shipment ([[orders-details]]) and in the customer's shipment e-mail.

## What the merchant can do here

- Choose whether the tracking link opens GLS's page or the store's own tracking page.
- Let a GLS delivery mark a cash-on-delivery order paid.
- Let a GLS delivery mark a paid order completed.

## Settings & fields

| Field | Key | Options | Default |
|---|---|---|---|
| **Tracking shipment** | `tracking` | **In your store** / **On courier site** | **On courier site** |
| **Mark the order as completed when GLS delivers it** | `complete_on_delivery` | switch | off |
| **Mark cash on delivery orders as paid when GLS delivers them** | `cod_paid_on_delivery` | switch, with a **Paid service** box | off |

The **Tracking shipment** choice applies to waybills made after it is saved; earlier waybills keep their link.

## Business rules

### On courier site

The link opens GLS's tracking page for the country of the GLS account (Croatia, Czechia, Hungary, Romania, Slovenia, Slovakia or Serbia), with the parcel number filled in. When the country is not known, GLS's group-wide tracking page opens.

### In your store

New waybills link to the store's tracking page, `/tracking/{waybill}`. It lists GLS's events for the parcel, oldest first, each with its time, the GLS depot city and GLS's note. The same events come through the Storefront API's parcel tracking (`parcelTracking`).

- **Event names** are in the store's language. English, Bulgarian and Hungarian stores get CloudCart's own names, for example *"Handed over to GLS"* (Пратката е предадена на GLS), *"Out for delivery today"*, *"Delivered"* (Пратката е доставена), *"Delivered to the GLS ParcelShop"* (Пратката е доставена в GLS ParcelShop), *"Placed in the parcel locker"* (Пратката е поставена в автомата), *"Picked up at the pickup point"* (Пратката е получена от точката за получаване), *"Returned to the sender"*. For an event without a CloudCart name, GLS's own text is shown when GLS writes the store's language (Croatian, Czech, Hungarian, Romanian, Slovak, Slovenian).
- **Refresh.** GLS is asked again after about 20 minutes, and after about 6 hours once the parcel is delivered, picked up or returned.
- **When GLS does not answer** or refuses the login, the page opens without events and GLS is asked again about 10 minutes later.
- Each parcel is asked with the GLS login its waybill was made with, so a later change of login does not hide older parcels.
- A parcel whose waybill GLS has only registered shows *"GLS has received the parcel data (not handed over yet)"* until GLS scans it.

### Delivered orders

GLS sends no delivery notice of its own, so while at least one of the two switches is on, CloudCart checks the store's GLS parcels **every hour**: orders fulfilled in the last 30 days that are paid (for completing) or pending with cash on delivery (for marking paid).

- **Delivered** means delivered, delivered to a neighbour, delivered to the parcel box, or picked up at the ParcelShop or locker ([[apps-gls-pickup-points]]). *"Delivered to the GLS ParcelShop"* is not yet delivered, because the customer still has to collect it. A parcel returned to the sender never counts.
- The first time a parcel counts as delivered, the order history gets *"GLS delivered the parcel: {status} ({parcel number})"* (GLS достави пратката: …) and the shipment gets its delivery date.
- Then the switches act: the cash-on-delivery payment is completed (the order becomes paid) and a paid order becomes completed. The cash-on-delivery switch uses the plan's payment-sync allowance. Full rules, shared with Wolt and Glovo: [[shipping-provider-mech-delivered-order]].

## Related

- [[apps-gls]] — hub.
- [[shipping-provider-mech-delivered-order]] — the delivered-order switches.
- [[shipping-provider-mech-status-tracking]] — carrier tracking vs the order's shipping status.
- [[orders-sync-cod-quota]] — the payment-sync allowance.
- [[orders-details-history]] — where the delivery line appears.

## Open questions

- None.
