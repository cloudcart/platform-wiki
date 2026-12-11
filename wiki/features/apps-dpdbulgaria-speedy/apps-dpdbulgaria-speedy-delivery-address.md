---
type: feature
nav_path: "Orders → Order details → Shipping → DPD Bulgaria waybill → delivery address"
route_name: admin.internal.waybill
route_path: /admin/orders/action/shipping/:order_id/waybill
aliases: ["DPD delivery address", "Speedy address not found", "DPD address matching", "Speedy recipient office", "Speedy recipient locker", "Change to pickup at Office", "Change Provider Office", "Change delivery to machine", "Courier locker change", "Change to delivery to address", "Промени на доставка до офис на куриер", "Промяна на офиса на куриера", "Промени на доставка до автомат на куриер", "Промяна на автомата на куриера", "Промени на доставка до адрес на клиент", "This shipping method is not available for your address", "Този метод за доставка не е наличен за вашия адрес", "Получател Име: Минималната позволена дължина е 3", "DPD company recipient", "DPD parcel locker weight limit"]
tags: [apps, shipping, courier, bulgaria, address, waybill]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 3
---

> Part of [[apps-dpdbulgaria-speedy]]. See the hub for credentials, rate cards and the waybill price.

# DPD Bulgaria (Speedy) — delivery address, office and locker

## Purpose

How the customer's delivery address, DPD office or parcel locker reaches DPD Bulgaria (Speedy): what the checkout quote sends, what the waybill sends, how the merchant changes the delivery point of an existing order, and the messages shown when DPD cannot serve an address.

## Where to find it

- Checkout: the DPD Bulgaria method in the shipping step.
- Admin: the order → **Shipping** → the DPD Bulgaria waybill form ([[orders-shipping-waybill]]). The top of the form shows the service chosen at checkout and the order's delivery address, with buttons to change the delivery point.

## What the merchant can do here

- See which service and address the waybill goes to.
- Move the order's delivery to an address, a DPD office or a parcel locker, or pick another office or locker, before the waybill is generated.

## Settings & fields

### Change-delivery buttons on the waybill form

Which buttons appear depends on where the order is going now:

| Order goes to | Buttons |
|---|---|
| An address | **Change to delivery to address** / *"Промени на доставка до адрес на клиент"*, **Change to pickup at Office** / *"Промени на доставка до офис на куриер"*, **Change delivery to machine** / *"Промени на доставка до автомат на куриер"* |
| A DPD office | **Change to delivery to address**, **Change Provider Office** / *"Промяна на офиса на куриера"*, **Change delivery to machine** |
| A parcel locker | **Change to delivery to address**, **Change to pickup at Office**, **Courier locker change** / *"Промяна на автомата на куриера"* |

Each opens a side panel: the address form, or a search of DPD's offices or lockers (*"Изберете офис"*). An office or locker is required there (*"Изборът на офис е задължителен"*; an unknown one: *"Офисът не съществува"*). Saving changes the order's own shipping address and prices the shipping again, the same as editing the address on the order ([[orders-address-edit-office-locker]]). The office the store sends from is not changed here: that is the store-wide **Sender data** on the app's settings ([[apps-dpdbulgaria-speedy]]).

The customer cannot change the delivery point after placing the order; only the merchant can, from the order.

## Business rules

### What the checkout quote sends

For delivery to an address, the quote carries the country, the state where there is one, the place and the post code. The place is looked up in DPD's post-code list by post code and town name ([[apps-dpdbulgaria-speedy-parcels]]); when it is found, DPD's own place id is sent, otherwise the town name. The street, number, block, entrance, floor and apartment are not part of the quote: DPD prices by place. For an office or locker, only DPD's id of that point is sent.

When DPD returns no price for any selected Service, the legacy checkout shows the method as unavailable: *"This shipping method is not available for your address"* / *"Този метод за доставка не е наличен за вашия адрес. Изберете друг адрес за доставка"*. The same text appears for every courier that returns no price for the address.

### What the waybill sends

- **To an office or locker** — DPD's id of the point the customer chose. No street or door detail is sent.
- **To an address** — the place (DPD id, else its name), the post code, the street, the number and the address note (the customer's extra address line). A residential complex or quarter (жк, кв.) goes as DPD's complex, and the **block, entrance, floor and apartment** go in their own fields (block up to 32 characters, the others up to 10). For an address in a complex with no separate door fields, they are read from the street line and the extra address line.
- **Outside Bulgaria and Romania** — the address also goes as two free address lines.

### The street on the waybill

The waybill sends DPD's own street id when DPD's street list for the place has exactly that street (the type typed by the customer, ул. or бул., settles a name DPD keeps under both). This avoids a fee DPD adds when it has to normalise a free-text address, which a checkout quote cannot show. A complex is matched the same way. In the places where DPD keeps a full street list, a street or complex DPD does not list is sent in the address note instead, as DPD refuses it as a street (*"За избраното населено място се изисква ул./бул. от номенклатура"*). Where DPD keeps no street list, the address goes as written.

### The recipient name and a company recipient

With a billing **Company name** (an invoice to a company), the recipient is sent as a company: the company name as the client name and the shipping person's full name as the contact. Without one, the recipient is a private person and the shipping person's full name is the client name. The phone is the shipping address phone exactly as stored on the order.

DPD checks the names it receives with its own rules. A company name shorter than 3 characters fails the waybill with DPD's message *"Получател Име: Минималната позволена дължина е 3"*. The check is DPD's, so CloudCart cannot lift it; the buyer's full company name on the billing address is what DPD accepts. Once the invoice is issued, the billing address is locked ([[orders-address-edit]]).

### Messages when DPD cannot serve the address

- Changing the delivery point on the order does not check the new address with DPD first; the shipping is priced again for it.
- At waybill generation, DPD's refusal is shown as DPD wrote it, for example a full or unsuitable parcel locker, a street DPD does not accept, or a name rule. The platform does not check how full a locker is; at checkout it only compares the products with the locker limits it knows ([[shipping-provider-mech-locker-fit]]).

## Related

- [[apps-dpdbulgaria-speedy]] — hub.
- [[orders-address-edit-office-locker]] — the order's office and locker picker.
- [[apps-dpdbulgaria-speedy-waybill-price]] — the waybill price and options.
- [[apps-dpdbulgaria-speedy-parcels]] — foreign addresses and the post-code list.
- [[orders-shipping-waybill]] — the waybill flow.

## Open questions

None.
