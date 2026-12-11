---
type: feature
nav_path: "Orders → order → Fulfill products (Pigeon Express)"
route_name: apps.pigeonexpress.settings
route_path: /admin/shipping/pigeonexpress/settings
aliases: ["Pigeon Express waybill", "Pigeon Express товарителница", "Pigeon sender address", "Pigeon pickup office", "Pigeon Express sender data", "Pigeon waybill errors", "Pigeon Express fiscal receipt", "касова бележка Pigeon", "изберете данъчна група", "данъчна група"]
tags: [apps, shipping, courier, pigeonexpress, waybill]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 2
---

> Part of [[apps-pigeonexpress]]. See the hub for the settings screen and pricing.

# Pigeon Express — sender data and the waybill

## Purpose

Where a Pigeon Express parcel is sent from, what the waybill window of a Pigeon order asks for, which messages stop a waybill, and what goes on the waybill for a locker or a cash-on-delivery parcel.

## Where to find it

- **Sender data**: Sidebar → **Apps** → **Pigeon Express** → **Settings** (`/admin/shipping/pigeonexpress/settings`), in the sender section under the credentials.
- **Waybill**: an order shipped with Pigeon Express → **Fulfill products** opens the waybill window, which sends the waybill to Pigeon Express's API ([[orders-shipping-waybill]]).

## What the merchant can do here

- Choose whether parcels are handed over at a Pigeon office or collected from an address.
- Change the parcel data, the payer, the delivery point and the services of one waybill before it is created.
- Print the waybill from the order, or several from the **Shipments** tab ([[apps-pigeonexpress]]).

## Settings & fields

### Sender data (where the parcel is sent from)

| Field | Notes |
|---|---|
| Sending method (`pickup`) | **Office** or **Client's address**. Required: *"You have not selected a shipping method"*. |
| **Select Pigeon Express office** (`office_id`) | Shown for Office. Required then: *"You have not selected an office to send from"*. |
| **Sender city** (`client_city_id`) | Shown for Client's address. Required then: *"You have not selected a sender city"*. |
| **Sender address** (`client_address`) | Shown for Client's address; at least 3 characters (*"You have not entered a sender address"*, *"The sender address is too short"*). |

There is one sender per store. A parcel is handed over at an office or collected from the address; a locker cannot be the starting point.

### The waybill window

| Field | Notes |
|---|---|
| Weight | Required, at least 0.1 (*"Enter the weight of the shipment."*). |
| Number of packages | Required, at least 1. |
| Payer | Sender or receiver; the store setting is the default (*"Choose who pays for the shipping."*). |
| Service | One of the services on the merchant's Pigeon Express account — **Standard** (*Стандартна*) or **Express** (*Експресна*). |
| Cash on delivery amount | Required when COD is on; 0 or more. |
| Insured value | Required when declared value is on; above 0. |
| Delivery | To an address, a Pigeon office or a locker. For an address: city (picked from Pigeon's places or typed), street, number, block, entrance, floor, apartment and details; for an office or a locker: the point. The order's and the customer's address can be updated from the same window. |
| Additional services | The same services as in Settings, pre-filled from the store defaults: preview before payment (none / review / review and test), card payment of COD, return receipt (electronic or paper), return documents, ID verification and signature. |

## Business rules

### Messages that stop a waybill

- *"The recipient has no name. Pigeon Express requires one — add it to the shipping address."*
- *"The recipient has no phone number. Pigeon Express requires one — add it to the shipping address."*
- *"Pigeon Express does not know the place {city}. Choose it from the list or type it."*
- *"This service is not one of your Pigeon Express services. Choose another one."* and *"This option is not offered. Choose another one."*
- The field messages of the window listed above. Anything else is Pigeon Express's own answer, shown as it comes ([[shipping-provider-mech-waybill]]).

### Services on a locker delivery

A locker delivery leaves out **declared value, review, review and test before payment, return receipt (electronic and paper), return documents, ID verification and signature**, from quotes and waybills, even when on as store defaults, and the waybill window does not offer them. Cash on delivery and card payment of COD stay. Lockers take parcels that fit their compartments: [[shipping-provider-mech-locker-fit]].

### Fiscal receipt lines on a COD waybill

A waybill with cash on delivery sends Pigeon Express the lines of the fiscal receipt it issues for the collected amount: each product after its discounts (returned quantities left out), the order's fees that count in the total, and the shipping when the COD collects it. Every line has a description, a whole quantity, a unit price and a VAT group: **А** for 0% (or a store without VAT), **Г** for 9%, **Б** for any other rate. The lines add up exactly to the COD amount: an order discount, a wallet payment or a COD the merchant typed is spread over the product lines, and a line whose total does not divide by its quantity is split in two. A product sold by weight goes as quantity 1 at its line total. This applies to the waybill window and to automatic waybills alike.

### Currency of amounts

The COD amount and the insured value are sent in EUR (or in the currency of the receiver's country when Pigeon Express's data gives one), converted from the store currency.

## Related

- [[apps-pigeonexpress]] — hub.
- [[orders-shipping-waybill]] — the waybill on an order.
- [[waybill-courier-specifics]] — what differs between couriers.
- [[shipping-provider-mech-waybill]] — how courier refusals are shown.
- [[shipping-provider-mech-locker-fit]] — locker compartments.
- [[shipping-provider-mech-cod-amount]] — how the COD amount is computed.

## Open questions

(none)
