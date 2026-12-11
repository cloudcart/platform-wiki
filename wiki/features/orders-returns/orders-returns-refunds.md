---
type: feature
nav_path: "Orders → open an order → Returns → Refund"
route_name: admin.core.orders.returns.refund-card
route_path: ""
aliases: ["Return refund", "Refund to card", "Return refund method", "return bank refund", "return voucher refund", "partial card refund return", "refund_method", "refunded_amount", "return refund side effects", "Refund to wallet", "CloudCart Wallet refund", "Refund as store credit", "Връщане в портфейл", "CloudCart Портфейл", "Exchange", "Замяна", "replacement order", "Trade-in amount offset", "Прихваната сумата по замяна"]
tags: [orders, returns, refund, payment, card, credit-note, wallet, exchange]
plan_gates: []
created: 2026-07-24
updated: 2026-12-11
source_count: 2
---

> Part of [[orders-returns]]. See the hub for the other aspects (lifecycle & states, refund an amount).

# Order returns — refund methods & side-effects

## Purpose

How a return gives the money back: the refund methods, the **card** refund, the **wallet** credit, the exchange, and their effect on the payment and the order.

## Where to find it

The **Issue return** form on [[orders-details]], and the return's page ([[orders-returns-detail]]).

## What the merchant can do here

- Choose the refund method on the **Issue return** form (By card, By bank transfer, CloudCart Wallet, Exchange, No refund); change it on a pending return (By card, By bank transfer, No refund).
- Send the **card refund** through the gateway, or record a reference for money moved outside the platform.

## Settings & fields

### Refund methods (`refund_method`)

| Method | Behaviour |
|---|---|
| **`card`** | Refund back to the original online-payment gateway — executed by the platform (see below). |
| **`bank`** | Manual bank transfer; the return captures the customer's **name / IBAN / BIC** for the payout. |
| **`voucher`** | Older returns only (code in `refund_reference`); the forms no longer offer it, the API still accepts it. |
| **`wallet`** | **CloudCart Wallet** (`CloudCart Портфейл`) — store credit on the customer's [[virtual-wallet|Virtual Wallet]]; offered for a registered customer outside the Guests group. See below. |
| **`exchange`** | **Exchange** / **Замяна** — no money goes back; a replacement order is opened instead. See below. |
| **`none`** | No refund (e.g. a goodwill restock). |

The return also records `refunded_amount`, `refunded_at`, and `refund_reference` (the gateway refund id, transfer reference, or voucher code) once the refund is done.

## Business rules

### Card refund — executed by the platform, full AND partial

The card refund calls the payment provider's API **matched to the return's scope**: a **full** return refunds the whole payment, a **partial** return refunds its frozen total. **By card** is offered only for an order paid online through a provider that supports that scope:

- **Full + partial refunds:** **Stripe, PayPal, Revolut, CloudCart Pay, SimplePay**.
- **Full only:** Borica Way4 and the other providers with a refund call ([[orders-payment-refund-provider-matrix]]); a partial return there offers no card option.
- **Never:** cash on delivery, bank transfer and other offline methods; the return then uses By bank transfer, CloudCart Wallet or No refund ([[payment-providers-cod-order-flow]]).

If the charge is already refunded at the gateway, the platform brings its record in line instead of erroring.

### When the card refund runs

- **Tick on** (*"Automatically refund to the card"* / *Автоматично възстановяване по картата*): the refund runs when the return is **issued**, not when the goods are received. For a **full return of the whole order** the gateway is asked **first**; a refusal creates no return and leaves the order unchanged: *"The card refund failed, so no return was created and the order is unchanged: …"*. A partial return, or a full return of what earlier returns left, is issued first and then refunded; a refusal keeps the return with *"The return was created, but the automatic card refund failed: …"*. A refund still running (e.g. [[cloudcart-pay-refund-in-progress|CloudCart Pay]]) marks the return refunded once confirmed.
- **Tick off**, or after a refusal: the return page shows **Refund the money** (*Върни парите*) while the money is not refunded ([[orders-returns-detail]]).

A partial return refunded at issue stays `pending` until **Mark received**; its stock comes back only then. Once its money is refunded it can no longer be cancelled ([[orders-returns-lifecycle]]).

### Refund to the wallet — executed at once

Choosing **CloudCart Wallet** on the **Issue return** form credits the wallet as soon as the return is issued. There is no separate refund action and no gateway call.

- **Any order** can be refunded this way, whatever paid it, with or without the wallet top-up switched on.
- The credit is a **new** wallet credit: type Refund, message `Refund for order #:order` / `Връщане на средства по поръчка #:order`, expiry from **Refunded-funds expiry** ([[virtual-wallet-settings]]). The wallet transaction number goes into `refund_reference`.
- **Order in a negative status:** the credit is the returned value minus the wallet money already spent on that order. The spent part comes back to the balance on its own — see [[virtual-wallet-order-lifecycle]].
- **Order in a positive status (partial return):** the full returned value is credited as one new Refund credit; the credits that paid the order are not touched.
- If the credit fails, the return stays issued and the form shows a warning.

The customer's account shows it as `Wallet` / `Портфейл`.

Wallet top-up and gift card lines themselves never go on a return or a credit note; see [[wallet-gift-instrument-checkout]].

### Exchange — a replacement draft order

An exchange is made by the merchant from the order: **Issue return**, pick the lines (or the whole order), refund method **Exchange** (*Замяна*). Issuing it:

- records the return as usual (a partial one stays pending until received; a full one reverses the order);
- creates an **empty draft order** for the same customer with the original's addresses, and opens it to add the replacement products; each order's history links to the other;
- with the switch **Trade-in amount offset** (*Прихваната сумата по замяна*), on by default, the returned value is applied as a discount on the replacement order. Such a return gets no credit note and stays out of the NRA audit export ([[apps-n18-audit]]).

### What the refund does to the payment and the order

- **Full card refund** → the payment becomes `refunded` and the order `refunded`. The stock comes back once, through that status change; a full return never restocks a second time ([[orders-returns-full-reversal]]).
- **Partial card refund** → the payment keeps the status `completed` and the order's status is untouched. The platform re-computes the customer's effective spend so **income totals and [[marketing-segments|segments]]** reflect that they paid less. Restock for a partial comes from **receiving the return** ([[orders-returns-lifecycle]]).
- **By bank transfer / No refund** → no money moves through CloudCart and the payment record is not changed. A full return still moves the order to `refunded` or `cancelled` by itself ([[orders-returns-full-reversal]]).

### Relationship to the Refund button

On a returnable order the **Refund** button on the Payment row opens this return modal pre-set to **By card** ([[orders-details-returns]]). Only on an order that is not returnable does it run the direct, full-amount refund ([[orders-payment-refund]]).

## Related

- [[orders-returns]] — hub.
- [[orders-payment-refund-partial-refunds]] — the two refund surfaces compared.
- [[orders-returns-amount-refund]] — refunding an amount with no goods.
- [[orders-credit]] — the credit note the return issues.
- [[virtual-wallet]] — the store credit behind the CloudCart Wallet method.

## Open questions

None.
