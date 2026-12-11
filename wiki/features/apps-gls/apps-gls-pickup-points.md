---
type: feature
nav_path: "Apps → GLS → Settings → delivery channels (to office = ParcelShop, to locker = parcel locker)"
route_name: apps.gls.settings
route_path: /admin/shipping/gls/settings
aliases: ["GLS ParcelShop", "GLS parcel locker", "GLS CsomagPont", "GLS Csomagautomata", "GLS locker delivery", "GLS pickup point", "GLS Automata", "GLS до автомат", "GLS до офис", "Точка за получаване GLS", "Delivery point", "GLS no longer lists the pickup point", "busy locker, delivery may take longer"]
tags: [apps, shipping, courier, europe, omniship, pickup-points, lockers]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 2
---

> Part of [[apps-gls]]. See the hub for credentials, sender data, additional services and tracking.

# GLS — delivery to ParcelShops and parcel lockers

## Purpose

Besides delivery to an address, GLS delivers to a **GLS ParcelShop** (a staffed pickup point in a shop or petrol station) and to a **GLS parcel locker**. The customer picks the point at checkout, GLS sends them a pickup code, and the merchant makes the waybill as usual. This page covers the two point channels: their rate cards, which points checkout offers, cash on delivery to a point and the waybill rules.

## Where to find it

Sidebar → **Apps → GLS → Settings** (`/admin/shipping/gls/settings`). The **to office** card is the ParcelShop channel and the **to locker** card is the parcel-locker channel, next to the **to address** card. Customers see them as office and locker delivery at checkout ([[checkout-step-shipping-method]]).

## What the merchant can do here

- Turn ParcelShop delivery and locker delivery on or off, each on its own.
- Price each channel with its own rate table.
- Let customers choose a ParcelShop or locker at checkout, then make the waybill to that point from the order.

## Settings & fields

| Card | Toggle | Pricing types |
|---|---|---|
| to address | `to_address` | **Fixed value by price**, **Fixed value by weight**, price and weight together |
| to office (GLS ParcelShop) | `to_office` | the same three |
| to locker (GLS parcel locker) | `to_locker` | the same three |

GLS has no live price calculator, so each channel's rate table is its price. Every type also offers the per-category table. Field mechanics: [[shipping-calc-rate-card-fields]] and [[shipping-calc-rate-models]].

## Business rules

### Which points checkout offers

- **The account's country only.** Checkout lists the GLS points of the country chosen in **Select country** in the credentials: Croatia, Czechia, Hungary, Romania, Slovenia or Slovakia. GLS's public point list has no points for Serbia, so a store on the Serbian account gets none.
- **Refreshed every 30 minutes** from GLS's own point list. A failed or incomplete refresh keeps the points already known.
- **Lockers GLS marks out of order are hidden.** A busy locker stays selectable with the note *"busy locker, delivery may take longer"*.
- **Notes in the picker** (in the store's language): GLS's own remark about the point, and a holiday closure that is on or starts within two weeks, as *"closed 18.12.2026 – 11.01.2027"*.
- **Size and weight.** A point takes parcels up to 40 kg. A locker takes one parcel up to 73 × 59 × 42 cm. The usual locker-fit rules apply ([[shipping-provider-mech-locker-fit]]).
- **A point that has gone.** When GLS drops a point or marks it out of order after the customer chose it, the order is refused with the general "no shipping method available" error ([[shipping-provider-mech-pickup-points-stale]]).

### Cash on delivery to a point

- Some points take no payment at all, neither cash nor card. For such a point checkout drops cash on delivery from the payment step.
- When cash on delivery is the store's only payment method, points that take no payment are not offered at all.

### The waybill to a point

- The waybill form shows the chosen point under **Delivery point** (Точка за получаване), with what it accepts: *pays in cash or by card*, *pays in cash*, *pays by card* or *takes no payment (no cash on delivery)*.
- GLS prints the point's own address on the label.
- The customer's phone number and e-mail address are required, because GLS sends the pickup code to both.
- The customer's own address goes with the parcel as GLS's backup address when the point becomes unavailable. A GLS account that does not have this service refuses it; the waybill is then sent again without it.

Messages when the waybill cannot be made:

| Situation | Message |
|---|---|
| Point gone | *"GLS no longer lists the pickup point:point chosen for this order. Change the delivery point or the delivery method of the order."* |
| Point out of order | *"GLS currently marks the pickup point:point as out of order and accepts no parcels for it. Try again later or change the delivery point of the order."* |
| Cash on delivery to a no-payment point | *"The pickup point:point takes no payment, so it cannot receive a cash on delivery parcel. Turn off cash on delivery or change the delivery point."* |
| Phone or e-mail missing | *"Delivery to a GLS ParcelShop or parcel locker needs the customer's phone number and email address, because GLS sends the pickup code to both. Add them to the order."* |

The Bulgarian texts begin *"GLS вече не показва точката за получаване…"*, *"В момента GLS отбелязва точката за получаване… като неработеща…"*, *"Точката за получаване… не приема плащания…"* and *"За доставка до GLS ParcelShop или автомат са нужни телефонът и имейлът на клиента…"*.

### Tracking at a point

A parcel left at the ParcelShop shows as *"Delivered to the GLS ParcelShop"* and one placed in a locker as *"Placed in the parcel locker"*. The customer has the parcel once it shows *"Picked up at the pickup point"* ([[apps-gls-tracking]]).

## Related

- [[apps-gls]] — hub.
- [[shipping-provider-mech-pickup-points]] — the office and locker picker every courier shares.
- [[shipping-provider-mech-locker-fit]] — whether a cart fits a locker.
- [[shipping-provider-mech-cod-availability]] — when checkout offers cash on delivery.
- [[orders-shipping-waybill]] — the waybill flow on the order page.

## Open questions

- None.
