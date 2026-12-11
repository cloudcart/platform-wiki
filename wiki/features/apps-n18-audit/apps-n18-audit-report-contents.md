---
type: feature
nav_path: "Apps → N18 Audit"
route_name: apps.n18_audit.overview
route_path: /admin/apps/n18_audit, /admin/apps/n18_audit/list
aliases: ["N18 report contents", "what enters the N18 file", "N18 sales and reversals", "N18 order and rorder", "N18 reporting month", "N18 document number", "N18 BGN EUR", "N18 payment type codes", "N18 cash on delivery paym", "кои поръчки влизат в одиторския файл Н-18", "сторно Н-18"]
tags: [apps, administration, fiscal, audit, compliance, bulgaria]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 3
---

> Part of [[apps-n18-audit]].

# N18 Audit — what the monthly file contains

## Purpose

Which orders a month's N18 audit file holds, as sales or as reversals; where each sale's document number comes from; in which reporting month an order lands; and how amounts, currency, payment type and text are written. It answers *"why is this order (not) in the file?"* and *"why is the document number empty?"*.

## Where to find it

Sidebar → Apps → **N18 Audit** (`/admin/apps/n18_audit`). The contents follow from the store's orders, its invoicing and the settings on [[apps-n18-audit-settings]]; they are seen by downloading a generated file.

## What the merchant can do here

- Work out which orders a month's file will hold, and in which month a sale or a reversal is reported.
- Make sure invoicing was active for the period, so each sale carries its document number ([[settings-invoicing]]).
- Set the refund method and the per-provider terminal numbers and provider IDs that appear in the file ([[apps-n18-audit-settings]]).

## Settings & fields

No fields of its own; the app's settings are on [[apps-n18-audit-settings]].

## Business rules

### What enters the report — orders, by their status history

The audit file is generated from the store's **orders**, selected by their **order-status history** (not from invoices). Each period's file has two kinds of rows:

- **Sales** (`<order>`) — every order that reached status **`paid`**, **`completed`**, or **`fulfilled`** during the month (by the date that status was set).
- **Reversals** (`<rorder>`) — orders that had **already been sold** (previously reached paid / completed / fulfilled) and then moved to a reversing status — **`voided`**, **`timeouted`**, **`cancelled`**, **`failed`**, **`refunded`**, **`chargebacked`**, **`disputed`**, or **`not_fulfilled`** — during the month, and were **not** re-sold afterwards.
- `fulfilled` / `not_fulfilled` are not order statuses: they are the order's [[shipping-status]] being set (shipment created / Fulfil) or removed, read from the same history.
- **Partial returns** are read separately from the order's return records (status returned, by the return date), because a partial return does not change the order status; each appears as a reversal row. Returns refunded by card, bank, wallet, exchange or with no refund are included; returns refunded with a voucher, exchanges whose **Trade-in amount** offsets the replacement order, and the remainder the system records when a whole order is refunded stay out.

Wallet top-up and gift card orders stay out of `<order>`; a fully wallet-paid order has `paym` = 5 ([[virtual-wallet-vat-documents]]).

**Each order is reported once.** When an order is included in a month's file it is marked internally (an `n18` = `YYYY-MM` stamp) so it can't also be pulled into a different month's report. Generating the same month again takes its stamped orders again; deleting a file leaves the stamps in place.

There is no separate exclusion for test orders or for orders placed while the store was in its test environment: an order enters when it meets these rules and carries a sale-registration document (next section). A reversal row is written only for an order that carries that document too.

### The document number is the order's sale-registration document

Each sale's document number (`doc_n`) and date (`doc_date`) are those of the order's **document for registering the sale** — the order receipt ([[orders-receipt]]), the document of Чл. 52о. It is never the invoice number: the receipt has its own sequential series, separate from invoices ([[orders-receipt-numbering]]), and an invoice on the same order does not replace it. The receipt is that of the active invoicing provider — the platform's own, or Számlázz.hu's receipt when that app is the provider ([[settings-invoicing-activation-modes]]).

- **Orders are selected by their status**, but an order **without a receipt number is left out of the file** (as a sale and as a reversal), because NAP's schema requires the number.
- A receipt is issued only while the N18 Audit app is installed and the order is eligible ([[orders-receipt-eligibility]]); it has no plan-feature gate. Orders paid before the app was installed, or while it was uninstalled, have no receipt and stay out.
- **Credit notes** ([[orders-credit]]) are not written into the file; reversal rows come from the order's status history and return records, with or without a credit note.

### Which reporting month an order lands in — by status-change date

An order is attributed to the month in which its **status changed**, not the month it was placed:

- A **sale** lands in the month its order reached **`paid` / `completed` / `fulfilled`**. An order that reached one of them in one month and another in a later month (paid in May, fulfilled in June) qualifies for both months; it is written into whichever of the two months' files is generated first, and the stamp keeps it out of the other.
- A **reversal** lands in the month its order moved to a reversing status; a **partial return** lands in the month it was returned.

| Scenario | Reported in | As |
|---|---|---|
| Ordered in April, reached `paid` / `completed` / `fulfilled` in April | April | `<order>` (sale) |
| Ordered in April, reached `paid` / `completed` / `fulfilled` only in May | **May** | `<order>` (sale) |
| Sold in May, refunded / cancelled in June | **June** | `<rorder>` (reversal) |
| Sold in May, a **partial** return processed in June | **June** | `<rorder>` (partial return) |

A sale and its later reversal therefore commonly fall in **different monthly files** — the sale in the month it was paid, the reversal in the month it was refunded / returned.

### How amounts, currency, payment type and the header are written

Currency (BGN before 2026, EUR from 2026), amounts, reversal amounts, payment-type codes, cash on delivery, text clean-up and the header values (EIK, UIN, address, e-shop type) are on [[apps-n18-audit-file-values]].

## Related

- [[apps-n18-audit]] — hub.
- [[apps-n18-audit-generation]] — generating, downloading and regenerating a month's file.
- [[apps-n18-audit-file-values]] — how amounts, currency, payment type and the header are written.
- [[apps-n18-audit-settings]] — UIN, refund method, terminal numbers and provider IDs.
- [[orders-receipt]] — the document whose number and date each sale carries.
- [[apps-n18-audit-regulation]] — the articles behind the file.
- [[shipping-status]] — the fulfilled / not fulfilled state read from the history.
- [[virtual-wallet-vat-documents]] — wallet top-ups, gift cards and wallet-paid orders.
- [[apps-bgn2eur]] — Bulgaria's euro adoption.

## Open questions

(none — questions about merchant-facing behaviour have been resolved against backend)
