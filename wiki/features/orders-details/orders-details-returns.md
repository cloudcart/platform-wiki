---
type: feature
nav_path: "Orders → Details → Returns"
route_name: admin.orders.details
route_path: /admin/orders/details/:order_id
aliases: ["Withdrawal box on order", "Issue return", "Returns box", "Returns and exchanges", "Return tag on order line", "Mark received", "Issue credit note", "Open return blocks waybill", "Refund an amount", "Издай връщане", "Връщания и замени", "Върни сума", "Генерирай кредитно", "Получи", "без кредитно", "Автоматично възстановяване по картата", "Без възстановяване"]
tags: [orders, order-details, returns, credit-note, refund, exchange]
plan_gates: []
created: 2026-08-06
updated: 2026-12-11
source_count: 1
---

> Part of [[orders-details]]. See the hub for the other aspects (header, products, addresses, payment, shipping, history, actions, known issues).

# Order details — Returns

## Purpose

Returns as the merchant meets them **on one order**: the **Issue return** action, the **Returns & exchanges** box, the return tags on product lines, and how a return takes over the **Refund** button and hides **Fulfill products** while open. The mechanism itself is on [[orders-returns]].

## Where to find it

All on `/admin/orders/details/<order_id>`:

- **Issue return** — header toolbar, in the slot where the old **Credit note** dropdown used to be.
- **Returns & exchanges** box — top of the right-hand sidebar, above the Customer card. It appears only once at least one non-cancelled return exists.
- **Отказ от договора** box — directly above it: the customer's open withdrawal requests (app installed, [[aftercare-withdrawals-admin]]).
- **Return tags** — inline on the affected rows of the products table.

## What the merchant can do here

### Issue return

Opens a modal with three tabs — **Full return** (*Пълно връщане*), **Partial return** (*Частично връщане*; offered while a line is left to return, single-unit orders included) and **Refund an amount** (*Върни сума*, money back with no goods, [[orders-returns-amount-refund]]). The merchant picks the **Refund method** (*Начин на възстановяване*): **By card** (*По карта*, offered only when the payment gateway supports the refund), **By bank transfer** (*По банка*), **CloudCart Wallet**, **Exchange** (*Замяна*) or **No refund** (*Без възстановяване*); and fills bank details, a reason, and the **Return carrier** (*Куриер за връщане*) and **Return tracking number** (*Номер на товарителница*). Carrier and tracking number are free text for reference only: they book no courier shipment and print no waybill.

**"Automatically refund to the card"** (*Автоматично възстановяване по картата*) appears with **By card** and is on by default. On, the gateway refund runs when the return is issued, not at **Mark received**: for a full return of the whole order it runs first, and if the gateway refuses no return is created; for any other return it runs right after the return is recorded, and a refusal keeps the return with the warning *"The return was created, but the automatic card refund failed: …"*. Off, or after such a failure, the money is sent later with **Refund the money** (*Върни парите*) on the return's own page ([[orders-returns-refunds]]).

The action is shown only when the order is **returnable** — see Business rules.

### Returns & exchanges box

One row per return that is not cancelled (a cancelled return is found from the returns list). Each row shows:

- the return number, linking to the full return page in a new tab;
- its type — **Full return**, **Partial return** or **Exchange** (an exchange also links to the replacement order);
- a status badge — **Pending** (*Заявено*, amber) or **Returned** (*Върнато*, green).

On the right of each row, exactly one control:

| Shown when | Control |
|---|---|
| the return is still **pending** | **Mark received** (*Получи*) — confirmation *"Mark the goods as received? They will be restocked."* Moves the return to Returned and restocks the goods. |
| the return is **returned**, the order has an invoice number, and the refund method is neither Exchange nor Voucher (**No refund** included) | **Issue credit note** (*Генерирай кредитно*) — confirmation *"Issue a credit note for this return?"* |
| a credit note already exists | its number, a **View credit note** (*Преглед на кредитно известие*) PDF icon, and a **Send credit note to the customer** (*Изпрати кредитно на клиента*) icon |
| none of the above — a returned return on an order with no invoice number, or an Exchange | the text *"no credit note"* (*"без кредитно"*) |

There is **no Cancel action in this box** — a pending return is cancelled with **Cancel return** on the return's own page, only while it has no credit note and its money has not been refunded ([[orders-returns-detail]]).

### Return tags on the product lines

A line covered by a return is dimmed and gains a clickable pill under the product name, e.g. **`#412 · ×2 · Pending`** or **`#412 · ×2 · Returned`** (`· Exchange` appended for exchanges), which opens the return.

## Settings & fields

No settings of its own. It depends on the order's invoice number, the credit-note numbering on [[settings-invoicing]], and the `orders.returns` permission ([[settings-staff]]).

## Business rules

### When "Issue return" is available

The order must be **returnable**: not already fully returned, **not** in a negative status (cancelled / refunded / voided / failed / chargebacked / disputed / timeouted), and either already invoiced **or** at the point where an invoice would be issued (`paid` / `completed` / fulfilled / fully digital).

So a pending, unpaid order has no **Issue return** button (it is cancelled instead), and a fully returned order loses it.

### The Refund button opens this modal, not a gateway refund

On a returnable order the red **Refund** button on the Payment row opens the **same return modal**, pre-set to **By card**, so a return record (credit note, restock) is always created.

Only when the order is *not* returnable does **Refund** (*Възстанови сумата*) fall back to the direct gateway refund with a plain confirmation dialog ([[orders-payment-refund]]). The label is the same in both cases.

### A pending return hides "Fulfill products"

While **any** return on the order is still `pending`, the **Fulfill products** button in the Shipping row is replaced by a warning:

> *"This order has an open return. Complete or cancel all open returns before preparing it for shipping — otherwise the fiscal receipt and cash-on-delivery amount may be wrong."*

**Mark received**, or cancelling the return, brings the button back ([[orders-details-shipping]]).

### The credit note now belongs to the return, not to the order

The order-level **Credit note** dropdown that used to sit in the header has been removed. Credit notes are issued **per return**, from this box, and only for an order that has an invoice number; issuing one also emails it to the customer. Notes created under the old flow stay downloadable from the returns list and [[orders-invoices]]. See [[orders-credit-actions]].

### Return events are in the order history

Issuing, receiving, credit-noting, cancelling and refunding a return each write a row in the order's timeline ([[orders-history-action-codes]]); the return keeps its own log too.

## Related

- [[orders-details]] — hub.
- [[orders-returns]] — the return mechanism itself (statuses, full vs partial, restock).
- [[orders-returns-amount-refund]] — the Refund an amount tab.
- [[orders-payment-refund]] — the plain gateway refund used when the order is not returnable.
- [[orders-credit-actions]] — issuing, viewing and sending the credit note.

## Open questions

None.
