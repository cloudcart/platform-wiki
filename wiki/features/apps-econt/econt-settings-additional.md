---
type: feature
nav_path: "Apps → Econt → Settings → Additional settings"
route_name: apps.econt.settings
route_path: /admin/shipping/econt/settings
aliases: ["Econt additional settings", "Econt general settings", "Econt parcel and waybill settings", "Econt communication settings", "Fixed text for the shipment content", "Use the fixed text in the inventory too", "Econt fixed content", "Econt съдържание на пратката фиксиран текст", "Inventory Enable", "packing_list", "two_tax_groups", "is_multipack", "Допълнителни настройки Еконт"]
tags: [apps, shipping, courier, bulgaria, omniship, econt, settings]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 5
---

> Part of [[apps-econt]]; aspect of [[econt-settings-tab]] (section 8).

# Econt — Settings tab: Additional settings (three boxes)

## Purpose

Section 8 of the Econt Settings tab: the three inline-edit boxes — general settings (payer, defaults, offices countries, content description and fixed text, опис switches, multi-package), parcel & waybill settings (COD, agreement, declared value, paid-sync, payment after receiving / testing) and communication settings (SMS, invoice before COD, acknowledgments).

## Where to find it

Sidebar → Apps → install → **Econt** → **Settings** tab → **Additional settings**. Route: `apps.econt.settings` at `/admin/shipping/econt/settings`. Hub: [[econt-settings-tab]].

## What the merchant can do here

- Set general (weight / dimensions / content), parcel / waybill (COD + payouts), and communication (SMS, acknowledgments) preferences.
- Turn on the shipment опис and decide whether the fixed content text also goes into it.

## Settings & fields

### 8. Additional settings — three inline-edit sub-boxes

#### Box 1 — general settings
- **Who pay the shipping cost** (`side`) — radio: sender / receiver / other. The same setting is called the courier's default payer side on [[waybill-payer-side-default]].
- **Default weight for one item** (`default_weight`) — required, weight unit; 0.1 when the app is installed. Every product line with no weight (0) is sent to Econt's price quote with this weight; the quoted weight is the sum of each line's weight times its quantity. The weight on a waybill is the one on the waybill form ([[econt-waybill-form]]).
- **Send package dimensions** (`send_dimensions`) — switch.
- **Default width / depth / height for one item** — cm; only when `send_dimensions = 1`.
- **Offices from countries** (`officesCountries`) — multi-select; only when `to_office = 1`. Required.
- **Choose a content description** (`order_content`) — **Product name**, **Product SKU** or **Product barcode**: what the waybill's content (съдържание) lists after *"Поръчка: <order number>, "* — each product's name, SKU or barcode (its name when it has none), duplicates dropped, comma-separated. Econt receives the whole text as one shipment description; there is no separate note field. Rule: [[shipping-provider-mech-waybill-request]].
- **Fixed text for the shipment content** (`fixed_content`) — optional text, up to 100 characters, e.g. *"Car multimedia"*. When filled in, every new waybill's content (съдържание) becomes *"Поръчка: <order number>, <this text>"* instead of the order number plus the product names; this goes for the waybill form, where it can still be edited per waybill, and for waybills made without the form (Pick & Pack dispatch, [[apps-pick-and-pack]]). Help: *"When filled in, this text is used in the shipment content instead of the product names, e.g. "Car multimedia". You can still edit it on each waybill before generating it."* Empty = the product names, as before.
- **Inventory Enable** (`packing_list`) — switch (submits a shipment опис).
- **Use the fixed text in the inventory too** (`fixed_content_inventory`) — switch shown with **Inventory Enable**, **off by default**. On, every product line of the опис carries the fixed text instead of the product name; prices, quantities and weights stay the same. Off by default because under a department agreement Econt issues the customer's fiscal receipt from the опис, so the customer would see the fixed text instead of the product names (help: *"With a department agreement Econt issues the fiscal receipt from the inventory, so the customer will see this text instead of the product names."*). See [[online-sales-without-cash-register]].
- **"Online sales without cash register" agreement with Econt** (`department_agreement`) — switch shown with `packing_list`; sets how a cart-wide discount appears in the опис (negative line vs proportional). Enable only with a signed department contract — see [[econt-opis-department-agreement]].
- **I have an agreement with two tax groups** (`two_tax_groups`) — switch shown with `department_agreement` on, for an agreement with groups of 20% and 9%. See [[econt-opis-department-agreement]].
- **Multi-package shipment** (`is_multipack`) — switch.

#### Box 2 — parcel & waybill settings

Full COD / agreement / insurance semantics live on [[econt-cod-insurance]]; the in-UI fields:

- **Enable cash on delivery** (`cd`) — switch.
- **Will an agreement be used for cash on delivery?** (`cd_agreement`) — switch; depends on `cd = 1`.
- **Agreement** (`cd_agreement_num`) — select; depends on `cd_agreement = 1`. Required when shown.
- **Client number** (`key_word`) — select; can be cleared.
- **Payout method** (`payment_method`) — Cash / Credit; depends on `key_word` set.
- **Declared Value** (`oc`) — switch; **Declared Value over** (`oc_total`) — currency, only when `oc = 1`.
- **Automatically set order status to paid** (`sync_payments`) — switch, **PAID PLAN-FEATURE GATED** (`SHIPPING_PAYMENT_SYNC`); yellow alert if the plan lacks it.
- **Payment after receiving** (`pay_after_accept`) — switch. Mutually exclusive with `pay_after_test`.
- **Payment after testing** (`pay_after_test`) — switch. Mutually exclusive with `pay_after_accept`.

#### Box 3 — communication settings
- **Enable SMS notifications** (`sms`) — switch.
- **Deliver invoice before payment of cash on delivery service added** (`invoice_before_cd`) — switch; "may increase shipping rate".
- **Acknowledgment of receipt service added** (`dc`) — switch; "may increase the shipping rate".
- **Acknowledgment of receipt/Stock receipt service added** (`dc_cp`) — switch; mutex with `dc`.

## Business rules

- **`dc` ↔ `dc_cp` and `pay_after_accept` ↔ `pay_after_test` are pairwise mutex** — see the Business rules of [[econt-settings-tab]].
- Nothing auto-saves: changes are committed with the tab's sticky **Save changes** bar ([[econt-settings-tab]]).
- **No "add shipping to the cash-on-delivery amount" setting.** Whether the delivery price is collected together with the COD amount follows **Who pay the shipping cost**: sender pays → the COD amount is the full order total with shipping included (the merchant recoups the fee); receiver pays → the COD amount leaves shipping out, as the customer pays the courier for it directly ([[shipping-provider-mech-cod-amount]]).

## Related

- [[econt-settings-tab]] — the full ten-section Settings layout.
- [[apps-econt]] — Econt hub.
- [[econt-cod-insurance]] — COD / agreement / insurance semantics of Box 2.
- [[econt-opis-department-agreement]] — the department agreement and how a cart-wide discount appears in the опис.
- [[shipping-provider-mech-waybill]] — the shared `order_content` rule.
- [[online-sales-without-cash-register]] — why the fixed text in the опис reaches the fiscal receipt.
- [[apps-pick-and-pack]] — waybills made without the form.

## Open questions

- The Bulgarian labels of **Fixed text for the shipment content** and **Use the fixed text in the inventory too** come from the admin's translations held outside the code (verify the wording).
