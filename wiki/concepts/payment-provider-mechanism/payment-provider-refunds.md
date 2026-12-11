---
type: concept
nav_path: "Concept → Payment provider mechanism → Refunds"
aliases: ["Payment provider refunds", "Refund mechanism", "Refund styles", "In-CloudCart refund button", "Merchant-portal refund", "No-refund methods", "Partial refunds", "Възстановяване на плащане"]
tags: [payments, payment-providers, refunds, concepts]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 1
---

> Part of [[payment-provider-mechanism]]. See the hub for the other aspects (configuration, integration patterns, tokenization & 3DS, confirmation, checkout visibility).

# Payment provider — refunds

## Definition

How a merchant issues a refund depends on **which provider** processed the payment. CloudCart's 72+ integrations sort into **three refund styles**: in-CloudCart refund button (gateway-API call from the platform), merchant-portal refund + manual mark (off-platform action + status flip in CloudCart), and no refund support (off-platform-only — cash, bank transfer, voucher). The end state is the same — [[payment-status]] = `refunded` — but the path differs.

## Scope

Covered:

- The three refund styles, with which providers fall into each.
- Where the Refund button lives in the admin.
- Partial refund availability, and what a refused refund leaves behind.
- Why offline / manual methods (Pattern 3) never have a Refund button.

Not covered here:

- The full [[payment-status]] enum and its 13 values — that's its own page.
- The voiding of authorized-but-not-captured holds — see [[orders-payment-capture]] (`authorized` → `voided`).
- The status mapping from gateway response codes — see [[payment-provider-confirmation]].
- The credit-memo / financial-side audit trail (what's owed back to the customer) — see [[orders-credit]].

## Contrasts

- **In-CloudCart refund vs merchant-portal refund** — the first calls the gateway's refund API from CloudCart and flips the payment to `refunded`. The second is two steps: the merchant refunds in the gateway's own portal, then sets the order's status to **Refunded** on the order page.
- **No-refund methods vs no-refund-button** — offline methods (COD, bank transfer, voucher) have no refund path through CloudCart because the refund itself happens off-platform (cash refunded in person, bank transfer reversed, voucher restored manually). The Refund button is absent by design.
- **Full refund vs partial refund** — the **Refund** button opens the return modal on a returnable order ([[orders-details-returns]]); otherwise it refunds the full payment. A partial refund through the gateway goes through an order return refunded to the card, for the providers listed under *Partial refunds* below.
- **Refund vs void** — refund returns money on a `completed` payment. Void cancels an authorization hold that was never captured (`authorized` → `voided`) — different path; see [[orders-payment-capture]].

## Where it applies

### Refund admin entry point

- [[orders-details]] — per-order edit hub; the payment row exposes the Refund button when the provider supports it. Status: `completed` → `refunded` on success.
- [[orders-payment-refund]] — the action page that fires the refund (always the full payment).
- [[orders-credit]] — the financial / credit-memo side of refunds (money movement audit).

### The three refund styles

| Style | How it works | Example providers |
|-------|--------------|-------------------|
| **In-CloudCart refund button** | The merchant clicks Refund on the order's payment row in [[orders-details]]; the platform calls the gateway's refund API; on success the [[payment-status]] flips to `refunded`. | Stripe, Borica Way4, CloudCart Pay, some Cardlink configs |
| **Merchant-portal refund + manual mark** | The **Refund payment** button is not shown for these providers. The merchant issues the refund in the gateway's own merchant portal, then sets the order's status to **Refunded** with the status control on the order page ([[orders-status-change-pill]]). There is no separate action that marks only the payment as refunded; the payment row keeps the status the gateway last reported. | Paynetics, Iute, Fusion Pay |
| **No refund support** | The method itself has no refund path through CloudCart. For COD / bank transfer / voucher, the merchant arranges the refund off-platform and sets the order's status to **Refunded**. | COD ([[payment-providers-cod]]), bank transfer, voucher |

### Partial refunds

The direct refund (the **Refund** button on an order that is not returnable) sends the full payment amount for every provider; it has no amount field. A partial refund through the gateway is made by issuing an order return and refunding it to the card ([[orders-payment-refund-partial-refunds]]). That path is available for **Stripe**, **PayPal**, **Revolut**, **CloudCart Pay** and **SimplePay**; for other providers the card refund on a partial return is not offered.

**Borica Way4** ([[payment-providers-borica-way4]]) refunds only the full stored amount from the admin; its protocol allows a smaller amount, but no admin action sends one ([[borica-way4-refund-sync]]).

### When the refund is refused

The platform records the gateway's answer at the moment of the refund. When the gateway refuses, the payment stays `completed` and the admin shows the gateway's message. Once the gateway has accepted the refund, the payment is `refunded`; CloudCart Pay alone is followed up until the refund is paid or refused ([[cloudcart-pay-refunds-webhooks]]). What the card issuer does with an accepted refund afterwards (for example a closed or prepaid card) is not reported back to the store; the gateway's own dashboard shows it.

## Related

- [[payment-provider-mechanism]] — hub.
- [[payment-provider-integration-patterns]] — Pattern 3 providers are exactly the ones with no Refund button.
- [[orders-payment-refund]] — the refund action page.
- [[orders-payment-capture]] — sibling action (capture / void authorized funds — not refund).
- [[orders-credit]] — the financial-side audit of money owed back.
- [[payment-status]] — the canonical enum, where `refunded` is the end state.
- [[payment-providers-stripe]] / [[payment-providers-borica-way4]] / [[payment-providers-cloudcart-pay]] — in-CloudCart refund-button providers.
- [[payment-providers-cod]] — no-refund-support example.

## Open Questions

- None open on this aspect.
