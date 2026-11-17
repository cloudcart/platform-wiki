---
type: feature
nav_path: "Settings → Payment methods → CloudCart Pay → Transactions → List & filters"
route_name: apps.cloudcart_pay.transactions
route_path: /admin/payment-providers/cloudcart_pay/transactions
aliases: ["CloudCart Pay transactions list", "Transactions filter bar", "Transactions table columns", "Transaction details", "No transactions yet", "No transactions match the filters", "Payment Method filter CloudCart Pay", "Apple Pay payments only", "Google Pay payments filter", "Филтри транзакции CloudCart Pay"]
tags: [paymentproviders, payment-providers, cloudcart-pay, transactions, payments, filters]
plan_gates: []
created: 2026-06-10
updated: 2026-11-17
source_count: 3
---

> Part of [[payment-providers-cloudcart-pay-transactions]]. See the hub for the other aspects (payouts and refund lines, totals, export, live read, status and amounts).

# Transactions — list & filters

## Purpose

The visible part of the Transactions tab: the **filter bar**, the **table** and the **opened row**. It lets the merchant find a payment by order, payment ID, customer, status, payment method or date, scan the list (payments and, as lines of their own, refunds), and open one line to see the card, the cardholder, the captured / refunded / fee / paid-out amounts, the bank's outcome and the order. The payout columns and refund lines are explained on [[cloudcart-pay-transactions-payouts]]; **Export** on [[cloudcart-pay-transactions-export]].

## Where to find it

Settings → Payment methods → CloudCart Pay → **Transactions** tab. The filters and the totals sit in the card at the top; the table is below. Clicking a row (or its arrow) opens it.

## What the merchant can do here

- **Filter** and press **Apply Filters** (Прилагане на филтри), or Enter in a text filter.
- **Show** all lines, only payments or only refunds; this switch applies at once.
- **Export** the loaded list as CSV — [[cloudcart-pay-transactions-export]].
- **Clear** (Изчистване) all filters at once.
- **Open a row** and click its **Order Reference** to open the order.
- **Refresh** (Обнови) and **Load More** (Зареди още).

## Settings & fields

### Filter bar

| Filter | What it matches | Notes |
|---|---|---|
| **Order Reference** (Референция на поръчката) | The order number stamped on the payment. | Placeholder "Order ID". Up to 100 characters. A refund line belongs to its payment's order. |
| **Payment ID** (ID на плащането) | The payment's own ID (the **Reference** column). | Up to 100 characters. Also finds the payment's refund lines, and a refund by its own ID. |
| **Customer ID** | The CloudCart Pay customer record of a signed-in customer who saved a card ([[cloudcart-pay-save-card]]). | Up to 100 characters. |
| **Status** | **Succeeded**, **Pending**, **Failed**, **Refunded**, **Paid Out** or **Pending Payout**; empty = all. | **Refunded** finds every payment with a refund, full or partial, with its refund lines. **Paid Out** and **Pending Payout**: see [[cloudcart-pay-transactions-payouts]]. |
| **Payment Method** | **Card** (a card typed in, no wallet), **Apple Pay** or **Google Pay**; empty = all. | |
| **From** / **To** | The day a payment or refund was made, or with **Filter Dates By** → **Paid Out**, the payout day. | From the start of the From day to the end of the To day. |
| **Filter Dates By** | **Transaction** (default) or **Paid Out**. | Says only what the dates mean; it narrows nothing by itself. |
| **Apply Filters** | Runs the search and recalculates the totals. | |
| **Clear** | Empties every filter and reloads. | Shown only while a filter has a value or **Show** is not **All**. |
| **Export** | Downloads the loaded list as CSV after a two-factor code. | Greyed out while loading or with an empty list. See [[cloudcart-pay-transactions-export]]. |
| **Show** | **All**, **Payments** or **Refunds**. | Under the filters; applies at once and also hides the totals cards that do not apply. |

### Table

| Column | What it shows |
|---|---|
| **Date** | When the payment, or the refund, was made, in the store's date format. |
| **Amount** | The payment amount in its currency; a refund line shows a minus amount — see [[cloudcart-pay-transactions-status-amount]]. |
| **Currency** | Currency code, e.g. EUR. |
| **Status** | Coloured label: **Succeeded**, **Pending**, **Failed**, **Refunded**, **Partially Refunded** …; **Refund** on a refund line. |
| **Payout** | **Paid Out** / **Pending Payout** on a payment; **Deducted**, **To Be Deducted**, **Not Deducted** or **Pending Payout** on a refund — see [[cloudcart-pay-transactions-payouts]]. |
| **Paid Out On** | The payout day, when known. |
| **Payment Method** (Метод на плащане) | The wallet alone for a wallet payment ("Google Pay", "Apple Pay"), otherwise the method (usually "card"); "-" when unknown. |
| **Reference** (Референция) | The payment ID, or the refund ID on a refund line. |

### Opened row

A payment:

| Field | What it shows |
|---|---|
| **Card** | Brand, last four digits and expiry, e.g. "Visa •••• 4242 · 09/2028". |
| **Cardholder** (Картодържател) | Name on the card. |
| **Description** | E.g. "Order #1234 \| mystore.bg". |
| **Captured** (Прихванато) | Amount captured. |
| **Refunded** | Amount refunded so far. |
| **Refunds** | Each refund with its amount and time, or "-". |
| **Fee** | CloudCart Pay's fee on this payment. |
| **Paid Out Amount** | The payment less its fee, once paid out. |
| **Outcome** (Резултат) | The bank's or network's message on the payment. |
| **Order Reference** | The order number, as a link to the order. |
| **Customer** | The customer record ID, or "-". |
| **Created** / **Updated** | Timestamps. |
| **Payment ID** | Full payment ID. |

A refund line shows the refund and the payment it was made on: see [[cloudcart-pay-transactions-payouts]].

## Business rules

### From payment to order

The **Order Reference** in an opened row links to the order's page ([[orders-details]]). Clicking it does not close the row.

### Two empty states

- With a filter set: *"No transactions match the filters."* (Няма транзакции, които да отговарят на филтрите.)
- Without filters: *"No transactions yet."* (Все още няма транзакции.)

When a merchant says "I see no transactions", the first thing to check is a forgotten filter, often an old date range.

### No account

Without a connected account the tab shows only *"Please complete the onboarding process first."* (Моля, първо завършете процеса на регистрация.) — see [[payment-providers-cloudcart-pay-onboarding]].

### No refund button here

The list does not move money. Refunds are made on the order — the full refund with **Refund payment**, a partial one through a return ([[cloudcart-pay-refunds-webhooks]]). The result then shows here as a **Refund** line with a minus amount, and the payment's label turns **Refunded** or **Partially Refunded**.

### Status labels are in English

The payment status labels and the **Succeeded** … **Refunded** filter options are shown as written above, also in the Bulgarian admin.

## Related

- [[payment-providers-cloudcart-pay-transactions]] — hub.
- [[cloudcart-pay-transactions-totals]] — the totals cards in the same card.
- [[cloudcart-pay-transactions-payouts]] — payout columns, refund lines, the paid-out dates.
- [[cloudcart-pay-transactions-export]] — the CSV export.
- [[cloudcart-pay-transactions-status-amount]] — how labels and amounts are worked out.
- [[orders-details]] — the page the order link opens.
- [[cloudcart-pay-refunds-webhooks]] — refunds.
- [[cloudcart-pay-save-card]] — where customer records come from.

## Open questions

(none)
