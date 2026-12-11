---
type: feature
nav_path: "Orders → open an order → Issue return → Refund an amount"
route_name: admin.orders.details
route_path: /admin/orders/details/:order_id
aliases: ["Refund an amount", "Amount-only refund", "Price correction", "Refund overcharge", "Refund the difference", "Refund without returning goods", "Върни сума", "Корекция на цена", "Сума за връщане", "Надплатена сума"]
tags: [orders, returns, refund, credit-note, price-correction]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 2
---

> Part of [[orders-returns]]. See the hub for the other aspects (lifecycle, refund methods).

# Order returns — Refund an amount (price correction)

## Purpose

The **Refund an amount** tab of the **Issue return** dialog gives the customer money back **with no goods coming back**: the store charged too much, a price was wrong, or a discount was forgotten when the order was placed. It is recorded as a return with one line, *"Price correction - <reason>"*, so the refund appears in the credit note (on an invoiced order), the returns list and the accounting export like any other return.

## Where to find it

Open the order ([[orders-details]]) → **Issue return** in the header toolbar → tab **Refund an amount** (*Върни сума*), the third tab after **Full return** and **Partial return**. The tab is offered on every order that can take a return ([[orders-details-returns]]).

## What the merchant can do here

- Enter the **Amount to refund** (*Сума за връщане*), VAT included, up to the limit shown.
- Enter the **reason**; it names the line on the credit note.
- Pick how the money goes back, as on the other tabs: by card (with the automatic card refund), by bank transfer, to the CloudCart Wallet, or no refund ([[orders-returns-refunds]]).

## Settings & fields

| Field | Rules |
|---|---|
| **Amount to refund** | Required, more than 0 and not more than what is left to refund. A comma or a dot as the decimal separator. The help text reads *"An amount refunded with no goods coming back (an overcharge, a wrong price). The reason below names it on the credit note. At most:"* followed by the limit. |
| **Reason** | Free text. The return line is named *"Price correction - <reason>"* (*Корекция на цена - …*); without a reason, just *"Price correction"*. |
| **Refund method** | **Exchange** is not offered on this tab. |

The return-shipment fields (carrier, tracking number) are hidden on this tab, since nothing is shipped back.

### Messages

| Message | When |
|---|---|
| *"An amount can be refunded on its own only for an order with a single VAT rate. Return the lines instead."* | The order has products at more than one VAT rate. The tab shows the note instead of the amount field. |
| *"Nothing is left to refund on this order."* | Earlier returns and corrections already cover the order total. |
| *"The amount must be greater than 0 and not more than what is left to refund on the order."* | The amount is 0 or over the limit. |
| *"An amount refunded on its own cannot be an exchange."* | Exchange was submitted as the refund method. |

## Business rules

### The limit

The most that can be refunded is the **order total less what the issued returns already refund**. Cancelled returns do not count. Earlier price corrections count, so two corrections cannot together exceed the order total.

### One VAT rate only

The amount is refunded at the order's own VAT rate, never one picked by hand. An order with products at several VAT rates cannot take an amount on its own, because one amount cannot be split between the rates on the credit note; such a correction is made as a **partial return** of the lines instead ([[orders-returns-lifecycle]]). An order without VAT is refunded at 0 %.

### Completed at once

With no goods to receive, the return is recorded straight as **Returned**. Nothing is restocked. On an invoiced order the **Issue credit note** button then appears in the order's **Returns & exchanges** box; the credit note carries the single *"Price correction - <reason>"* line and reduces the tax base and the VAT by the amount ([[orders-credit]]). On an order without an invoice, the return record is the whole of it.

### The money

- **By card** with the automatic refund: a **partial** card refund of the amount, on gateways that support partial refunds ([[orders-payment-refund-provider-matrix]]). If the gateway refuses, the return stays and the dialog shows *"The return was created, but the automatic card refund failed: …"*; the refund can be retried from the return's page.
- **CloudCart Wallet:** the amount is credited at once ([[orders-returns-refunds]]).
- **By bank transfer** or **No refund:** recorded, the money moved outside the platform.

The order's status does not change: a price correction never moves the order to `refunded`.

### Later returns take the correction into account

A return made after a refunded price correction refunds only what is still left on the order. A later product return has the correction taken off its value, and a full reversal of a corrected order records the **remainder** (every line and the shipping, less the correction) as a partial return with a partial card refund, instead of refunding the whole order a second time.

### Where it can be made

Only from the admin's **Issue return** dialog; returns created through the API are product returns. The returns webhook and the accounting export list the line with its type, so connected systems can tell a price correction from a returned product.

## Related

- [[orders-returns]] — hub.
- [[orders-returns-refunds]] — refund methods, card and wallet refunds.
- [[orders-returns-lifecycle]] — states, full vs partial, cancelling.
- [[orders-details-returns]] — the Issue return dialog on the order page.
- [[orders-credit]] — the credit note.
- [[tax-computation]] — VAT rates on order lines.

## Open questions

None.
