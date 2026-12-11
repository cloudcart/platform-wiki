---
type: feature
nav_path: "Orders → Order details → Credit note"
route_name: admin.order.credit.action
route_path: /admin/orders/credit/action/:order_id
aliases: ["Credit note", "Credit memo", "Refund document", "Order credit note", "Кредитно известие"]
tags: [orders, credit-note, refund, pdf, invoicing, smarty]
plan_gates: []
created: 2026-05-21
updated: 2026-12-11
source_count: 8
---
# Credit note (per order)

## Purpose

The **credit note generation, download, and customer-send flow** for a single order. A credit note is the tax-document counterpart to an invoice — issued when an order is refunded or cancelled, it formally documents the merchant's reversal of charges for accounting and tax compliance. Required by tax law in most jurisdictions whenever a sale is reversed.

Credit notes are issued per return, from the **Returns & exchanges** box (*Връщания и замени*) on [[orders-details]]; a whole-order credit note belongs to the order's **Full return** row (the order-level **View credit note** dropdown in the header was removed). Every credit note of the store, whole-order and return-issued, is also listed under **Orders → Credit notes** (`/admin/orders/credit-notes`). That item shows only while invoicing is on, and the list opens filtered to the last month (the filter can be cleared). Each return row offers **Issue credit note**, then **View credit note** and **Send credit note to the customer** ([[orders-credit-actions]]). This hub gives the overview; each aspect below covers one slice in depth.

## Where to find it

From [[orders-details]] → right-hand sidebar → **Returns & exchanges** box → the return's row ([[orders-details-returns]]). Cancelling or refunding an invoiced order records a **Full return** there; **Issue return** creates full or partial ones. Eligibility: [[orders-credit-eligibility]].

A moderator needs the **Orders** box and the **Credit notes** list row to open the list; see [[settings-staff-permissions-tree]].

## What the merchant can do here

- **Issue credit note** (*Генерирай кредитно*) — issues the note for a received return of an invoiced order, consuming the next credit-note number, and emails it to the customer. See [[orders-credit-actions]].
- **View credit note** — opens the rendered PDF in a new tab. See [[orders-credit-document]].
- **Send credit note to the customer** — emails the PDF again through the notification pipeline. See [[orders-credit-actions]] + [[orders-credit-send-quirks]].

What the merchant CANNOT do here:

- Issue a credit note for an order with no invoice number, or for a return not yet received — see [[orders-credit-eligibility]].
- Edit the credit note's content (line items, totals, reason) — all of it comes from the order's current state.
- Issue a second whole-order credit note — the order holds exactly one. A partial credit note comes from a **Partial return** or **Refund an amount** — see [[orders-credit-numbering]] and [[orders-returns-lifecycle]].

## Settings & fields

The credit-note flow has **no data-entry UI** — no amount field, no reason field, no date picker. Everything is filled from the order's current state at issuance:

- **Credit-note number** — from a separate sequential counter. See [[orders-credit-numbering]].
- **Credit-note date** — set to "now" (UTC) at issuance.
- **Line items + totals** — taken verbatim from the order (negative-sense in the PDF).
- **Reason / VAT-exemption text** — from [[settings-invoicing]] `credit_body` if customised, else the default template. See [[orders-credit-document]].

For a **partial refund** this flow is not the answer: it can only credit the whole order. The merchant issues a **return** for the affected lines and issues that return's own credit note — see [[orders-returns-lifecycle]] and [[orders-credit-numbering]].

## Business rules

- **No plan feature** — issuing credit notes and the **Orders → Credit notes** list are not plan-gated; the `invoices` plan feature is not checked for either. The list follows the staff permission above.
- **Eligibility** — every credit note needs an invoice number on the order; only the whole-order note (Full return) also needs the order `cancelled` or `refunded`. See [[orders-credit-eligibility]].
- **One WHOLE-ORDER credit note per order** — the order carries a single `credit_number` / `credit_date`. Partial credit notes exist, but they live on the order's returns, not here. See [[orders-credit-numbering]].
- **Issuing a credit note locks the order's status** — a cancelled / refunded order that carries a credit note or a return can no longer be moved back to a normal status. See [[orders-credit-numbering]].
- **Send always emails, ignoring the order's `notify_customer` flag** — and has several UI quirks (always-green toast, silent no-op on ineligible orders). See [[orders-credit-send-quirks]].
- **Send issues-on-the-fly** — clicking Send with no credit note yet will create one first, then send. See [[orders-credit-actions]].
- **External invoicing apps** (Szamlazz, FGO, SmartBill, FlixFacts) own their own number assignment and storage; the platform stores a reference. See [[orders-credit-eligibility]] + [[apps-szamlazz-orders-credit-note]].

## Sub-pages (in this cluster)

This feature is split into 5 aspect pages. Drill into the one that matches the question rather than reading all five.

- [[orders-credit-actions]] — Issue / View / Send in the Returns & exchanges box, their messages, notes issued under the old order-level flow.
- [[orders-credit-eligibility]] — when Issue credit note shows and succeeds: invoice number, refund method, `cancelled`/`refunded` for the whole-order note only; external-app integration.
- [[orders-credit-numbering]] — the separate credit-number series shared with partial returns; one whole-order `credit_number`/`credit_date`; permanence; the over-credit ceiling; the post-reversal status lock; the real partial-refund path.
- [[orders-credit-document]] — the credit-note PDF (A4, watermark, print-only protection); the `credit_body` custom template; download filename; styling parity with the invoice.
- [[orders-credit-send-quirks]] — Send bypasses `notify_customer`; always-success toast; silent no-op on ineligible orders; no rate-limit; async external-provider failures.

## Related

- [[invoicing-and-accounting]] — invoicing & accounting concept hub.
- [[orders-details-returns]] — the Returns & exchanges box where credit notes are issued.
- [[orders-returns-lifecycle]] — the partial-credit-note path and the lock it puts on a later full reversal.
- [[orders-returns]] — the unit price a return line carries onto its credit note.
- [[orders-details-products]] — why an invoiced order can't simply be edited before crediting.
- [[orders-invoice]] — sister flow for the original invoice.
- [[settings-invoicing]] — invoice + credit-note template + numbering configuration.
- [[settings-invoicing-credit-note]] — credit-note template settings.
- [[apps-szamlazz-orders-credit-note]] — external-app credit-note flow (Szamlazz).
- [[orders-payment-refund]] — the money-movement side of a refund.
- [[orders-invoices-export]] — bulk export including credit notes.
- [[orders]] — parent list.
- [[order]] — entity page.
- [[credit-note]] — credit-note entity.
- [[settings-hooks]] — `order.updated` webhook fires when a credit note is issued (verify).

## Open questions

_None._
