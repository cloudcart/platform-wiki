---
type: feature
nav_path: "Settings → Payment methods → CloudCart Pay → Payouts → Payout History"
route_name: apps.cloudcart_pay.payouts
route_path: /admin/payment-providers/cloudcart_pay/payouts
aliases: ["Payout breakdown", "Payout CSV", "Which orders are in this payout", "Why is my payout smaller", "Other Movements", "Whole Payout (All Stores)", "Payout lines not published", "The payout lines could not be loaded", "Arrives on", "Gross", "Пристига на", "Бруто", "Разбивка на изплащане CloudCart Pay", "Кои поръчки са в това изплащане"]
tags: [paymentproviders, payment-providers, cloudcart-pay, payouts, reconciliation, csv]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 1
---

> Part of [[payment-providers-cloudcart-pay-payouts]]; an aspect of [[cloudcart-pay-payouts-history]].

# Payouts — an opened payout and its CSV

## Purpose

What an opened payout in **Payout History** shows: its figures (payments, refunds, fees, other movements, what was paid out), one line per payment and refund with a link to the order, and the **Download CSV** of those lines; why a payout is smaller than the day's sales; and when a payout's lines are published and read. It is the page for "which orders are in this bank transfer?" and "why is this payout smaller?".

## Where to find it

Settings → Payment methods → CloudCart Pay → **Payouts** tab → **Payout History** → click a payout row (or its arrow). Address: `/admin/payment-providers/cloudcart_pay/payouts`.

## What the merchant can do here

- **Open a payout** to see its payments, refunds and fees, and open each line's order.
- **Download CSV** of one payout's lines (after the code step), to match the bank transfer to orders in a spreadsheet.

## Settings & fields

### An opened payout

The figures at the top:

| Figure | What it is |
|---|---|
| **Payments (n)** | The payments paid out in it and their sum. |
| **Refunds (n)** | The refunds deducted from it and their sum, or "-". |
| **Fees** | CloudCart Pay's fees on those lines ([[cloudcart-pay-pricing]]). |
| **Other Movements** | Shown only when the payout holds money that is neither a payment nor a refund. |
| **Paid Out** | What the lines add up to: the payout, or this store's part of it on a shared account. |
| **Whole Payout (All Stores)** | Only on a shared account: the whole bank transfer. |

Under them, the **Payout ID** and **Download CSV**, then one line per payment and refund:

| Column | What it shows |
|---|---|
| **Type** | **Charge** (green) for a payment, **Refund** (red) for a refund. |
| **Order** | The order number as a link to the order ([[orders-details]]). |
| **Date** | When the payment was made, or when the refund was made. |
| **Payment Method** | The wallet (e.g. "Google Pay"), or the card brand and its last four digits. |
| **Amount** | What the line adds to the payout: a payment less its fee, a refund as a minus amount. |

Payments come first, then refunds, each oldest first.

### Download CSV

**Download CSV** runs the [[cloudcart-pay-transactions-export|Transactions export]] narrowed to this payout, so the file has the same columns in the same order as that export and one spreadsheet or importer reads both. Like every admin export it asks for the two-factor code first ([[account-cc2fa]]). The file `cloudcart-pay-payout-<payout ID>.csv` has one row per payment paid out in the payout and per refund taken from it. Its last two columns come from the payout:

- **Arrives on** (Пристига на) — the day CloudCart Pay gives for the money to reach the bank account.
- **Gross** (Бруто) — what a payment brought into the payout before fees; empty on refund rows, for which CloudCart Pay gives no gross.

Amounts are plain decimals with a point (e.g. "6289.07", "-16.48"), and the file opens with Cyrillic intact in Excel. The button is greyed out while the lines load or when there are none.

## Business rules

### Why a payout is smaller than the day's sales

A payout pays out payments less their fees, and takes off any refund made after its payment had already been paid out. Such a refund shows in **Refunds Deducted** and as a **Refund** line. A refund made before the payment was paid out is not deducted from anything: the payment was simply paid out with less. Under the agreement, chargebacks and related costs can also be taken from payouts ([[cloudcart-pay-merchant-terms]]); money in a payout that is neither a payment nor a refund shows under **Other Movements**, and as lines of its own after the refunds, each under the name CloudCart Pay's payout report gives it. CloudCart names no such kind itself: whatever the report lists that is not a payment or a refund lands there. On an account shared with other stores, such a line counts for this store only when it belongs to one of its payments.

### Contents follow the payout

A payout's lines are published once it is paid and CloudCart Pay has reconciled it. Until then the opened row says *"The payments and refunds in this payout are not published by Paypercut yet."* (Paypercut runs the payment platform behind CloudCart Pay), and **Payments** and **Refunds Deducted** show "-". CloudCart checks for new payouts about every hour and reads a payout's lines in the hour after they are published, newest payouts first. These checks run while CloudCart Pay is switched on (**Active**) in a store on the account; with it switched off, new payouts stop appearing until it is on again. Once a refund's payout is known, the Transactions tab shows that payout's day on the refund ([[cloudcart-pay-transactions-payouts]]).

If the lines cannot be loaded when a payout is opened, it shows *"The payout lines could not be loaded."*; opening it again (or reloading the page) retries.

## Related

- [[payment-providers-cloudcart-pay-payouts]] — hub.
- [[cloudcart-pay-payouts-history]] — the payout list, empty states, shared accounts, read-only rules.
- [[cloudcart-pay-transactions-payouts]] — the payout day of each payment on the Transactions tab.
- [[cloudcart-pay-transactions-export]] — the export the payout CSV is narrowed from.
- [[account-cc2fa]] — the code step before the download.
- [[cloudcart-pay-pricing]] — the fees.
- [[cloudcart-pay-merchant-terms]] — chargebacks and costs taken from payouts.
- [[orders-details]] — the order each line links to.

## Open questions

- Which kinds CloudCart Pay's payout report uses for chargebacks and other costs (the names shown under **Other Movements**): set by the report, not by CloudCart's code; seen only on real payouts.
