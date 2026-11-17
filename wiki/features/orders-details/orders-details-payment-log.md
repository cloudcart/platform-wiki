---
type: feature
nav_path: "Orders → Details → Payment → View more → Full LOG"
route_name: admin.orders.details
route_path: /admin/orders/details/:order_id
aliases: ["Payment details", "Payment View more", "Payment log", "Full LOG", "Лог на плащанията", "Истор на плащанията", "Payment request response log"]
tags: [orders, order-details, payment, payment-log]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 6
---

> Part of [[orders-details]]. Aspect of [[orders-details-payment]] (the Payment action row).

# Order details — Payment details panel & Full LOG

## Purpose

The read-only side of the Payment row: the inline **View more** panel with the payment record, and the **Full LOG** page with the complete request / response history the platform exchanged with the payment provider for one order — and which providers get that link.

## Where to find it

Main column of `/admin/orders/details/<order_id>` → **Payment** row → **View more** → **Full LOG** (top-right of the panel; opens in a new tab).

## What the merchant can do here

### Payment details inline panel (View more)

An inline expansion (not a modal) showing a read-only payment table: payment number (`site_reference_id`), `provider_reference_id`, last-update date / time, payment status badge, and formatted amount. The payment-actions cog (same secondary-action list as above) is nested inside this panel. For pending payments (`is_not_paid`), the panel auto-opens on load.

When the gateway has rich `provider_data` (transactions, auth codes), a **Full LOG** link is surfaced top-right of the panel — opens the per-payment request/response log (route `admin.orders.payment.log`) in a new tab.

### Payment Log (Full LOG link)

The single place to read the **full request/response history** the platform exchanged with the provider for one order — covers both **card-gateway exchanges** (authorize / capture / refund / sync / 3DS callbacks to the bank) and **BNPL request exchanges** (loan-application / status-poll / confirm / refund calls to the lender), in one unified timeline. To reach it: open the order, scroll to the **Payment** row, click **View more**, then **Full LOG**. Each entry shows **Date**, **Action**, **Sender**, **Receiver**, **REQUEST** body, **RESPONSE** body, separated by `=========================`.

**Supported provider allowlist** — the Full LOG link renders only for these 17 provider keys (verified 2026-11-09): card gateways `borica_way4`, `raiffeisen`, `dsk_bank`, `nestpay`, `euplatesc`, `cardlink`, `cib_bank`, `btepos`, `icard`, `cloudcart_pay`, `revolut`, `simple_pay`; BNPL `iute`, `payapp`, `dsk_bnpl`, `fibank_bnpl`, `plati_posle`. Other providers (Fibank, myPOS, Stripe, Braintree, EveryPay, Mokka, Klear, TBI Bank, Mollie, PayPal, etc.) write to the same log, but no Full LOG link shows: only CloudCart staff read those entries.

## Settings & fields

No editable fields — both surfaces are read-only views of the order's payment record and its provider exchanges.

## Business rules

- The payment-actions cog inside the panel carries the same secondary actions as the row's cog — see [[orders-details-payment]].
- The Full LOG link depends on the provider allowlist above, not on any setting.

## Related

- [[orders-details]] — hub.
- [[orders-details-payment]] — the Payment row and its actions.
- [[orders-details-payment-rules]] — provider dropdown, refund and authorization rules.
- [[settings-payment-providers]] — provider catalogue.
- [[payment-provider-mechanism]] — the model behind the Payment row.

## Open questions

None.
