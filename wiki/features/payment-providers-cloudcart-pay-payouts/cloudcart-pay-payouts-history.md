---
type: feature
nav_path: "Settings → Payment methods → CloudCart Pay → Payouts → Payout History"
route_name: apps.cloudcart_pay.payouts
route_path: /admin/payment-providers/cloudcart_pay/payouts
aliases: ["Payout History", "CloudCart Pay payout history", "CloudCart Pay payouts list", "Which orders are in this payout", "Match a bank transfer to orders", "Payout breakdown", "Payout CSV", "Refunds Deducted", "Arrives On", "Whole Payout (All Stores)", "Other Movements", "История на изплащанията", "Кои поръчки са в това изплащане", "Разбивка на изплащане CloudCart Pay"]
tags: [paymentproviders, payment-providers, cloudcart-pay, payouts, reconciliation, csv]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 1
---

> Part of [[payment-providers-cloudcart-pay-payouts]]. See the hub for the other aspects (payout status, bank accounts, schedule and limits).

# Payouts — payout history

## Purpose

The **Payout History** section of the Payouts tab lists every payout CloudCart Pay sent to the merchant's bank account, newest first: the day, the amount, how many payments it carries, the refunds taken from it, when it arrives and its status. Opening a payout shows what it is made of: each payment paid out in it and each refund deducted from it, with a link to the order, and a CSV of the same lines.

### Aspect pages

- [[cloudcart-pay-payouts-history-breakdown]] — what an opened payout and its CSV show, why a payout is smaller, when its lines are published.

## Where to find it

Settings → Payment methods → CloudCart Pay → **Payouts** tab → **Payout History**, between the **Payout Status** card and **Bank Accounts**. Address: `/admin/payment-providers/cloudcart_pay/payouts`. Clicking a row (or its arrow) opens it.

## What the merchant can do here

- **See every payout**, 25 at a time, with **Load More** for older ones.
- **Open a payout** to see its payments, refunds and fees, and open each line's order.
- **Download CSV** of one payout's lines (the Transactions export narrowed to the payout, after the code step), to match the bank transfer to orders.
- There is no **Refresh** button: new payouts arrive by themselves (hourly check and payout notifications, see below); reopen the tab or reload the page to see them.

## Settings & fields

### The list

| Column | What it shows |
|---|---|
| **Paid Out On** | The payout's bank day: the day the money reaches the bank account, or the day the payout was made while CloudCart Pay gives no arrival day. Each payment and refund in it shows the same day on the [[payment-providers-cloudcart-pay-transactions|Transactions tab]]. |
| **Amount** | The amount of the bank transfer. On an account shared with other stores, this store's part of it (see below). |
| **Payments** | How many of the store's payments the payout carries; "-" until its contents are published. |
| **Refunds Deducted** | The refunds taken from this payout; "-" when none, or until its contents are published. |
| **Arrives On** | The day CloudCart Pay gives for the money to reach the bank account, shown as CloudCart Pay reports it; CloudCart does not work it out. |
| **Status** | **Paid** (green), **In Transit** (blue), **Pending** (amber), **Failed** (red) or **Canceled** (grey). |

### An opened payout and its CSV

An opened payout shows its figures (**Payments (n)**, **Refunds (n)**, **Fees**, **Other Movements** when any, **Paid Out**, and **Whole Payout (All Stores)** on a shared account), the **Payout ID**, **Download CSV**, and one line per payment and refund with its order. The figures, the line columns and the CSV's columns are on [[cloudcart-pay-payouts-history-breakdown]].

## Business rules

### Matching a bank transfer to orders

Find the payout by **Paid Out On** or by its **Amount**, open it, and read the orders on its lines; **Download CSV** gives the same lines for a spreadsheet. The Transactions tab answers the other way round: for any payment it shows the payout day, and **Filter Dates By** → **Paid Out** with that day as **From** and **To** lists the payments of that payout ([[cloudcart-pay-transactions-payouts]]).

### Why a payout is smaller, and when its lines appear

A payout pays out payments less their fees and takes off refunds made after their payment was paid out; chargebacks and other costs can also be taken from it. Its lines are published once it is paid and reconciled; CloudCart reads a payout as soon as Paypercut reports it, and also checks for new payouts every hour while CloudCart Pay is **Active** in a store on the account. This is the payout list; the **Paid Out** marks on single payments in the Transactions tab come from a separate read of the payments, every 6 hours ([[cloudcart-pay-transactions-payouts]]). There is no export of the whole payout list; **Download CSV** is per payout, and the Transactions export carries each payment's payout ([[cloudcart-pay-transactions-export]]). Details on [[cloudcart-pay-payouts-history-breakdown]].

### Empty list

With an account but no payout yet: *"No payouts yet. Each payout shows here once Paypercut has sent it; until then, the payout day of each payment is on the Transactions tab."* Without a connected account: *"Please complete the onboarding process first."*

### Shared account

Payouts belong to the account, so a store sharing an account sees every payout of that account. Once a payout's lines are published, **Amount** and **Paid Out** show only this store's payments and refunds, and **Whole Payout (All Stores)** shows the full transfer; before that, **Amount** shows the full transfer. A payout that carries none of this store's payments shows a zero amount. See [[cloudcart-pay-account-model]].

### Environment

Only payouts of the environment the store charges in (test or live) are listed, as on the Transactions tab ([[cloudcart-pay-transactions-live-read]]).

### Read-only

Nothing here moves money: there is no manual payout, no retry of a failed payout and no change of schedule ([[cloudcart-pay-payouts-schedule-limits]]). A **Failed** payout is shown with its status only: CloudCart keeps no failure reason, sends no e-mail or admin notification about a payout (failed or not), and cannot send it again. Payouts are made by Paypercut, so why one failed and when the money goes out again is answered on CloudCart Pay's side, not in the admin.

### Staff access

Like the rest of the CloudCart Pay tabs, it needs the permission for the store's payment methods settings ([[settings-staff]]).

## Related

- [[payment-providers-cloudcart-pay-payouts]] — hub.
- [[cloudcart-pay-payouts-history-breakdown]] — an opened payout, its CSV, why it is smaller, when its lines appear.
- [[payment-providers-cloudcart-pay-transactions]] — every payment and refund, with its payout day.
- [[cloudcart-pay-transactions-payouts]] — the payout columns and the **Paid Out** filter on the Transactions tab.
- [[cloudcart-pay-transactions-export]] — the CSV of the Transactions list.
- [[cloudcart-pay-refunds-webhooks]] — refunds and when they are taken from a payout.
- [[cloudcart-pay-payouts-schedule-limits]] — what the Payouts tab still does not do.
- [[cloudcart-pay-account-model]] — shared accounts.
- [[orders-details]] — the order each line links to.

## Open questions

- Bulgarian labels of **Payout History** and its columns, statuses and figures: they are not in the code nor in the CloudCart Pay translation seed (which holds only **Payments** = Плащания, **Load More** = Зареди още, **Bank Accounts** = Банкови сметки, **Payout Status** = Статус на изплащането), so they live only in the admin's production translation table. "История на изплащанията" in the aliases is a search wording, not a confirmed label.
