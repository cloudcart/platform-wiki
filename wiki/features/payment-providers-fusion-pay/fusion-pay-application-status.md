---
type: feature
nav_path: "Payment Providers → Fusion Pay (the shopper's tbi application and the order's payment status)"
route_name: apps.fusion_pay.overview
route_path: /admin/payment-providers/fusion_pay
aliases: ["Fusion Pay application status", "TBI application status", "Fusion Pay order stuck in requested", "Fusion Pay payment pending", "MP Sent", "MP Delayed", "ContractSigned", "tbi bank cannot finance", "The order total is outside the amount tbi bank can finance for this store", "Сумата на поръчката е извън лимита, който tbi bank финансира", "Статус на кредита ТБИ", "Fusion Pay statuses"]
tags: [paymentproviders, payment-providers, fusion-pay, tbi-bank, bnpl, payment-status, orders]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 1
---

> Part of [[payment-providers-fusion-pay]]. See the hub for the settings, schemes, amount limits and free leasing.

# Fusion Pay — the shopper's application and the payment status

## Purpose

What happens after a shopper picks Fusion Pay (tbi bank's instalment loan) at checkout in a Bulgarian store: the application at tbi, how each tbi status becomes the order's payment status, how CloudCart keeps checking an application until tbi decides, what the shopper sees when the basket is outside what tbi will finance, and when the product page's instalment line shows. It is the page for "the order is still pending, has tbi approved it?" and "why did the shopper get a message that tbi cannot finance the order?".

## Where to find it

There is no screen of its own. The payment status shows on the order ([[orders-details]]) and in the orders list. The provider is set up at Sidebar → **Payment Providers** → **Fusion Pay** (`/admin/payment-providers/fusion_pay`).

## What the merchant can do here

- **Follow the application** through the order's payment status, which updates by itself.
- **Rely on the order being closed** when an application is never finished.

## Settings & fields

None of its own. The amount range, periods and calculator are on [[payment-providers-fusion-pay-settings]].

## Business rules

### The application, step by step

1. **Cart** — the shopper picks Fusion Pay (tbi instalments) at checkout.
2. **Calculation** — CloudCart asks tbi for the instalment schemes for the cart amount and the products' category. Each scheme has its period and monthly payment and is either interest-bearing or free leasing (0 %).
3. **Filtering** — the schemes are narrowed by the merchant's **Min / Max / Step period** and, for carts with discounted products, the free-leasing switch ([[payment-providers-fusion-pay-settings]]).
4. **Credit form** — the storefront form also asks for **Middle name** and **EGN**, both required. The middle name goes to tbi; tbi has no field for the EGN.
5. **Application at tbi** — the order is placed and the shopper completes the application on tbi's side.
6. **tbi decides** — tbi reports each step of the application, and the order's payment status follows it (below).

### When tbi cannot finance the basket

When tbi refuses to register the application because the order total is outside the amount it finances for this store, the shopper sees *"The order total is outside the amount tbi bank can finance for this store. Please choose another payment method."* (Сумата на поръчката е извън лимита, който tbi bank финансира за този магазин. Моля, изберете друг начин на плащане.) The store's own range is **Amount from / Amount to** ([[payment-providers-fusion-pay]]); this message comes from tbi's own check of the total against the range it finances for the store.

### tbi status → payment status

tbi has separate status sets for its standard loan, its buy-now-pay-later product and its self-service flow. The order's payment status ([[payment-status]]) follows them:

| tbi status | Payment status |
|---|---|
| Draft, draft | `requested` |
| MP Sent, MP Delayed, InProgress, InProgressAssessment, Approved, KYC, ContractSigning, in_progress | `pending` |
| ContractSigned, Paid, approved & signed, disbursed | `completed` |
| Rejected, Canceled, rejected, canceled | `cancelled` |
| expired | `timeouted` |

- **MP Sent** is an application sent to tbi; **MP Delayed** is one waiting for the merchant to confirm stock, when the merchant has asked tbi for manual order confirmation (tbi e-mails the merchant). Both show as `pending`, so a submitted application no longer looks like one the shopper never started.
- **Approved** is tbi's risk approval before the contract is signed, so it stays `pending`. The payment is `completed` once the contract is signed or the loan paid out.
- **A completed payment is never moved back.** Once the contract is signed, money goes back only through a refund at tbi, whatever tbi reports later (for example an `expired` after `disbursed`).
- **A closed payment only moves on to completed.** A `cancelled`, `timeouted` or `failed` payment changes again only if tbi reports a signed contract or a paid loan.
- A status tbi has not documented changes nothing.

### CloudCart keeps checking

tbi reports each status once and does not repeat a report that did not arrive, and an application can take hours (identity check, contract signing). So after the application is registered, CloudCart also asks tbi for its status: every 5 minutes for the first 3 hours, then every hour for 2 days, then every 6 hours. The checks stop when the payment reaches a final status.

An application still open **14 days** after it started is closed as `timeouted`. The order follows as for any timed-out payment, but the shopper is **not** e-mailed about this status change; webhooks and installed apps are still told ([[settings-hooks]]).

### The product page's instalment line

The product page's tbi line (the promo button of [[fusion-pay-settings-tiers]]) is shown from tbi's tier data. When tbi answers that request with an error, the line is not shown and tbi is asked again at most every 10 minutes; once tbi answers, the line shows again. An error answer is never kept as the store's tier data.

## Related

- [[payment-providers-fusion-pay]] — hub.
- [[payment-providers-fusion-pay-settings]] — amount range, periods, calculator.
- [[payment-providers-fusion-pay-schemes]] — free-leasing schemes.
- [[fusion-pay-settings-tiers]] — the product-page promo button.
- [[payment-providers-fusion-pay-ro]] — the Romanian provider.
- [[payment-status]] — the payment status values.
- [[orders-details]] — where the payment status shows.

## Open questions

- tbi's Shopping App flow (an application started from tbi's own app) is built but not yet tested, pending an app token from tbi; not documented until it is live.
