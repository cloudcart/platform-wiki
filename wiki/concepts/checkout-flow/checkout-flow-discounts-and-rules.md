---
type: concept
nav_path: "Concept → Checkout flow → Discounts & Cart Rules"
aliases: ["Discount attach", "Discount snapshot", "Cart Rule order", "Post-discount pricing", "discounts_used_statuses", "Counted statuses"]
tags: [orders, checkout, discounts, cart-rules, concepts]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 3
---

> Part of [[checkout-flow]]. See the hub for the other aspects (cart entity, abandoned detection, submit-to-order, guest vs registered, lifecycle overview, events & webhooks).

# Checkout flow — Discounts & Cart Rules

## Definition

Two distinct pricing-modifier systems run during the checkout flow: **Discounts** ([[discount]]) — promotional pricing tied to discount entities, evaluated continuously during the cart phase, snapshotted at submit — and **Cart Rules** ([[cart-rule]]) — custom condition→action rules from the app, evaluated AFTER product discounts and line-level codes, before order-level discounts. The ordering is deterministic: product discounts and line-level codes first, Cart Rules second, order-level discounts last. The `uses` counter on a discount is a recount of orders in a **counted status** (`discounts_used_statuses`, set in the discount statuses panel, default `paid` / `completed` / `fulfilled`).

## Scope

Covered:

- When discounts attach during the cart phase + how they fix at submit.
- The Cart-Rule-runs-after-discounts ordering rule.
- Post-discount line-price input semantics for Cart Rules.
- The `discounts_used_statuses` counted-status setting and how negative-branch orders escape the counter.

Not covered here:

- Discount-vs-discount stacking semantics + `code_apply` / `force_save` flags — see [[discount-stacking]].
- Discount type catalogue (flat / percent / shipping / fixed / quantity / code / etc.) — see [[marketing-discounts]].
- Cart-rule condition / action catalogue — see [[apps-cart-rules]].
- Tax recomputation when discounts change line prices — see [[tax-computation]].

## Contrasts

- **Discount eligibility (during cart) vs discount snapshot (at submit)** — eligible discounts attach and re-evaluate on every cart change. At submit, the attached set is snapshotted into per-order-discount rows; further cart changes after submit no longer affect the order's discounts.
- **Line discounts evaluated FIRST vs Cart Rules SECOND** — Cart Rules run after product discounts and line-level codes. A "Cart total > 100 EUR" Cart Rule sees the total after those, before any order-level discount.
- **Counted status vs non-counted status** — only orders in `discounts_used_statuses` (default `paid` / `completed` / `fulfilled`) count towards the discount's `uses` counter, and a cancelled or refunded order leaves that total. The one-per-customer check (`maxused_user`) has no such exclusion: it still counts an order whose fulfilment status is a counted one.

## Where it applies

### Discounts attach during cart, fix at submit

While the cart is open, the matching-discounts evaluator runs on every cart change. Any [[discount]] whose target + conditions match the current cart state attaches automatically. See [[discount-stacking]] for the interaction rules between codeless discounts, code-based discounts, Cart Rules, and the `code_apply` / `force_save` flags.

At **Place order** (step 2 of [[checkout-flow-submit-order-creation]]) the cart is priced once more with the same rules as on every cart view, so a discount that no longer applies (switched off, expired, cart below its minimum) drops out and one that now matches is taken; the result is **snapshotted** into per-order-discount rows. One more check runs before the order is saved: a discount whose total-uses limit is already reached refuses the order with *"Discount cannot be used anymore"*, and the order is not placed. From then on, the discount's `uses` counter is recounted on each status change and includes the order only in one of the **counted statuses** (default: `paid`, `completed`, `fulfilled` — set in the discount statuses panel, setting `discounts_used_statuses`). A cancelled or refunded order leaves the count.

### Cart Rule pricing — sees post-discount line prices

Cart Rules run AFTER discounts during cart re-evaluation and order submit (step 3 of [[checkout-flow-submit-order-creation]]). When both a Cart Rule and a discount target the same line, the Cart Rule's input is the line price AFTER the discount has been applied — the Cart Rule sees the post-discount price, never the catalog / pre-discount price.

Concrete consequences:

- A Cart Rule **amount** comes off the already discounted line.
- A Cart Rule **percentage** is applied to the post-discount price.
- A Cart Rule cannot set a price or add an amount.

This ordering is non-configurable.

### `discounts_used_statuses` counted-status setting

| Setting | Location | Default | Effect |
|---|---|---|---|
| `discounts_used_statuses` | Discount statuses panel | `paid`, `completed`, `fulfilled` | Discount's `uses` counter counts only orders in one of these statuses. |

Merchants can add custom statuses to this list — useful when a custom sub-status (e.g. "Out for delivery") should also count.

### Discount-uses sync side-effects

The discount-uses counter is updated both **inline** during the `OrderStatusChange` event AND via a fallback **`DiscountUsageSync`** job queued with a 10-second delay on the same transition — see [[checkout-flow-events-and-webhooks]] for the full status-change side-effect sequence. The dual-path design guarantees the counter is reconciled even if the inline path deadlocked.

## Related

- [[checkout-flow]] — hub.
- [[checkout-flow-submit-order-creation]] — where steps 2 (discount re-eval) and 3 (Cart Rule re-eval) live.
- [[checkout-flow-events-and-webhooks]] — the `DiscountUsageSync` 10-second delayed sync.
- [[discount]] — Discount entity.
- [[cart-rule]] — Cart Rule entity.
- [[discount-stacking]] — discount-vs-discount interaction rules.
- [[marketing-discounts]] — discount catalogue + editor.
- [[apps-cart-rules]] — Cart Rule editor.
- [[tax-computation]] — taxes recomputed after discount + Cart Rule pricing.

## Open Questions

None.
