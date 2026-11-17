---
type: feature
nav_path: "Settings → Payment methods → CloudCart Pay → Transactions → Totals"
route_name: apps.cloudcart_pay.transactions
route_path: /admin/payment-providers/cloudcart_pay/transactions
aliases: ["CloudCart Pay totals", "Total Payments", "Total Refunds", "Total Fees", "Net CloudCart Pay", "How much did I earn with CloudCart Pay", "Общо плащания CloudCart Pay", "Такси общо CloudCart Pay"]
tags: [paymentproviders, payment-providers, cloudcart-pay, transactions, totals, fees]
plan_gates: []
created: 2026-10-06
updated: 2026-11-17
source_count: 2
---

> Part of [[payment-providers-cloudcart-pay-transactions]]. See the hub for the other aspects (list and filters, payouts and refund lines, export, live read, status and amounts).

# Transactions — totals

## Purpose

The **totals cards** at the top of the Transactions tab add up every line that matches the current filters: what was captured, what was refunded (the refunds made in the period), what CloudCart Pay charged in fees, and what is left (**Net**). They add up the same lines as the list and the CSV export. They answer "how much did I take with CloudCart Pay this month?" and "how much went on fees?" without adding up rows by hand.

## Where to find it

Settings → Payment methods → CloudCart Pay → **Transactions** tab, in the filter card, under the filters. The cards appear once there is something to total.

## What the merchant can do here

- **Read the totals** for the current filters.
- **Total by payout day** with **Filter Dates By** → **Paid Out** ([[cloudcart-pay-transactions-payouts]]).
- **Change the filters** (for example **From** / **To** for a month) and press **Apply Filters** to total a different set.
- **Read the totals per currency** when the account took payments in more than one currency.

## Settings & fields

Up to four cards per currency:

| Card | Amount | Second line |
|---|---|---|
| **Total Payments** | Sum of the amounts captured by the matching payments. | "<n> payments" — every matching payment counted, including failed and pending ones. |
| **Total Refunds** | Sum of the matching refund lines: the refunds made in the period (or, with **Filter Dates By** → **Paid Out**, deducted from payouts in it). | "<n> refunded" — the number of refunds. Shown in amber when above zero. |
| **Total Fees** | Sum of CloudCart Pay's fees on the matching payments. | — |
| **Net** | Total Payments − Total Refunds − Total Fees. | — |

**Show** → **Payments** hides **Total Refunds**; **Show** → **Refunds** hides **Total Payments** and **Total Fees**, leaving the refunds and **Net**.

When the account has payments in several currencies, each currency gets its own row of cards, headed by the currency code. Currencies are never added together.

Totals read from CloudCart's copy have no limit. Only when the tab has to read CloudCart Pay live ([[cloudcart-pay-transactions-live-read]]) do they stop at 5000 payments, with this note: *"Totals cover only the first 5000 matching payments. Narrow the filters for an exact figure."*

## Business rules

### The whole filter, not the visible page

The totals cover **every line matching the filters**, not only the 25 rows loaded in the table. **Load More** therefore does not change them; **Apply Filters**, **Clear** and **Refresh** recalculate them.

### Only captured money counts

Failed, pending and not-captured payments add nothing to **Total Payments** (their captured amount is zero), but they are included in the "<n> payments" count. A status filter changes both accordingly.

### A refund counts when it is made

A refund counts in the period in which it was made, not in the period of the payment it refunds: a payment taken in October and refunded in November adds to October's **Total Payments** and to November's **Total Refunds**. With **Filter Dates By** → **Paid Out**, a refund counts on the day of the payout it was taken from, once that is known ([[cloudcart-pay-transactions-payouts]]).

### The 5,000 limit applies only to the live read

Totals from CloudCart's copy are exact however many lines match. Only while the tab reads CloudCart Pay live are they added up over at most 5,000 payments; beyond that the note above appears, and a shorter date range gives an exact figure.

### Fees and the promotion

**Total Fees** adds up the fee of each payment. Until 31 December 2026 CloudCart Pay charges a 0% transaction fee ([[cloudcart-pay-pricing]]). The invoices for fees are on the [[payment-providers-cloudcart-pay-tax-invoices|Tax Invoices tab]].

### Net and payouts

With the default dates, **Net** is what the period's payments brought less its refunds and fees; it is not a statement of what was paid out. With **Filter Dates By** → **Paid Out**, **Net** comes close to what the payouts of those days brought, less the refunds known to be taken from them. Each payout's exact amount, with anything else in it, is in the [[cloudcart-pay-payouts-history|payout history]] on the Payouts tab.

### Same environment and account as the list

Like the list, the totals cover only this store's payments, even on an account shared with other stores, in the environment the store charges in ([[cloudcart-pay-transactions-live-read]]).

## Related

- [[payment-providers-cloudcart-pay-transactions]] — hub.
- [[cloudcart-pay-transactions-list-filters]] — the filters the totals follow.
- [[cloudcart-pay-transactions-status-amount]] — how amounts are shown.
- [[payment-providers-cloudcart-pay-tax-invoices]] — fee invoices.
- [[payment-providers-cloudcart-pay-payouts]] — payouts.
- [[cloudcart-pay-payouts-history]] — each payout's amount and lines.
- [[cloudcart-pay-transactions-payouts]] — paid-out dates and refund lines.
- [[cloudcart-pay-transactions-export]] — the CSV that adds up the same way.
- [[cloudcart-pay-pricing]] — fees.

## Open questions

- Bulgarian labels of the four cards (not in the translation files read).
