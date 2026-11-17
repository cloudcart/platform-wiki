---
type: feature
nav_path: "Settings → Payment methods → CloudCart Pay → Transactions → Payouts & refund lines"
route_name: apps.cloudcart_pay.transactions
route_path: /admin/payment-providers/cloudcart_pay/transactions
aliases: ["Refund lines CloudCart Pay", "Deducted", "To Be Deducted", "Not Deducted", "Refund taken from payout", "Deducted From Payout", "Deduction Not Confirmed", "Refunded Before Payout", "Удържано от изплащане"]
tags: [paymentproviders, payment-providers, cloudcart-pay, transactions, payouts, refunds]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 1
---

> Part of [[payment-providers-cloudcart-pay-transactions]]; an aspect of [[cloudcart-pay-transactions-payouts]].

# Transactions — refund lines and their payout

## Purpose

How a CloudCart Pay refund shows on the Transactions tab as a line of its own, what its **Payout** label means (**Deducted**, **To Be Deducted**, **Not Deducted**, **Pending Payout**), when the payout it was taken from becomes known, and when a refund line appears. It is the page for "was this refund taken from my payout?".

## Where to find it

Settings → Payment methods → CloudCart Pay → **Transactions** tab: the refund lines (switch **Show** to **Refunds**, or leave it on **All**), their **Payout** and **Paid Out On** columns, and the opened refund line.

## What the merchant can do here

- **See refunds as lines**: switch **Show** to **Refunds**, or leave it on **All**.
- **See whether a refund was taken from a payout**, and from which day's.

## Settings & fields

### On a refund line

Each refund is a line of its own: dated when the refund was made, a minus **Amount**, a red **Refund** label in **Status**, and the refunded payment's card and order.

| **Payout** column | Meaning (the label's tooltip) | **Paid Out On** |
|---|---|---|
| **Deducted** (green) | *"Taken from the payout of the date shown."* | That payout's day. |
| **To Be Deducted** (amber) | *"Refunded after the payment was paid out, so it is taken from a later payout. Which payout is not confirmed yet."* | Empty. |
| **Not Deducted** (grey) | *"Refunded before the payment was paid out: less was paid out, so nothing is taken from a later payout."* | Empty. |
| **Pending Payout** (amber) | *"The payment is not paid out yet."* | Empty. |

An opened refund line shows **Refund ID**, **Original Payment**, **Payment Date**, **Payment Amount**, **Card**, **Deduction** (**Deducted From Payout · <date>**, **Deduction Not Confirmed**, **Refunded Before Payout** or **Pending Payout**), **Order Reference**, **Customer** and **Description**.

## Business rules

### When a refund's payout is known

A refund made after its payment was paid out is taken from a later payout, but CloudCart Pay only says which one in that payout's contents. Until those are read, the refund shows **To Be Deducted**; once the payout's lines are published and read (about every hour, see [[cloudcart-pay-payouts-history]]), it turns **Deducted** with that payout's day. A refund made before the payout never comes out of a payout: the payment's own payout was smaller (**Not Deducted**).

### Refund lines appear

A refund made from CloudCart (the order's **Refund payment**, or a return refunded to the card — [[cloudcart-pay-refunds-webhooks]]) appears as a line at once. One made outside CloudCart appears when its payment is next read ([[cloudcart-pay-transactions-live-read]]).

## Related

- [[payment-providers-cloudcart-pay-transactions]] — hub.
- [[cloudcart-pay-transactions-payouts]] — the payout of each payment, the payout filters and statuses.
- [[cloudcart-pay-payouts-history]] — each payout with its payments and refunds.
- [[cloudcart-pay-refunds-webhooks]] — making refunds.
- [[cloudcart-pay-transactions-live-read]] — when a payment is read again.
- [[cloudcart-pay-merchant-terms]] — deductions from payouts under the agreement.

## Open questions

- Bulgarian labels of the refund badges (**Deducted**, **To Be Deducted**, **Not Deducted**): see the open question on [[cloudcart-pay-transactions-payouts]].
