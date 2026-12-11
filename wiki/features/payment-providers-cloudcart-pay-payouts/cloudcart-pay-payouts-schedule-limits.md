---
type: feature
nav_path: "Settings → Payment methods → CloudCart Pay → Payouts → Schedule & limits"
route_name: apps.cloudcart_pay.payouts
route_path: /admin/payment-providers/cloudcart_pay/payouts
aliases: ["CloudCart Pay payout schedule", "When will I get paid CloudCart Pay", "Settlement currencies", "Delete bank account CloudCart Pay", "Кога се изплащат парите CloudCart Pay", "Поддържани валути за разплащане"]
tags: [paymentproviders, payment-providers, cloudcart-pay, payouts, schedule, currency]
plan_gates: []
created: 2026-06-10
updated: 2026-11-18
source_count: 3
---

> Part of [[payment-providers-cloudcart-pay-payouts]]. See the hub for the other aspects (payout status, payout history, bank accounts).

# Payouts — schedule & limits

## Purpose

What the Payouts tab does **not** do: no payout schedule to change, no manual payout, no editing or deleting of bank accounts. It also lists the settlement currencies and the one currency difference with the onboarding. The page exists so support can answer "when will the money arrive?" and "can I change when I get paid?" without promising controls that are not there. The list of payouts is in the [[cloudcart-pay-payouts-history|payout history]].

## Where to find it

Settings → Payment methods → CloudCart Pay → **Payouts** tab. The limits apply to the whole tab; the only related element on screen is **Supported Settlement Currencies** (Поддържани валути за разплащане) at the bottom.

## What the merchant can do here

- **Read the supported settlement currencies** and the account's default currency.
- **See past payouts**, their arrival day and status in the [[cloudcart-pay-payouts-history|payout history]].
- The merchant **cannot**: change how often payouts happen, trigger or retry a payout, set a minimum balance, edit or delete a bank account, or change the default on an existing row.

## Settings & fields

**Supported Settlement Currencies** — a read-only row: **EUR, USD, DKK, SEK, NOK, GBP, CHF, CZK, HUF, PLN, RON**.

There are no schedule or limit fields.

## Business rules

### Payouts are listed, not controlled

The **Payout History** section lists every payout with its day, amount, arrival day and status (**Paid**, **In Transit**, **Pending**, **Failed**, **Canceled**), and opens each to its payments and refunds ([[cloudcart-pay-payouts-history]]). It does not show which bank account a payout went to, and a **Failed** payout cannot be retried from the admin. For the money taken and refunded per period, the [[cloudcart-pay-transactions-totals|Transactions totals]] give captured, refunded, fees and net.

### No schedule controls

Payout timing is not configured in CloudCart: there is no cadence picker, manual payout or minimum balance. The agreement accepted during onboarding governs payouts and allows chargebacks, fees and penalties to be deducted from the money being paid out ([[cloudcart-pay-merchant-terms]]).

### Existing bank accounts are view-only

Adding is the only change possible. To make another account the default for a currency, add it with **Set as default payout account for its currency** ticked ([[cloudcart-pay-payouts-bank-accounts]]). Removing or editing an account is not available on the tab.

### BGN only in onboarding

Onboarding step 6 offers **BGN** among its currencies ([[ccpay-onboarding-bank-account]]); the Payouts tab's form and the **Supported Settlement Currencies** list do not. Both forms start at EUR.

## Related

- [[payment-providers-cloudcart-pay-payouts]] — hub.
- [[cloudcart-pay-payouts-bank-accounts]] — adding accounts and the default per currency.
- [[ccpay-onboarding-bank-account]] — onboarding step 6.
- [[cloudcart-pay-payouts-history]] — the payouts sent and what each carries.
- [[cloudcart-pay-transactions-totals]] — totals per period.
- [[cloudcart-pay-merchant-terms]] — deductions from payouts.
- [[multi-currency]] — store currencies.

## Payout timing

Paypercut, which runs CloudCart Pay, decides when money is paid out. Its own documentation: funds collected on the account *"accumulate in that account's balance and are paid out on a rolling basis"*, after *"processing and settlement delays"*; it publishes no fixed number of days, and CloudCart has no setting for it. The arrival day of each payout shows in the payout history.

## Open questions

- Whether, and how, the merchant is told about a failed payout beyond its status in the payout history.
- How a bank account is removed or corrected (likely through support).
- Whether payouts in BGN are possible, given that BGN is offered only in onboarding.
