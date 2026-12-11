---
type: feature
nav_path: "Apps → Econt → Waybill recipient mapping"
route_name: apps.econt.overview
route_path: /admin/shipping/econt
aliases: ["Econt recipient mapping", "Econt B2B waybill", "упълномощено лице", "Econt billing override", "Econt company waybill", "name_person Econt", "Econt legal entity waybill error", "Econt юридическо лице грешка", "Econt recipient name legal entity", "add dot recipient name Econt", "Econt Квартал", "Econt quarter missing", "Нужно е да посочите един от тях в поле Квартал"]
tags: [apps, shipping, courier, bulgaria, econt, waybill, b2b, billing]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 5
---

> Part of [[apps-econt]]. See the hub for the other aspects (Settings, addresses, shipments, pallet, COD / insurance, coverage / caches).

# Econt — waybill recipient mapping (B2B "упълномощено лице")

## Purpose

The recipient block sent to Econt with a waybill is built from the order's shipping address, its billing company data and the customer email. For a company recipient Econt requires both a company name and an authorised person ("упълномощено лице"), which come from two parts of the order. This page gives the mapping, the quarter, and the manual-order case.

## Where to find it

This logic runs invisibly when the merchant generates a waybill from [[orders-shipping-waybill]] or from the Shipments / Shipments return tabs on [[econt-shipments]]. There is no separate screen.

## What the merchant can do here

- Generate an outbound waybill from any order with shipping = Econt — the platform automatically composes the recipient block per the table below.
- Generate a return waybill from the Shipments return tab — same composition with sender / recipient swapped.
- Correct the recipient name on the order's shipping address before **Fulfill products** — see the Business rules below.

## Settings & fields

### Recipient name mapping → Econt API ("упълномощено лице")

The recipient block sent to Econt is composed by **merging the order's shipping address with the order's billing address**:

| Econt API field | Bulgarian Econt label | Source on the CloudCart order |
|---|---|---|
| `name` | Име (на получател) | **Billing address Company name** whenever the order has a billing address with a Company name filled in; otherwise First name + Last name from the **shipping address** |
| `name_person` | **Упълномощено лице** (sent only when a company name is sent) | First name + Last name from the **shipping address** |
| `phone_num` | Телефон | Phone from the shipping address |
| `email` | Имейл | The order's customer email |
| Country / city / office / street / post code | Адрес | Shipping address |
| Street number, block, entrance, floor, apartment | Адрес | Shipping address, each sent when filled in; with no additional-info line, street + number also go in the free-text line |
| Quarter | Квартал | No input anywhere — see below |
| VAT / MOL / Bulstat | Дан. данни | Billing address (company-side fields) |

The **Enable SMS notifications** switch ([[econt-settings-additional]]), or the waybill form's own SMS switch, orders Econt's SMS notice service on the waybill; the recipient contacts Econt holds are the phone and email above.

So for a B2B waybill the merchant must populate **two different places**: company-side info (Company name, VAT, MOL, Bulstat) goes on the **billing address**; the receiving person's name goes on the **shipping address** (First name + Last name).

**The legal-entity test is only this:** a non-empty **Company name** (**Име на фирма**) on the order's billing address. There is no separate company switch and no contact-person field; the shipping address has no company fields at all, in the admin or at checkout. Labels in the address panel (**Редакция на адрес**): **Име**, **Фамилия**, and on billing **Име на фирма**, **МОЛ на фирма** (Company owner).

## Business rules

### Known UX issue: manual order to a company customer

When a merchant creates an order manually from [[orders-add]] for a B2B customer, this Econt validation rejects the waybill:

> *"Грешка от системата на Econt: получател: За юридическо лице, задължително се попълва упълномощено лице."*

**Cause:** the selected customer is a company → billing has Company name set; the manual order's *shipping* address form for "Доставка до офис" exposes only **First name / Last name / Phone** — and the merchant either skips First/Last name or fills them with the company name. When the platform composes the waybill → Econt receives the company name in `name` and an empty `name_person` → API rejects.

**Fix:** enter the authorised receiving person's First name + Last name on the shipping address before generating the waybill.

### Quarter (Квартал) — no field for the recipient

No form (checkout, order address panel, saved address, Econt waybill form) has a quarter field for the recipient. The address forms have only the street (help text *"В това поле въведете името на улицата"*) and **Номер на улица**; a district typed into the street stays part of the street text. The quarter fields in the Econt app are for the **sender** only ([[econt-addresses-tab]]). For a typed home address the platform matches only the street to Econt's street list, never a quarter, so the waybill normally goes without one (verify that no other path fills it). The platform does not check the quarter itself. When Econt answers *"…Нужно е да посочите един от тях в поле Квартал"*, there is no field to fix it: the merchant creates that shipment in Econt's own system, or sends it to an office.

### Econt rejects an individual as a legal entity — differentiate the name

Econt matches the recipient **name** against its own register of legal entities (companies), and also recognises a legal entity by the recipient's **phone number** (operator, 2026-11-17). When an **individual** recipient's name coincides with a **registered company name**, Econt's system flags the shipment as a legal entity and refuses to generate the waybill — it then demands the legal-entity data / *упълномощено лице* — even though the customer is a private person.

**Workaround:** edit the recipient name on the order's **shipping address** so it no longer matches the registered company **exactly** — e.g. add a **trailing full stop (`.`)** at the end of the name. The match is Econt's own (verify how Econt treats the altered name).

### How this differs from other couriers

**Econt** sends the billing company as the recipient. **[[apps-dpdbulgaria-speedy|DPD Bulgaria]]**, Pigeon Express, [[apps-mpl|MPL]] and Next Level send a filled-in billing Company name as a separate client name (with it empty, DPD Bulgaria's recipient goes as a private person under the shipping name; a refusal after that is the courier's own check, [[apps-dpdbulgaria-speedy]]). The other couriers send no company, because the shipping address has none.

### Quote vs waybill — billing only used at waybill time

The billing-override **only** runs at waybill generation; the checkout quote uses the shipping address alone. The quote sends the town name, post code, street, number and door detail as typed, with no street matching; if Econt returns no price, the method shows as unavailable ([[econt-addresses-tab]]).

## Related

- [[apps-econt]] — hub.
- [[orders-shipping-waybill]] — where Generate Waybill is clicked.
- [[econt-shipments]] — lists generated outbound + return waybills.
- [[orders-add]] — manual-order screen where the B2B UX issue surfaces.
- [[apps-dpdbulgaria-speedy]] — also sends the billing company, as a separate client name.

## Open questions

None.
