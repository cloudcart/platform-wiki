---
type: feature
nav_path: "Settings → Payment methods → CloudCart Pay → Transactions → Payouts & refund lines"
route_name: apps.cloudcart_pay.transactions
route_path: /admin/payment-providers/cloudcart_pay/transactions
aliases: ["Paid Out", "Pending Payout", "Paid Out On", "Paid Out Amount", "Filter Dates By", "When was this payment paid out", "Refund lines CloudCart Pay", "Deducted", "To Be Deducted", "Not Deducted", "Refund taken from payout", "Show Payments Refunds", "Изплатено", "Очаква изплащане", "Удържано от изплащане", "Кога е изплатено плащането"]
tags: [paymentproviders, payment-providers, cloudcart-pay, transactions, payouts, refunds]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 1
---

> Part of [[payment-providers-cloudcart-pay-transactions]]. See the hub for the other aspects (list and filters, totals, export, live read, status and amounts).

# Transactions — payouts & refund lines

## Purpose

The Transactions tab shows, for every payment, whether it has been paid out to the merchant's bank and on which day, and lists every refund as a line of its own, dated when it was made, with a minus amount and what is known of the payout it was taken from. It is the page for "when was this order's money paid out?", "which payments are still to be paid out?" and "was this refund taken from my payout?". The payouts themselves, each with its payments and refunds, are on [[cloudcart-pay-payouts-history]].

### Aspect pages

- [[cloudcart-pay-transactions-refund-lines]] — what a refund line's payout label means and when its payout becomes known.

## Where to find it

Settings → Payment methods → CloudCart Pay → **Transactions** tab: the **Payout** and **Paid Out On** columns of the table, **Paid Out Amount** and **Refunds** in an opened payment, the opened refund line, and in the filter card **Filter Dates By**, the **Paid Out** and **Pending Payout** statuses and the **Show** switch.

## What the merchant can do here

- **See the payout of each payment**: **Paid Out** with its day, or **Pending Payout**.
- **List the payments of one payout**: **Filter Dates By** → **Paid Out**, with the payout day as **From** and **To**.
- **List what is still to be paid out**: **Status** → **Pending Payout**.
- **See refunds as lines**: switch **Show** to **Refunds**, or leave it on **All**.
- **See whether a refund was taken from a payout**, and from which day's.

## Settings & fields

### On a payment

| Field | What it shows |
|---|---|
| **Payout** column | **Paid Out** (green): paid out to the bank. **Pending Payout** (amber): captured and not refunded in full, no payout yet. Empty: never captured, refunded in full before any payout, or nothing to say yet. A payment refunded in full after its payout stays **Paid Out**. |
| **Paid Out On** column | The payout's bank day once the payout's lines are read: the day the money reaches the bank account, or the day the payout was made when CloudCart Pay gives no arrival day. Before that, the day CloudCart Pay gives with the payment. A calendar day, not moved to the store's time zone. |
| **Paid Out Amount** (opened row) | The payment less its fee: what the payout brought for it. A later refund does not reduce it, and a payment refunded in full after its payout still shows it (the captured amount less the fee). |
| **Refunds** (opened row) | Each refund of the payment, with its amount and time. |

### On a refund line

Each refund is a line of its own, dated when it was made, with a minus **Amount** and a **Payout** label: **Deducted** (with the payout's day), **To Be Deducted**, **Not Deducted** or **Pending Payout**. The labels, the opened refund line and when each label applies: [[cloudcart-pay-transactions-refund-lines]].

### Filters

| Control | Values | Effect |
|---|---|---|
| **Filter Dates By** | **Transaction** (default), **Paid Out** | Whether **From** / **To** mean the day a payment or refund was made, or the payout day: the day a payment was paid out, or the day of the payout a refund was taken from. |
| **Status** → **Paid Out** | | Paid-out payments, together with the refunds deducted from payouts. |
| **Status** → **Pending Payout** | | Payments captured and not refunded in full that have no payout yet. Refund lines are left out. |
| **Show** | **All** (default), **Payments**, **Refunds** | Which lines the list and the totals show. It applies at once, without **Apply Filters**. |

The other statuses describe a payment: **Refunded** lists the payments with a refund, together with their refund lines; **Succeeded**, **Pending** and **Failed** list payments only.

## Business rules

### When a payout shows

CloudCart Pay does not announce a payment's payout, so CloudCart reads it: the last 7 days of payments every 6 hours, and the last 35 days once a day. When a payment is paid out is decided by Paypercut, not by CloudCart ([[cloudcart-pay-payouts-schedule-limits]]), and the day of each payout shows in **Paid Out On** and on [[cloudcart-pay-payouts-history]]. **Paid Out** can appear some hours after the money actually left. Opening the tab does not fetch payouts on the spot, and these reads run only while CloudCart Pay is switched on (**Active**) in a store on the account.

### Paid-out dates and totals

The payments and the refunds of one payout carry the same day, the payout's bank day, as **Paid Out On** in the [[cloudcart-pay-payouts-history|payout history]] does. With **Filter Dates By** → **Paid Out**, the [[cloudcart-pay-transactions-totals|totals]] add up the payments paid out on those days and the refunds deducted on them, so **Net** comes close to what those payouts brought, and the export's **Paid out amount** adds up to them. Anything else in a payout (**Other Movements**) is only on [[cloudcart-pay-payouts-history]].

### Needs the store's copy

The payout columns, the **Paid Out** / **Pending Payout** statuses, the paid-out dates and the refund lines exist only in CloudCart's copy of the account's history. The tab copies the whole history on its first opening; if that cannot be done at the moment, a payout filter answers *"The payments could not be read from CloudCart Pay right now. Please try again in a few minutes."* and the list without payout filters shows payments only ([[cloudcart-pay-transactions-live-read]]).

### The same in the export

The CSV export carries the payout value, the paid-out day and amount of every line, and the payout's **Arrives on** day and **Gross** at the end ([[cloudcart-pay-transactions-export]]). A payout's own **Download CSV** is the same export narrowed to that payout.

## Related

- [[payment-providers-cloudcart-pay-transactions]] — hub.
- [[cloudcart-pay-transactions-refund-lines]] — refund lines and their deduction from payouts.
- [[cloudcart-pay-payouts-history]] — each payout with its payments and refunds.
- [[cloudcart-pay-transactions-list-filters]] — the rest of the filter bar and table.
- [[cloudcart-pay-transactions-totals]] — totals by transaction day or payout day.
- [[cloudcart-pay-transactions-export]] — the CSV.
- [[cloudcart-pay-refunds-webhooks]] — making refunds.
- [[cloudcart-pay-merchant-terms]] — deductions from payouts under the agreement.

## Open questions

- Bulgarian labels of the badges and filters on screen (**Paid Out**, **Pending Payout**, **Deducted**, **To Be Deducted**, **Not Deducted**, **Filter Dates By**, **Show**): not in the code nor in the CloudCart Pay translation seed, so they live only in the admin's production translation table. The Bulgarian aliases are the CSV export's labels, which the code does hold.
