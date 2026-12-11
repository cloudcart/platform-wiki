---
type: feature
nav_path: "Settings → Payment methods → CloudCart Pay → Transactions → Export"
route_name: apps.cloudcart_pay.transactions
route_path: /admin/payment-providers/cloudcart_pay/transactions
aliases: ["Export CloudCart Pay transactions", "CloudCart Pay CSV", "Download CloudCart Pay payments", "CloudCart Pay payments export", "CloudCart Pay transactions Excel", "Експорт на транзакции CloudCart Pay", "Плащания през CloudCart Pay", "Изтегляне на плащанията CloudCart Pay", "Arrives on", "Gross", "Пристига на", "Бруто"]
tags: [paymentproviders, payment-providers, cloudcart-pay, transactions, export, csv, 2fa]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 1
---

> Part of [[payment-providers-cloudcart-pay-transactions]]. See the hub for the other aspects (list and filters, payouts and refund lines, totals, live read, status and amounts).

# Transactions — export

## Purpose

**Export** on the Transactions tab downloads the list as a CSV file: the same payments and refund lines the screen shows for the applied filters, with their fees, net amounts and payouts. It is for accounting and for reconciling CloudCart Pay with the books. A payout's **Download CSV** on [[cloudcart-pay-payouts-history]] is this export narrowed to that payout.

## Where to find it

Settings → Payment methods → CloudCart Pay → **Transactions** tab → **Export** button, next to **Apply Filters** in the filter card.

## What the merchant can do here

- **Export the list as loaded**: set the filters, press **Apply Filters**, then **Export**.
- **Confirm with the two-factor code**, as for every export in the admin ([[account-cc2fa]]).
- **Open the file in Excel** or another spreadsheet.

## Settings & fields

### The confirmation

**Export** opens the two-factor confirmation with the text *"Once you confirm with your code, the export of your CloudCart Pay payments will begin."* (След като потвърдите с кода си, ще започне експорт на плащанията ви през CloudCart Pay.)

### The columns

One row per line of the list, newest first:

| Column | Bulgarian | A payment | A refund |
|---|---|---|---|
| **Date** | Дата | When it was made, in the store's time zone. | When the refund was made. |
| **Type** | Вид | **Payment** (Плащане) | **Refund** (Възстановяване) |
| **Order** | Поръчка | The order number. | The order of the refunded payment. |
| **Status** | Статус | **Succeeded**, **Pending**, **Failed**, **Refunded** or **Partially refunded** (Успешно, Изчакващо, Неуспешно, Възстановено, Частично възстановено). | **Refund** |
| **Amount** | Сума | The payment amount. | A minus amount. |
| **Captured** | Получена сума | Amount captured. | — |
| **Refunded** | Възстановена сума | How much of it was refunded so far. | — |
| **Fee** | Такса | CloudCart Pay's fee. | — |
| **Net** | Нето | Captured less the fee. | The minus amount. |
| **Payout** | Изплащане | **Paid out** (Изплатено) or **Pending payout** (Очаква изплащане). | **Deducted from payout**, **Deduction not confirmed**, **Refunded before payout** or **Pending payout** (Удържано от изплащане, Удържането не е потвърдено, Възстановено преди изплащане, Очаква изплащане). |
| **Paid out on** | Изплатено на | The payout's bank day ([[cloudcart-pay-transactions-payouts]]). | The day of the payout it was taken from, when known. |
| **Paid out amount** | Изплатена сума | The payment less its fee. | The minus amount, when the payout is known. |
| **Currency** | Валута | | |
| **Card** | Карта | Brand and last four digits. | The refunded payment's card. |
| **Wallet** | Портфейл | **Apple Pay** or **Google Pay** when paid with one. | |
| **Cardholder** | Картодържател | | |
| **Outcome** | Резултат | The bank's message. | — |
| **Description** | Описание | E.g. "Order #1234 \| mystore.bg". | |
| **Customer ID** | ID на клиент | The saved-card customer record, if any. | |
| **Payment ID** | ID на плащане | | The refunded payment's ID. |
| **Refund ID** | ID на възстановяване | — | The refund's ID. |
| **Arrives on** | Пристига на | The day CloudCart Pay gives for its payout to reach the bank. | The same, for the payout it was taken from. |
| **Gross** | Бруто | What it brought into its payout before fees. | Empty. |

The column names follow the admin's language. **Arrives on** and **Gross** are empty for a line in no payout yet; they are the last two columns, so a reader of the earlier columns by position is unaffected. The meaning of the payout values is on [[cloudcart-pay-transactions-payouts]].

## Business rules

### The applied filters, not the typed ones

The file follows the filters the list was last loaded with, including **Show** and **Filter Dates By**: a value typed into a filter but not yet applied with **Apply Filters** is not used. **Export** is greyed out while the list is loading or empty.

### The same lines as the screen

The list, its totals and the file come from the same lines, so the file adds up like the [[cloudcart-pay-transactions-totals|totals cards]]: summing **Net** gives payments less fees less refunds. A payment's **Refunded** cell only says how much of it was refunded; the refunds themselves are their own rows, so do not add that cell up again. With **Filter Dates By** → **Paid Out**, **Paid out amount** adds up to the payouts of those days.

### Small and large exports

Up to **5,000** lines download at once as `cloudcart-pay-transactions-<date and time>.csv`. More lines are prepared by a background task, like the other large exports of the admin: in parts, packed into one ZIP `cloudcart-pay-transactions-<date and time>.zip` saved to the store's files ([[settings-files]], archive folder). When it is ready, the download link is e-mailed as for the other large exports, and an admin notification says *"Your file with "CloudCart Pay payments" is ready for download…"* (Вашият файл с "Плащания през CloudCart Pay" е готов за сваляне…), with links to the file and to Files. The shared mechanics of large exports are described on [[customers-export-sync-vs-async]]. Large exports are named **CloudCart Pay payments** (Плащания през CloudCart Pay).

### Numbers and letters

Amounts are plain decimals with a point, for example "19.95" and "-16.48". The file is saved so that Excel shows Cyrillic correctly.

### When the export is refused

- Without a connected account: *"CloudCart Pay is not connected for this store."* (CloudCart Pay не е свързан с този магазин.)
- When the store's payment history has not been copied yet and cannot be read now: *"The payments could not be read from CloudCart Pay right now. Please try again in a few minutes."* (В момента плащанията не могат да бъдат прочетени от CloudCart Pay. Моля, опитайте отново след няколко минути.) The first export, or the first opening of the tab, copies the account's whole history first ([[cloudcart-pay-transactions-live-read]]).

### Who can export

The administrator, and staff whose role includes the payment methods settings or the Settings section ([[settings-staff]]). Every export needs the code step shared by all admin exports ([[csv-exports]]).

## Related

- [[payment-providers-cloudcart-pay-transactions]] — hub.
- [[cloudcart-pay-transactions-list-filters]] — the filters the file follows.
- [[cloudcart-pay-transactions-payouts]] — payout and deduction values.
- [[cloudcart-pay-transactions-totals]] — the totals the file adds up to.
- [[cloudcart-pay-payouts-history]] — one payout's lines as a CSV.
- [[csv-exports]] — the code step, permissions and cell rules shared by every admin export.
- [[account-cc2fa]] — two-factor authentication.
- [[settings-files]] — where a large export is saved.

## Open questions

- None.
