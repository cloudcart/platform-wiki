---
type: feature
nav_path: "Orders → Returns → open a return"
route_name: orders.returns.details
route_path: /admin/orders/returns/:id
aliases: ["Return page", "Return details", "Cancel return", "Mark received", "Refund the money", "Issue credit note on a return", "Отказано връщане", "Получи"]
tags: [orders, returns, detail, cancel, receive, refund, credit-note]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 1
---

# Return page

## Purpose

The page of one order return: its details, refund data, products, refund amount and history, with the actions that move it on: receive the goods, issue the credit note, refund the money to the card, or cancel it.

> Part of [[orders-returns]]. See the hub for the return mechanism and its other aspects.

## Where to find it

Sidebar → **Orders** → **Returns** → click a return's reference ([[orders-returns-list]]), or click the return's number in the **Returns & exchanges** box or a return tag on the order ([[orders-details-returns]]). Address: `/admin/orders/returns/<id>`. The header reads *Return #&lt;id&gt;* with a status badge: Pending (amber), Returned (green), Cancelled (red).

## What the merchant can do here

The header buttons, each shown only while the return allows it:

| Button | Shown when | What it does |
|---|---|---|
| **Mark received** | the return is `pending` and has goods coming back (a partial return with at least one line ticked to return to stock) | The goods are back: restocks the returned lines and moves the return to `returned` ([[orders-returns-lifecycle]]). |
| **Issue credit note** | the return is `returned`, the order is invoiced and a credit note is due | Issues the return's credit note. For a partial return that would lock the order out of a later full return, a confirmation asks first: *"This is a partial return. Issuing its credit note locks the order for a full return — every subsequent return will be partial (for the remaining items only). Continue?"* |
| **Refund the money** | the refund method is By card, the money is not refunded yet, and the order's payment provider can refund it | Sends the card refund through the gateway; on success *"The money was refunded."*; a refusal shows the gateway's message ([[orders-returns-refunds]]). |
| **Cancel return** | the return is `pending`, has no credit note, and its money is not refunded | Cancels the return at once (no confirmation window); the page then shows it as Cancelled. |

On the order page the same receive action is **Получи** in Bulgarian, with the confirmation *"Да маркирам ли стоката като получена? Ще се заприходи в наличност."*

## Settings & fields

| Card | Content |
|---|---|
| **Details** | Order (link), Customer, Type, Credit note (number and **View** PDF link), Created on. |
| **Refund** | Refund method, the exchange order (for an exchange), account holder / IBAN / BIC for a bank transfer, Reference, Refunded on, Withdrawal request, Return carrier, Return tracking number. |
| **Products** | Each returned line: product, quantity, unit price (a discounted line shows the regular price struck through and *"Discount: &lt;name&gt;"*), total. |
| **Refund amount** | Subtotal, discount, shipping, VAT and total of the return. |
| **History** | Return created, Goods received, Money refunded, Refund details updated, Credit note issued, Exchange order created, Return cancelled, Return superseded, each with who did it: the admin, the customer, or the API. |

**Edit** on the Refund card changes the tracking data of a `pending` return: the refund method (By card when the payment allows it, By bank transfer, No refund), the bank details, the return carrier and the tracking number. An exchange cannot be changed to another method, and a completed return cannot be edited.

## Business rules

- **Refused actions** show their message: *"The money of this return has already been refunded - it can no longer be cancelled."*, *"A return with an issued credit note cannot be cancelled — reverse it with a debit note."*, *"Only an issued return can be marked as received."*, *"The credit note could not be issued yet — refund the order first."*, *"A card refund is not available for this return."*
- **A full return** has no **Mark received** button; see [[orders-returns-full-reversal]].
- **Cancelled returns** stay readable here and in the returns list, while the order's Returns & exchanges box no longer shows them.

## Related

- [[orders-returns]] — hub.
- [[orders-credit]] — the credit note document.

## Open questions

None.
