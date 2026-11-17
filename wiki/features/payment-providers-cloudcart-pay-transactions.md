---
type: feature
nav_path: "Settings → Payment methods → CloudCart Pay → Transactions"
route_name: apps.cloudcart_pay.transactions
route_path: /admin/payment-providers/cloudcart_pay/transactions
aliases: ["CloudCart Pay transactions", "CloudCart Pay payments list", "Card payments list", "CloudCart Pay totals", "CloudCart Pay net amount", "CloudCart Pay export", "CloudCart Pay refunds list", "When was the payment paid out", "Транзакции CloudCart Pay", "Плащания с карта", "Експорт на плащанията CloudCart Pay"]
tags: [paymentproviders, payment-providers, cloudcart-pay, transactions, payments]
plan_gates: []
created: 2026-05-21
updated: 2026-11-17
source_count: 3
---
# CloudCart Pay — Transactions

## Purpose

The **Transactions** tab (Транзакции) lists every card payment this store took through its CloudCart Pay account, and every refund as a line of its own with a minus amount. Above the list, **totals cards** sum the payments, refunds, fees and net amount for the current filters. Each row shows the date, amount, currency, status, payout, payout day, payment method and reference; opening a row shows the card, cardholder, captured / refunded / fee / paid-out amounts, the bank's outcome and a link to the order. The list can be exported as CSV. The merchant uses it to check a single payment, answer "did the card really get charged?" and "when was it paid out?", see the fees, and reconcile with payouts.

## Sub-pages (in this cluster)

- [[cloudcart-pay-transactions-list-filters]] — the filter bar, the table columns, the expanded row, the order link, the empty states.
- [[cloudcart-pay-transactions-payouts]] — **Paid Out** / **Pending Payout**, the payout day, **Filter Dates By**, refunds as minus lines and whether they were taken from a payout.
- [[cloudcart-pay-transactions-totals]] — the Total Payments, Total Refunds, Total Fees and Net cards.
- [[cloudcart-pay-transactions-export]] — **Export** to CSV after a two-factor code: columns, large exports.
- [[cloudcart-pay-transactions-live-read]] — where the list is read from, test vs live environment, shared accounts, **Load More**, how the status filter works.
- [[cloudcart-pay-transactions-status-amount]] — how the status label (including **Partially Refunded**) and the amounts are worked out.

## Where to find it

Settings → Payment methods → CloudCart Pay → **Transactions** tab. Address: `/admin/payment-providers/cloudcart_pay/transactions`.

## What the merchant can do here

- **See the card payments and refunds**, newest first, 25 lines at a time — [[cloudcart-pay-transactions-list-filters]].
- **Filter** by order reference, payment ID, customer ID, status, payment method and date range (by transaction day or payout day); **Apply Filters** / **Clear**; **Show** all lines, payments or refunds.
- **See when each payment was paid out**, and which payout a refund was taken from — [[cloudcart-pay-transactions-payouts]].
- **Export** the loaded list as CSV — [[cloudcart-pay-transactions-export]].
- **Read the totals** for the filtered payments, per currency — [[cloudcart-pay-transactions-totals]].
- **Open a row** for the card, cardholder, captured, refunded, fee, outcome and order link.
- **Open the order** from the row.
- **Load More** and **Refresh** — [[cloudcart-pay-transactions-live-read]].

## Settings & fields

- **Filter bar**: Order Reference, Payment ID, Customer ID, Status (Succeeded / Pending / Failed / Refunded / Paid Out / Pending Payout, or all), Payment Method (Card / Apple Pay / Google Pay), From, To, Filter Dates By (Transaction / Paid Out), **Clear**, **Apply Filters**, **Export**; under them the **Show** switch (All / Payments / Refunds).
- **Totals cards**: Total Payments, Total Refunds, Total Fees, Net.
- **Table**: Date, Amount, Currency, Status, Payout, Paid Out On, Payment Method, Reference.
- **Opened row**: Card, Cardholder, Description, Captured, Refunded, Refunds, Fee, Paid Out Amount, Outcome, Order Reference, Customer, Created, Updated, Payment ID; on a refund line, the refund and its deduction.

Field-by-field detail is on [[cloudcart-pay-transactions-list-filters]].

## Business rules

- **Per environment and per store.** The list shows only this store's payments and only the environment the store charges in (test or live). It reads CloudCart's copy of the charges and refunds, refreshed every 10 minutes for the last 2 hours; the first opening copies the account's whole history. See [[cloudcart-pay-transactions-live-read]].
- **Totals cover the whole filter, not just the page.** They add up the same lines as the list and the export, with no limit. See [[cloudcart-pay-transactions-totals]].
- **Refunds are lines of their own.** Each refund shows dated when it was made, with a minus amount; the payment it refunds keeps its date and reads **Refunded** or **Partially Refunded**. See [[cloudcart-pay-transactions-status-amount]] and [[cloudcart-pay-transactions-payouts]].
- **Payouts.** Each payment shows **Paid Out** with the payout day, or **Pending Payout**; the payouts themselves, with their payments and refunds, are in the [[cloudcart-pay-payouts-history|payout history]] on the Payouts tab.
- **Fees.** The **Fee** of each payment and **Total Fees** show what CloudCart Pay charged; until 31 December 2026 the transaction fee is 0% ([[cloudcart-pay-pricing]]). The invoices for the fees are on the [[payment-providers-cloudcart-pay-tax-invoices|Tax Invoices tab]].
- **No account yet.** Without a connected account the tab shows *"Please complete the onboarding process first."*
- **Read-only.** No refunds from this list (they are made on the order — [[cloudcart-pay-refunds-webhooks]]), and only CloudCart Pay payments. **Export** downloads the list as CSV after a two-factor code ([[cloudcart-pay-transactions-export]]).
- **Staff access** needs the permission for the store's payment methods settings ([[settings-staff]]).

## Related

- [[csv-exports]] — the transactions export: **Settings** or **Payment providers** allows it; cells that look like a formula get a tab in front.
- [[payment-providers-cloudcart-pay]] — CloudCart Pay hub.
- [[payment-providers-cloudcart-pay-onboarding]] — needed before the tab shows anything.
- [[payment-providers-cloudcart-pay-tax-invoices]] — fee invoices.
- [[payment-providers-cloudcart-pay-payouts]] — where the money is paid out.
- [[cloudcart-pay-payouts-history]] — each payout with the payments and refunds in it.
- [[cloudcart-pay-refunds-webhooks]] — full and partial refunds.
- [[orders-details]] — the order each row links to.
- [[payment-status]] — payment statuses on orders.

## Open questions

- How far back the date filter can reach (CloudCart sets no limit).
