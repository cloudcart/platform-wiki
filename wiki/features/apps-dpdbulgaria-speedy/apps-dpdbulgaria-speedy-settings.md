---
type: feature
nav_path: "Apps → DPD Bulgaria (Speedy)"
route_name: apps.dpdbulgaria.overview
route_path: /admin/shipping/dpdbulgaria, /admin/shipping/dpdbulgaria/settings, /admin/shipping/dpdbulgaria/payments, /admin/shipping/dpdbulgaria/shipments, /admin/shipping/dpdbulgaria/shipments-return, /admin/shipping/speedy, /admin/shipping/speedy/settings, /admin/shipping/speedy/payments, /admin/shipping/speedy/shipments, /admin/shipping/speedy/shipments-return
aliases: ["DPD Bulgaria settings", "Speedy settings", "DPD calculator", "DPD rate cards", "Delivery price calculation DPD", "DPD free delivery service", "DPD additional settings", "Speedy additional settings", "speedy_print_size", "Options before payment", "Return voucher", "Настройки Спиди", "Настройки DPD"]
tags: [apps, shipping, courier, bulgaria, omniship, settings]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 7
---

> Part of [[apps-dpdbulgaria-speedy]].

# DPD Bulgaria (Speedy) — services, rate cards and additional settings

## Purpose

The **Services** select, the three per-channel rate cards with their six **Delivery price calculation** types, and the three **Additional settings** boxes (parcel & waybill, general, last-mile) on the DPD Bulgaria Settings sub-page.

## Where to find it

Sidebar → Apps → install → **DPD Bulgaria** → **Settings** (`/admin/shipping/dpdbulgaria/settings`). Hub: [[apps-dpdbulgaria-speedy]].

## What the merchant can do here

- Pick the DPD services and enable the address / office / locker channels.
- Choose a price-calculation type per channel and fill the fields it reveals.
- Set payer, COD, declared value, defaults for parcels and waybills, print size and last-mile options.

## Settings & fields

### Services & per-channel rate cards

**Services** is a multi-tag select against DPD's services list. Each of the **three delivery channels — to **address**, to **office**, to **locker (Automat / APS)** — is a separate rate card with a status badge and its own enable toggle (`to_address` / `to_office` / `to_locker`).

**Per channel, the merchant picks a "Delivery price calculation" type — the same six on every channel:**

| Option | Label | What it does |
|---|---|---|
| `calculator` | **DPD calculator** | Real-time DPD-quoted price (automatic calculation of the delivery price). |
| `calculator_fixed` | **DPD calculator + processing fee** | The DPD-quoted price plus a fixed fee entered in the **Parcel processing Fee** field (`fixed_price_<channel>`). |
| `free` | **Speedy v2 calculator + free shipping** | The DPD price, but **free when the cart total before shipping is at or above** the **Minimum Order Value for Free Delivery** (empty = always free). |
| `fixed_price` | **Fixed value at price without DPD calculator** | A merchant-defined rate table keyed by **cart subtotal** tiers — DPD's quote is ignored. |
| `fixed_weight` | **Fixed weight value without DPD calculator** | A merchant-defined rate table keyed by **weight** tiers. |
| `price_and_weight` | **Fixed value for price and weight without DPD calculator** | A merchant-defined rate combining **both** subtotal and weight. |

Each calculator-based card also shows a **fallback price** sub-switch, but DPD Bulgaria never applies it: with no DPD price the channel is not offered ([[shipping-calc-rate-card-fields]]). Every card adds a **category-condition** sub-switch (different rates for products in chosen categories). The **office** and **locker** channels add a **country** multi-tag (`{channel}_countries`) controlling which countries' offices / lockers are shown. When the type is **`free`**, City / Intercity / International **free-delivery service** selects appear (International is multi-tag). The price calculation does not read them: once the minimum is met, every DPD service quoted for the destination is free, and leaving a select empty changes nothing. On every type, including the fixed tables, a channel is offered only for destinations DPD quotes: the fixed table replaces DPD's price but does not replace DPD's answer. The same **Services** are asked for all three channels; a locker is offered when DPD prices one of them to that locker, and which DPD services reach lockers is DPD's. The shared field-by-type reference is on [[shipping-calc-rate-card-fields]].

