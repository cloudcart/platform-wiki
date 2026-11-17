---
type: entity
nav_path: "Entity → Credit Note → Attributes & relationships → Relationships & printed payment method"
aliases: ["Credit Note relationships", "Credit Note 1:1 invoice", "Credit Note vs payment refund", "Credit note without refund", "credit_payment", "Method of payment by credit note", "Кредитно известие и възстановяване на плащане", "Начин на плащане в кредитното известие"]
tags: [entity, finance, invoicing, refund, credit-note, relationships]
created: 2026-11-17
updated: 2026-11-17
source_count: 0
---

> Part of [[credit-note]] — split from [[credit-note-attributes]], which keeps the full attribute table.

# Credit Note — Relationships & printed payment method

## Identity

How a Credit Note relates to its parent [[invoice|Invoice]], to the Order's [[tax|Tax]] treatment and to the **payment refund**, and what the `credit_payment` setting on [[settings-invoicing]] does — and does not — change.

## Aliases

- **Credit Note 1:1 invoice** — merchant phrasing for the parent-invoice relationship.
- **Credit Note vs payment refund** — the accounting document vs the money movement at the payment provider.
- **Method of payment by credit note** — the label of the `credit_payment` setting.

## Key Attributes

### `credit_payment` only changes what the document PRINTS

The `credit_payment` setting on [[settings-invoicing]] (label: *"Method of payment by credit note"*) is neither a refund instruction nor a payment-status rule. Picking a provider simply relabels the payment line printed on the credit note (and on the invoice) with that provider's storefront name, dated with the credit-note's date, instead of showing the method the customer originally paid with. Nothing is saved to the Order, no money is moved, and no status changes. Default `no_change` — the first dropdown option, *"Do not change the payment method"* — leaves the original method printed. The actual refund is a separate action on [[orders-payment-refund]].

## Relationships

A Credit Note **references** exactly one [[invoice|Invoice]] (the parent it reverses) in its body text, and **carries forward** the [[tax|Tax]] treatment from the Order — its line items reverse the same tax amounts the Invoice originally charged. An Order has **at most one Invoice**, but it can accumulate **one whole-order Credit Note plus one per credited return** — capped by the rule that the total credited must not exceed the Order total.

A Credit Note is **distinct from** but often paired with a **payment refund** ([[orders-payment-refund]]) — the money movement at the payment provider. The refund happens at the gateway; the Credit Note proves it. The two are independent: a merchant can refund without a Credit Note, or issue a Credit Note without refunding (rare — full-cancellation orders that were never paid).

## Where it appears

- [[orders-credit]] — the per-order Credit Note action.
- [[orders-payment-refund]] — the separate payment-refund action.
- [[settings-invoicing]] — the `credit_payment` dropdown.

## Related

- [[credit-note-attributes]] — the full attribute table.
- [[credit-note]] — hub.
- [[invoice]] — the parent Invoice the Credit Note references.
- [[tax]] — the tax treatment carried forward from the Order.
- [[settings-payment-providers]] — the `credit_payment` dropdown lists the store's payment providers.
- [[orders-payment-refund]] — the payment-refund flow that typically pairs with the Credit Note issuance.

## Open Questions

None beyond those on [[credit-note-attributes]].
