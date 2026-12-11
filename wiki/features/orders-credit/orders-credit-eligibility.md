---
type: feature
nav_path: "Orders → Order details → Credit note → Eligibility"
route_name: admin.order.credit.create
route_path: /admin/orders/credit/create
aliases: ["Credit note eligibility", "When credit note can be issued", "isReadyForCreditNote", "Credit note gate", "Credit note provider check"]
tags: [orders, credit-note, refund, invoicing, eligibility]
plan_gates: []
created: 2026-05-21
updated: 2026-12-11
source_count: 7
---
# Credit note — eligibility (when it can be issued)

> Part of [[orders-credit]]. See the hub for the other aspects (actions, numbering, document, send quirks).

## Purpose

The rules that decide **when Issue credit note shows** on a return row of the **Returns & exchanges** box and when issuing succeeds. The order-level **View credit note** dropdown that used to carry this was removed; credit notes are issued per return ([[orders-credit-actions]]).

## Where to find it

[[orders-details]] → right-hand sidebar → **Returns & exchanges** → the return's row ([[orders-details-returns]]). When the conditions are not met, the row shows the text *"no credit note"* (*"без кредитно"*) instead of the button.

## What the merchant can do here

- Issue the note once the return qualifies (see below).
- Get a whole-order note by cancelling or refunding an invoiced order (this records a **Full return**) or by issuing a **Full return**.
- Rely on the active external accounting app's own rules when one is connected.

## Settings & fields

No merchant-editable fields — eligibility is computed. The store-level inputs are the invoicing switch and the active provider on [[settings-invoicing]].

## Business rules

### When Issue credit note shows

All of these must hold:

1. The return is **Returned** (goods received with **Mark received**, or a return with nothing to receive).
2. The order has an invoice number.
3. The refund method is not **Exchange**. On a partial return it is not **Voucher** either (the future discount reverses the amount later). **No refund** qualifies: VAT was declared when the invoice was issued, so it is reversed even without money going back.
4. No credit note exists yet for that return.

A **Full return** always qualifies on these terms; it issues the order's one whole-order credit note.

### Order status: only the whole-order note needs it

A partial return's credit note is issued whatever the order's status. A **Full return**'s note is issued only once the order is **cancelled** or **refunded**: before that the button shows, but no note is issued.

### Without an invoice

An order with only a receipt, or with neither document, has no credit note: the button does not show. A credit note reverses an invoice.

### Refusals when issuing

- *"The credit note could not be issued yet — refund the order first."* — on the return's own page, a Full return on an order that is not yet cancelled or refunded.
- *"A credit note cannot be issued for this refund method."* / *"A credit note requires an invoiced order."*
- *"Issuing this credit note would exceed the order total."* (*"Издаването на това кредитно би надвишило сумата на поръчката."*) — the credit notes already issued on the order plus this one may not pass the order total.

### External invoicing apps own their own rules

When the active provider is an external accounting app (Szamlazz, FGO, SmartBill, FlixFacts, etc.), eligibility and issuance defer to that system. The issue action makes an API call; the external system assigns the number and stores the credit note there, and the platform stores a reference. Some providers add their own rules (e.g. the original invoice must be at least X days old) or may allow partial credit notes for partial refunds. Failures (API down, invalid order state) bubble back as errors. See [[apps-szamlazz-orders-credit-note]] for the Szamlazz flow.

## Related

- [[orders-credit]] — hub.
- [[orders-details-returns]] — the Returns & exchanges box and its controls.
- [[orders-status-change]] — cancelling / refunding an invoiced order records a Full return.
- [[orders-payment-refund]] — the refund that typically precedes eligibility.
- [[settings-invoicing]] — `allow_invoicing` + the active provider.
- [[apps-szamlazz-orders-credit-note]] — external-app eligibility differs.

## Open questions

- Exact billing-address rule that can suppress `allow_invoicing` per order (verify against [[settings-invoicing]]).
