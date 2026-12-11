---
type: feature
nav_path: "Orders → open an order → Issue return → Full return"
route_name: admin.core.orders.returns
route_path: /admin/orders/details/:order_id
aliases: ["Full return", "Пълно връщане", "Whole-order return", "Full reversal", "Return the whole order", "Order status after full return", "Auto-created return on cancel", "Return on refund", "Full return restock"]
tags: [orders, returns, full-return, status, restock, refund]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 1
---

# Order returns — full return (whole-order reversal)

## Purpose

What a **full return** does to the order: the order's own status, the return record, the stock and the money. A full return is the reversal of the whole sale; it differs from a partial return, which leaves the order's status alone and waits for the goods ([[orders-returns-lifecycle]]).

> Part of [[orders-returns]]. See the hub for the other aspects (lifecycle, refund methods, refund an amount, the returns list).

## Where to find it

Open the order on [[orders-details]] → **Issue return** (*Издай връщане*) → tab **Full return** (*Пълно връщане*). The modal lists everything that goes back (every line left, plus the shipping) with the total, and the note *"Връща се цялата поръчка — всичко изброено по-горе."* Choosing every product on the **Partial return** tab asks whether to make it a full return and refund the delivery too (*"Да, пълно връщане"* / *"Не, само продуктите"*).

## What the merchant can do here

- Reverse the whole order in one step, with any refund method: **By card**, **By bank transfer**, **CloudCart Wallet**, **Exchange** or **No refund** ([[orders-returns-refunds]]).
- Tick *"Automatically refund to the card"* (*Автоматично възстановяване по картата*) so the gateway refund runs with it.

## Settings & fields

The full return has no fields of its own beyond the shared return details (refund method, bank details, return carrier and tracking number, reason).

## Business rules

### Issuing the full return changes the order's status

The full return **is** the order's reversal, whatever the refund method:

| Order status before | Order status after |
|---|---|
| `paid` or `completed` | `refunded` |
| any other status the return allows (for example an invoiced or fulfilled order still awaiting payment) | `cancelled` |

So a full return refunded by bank transfer, to the wallet or with **No refund** moves the order just as a card refund does. A cash-on-delivery order whose money was never collected (a parcel that came back unclaimed, for instance) goes to `cancelled`.

### The record is created as `returned` — no Mark received step

A full return made from the order is recorded straight as **`returned`**; it never sits `pending` and has no **Mark received** step. Any return on the order still `pending` is cancelled and marked as superseded by the new one, in both returns' history.

A full return can be `pending` only when it comes from a customer's withdrawal request ([[aftercare-order-return-sync]]). Its page then says: *"A full return has no per-item "mark received" step — it is completed by the refund (or by marking the order refunded), which restocks the whole order and issues the credit note."*

### Stock comes back once, through the status change

The stock of a full return is returned by the order's move to `cancelled` / `refunded`, under the usual restock rules: only lines whose stock was actually taken are put back ([[inventory-restock]]). Units already put back by earlier partial returns are netted out, so they are not restocked twice. A full card refund does not add a second restock: the refund moves the order to `refunded`, and the return is recorded against that same status change.

### The money

- **By card with the automatic refund:** for a return of the whole order, the gateway is asked **first**. If it accepts, the payment becomes `refunded`, the order moves to `refunded` and the return is marked refunded. If it refuses, nothing is created and the order is unchanged ([[orders-returns-refunds]]).
- **By bank transfer, No refund:** no money moves through CloudCart; the payment record keeps its status. The return records the bank details or reference.
- **CloudCart Wallet:** the order is in a negative status, so the credit is the returned value minus the wallet money spent on the order; that part comes back to the balance by itself ([[virtual-wallet-order-lifecycle]]).

### Cancelling or refunding a committed order records a return too

Moving an order to **`cancelled` or `refunded`** by any route (the status chip, a bulk action, the API, a gateway refund) records a full return automatically when the order was a **committed sale**: already invoiced, or `paid`, `completed` or `authorized` before the change. That return is created as `returned`, with source `refund` and created by the system, and covers the whole order or what earlier returns left. A plain cancel of an unpaid, uninvoiced order records none. The other negative statuses (`voided`, `timeouted`, `failed`, `chargebacked`, `disputed`) record no return. It is idempotent: moving the status back and forth does not add returns.

After earlier partial returns, or a refunded price correction ([[orders-returns-amount-refund]]), the reversal records only the **remainder**, as a partial return. Return analytics count partial returns only, since a full reversal already shows through the order's status ([[analytics-overview-returns-boxes]]).

### The credit note

For an invoiced order, a full return carries no credit note of its own: the reversal is credited by the order's own credit note, which belongs to a cancelled or refunded order ([[orders-credit]]). Once a partial return's credit note exists, the order can no longer be reversed as a whole ([[orders-returns-lifecycle]]).

## Related

- [[orders-returns]] — hub.
- [[orders-details-returns]] — the Issue return modal on the order.
- [[order-status-workflow]] — the negative statuses.
- [[inventory-restock]] — the restock rules the status change applies.
- [[orders-payment-refund-side-effects]] — what a full gateway refund cascades.

## Open questions

None.
