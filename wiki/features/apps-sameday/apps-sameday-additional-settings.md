---
type: feature
nav_path: "Apps → Sameday"
route_name: apps.sameday.overview
route_path: /admin/shipping/sameday, /admin/shipping/sameday/settings, /admin/shipping/sameday/shipments, /admin/shipping/sameday/shipments-return
aliases: ["Sameday additional settings", "Sameday general settings", "Sameday parcel and waybill settings", "Submit product sizes", "item_sizes", "Choose a sender address", "Sameday package type", "Sameday content description", "Create return waybill", "Select return service", "Open before payment", "Допълнителни настройки Sameday", "VAT to add to the Sameday price by country", "VAT to add to the Sameday price for all other countries", "Sameday VAT", "courier_vat", "ДДС върху цената на Sameday"]
tags: [apps, shipping, courier, romania, bulgaria, hungary, omniship, settings]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 9
---

> Part of [[apps-sameday]].

# Sameday — Additional settings (Box 1, Box 2 and courier VAT)

## Purpose

The three **Additional settings** boxes of the Sameday Settings sub-page: Box 1 (`general_settings`) for package defaults, product sizes, the sender address, package type and content description; Box 2 (`parcel_and_waybill_settings`) for COD, insurance, open before payment and the return waybill; Box 3 (`courier_vat_settings`) for the VAT added to Sameday's price.

## Where to find it

Sidebar → Apps → install → **Sameday** → **Settings** (`/admin/shipping/sameday/settings`) → **Additional settings**. Hub: [[apps-sameday]].

## What the merchant can do here

- Configure package defaults, COD, insurance, and return-waybill behaviour.
- Choose the sender address returned by Sameday's API.
- Set the VAT percentage added to Sameday's price, per receiver country.

## Settings & fields

### Additional settings — Box 1 (`general_settings`)
- **Default weight for one item** (`default_weight`) — required (100g default per item when unspecified).
- **Default width for one product** / **Default length for one product** / **Default height for a product** — entered in millimetres, default 100 mm each (10 × 10 × 10 cm). CloudCart converts them, and a product's own dimensions, to centimetres when it sends a parcel to Sameday.
- **Submit product sizes** (`item_sizes`) — switch. When OFF, all items ship as ONE package with default dimensions; when ON, each piece ships as a separate package with its own dimensions, so Sameday calculates volumetric weight per package. A product sold by measure (centimetres of cable, kilograms of goods) is one package for the whole line, weighing the unit weight times the quantity. The waybill form's number of parcels counts the same way.
- **Choose a sender address** (`default_address`) — select; only populated while a session is active, lists sender addresses returned by Sameday's API.
- **Package Type** (`package_type`) — Package / Small Package / Big Package (numeric IDs 0/1/2).
- **Default number of packages to deliver to an address** (`package_address`) — number; depends on `item_sizes = 0`.
- **Default number of packets to deliver to a locker** (`package_locker`) — number; depends on `item_sizes = 0`.
- **Choose a content description** (`content`) — Product name / SKU / barcode / Order number (Sameday adds "Order number", not present on other couriers).

### Additional settings — Box 2 (`parcel_and_waybill_settings`)
- **Enable cash on delivery** (`cd`) — switch.
- **Insurance** (`insurance`) — switch.
- **Open before payment** (`open_before_test`) — switch; help-text: *"This option can only be used for delivery to an address."*
- **Create return waybill** (`return_waybill`) — switch. The four fields below all depend on `return_waybill = 1`:
  - **Add cash on delivery to return waybill** (`return_waybill_cod`) — switch.
  - **Add insurance to return waybill** (`return_waybill_insurance`) — switch.
  - **Select return service** (`return_waybill_service`) — lists Sameday's two return services only: the locker return within the country (Locker Return) and the cross-border locker return (Crossborder Locker return). The single-order waybill form no longer starts from it (it picks the return service by the order's country, see Business rules); bulk printing still uses it ([[apps-bulk-print-waybills]]).
  - **How many days return waybill is valid** (`return_waybill_days`) — number, 1–365.

### Additional settings — Box 3 (`courier_vat_settings`)
- **VAT to add to the Sameday price by country** (`courier_vat`) — rows of **Country** + **VAT** (%), added with **Add country** and removed with the bin icon. Each country can be in the list once (*"Each country can be added only once"*); a row needs a country (*"Choose a country"*) and a percentage from 0 to 100 (*"The VAT must be a percentage from 0 to 100"*).
- **VAT to add to the Sameday price for all other countries** (`courier_vat_other`) — one percentage, 0–100, for every receiver country without its own row. Help text: *"Sameday returns its price without VAT. The percentage is added to the calculated price by the receiver's country, e.g. 23.40 + 21% = 28.31. Leave empty to use the Sameday price as it is."*

Both empty (the default): the Sameday price is used as Sameday returns it. Where the percentage is applied: [[apps-sameday-waybill-price]].

Defaults out of the box: sender pays; address channel on; Sameday-calculator (real-time API quote) pricing.

## Business rules

Sameday quotes every service without VAT. The courier VAT of Box 3 goes on Sameday's price for the receiver's country before the shipping method's own pricing rules; a store whose prices are entered without VAT (**Prices include taxes** off on its VAT rule, [[settings-taxes-pricing-display]]) does not add it, because its checkout adds VAT on top already.

How these values reach the quote, the waybill and the return waybill: [[apps-sameday-waybill-price]] and [[apps-sameday-return-waybill]]. "Open before paying" requires sender-pays ([[apps-sameday]]).

## Related

- [[apps-sameday]] — Sameday hub.
- [[apps-sameday-waybill-price]] — quote contents, courier VAT, price sync and payer.
- [[apps-sameday-return-waybill]] — return service, drop-off easybox and refused returns.
- [[apps-bulk-print-waybills-request]] — bulk waybills that use **Select return service**.
- [[shipping-provider-mech-waybill]] — the shared content-description rule.

## Open questions

None.
