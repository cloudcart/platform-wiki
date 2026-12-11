---
type: feature
nav_path: "Orders → Order details → Returns & exchanges → Credit note"
route_name: admin.orders.details
route_path: /admin/orders/details/:order_id
aliases: ["Credit note actions", "Create credit note", "Issue credit note", "Download credit note", "Send credit note", "Генерирай кредитно", "Преглед на кредитно известие"]
tags: [orders, credit-note, refund, pdf, invoicing, smarty]
plan_gates: []
created: 2026-05-21
updated: 2026-12-11
source_count: 7
---
# Credit note — actions (Issue / View / Send)

> Part of [[orders-credit]]. See the hub for the other aspects (eligibility, numbering, document, send quirks).

## Purpose

Where the merchant issues, opens and re-sends a credit note on an order today. The order page no longer has an order-level **View credit note** dropdown in its header; credit notes are issued **per return**, from the **Returns & exchanges** box (*Връщания и замени*). Eligibility is on [[orders-credit-eligibility]]; the PDF itself is on [[orders-credit-document]].

## Where to find it

[[orders-details]] → right-hand sidebar → **Returns & exchanges** box, one row per return that is not cancelled ([[orders-details-returns]]). A whole-order credit note belongs to the order's **Full return** row: cancelling or refunding an invoiced order records a Full return there, and **Issue return → Full return** creates one too. All credit notes of the store are also listed under **Orders → Credit notes** (`/admin/orders/credit-notes`).

## What the merchant can do here

- **Issue credit note** (*Генерирай кредитно*) — on a row whose return is **Returned**, when the order has an invoice number and the refund method is not **Exchange**. Confirmation: *"Issue a credit note for this return?"* (*"Да се издаде ли кредитно известие за това връщане?"*). Consumes the next credit-note number ([[orders-credit-numbering]]).
- **View credit note** (*Преглед на кредитно известие*) — the PDF icon next to the note's number; opens the PDF in a new tab. For a Full return it is the whole-order credit note.
- **Send credit note to the customer** (*Изпрати кредитно на клиента*) — the paper-plane icon; emails the PDF again.

## Settings & fields

**Result messages:**

- Issue success: *"The credit note was created."* — the customer is emailed the credit note at the same time.
- Send success: *"The credit note was sent to the client."*
- Refused: *"A credit note cannot be issued for this refund method."*, *"A credit note requires an invoiced order."* or the over-total message ([[orders-credit-eligibility]]). The return's own page also answers *"The credit note could not be issued yet — refund the order first."* when a Full return's order is not yet cancelled or refunded.

## Business rules

### No data-collection step

Issuing asks only for the confirmation. Number, date, lines, totals and the reason come from the return and the order ([[orders-credit-numbering]], [[orders-credit-document]]). A partial amount is credited through a **Partial return** or the **Refund an amount** tab of **Issue return**, not by editing the note.

### Notes issued before the change

Whole-order credit notes created under the old order-level flow stay on their orders: they show on the order's Full return row and remain downloadable from **Orders → Credit notes**, the returns list and [[orders-invoices]].

### Permission

Standard orders permission scope; the returns surface also needs the `orders.returns` permission ([[settings-staff]]).

## Related

- [[orders-credit]] — hub.
- [[orders-details-returns]] — the Returns & exchanges box where these controls live.
- [[orders-invoice]] — sister flow; its modal-based manual-number entry contrasts with the no-modal credit flow.

## Open questions

None.
