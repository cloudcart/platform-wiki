---
type: feature
nav_path: "Apps → MPL"
route_name: apps.mpl.overview
route_path: /admin/shipping/mpl, /admin/shipping/mpl/settings, /admin/shipping/mpl/posting-lists, /admin/shipping/mpl/payments, /admin/shipping/mpl/shipments
aliases: ["MPL", "Magyar Posta", "Hungarian Post", "Magyar Posta Logisztika", "PostaPont", "MPL parcel locker", "csomagautomata", "Унгарска поща", "MPL куриер", "Customer code", "Agreement number", "Retention time at the pick-up point", "Label format", "MPL cannot calculate a price on its own", "Свържи се с MPL", "Срок на съхранение", "API ключ", "API таен ключ"]
tags: [apps, shipping, courier, hungary, mpl, omniship]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 1
---

# MPL (Magyar Posta, Hungary)

## Purpose

**MPL** is the parcel service of **Magyar Posta**, the Hungarian Post. The app delivers within **Hungary** to an address, to a **post office or PostaPont** counter, or to an MPL **parcel locker**, with cash on delivery and declared value. It makes the waybills and labels, tracks the parcels, and closes the day's shipments into MPL **posting lists**, which MPL needs before it forwards any parcel.

## Where to find it

Sidebar → **Settings → Shipping** (`/admin/shipping`) → **+ View more Shipping methods** → install **MPL** → open its settings.

| Tab | Path | Shown |
|---|---|---|
| Overview | `/admin/shipping/mpl/` | always |
| Settings | `/admin/shipping/mpl/settings` | always |
| Posting lists | `/admin/shipping/mpl/posting-lists` | once the credentials are valid ([[apps-mpl-posting-lists]]) |
| Synced payments | `/admin/shipping/mpl/payments` | always; cash-on-delivery payments marked paid ([[orders-sync-cod]]) |
| Shipments | `/admin/shipping/mpl/shipments` | once connected |

## What the merchant can do here

- Connect the store's MPL business account, in test or live mode.
- Set the sender and where parcels are handed to MPL: from the merchant's address or at a post office.
- Offer delivery to an address, a post office or PostaPont, and a parcel locker, each priced by the merchant's own rate table.
- Make waybills from the order, print A4 or A5 labels, and follow the parcels.
- Close shipments into posting lists by hand or daily, and download each delivery note ([[apps-mpl-posting-lists]]).

## Settings & fields

### Credentials

| Field | Key | Rule |
|---|---|---|
| **Mode** | `test_mode` | **Test** or **Production**. |
| **API Key** | `client_id` | Required: *"You have not entered an API key"*. |
| **API Secret** | `client_secret` | Required: *"You have not entered an API secret"*. |
| **Customer code** | `accounting_code` | Required: *"You have not entered a customer code"*. |
| **Agreement number** | `agreement` | The merchant's MPL contract. |

The credentials are checked with MPL; a refusal shows *"Invalid credentials"* under the fields.

### Sender data

| Field | Key | Rule |
|---|---|---|
| **Sender name** | `sender_name` | Required on every shipment: *"You have not entered a sender name"*. |
| **Bank account number** | `account_no` | Optional. A Hungarian giro account: *"The bank account number must look like 12345678-12345678 (or 12345678-12345678-12345678)"*. |
| Pickup | `pickup` | **Client's address** or **Office**. |
| **Select MPL office** | `office_id` | With **Office**: *"You have not selected an office to send from"*. |
| **Sender city** / **Sender address** | `client_city_id` / `client_address` | With **Client's address**: *"You have not selected a sender city"*, *"You have not entered a sender address"*, *"The sender address is too short"*. |

The same box holds the daily posting-list close: **Close the posting list automatically every day** and **Closing time** ([[apps-mpl-posting-lists]]).

### Delivery channels and pricing

Three cards, each with its own toggle: **to address** (`to_address`), **to office** (`to_office`: post offices and PostaPont counters) and **to locker** (`to_locker`: MPL parcel lockers). All three are on after install.

MPL gives no price quote, so each card is priced by the merchant's own table: **fixed value by price**, **fixed value by weight**, or **price and weight** together. An enabled card needs at least one rate: *"MPL cannot calculate a price on its own. Add at least one shipping rate for delivery to address."* (… *office* / *parcel machine*). Free shipping is a row with amount 0. Rate-row semantics: [[shipping-calc-rate-models]].

### General settings

- **Default weight for one item** (`default_weight`).
- **Choose a content description** (`order_content`): **Product name**, **Product SKU** or **Product barcode**.

### Parcel and waybill settings

| Field | Key | Options |
|---|---|---|
| **Enable cash on delivery** | `cd` | switch |
| **Declared value** | `declared_value` | switch |
| **Retention time at the pick-up point** | `package_retention` | **5 working days** or **10 working days** (default 10). Help: *"How long a post office or parcel terminal holds the parcel before returning it. MPL accepts only these values for business parcels."* |
| **Label format** | `label_type` | **A4** (default), **A5**, **Ask every time** |
| **Tracking shipment** | `tracking` | **In your store** (default) or **On courier site** |

## Business rules

### Hungary only, sender pays

MPL ships within Hungary. Every shipment is charged to the merchant's MPL agreement, so there is no choice of who pays.

### Pickup points

- MPL has three kinds of point: post offices, **PostaPont** partner counters (for example at petrol stations) and parcel lockers. Post offices and PostaPont counters are listed together under office delivery; a PostaPont shows as *"PostaPont – {name}"*. Lockers are listed under locker delivery.
- The point list is refreshed from MPL once a day. Points MPL no longer lists are removed from the picker.
- The waybill sends each point with its own MPL delivery type, so post office, PostaPont and locker waybills are each accepted.

### Waybills and labels

- The waybill form ([[orders-shipping-waybill]]) has the delivery address as tabs (**To an address**, **To a post office or PostaPont**, **To a parcel locker**), the **Weight** (at least 0.1 kg), **Package retention**, the **Service** with MPL's price, the cash-on-delivery amount for a cash-on-delivery order, and **Insurance** with its amount.
- MPL adds its payment, insurance and retention services itself from those amounts; there are no service switches.
- **Print** opens the label PDF in the chosen format; with **Ask every time** a small picker asks for A4 or A5. Bulk label printing is supported.
- A waybill is an open shipment at MPL until it is closed into a posting list ([[apps-mpl-posting-lists]]).
- MPL has no return-shipment flow, so there is no return waybill.

### Cash on delivery

Cash on delivery is offered when **Enable cash on delivery** is on and the order is within the COD cap ([[shipping-provider-mech-cod-availability]]). Changing an order's payment method recalculates its shipping. Once MPL reports the parcel delivered, the courier payment sync marks the cash-on-delivery payment paid, within the plan's payment-sync allowance ([[orders-sync-cod]]).

## Aspect pages

- [[apps-mpl-posting-lists]] — the **Posting lists** tab: shipments waiting to be closed, **Close posting list**, delivery notes and postage, and the daily automatic close.

## Related

- [[shipping]] — the courier directory.
- [[shipping-provider-mechanism]] — the pattern every courier follows.
- [[shipping-provider-mech-pickup-points]] — the office and locker picker.
- [[orders-shipping-waybill]] — the waybill flow on the order page.
- [[orders-sync-cod]] — cash-on-delivery payment sync.
- [[apps-gls]] — the other courier with Hungarian pickup points.
- [[apps]] — App Store.

## Open questions

- The Bulgarian and Hungarian labels of the settings are published translations, not readable from the code (verify).
- The app's price (verify on its App Store page).
