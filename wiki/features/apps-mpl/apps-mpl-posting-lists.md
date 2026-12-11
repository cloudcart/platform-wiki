---
type: feature
nav_path: "Apps → MPL → Posting lists"
route_name: apps.mpl.posting-lists
route_path: /admin/shipping/mpl/posting-lists
aliases: ["MPL posting list", "Posting lists", "Close posting list", "Waiting to be closed", "Closed posting lists", "MPL delivery note", "MPL manifest", "Close the posting list automatically every day", "Closing time", "Няма пратки на MPL, които чакат приключване", "MPL не отговори на заявката за приключване", "Списъците за MPL все още не са настроени"]
tags: [apps, shipping, courier, hungary, mpl, waybill, omniship]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 1
---

> Part of [[apps-mpl]]. See the hub for credentials, channels, pricing and the waybill settings.

# MPL — posting lists

## Purpose

MPL forwards a parcel only after its shipment has been **closed into a posting list**. The screen says it plainly: *"MPL forwards a parcel only after its shipment is closed into a posting list. Closing prices the shipments and creates the delivery note to hand over with the parcels. A closed shipment can no longer be cancelled."* A waybill made in CloudCart is therefore an open shipment at MPL until it is closed here, by hand or automatically once a day.

## Where to find it

Sidebar → **Settings → Shipping** → **MPL** → tab **Posting lists** (`/admin/shipping/mpl/posting-lists`). The tab appears once the MPL credentials are valid. The automatic close is set on the **Settings** tab, in the sender data box ([[apps-mpl]]).

## What the merchant can do here

- See the MPL shipments waiting to be closed.
- Close them all into a posting list with **Close posting list**, and get the delivery note PDF to hand over with the parcels.
- See the posting lists closed so far, with their postage, and download each delivery note again.
- Switch on the daily automatic close and choose its hour.

## Settings & fields

### Card "Waiting to be closed"

| Element | What it shows |
|---|---|
| **Close posting list** | Closes every shipment in the table. Disabled when nothing is waiting. |
| Info line | With automatic closing on: *"Open shipments are closed automatically every day at {hour}:00."* With it off, as a warning: *"Automatic closing is off. Close the posting list here every day you hand parcels to MPL, or switch on automatic closing in Settings."* |
| **Order** | The order number; opens the order in a new tab. |
| **Tracking number** | The MPL shipment number. |
| **Created on** | When the waybill was made. |

Before closing, a confirmation asks **Close the posting list?** — *"{count} shipments will be handed to MPL and priced. They can no longer be cancelled."* After the close, the new delivery note opens in a new tab.

### Card "Closed posting lists"

The latest 50 closes, newest first:

| Column | Content |
|---|---|
| **Closed on** | Date and time of the close. |
| **Type** | **Manual** or **Automatic**. |
| **Status** | **Closed** · *N shipments*, with any MPL warning under it, or **Failed** with MPL's reason. |
| **Postage** | The postage MPL charged for the list, in forints. |
| **Delivery note** | **Download** opens the delivery note PDF. |

### Automatic close (Settings tab, sender data box)

| Field | Key | Default |
|---|---|---|
| **Close the posting list automatically every day** | `auto_close` | Off |
| **Closing time** | `auto_close_hour` | 17:00; any full hour 00:00–23:00 in the store's time zone. Shown when the switch is on. |

Help: *"MPL forwards parcels only from a closed posting list. Choose a time after your last parcel of the day; the delivery note is then ready under Posting lists."*

## Business rules

### Which shipments are closed

- MPL waybills made from CloudCart that are not in a posting list yet. Orders that are cancelled, refunded, failed or abandoned are left out.
- Only these shipments are sent to MPL by number. Shipments made on the same MPL account outside CloudCart are not closed by CloudCart.
- A new waybill on an order whose earlier waybill was already closed is a new open shipment.
- MPL can return more than one delivery note for one close (for example, per agreement or sender data). Each becomes its own row in **Closed posting lists**.

### After the close

- The shipments are priced by MPL, and the postage shows on the row.
- A closed shipment can no longer be cancelled.
- The delivery note goes with the parcels when they are handed to MPL. It stays downloadable from the row.

### Automatic close

- Checked every hour. Once the store's local time reaches the chosen hour, the open shipments are closed, once a day.
- With nothing waiting, nothing is closed.
- A failed close shows as **Failed** in the list and is tried again the next hour, up to three tries a day.
- It is off by default: the first close prices and hands over every open shipment, including ones made in **Test** mode.

### Messages

| Situation | Message |
|---|---|
| Nothing waiting | *"There are no MPL shipments waiting to be closed."* |
| MPL did not answer | *"MPL did not answer the close request. Please try again."* |
| MPL refused | MPL's own reason, on the screen and on the **Failed** row. |
| Posting lists not available for the store yet | *"MPL posting lists are not set up for this store yet. Please contact CloudCart support."* |
| Any other failure | *"The posting list could not be closed."* |

In Bulgarian, nothing waiting, no answer and not set up read *"Няма пратки на MPL, които чакат приключване."*, *"MPL не отговори на заявката за приключване. Моля, опитайте отново."* and *"Списъците за MPL все още не са настроени за този магазин. Моля, свържете се с поддръжката на CloudCart."*

Uninstalling the MPL app keeps the posting lists and their delivery notes.

## Related

- [[apps-mpl]] — hub.
- [[orders-shipping-waybill]] — making the MPL waybill from the order.
- [[shipping-provider-mech-waybill]] — the waybill step every courier shares.

## Open questions

- The Bulgarian and Hungarian labels of this screen are published translations, not readable from the code (verify).
