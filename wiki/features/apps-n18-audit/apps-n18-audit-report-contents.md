---
type: feature
nav_path: "Apps → N18 Audit"
route_name: apps.n18_audit.overview
route_path: /admin/apps/n18_audit, /admin/apps/n18_audit/list
aliases: ["N18 report contents", "what enters the N18 file", "N18 sales and reversals", "N18 order and rorder", "N18 reporting month", "N18 document number", "N18 BGN EUR", "N18 payment type codes", "N18 cash on delivery paym", "кои поръчки влизат в одиторския файл Н-18", "сторно Н-18"]
tags: [apps, administration, fiscal, audit, compliance, bulgaria]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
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
- **Partial returns** are read separately from the order's return records (by the return date), because a partial return does not change the order status and would otherwise be invisible; each appears as a reversal row.

Wallet top-up and gift card orders stay out of `<order>`; a fully wallet-paid order has `paym` = 5 ([[virtual-wallet-vat-documents]]).

**Each order is reported once.** When an order is included in a month's file it is marked internally (an `n18` = `YYYY-MM` stamp) so it can't also be pulled into a different month's report.

### The document number comes from invoicing — invoicing should have been active for the period

Each sale must carry the **document number** Наредба Н-18 requires (чл. 52о) — the **cash-receipt number** (касова бележка), or the **invoice number** when only an invoice was issued. CloudCart takes that number from the store's **invoicing** (receipts / invoices):

- **Orders are selected by their status regardless of invoicing** — a sale is picked up even without invoicing.
- **But its document number is filled only from active invoicing.** If invoicing (receipts / invoices) was **not** active during a past period, those sales appear with an **empty document number**, which makes the file non-compliant. So in practice invoicing must have been active during any period you report — see [[settings-invoicing]].

### Which reporting month an order lands in — by status-change date

An order is attributed to the month in which its **status changed**, not the month it was placed:

- A **sale** lands in the month its order reached **`paid` / `completed` / `fulfilled`**.
- A **reversal** lands in the month its order moved to a reversing status; a **partial return** lands in the month it was returned.

| Scenario | Reported in | As |
|---|---|---|
| Ordered in April, reached `paid` / `completed` / `fulfilled` in April | April | `<order>` (sale) |
| Ordered in April, reached `paid` / `completed` / `fulfilled` only in May | **May** | `<order>` (sale) |
| Sold in May, refunded / cancelled in June | **June** | `<rorder>` (reversal) |
| Sold in May, a **partial** return processed in June | **June** | `<rorder>` (partial return) |

A sale and its later reversal therefore commonly fall in **different monthly files** — the sale in the month it was paid, the reversal in the month it was refunded / returned.

### How sales appear — currency, amounts and payment type

- **Currency.** Amounts are reported in **BGN for order dates before January 2026** and in **EUR from January 2026 onward** (matching Bulgaria's euro adoption — see [[apps-bgn2eur]]). An order in the other currency is converted at the fixed **1.95583** rate.
- **Amounts per sale**: goods value **without VAT**, **discount**, **VAT**, and **total with VAT**; each line item carries its name (trimmed to ~200 characters), quantity, unit price and VAT rate. Reversals are written as **negative** amounts and summed into `<r_total>` (a negative total).
- **Payment type.** Each sale's payment maps to a NAP payment-type code, fixed by CloudCart **per payment provider** (its `n18_type`; no screen changes it — see [[apps-n18-audit-settings]]). **Cash on delivery (наложен платеж)** has its own codes, and is **not** merged into "bank transfer": on a shipping method with **Use postal money order** on, code 3; through a courier integration with **Money transfer** (`money_transfer`) on when the order was placed, the provider's own type; through a courier integration without it, code 5; on a method with no courier integration, the provider's own type.
- **Text values.** `&` becomes " and ", `<` and `>` become a space, and repeated spaces collapse, because the tax authority's validator rejects XML entities.

## Related

- [[apps-n18-audit]] — hub.
- [[apps-n18-audit-generation]] — generating, downloading and regenerating a month's file.
- [[apps-n18-audit-settings]] — UIN, refund method, terminal numbers and provider IDs.
- [[settings-invoicing]] — the source of each sale's document number.
- [[shipping-status]] — the fulfilled / not fulfilled state read from the history.
- [[virtual-wallet-vat-documents]] — wallet top-ups, gift cards and wallet-paid orders.
- [[apps-bgn2eur]] — Bulgaria's euro adoption.

## Open questions

(none — questions about merchant-facing behaviour have been resolved against backend)
