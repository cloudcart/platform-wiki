---
type: feature
nav_path: "Settings → Payment methods → CloudCart Pay → Transactions → Live read & environment"
route_name: apps.cloudcart_pay.transactions
route_path: /admin/payment-providers/cloudcart_pay/transactions
aliases: ["CloudCart Pay transactions live read", "Transactions test vs live", "CloudCart Pay test payments not shown", "Transactions Load More", "Transactions status filter", "Transactions refresh"]
tags: [paymentproviders, payment-providers, cloudcart-pay, transactions, payments, pagination]
plan_gates: []
created: 2026-06-10
updated: 2026-11-17
source_count: 3
---

> Part of [[payment-providers-cloudcart-pay-transactions]]. See the hub for the other aspects (list and filters, payouts and refund lines, totals, export, status and amounts).

# Transactions — where the list comes from & environment

## Purpose

Where the Transactions list comes from and why it shows what it shows. CloudCart keeps a **copy of every charge and refund** per account, and the tab, its totals and the export read it. The first opening of the tab copies the account's whole history; only when that copy cannot be made does the tab read CloudCart Pay live, without refund lines and payout filters. It covers only **this store's payments**, even when the account serves several stores, and only the environment (test or live) the store charges in. This page also explains **Load More**, **Refresh** and how the **Status** filter finds refunds. It is the page for "why can't I see my test payment?" and "why does a refund show late?".

## Where to find it

Settings → Payment methods → CloudCart Pay → **Transactions** tab. The only controls involved are **Refresh** at the top and **Load More** under the table; the environment is shown read-only in the page header.

## What the merchant can do here

- **Refresh** — reads the list and the totals again.
- **Load More** — adds the next 25 lines under the list.
- The merchant **cannot** switch between test and live payments: the environment is set by CloudCart for the whole platform.

## Settings & fields

No settings. What the tab sends with each read:

| What | Comes from | Effect |
|---|---|---|
| Environment | The platform's test/live setting | Only payments of that environment are listed. |
| Store | The store's connected account | Only this store's payments are listed, also on a shared account. |
| Status | The **Status** filter | **Succeeded**, **Pending**, **Failed** match the payment's state; **Refunded** matches any payment with a refund; **Paid Out** / **Pending Payout** match the payout ([[cloudcart-pay-transactions-payouts]]). |
| Dates | **From** / **To**, **Filter Dates By** | Start of the From day to end of the To day, by the day of the payment or refund, or by the payout day. |
| Lines | **Show** | Payments, refunds, or both. |
| Page | **Load More** | 25 lines per page. |

## Business rules

### Where the payments are read from

CloudCart's copy is refreshed every 10 minutes for the last 2 hours, once after each completed payment, every 6 hours for the last 7 days (to pick up payouts), and daily for a rolling 35-day window, as refunds can land on old payments. Payments whose refunds do not add up are read again one by one, so each refund becomes a line. A refund made from CloudCart is read at once. Opening the first page re-reads the last 2 hours. A refund or dispute made outside CloudCart can therefore show with up to a day's delay, unless it falls within those 2 hours.

### The first opening copies the history

An account whose history is not copied yet (one connected recently) gets all of it copied when the tab, its totals or the export is first opened; that first opening can take longer. If the copy cannot be made at that moment, the tab reads CloudCart Pay live instead: payments only, no refund lines, and a payout filter or **Show** → **Refunds** answers *"The payments could not be read from CloudCart Pay right now. Please try again in a few minutes."* Accounts are also copied in the background.

### Per environment, account and store

- **Environment.** A payment made in the test environment never appears while the store charges in the live environment, and the other way round. A merchant who "can't find" a payment should check the environment badge in the page header first.
- **Account.** After the store disconnects and links another account, the tab shows the new account's payments; there is nothing to clear.
- **Store.** On an account shared by several stores, the tab shows a notice naming the others and lists only this store's payments ([[cloudcart-pay-account-model]]).

### How the Status filter finds refunds

A refund does not change a payment's own state, which stays succeeded. So **Refunded** lists the payments with a refunded amount, fully or partially refunded, together with the refund lines. The label in the row then says which one it is — see [[cloudcart-pay-transactions-status-amount]]. To see only the refunds, use **Show** → **Refunds**.

### Load More

The list loads 25 lines at a time (payments and refunds together), newest first. **Load More** fetches the next 25 and disappears when there are no more. The totals cards are not recalculated by **Load More**; they already cover every matching line ([[cloudcart-pay-transactions-totals]]).

### Refresh, Apply Filters, Clear

Each of them reads the first page again and recalculates the totals.

### No account

Without a connected account nothing is read and the tab shows *"Please complete the onboarding process first."*

### Staff access

The tab and its reads are available only to staff whose role allows the store's payment methods settings ([[settings-staff]]).

## Related

- [[payment-providers-cloudcart-pay-transactions]] — hub.
- [[cloudcart-pay-transactions-list-filters]] — the filter bar.
- [[cloudcart-pay-transactions-totals]] — the totals.
- [[cloudcart-pay-account-model]] — the account and the test/live environment.
- [[payment-providers-cloudcart-pay-onboarding]] — needed before anything is listed.
- [[payment-providers-cloudcart-pay-payouts]] — payout status and bank accounts, read live; the payout history, kept in CloudCart's copy ([[cloudcart-pay-payouts-history]]).
- [[cloudcart-pay-transactions-payouts]] — payout columns and refund lines.

## Open questions

- How far back the date filter can reach (CloudCart sets no limit).
