---
type: feature
nav_path: "Apps → N18 Audit"
route_name: apps.n18_audit.overview
route_path: /admin/apps/n18_audit, /admin/apps/n18_audit/settings
aliases: ["N18 file currency", "N18 EUR BGN", "N18 paym", "N18 payment type code", "N18 pos_n proc_id trans_n", "N18 e_shop_type", "N18 EIK", "одиторски файл валута", "вид плащане paym"]
tags: [apps, administration, fiscal, audit, compliance, bulgaria, export]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 2
---

> Part of [[apps-n18-audit]].

# N18 Audit — how the file's values are written

## Purpose

How each value of a month's N18 audit file is filled: the header (company number, UIN, address, e-shop type), the currency and amounts of sales and reversals, the NAP payment-type code, the terminal, transaction and provider numbers, and the text clean-up. Which orders enter the file, and their document numbers, are on [[apps-n18-audit-report-contents]].

## Where to find it

Sidebar → Apps → **N18 Audit**. The values come from the orders, the invoicing company details and the boxes on the **Settings** tab ([[apps-n18-audit-settings]]); they are seen by downloading a generated file ([[apps-n18-audit-generation]]).

## What the merchant can do here

- Set the values that have a box: the UIN, the store address, the return method, and per payment provider the **Virtual POS terminal number** and **Payment service provider ID** ([[apps-n18-audit-settings]]).
- Set the company registration number (EIK) in the invoicing company details ([[settings-invoicing-issuer-block]]); the app asks for it before the first generation.

## Settings & fields

No fields of its own.

## Business rules

### The file header

- **`eik`** — the company registration number from the invoicing company details. Generation is refused while it is empty.
- **`e_shop_n`** — the UIN from the Settings tab.
- **`domain_name`** — the address stored in the Settings tab's store address box (saving the tab stores the primary address shown there by default); while nothing is stored, the store's primary address at the moment of generation.
- **`e_shop_type`** — always **1**, the schema's indicator for the merchant's own domain (2 would be an online platform). There is no setting for it.
- **`creation_date`** — the generation date; **`mon`** / **`god`** — the reporting month and year.

All of them are fixed when the file is generated; a stored file is not rebuilt from later settings.

### Currency

Amounts are written in **BGN when the date is before 1 January 2026** and in **EUR from then on** (Bulgaria's euro adoption — see [[apps-bgn2eur]]). For a sale the date is its document date (the order date when there is none); for a reversal, the reversal or return date. A EUR order dated before 2026 is converted to BGN, and a BGN order dated from 2026 to EUR, at the fixed **1.95583** rate. The schema's own field descriptions, written before the euro, still say *"в лв."*.

### Amounts

- **Per sale**: goods value **without VAT** (`ord_total1`), **discount** (`ord_disc`), **VAT** (`ord_vat`) and **total with VAT** (`ord_total2`), kept so that total without VAT − discount + VAT = total with VAT. Each line carries its name (up to 200 characters), quantity, unit price without VAT, VAT rate, VAT and line total. Paid product options are separate lines; taxes and the shipping charge are lines of their own, except shipping that the receiver pays the courier through an integration.
- **Per reversal**: a whole-order reversal carries the order total (less shipping that the receiver paid the courier through an integration); a partial return carries the return's total. Reversal amounts are positive and summed into `<r_total>`, with their count in `<r_ord>`.
- **`r_paym`** on every reversal is the Settings tab's **How to return the amount** (1 By bank, 2 By credit/debit card, 3 Cash, 4 Other; 4 when never set).

### Payment type (`paym`)

- Each sale's code is the NAP payment type CloudCart stores on its payment provider (`n18_type`); no screen changes it.
- An order paid entirely from the store wallet gets **5**, with no terminal, transaction or provider number ([[virtual-wallet-vat-documents]]).
- **Cash on delivery (наложен платеж)** is not merged into bank transfer: on a shipping method with **Use postal money order** on, code **3**; through a courier integration with **Money transfer** (`money_transfer`) on when the order was placed, the provider's own type; through a courier integration without it, code **5**; on a method with no courier integration, the provider's own type.
- The code sets `n18_type` only where a provider's registration ships with it: **4** for Revolut, iCard, PayPal credit & debit cards and SimplePay, **2** for Fusion Pay RO, **5** for the wallet. For the others (CloudCart Pay, myPOS, Stripe, Borica Way4, Fibank, Bank Wire Transfer, …) the value is held only in the production catalogue; the `paym` of that provider's sales in a generated file shows it, and the Settings tab shows boxes for providers whose type is 2 or 4.

### Terminal, transaction and provider numbers

- **`pos_n`** (every sale except a wallet-only one): the terminal ID the gateway returned with the payment, if any, otherwise the provider's **Virtual POS terminal number** box.
- **`trans_n`**: CloudCart's own payment number, not the gateway's transaction ID.
- **`proc_id`** (every sale except a wallet-only one), in this order: the provider's **Payment service provider ID** box when filled; otherwise CloudCart's built-in identifier for providers that have one (**myPOS: 700880**, the identifier of myPOS Limited); otherwise the provider's **Virtual POS terminal number**.
- A store that fills nothing gets the terminal number repeated as `proc_id`, except myPOS, which gets 700880. The **Payment service provider ID** box was added on 2026-11-13.

### Text values

`&` becomes " and ", `<` and `>` become a space, repeated spaces collapse, and characters that have no Windows-1251 form (such as narrow no-break or zero-width spaces) become a plain space or are dropped, because NAP's validator rejects XML entities and anything outside Windows-1251.

## Related

- [[apps-n18-audit]] — hub.
- [[apps-n18-audit-report-contents]] — which orders enter the file, and their document numbers.
- [[apps-n18-audit-settings]] — the boxes behind `e_shop_n`, `domain_name`, `r_paym`, `pos_n` and `proc_id`.
- [[settings-invoicing-issuer-block]] — the company details behind `eik`.
- [[apps-bgn2eur]] — Bulgaria's euro adoption.
- [`dec_audit-schema-cheatsheet.md`](../../resources/dec_audit-schema-cheatsheet.md) — the schema's field reference.

## Open questions

- The `n18_type` of CloudCart Pay, myPOS, Stripe, Borica Way4, Fibank, Bank Wire Transfer and the other providers without a registration file is held only in the production catalogue (a development copy has CloudCart Pay 2, Borica Way4 2, myPOS 4, Stripe 4).