### Additional settings
Parcel & waybill box (rendered first): **Who pay the shipping cost** (`side`: Receiver *"Получател"* / Sender *"Изпращач"* / Third party *"Трета страна"*), the store's default payer, sent with every checkout quote and pre-selected on the waybill (for a destination outside Bulgaria a Receiver default becomes Sender; [[waybill-payer-side-default]]); **Payer** (`payer_id`, only when `side = other`: one of the clients on the store's DPD contract, sent to DPD as the paying third party); **Enable cash on delivery** (`cd`); **Show cash on delivery in the ref2 field** (`cod_ref2`, needs `cd = 1`); **Add a Fiscal Receipt** (`fiscal_receipt`, needs `cd = 1`, only when the contract allows fiscal receipts with COD AND the store has at least one VAT rule, of any scope); **Do not allow card payment when COD shipment** (`pos_enabled`); **Money transfer** (`money_transfer`, only when contract `moneyTransferAllowed = true`); **Declared value** (`declared_value`: on, the order's declared amount is sent with every quote and waybill, so DPD's price includes its insurance charge by DPD's tariff); **The package contains fragile** (`fragile`, needs `declared_value = 1`); **Back documents request** (`back_documents`); **Back receipt request** (`back_receipt`); **Document shipment** (`documents`); **Automatically set order status to paid** (`sync_payments`) — **paid plan-feature gated**.

General box: **Default weight for one item** (`default_weight`, required; 0.1 kg default when products lack a weight); default width / depth / height (mm); **Package type by default** (`packing`, required); **Choose a content description** (`order_content` — a dropdown of **Product name / Product SKU / Product barcode** that sets the **product-description note (заб.)** on the waybill, **not** the main **content (съдържание)** field — that shows the **order number** (`Поръчка: <order number>` → "ПОРЪЧКА # …" on the label). Shared OmniShip rule incl. the name-fallback when a product has no SKU / barcode — see [[shipping-provider-mech-waybill]]); **Submit product sizes** (`item_sizes`); **Delivery boxes** (`boxes`); **Print paper size** (`speedy_print_size`) — All / A4 / A6, drives the bulk-print flow. Parcels and boxes: [[apps-dpdbulgaria-speedy-parcels]]. A third box, last-mile settings: **Options before payment** (No options / Test before payment / Open before payment), **If the order is canceled the returning cost is paid by the merchant**, **Select return service**, **Return voucher** with its service, **Return voucher payer** (Sender / Receiver / Other, sent to DPD as sender, recipient or third party) and validity (days, default 7), and **Tracking shipment** (In your store / On courier site: [[apps-dpdbulgaria-speedy-shipments-tracking]]). The app has no COD agreement or account field: cash on delivery runs on the DPD contract the credentials belong to.

Also standard: **Visualization** (name and logo), **Ships to** (the zone limit), **Payment providers**, **Sender Data**, and a submit-changes sticky footer.

Sender Data box: the pickup choice (from the client's address, a DPD office or an automat); **Client** (`address_id`, required: one of the clients on the store's DPD contract, the one the store sends as); **Full name** (`client_name`); **Phone number** (`client_phone`, required); and the office or automat select for those pickups. The waybill names the sender by the contract client, so DPD prints that client's name as the sender. **Full name** is sent as the sender's contact person: it is required when the chosen client is a company and is neither asked for nor sent when the client is a private person (DPD reads which from the contract). With pickup from an address, the waybill form repeats **Sender address**, **Sender name** and **Sender phone**, pre-filled from these settings and changeable for that one waybill.

## Business rules

The rules that bind these settings — EUR quoting, the COD cap, the waybill price sync and COD options of the waybill form — are on [[apps-dpdbulgaria-speedy]] and [[apps-dpdbulgaria-speedy-waybill-price]].

## Related

- [[apps-dpdbulgaria-speedy]] — DPD Bulgaria hub.
- [[shipping-calc-rate-card-fields]] — shared field-by-type reference.
- [[shipping-calc-rate-models]] — rate-table semantics.
- [[shipping-provider-mech-waybill]] — the shared `order_content` rule.
- [[apps-dpdbulgaria-speedy-parcels]] — parcels and boxes.
- [[apps-dpdbulgaria-speedy-waybill-price]] — waybill price, COD and waybill options.
- [[apps-bulk-print]] — bulk printing that uses the print size.

## Open questions

None.
