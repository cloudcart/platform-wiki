---
type: entity
nav_path: "Entity → Cart Rule → Stacking"
aliases: ["Cart Rule stacking", "Cart Rule priority", "Cart Rule sort order", "Cart-level vs product-level stacking"]
tags: [entity, marketing, automation, discounts, rules-engine, stacking]
created: 2026-06-10
updated: 2026-12-11
source_count: 5
---

# Cart Rule — Stacking

> Part of [[cart-rule]]. See the hub for related aspects (fields, rows-and-triggers, actions, lifecycle, evaluation).

## Identity

How [[cart-rule|Cart Rules]] interact with each other and with [[discount|Discounts]] when more than one could apply to the same cart at the same time. The headline rule: **cart-level actions are winner-takes-all; a product line is discounted by at most one rule, the first (by `sort_order`) that targets it.**

## Aliases

- "Cart Rule stacking" / "Cart Rule priority" — merchant-facing terms.
- "Cart Rule sort order" — the `sort_order` field that controls evaluation order.
- "Cart-level vs product-level stacking" — the split this page exists to document.

## Key Attributes

Stacking semantics ride on these per-rule + per-action fields:

- **`sort_order`** (rule) — evaluation priority; higher = first. Auto-set to `MAX(sort_order)+1` on create.
- **`group`** (action) — `cart` (whole-cart) vs `product` (per-line). Drives the winner-takes-all vs first-rule-claims-the-line split.
- **`value`** (action) — used by the cart-level highest-`value`-wins tiebreaker.

## Cart Rules run after product discounts and line-level codes

Product discounts and codes applied per line come first, so a rule's conditions see the cart on that basis. A Cart Rule that says *"if cart total > 50 EUR, free shipping"* is not triggered when a 50% product discount brings a 100 EUR cart down to exactly 50 EUR.

Order-level discounts come after the rules: an "Orders over" discount with or without a code, a Countdown and a payment-method discount. A rule's cart-total condition does not see them, so a 20 EUR "Orders over" discount on a 60 EUR cart leaves that condition at 60 EUR. Those discounts are worked out, and their thresholds checked, on the subtotal after the rule's product-level reductions. See [[discount-stacking-evaluation-order]] for the full ordering.

## Rules stack — split by scope

Stacking behaviour is **split by scope**:

### Cart-level (whole-cart) action stacking — HIGHEST-VALUE wins

When multiple rules each produce a cart-level match (whole-cart actions like *"5% off the cart"*, *"50 EUR off the order"*, *"free shipping for the order"*), the platform groups all matched cart-level actions and selects the **single highest `value`** — the others are dropped without surfacing to the merchant or customer. Two whole-cart percent rules — 50% and 30% — on the same cart will yield ONLY the 50% applied; the 30% does not stack on top, does not appear on the cart summary, does not appear in the order's discount list.

This is hard-coded behaviour — there is NO merchant-toggleable setting to change it. (Older wiki phrasing referred to a `combine_rules` setting; no such setting exists anywhere on the platform.)

### Product-level (per-line) actions — the first rule claims the line

Rules are evaluated from the highest `sort_order` down, and within a rule the first row that fires wins. When a product-level row fires, the lines its action discounts are **removed from the pool**, so later rules no longer see them. A category rule giving 5% off summer items and a brand rule giving 10% off Brand X products do **not** both land on a *"Brand X summer T-shirt"* line: whichever rule is evaluated first takes it, and the other discounts only the lines left. Lines a rule's conditions matched but its action did not discount stay in the pool for later rules. Full mechanism: [[cart-rules-stacking-between-rules]].

One defensive cap: a fixed-amount modification is silently dropped if it would push the per-unit price below zero (percent modifications are always allowed). See [[cart-rule-actions]].

### Merchant implication

Several deals on one cart combine only when they touch **different lines** (product-level rules on separate products) or when one cart-level action is added to product-level ones. Two competing cart-level percent rules → only the higher one applies; two product-level rules on the same line → only the first-evaluated one applies. A combined *"5% + 3%"* on the same products is set up as one rule with an 8% action.

## `sort_order` = evaluation priority, NOT winner picker

The `sort_order` field decides which rule claims a product line first; it does NOT change the cart-level winner-takes-all rule. Drag-and-drop reorder on the list updates `sort_order` for the affected rules in one operation. Higher = evaluated first.

### Auto-assigned sort order on create

When a brand-new Cart Rule is saved (no `sort_order` supplied by the merchant — which is the default since the form doesn't expose the field), the model's `creating` hook calls `MAX(sort_order) + 1` across the merchant's existing rules and writes that value before persistence. So a freshly-created rule always lands at the top of the priority stack. The merchant can re-order afterwards via drag-and-drop, but a brand-new rule is guaranteed visible at position 1 without any merchant action.

## Where it appears

- [[cart-rules-stacking]] — feature-side aspect on the same topic from the merchant editor UX.
- [[discount-stacking]] — concept page on overall stacking semantics including Discounts.
- [[discount-stacking-evaluation-order]] — the full ordering of product discounts, codes, Cart Rules and order-level discounts.
- [[discount-stacking-cart-rules-interaction]] — concept-side analysis of the interaction layer.

## Related

- [[cart-rule]] — hub.
- [[cart-rule-rows-and-triggers]] — within-rule row OR-fallback (different mechanism from cross-rule stacking).
- [[cart-rule-actions]] — the cart-level vs product-level split that drives stacking behaviour.
- [[cart-rule-evaluation]] — when stacking re-computes.
- [[discount]] — product discounts and line-level codes are worked out before rules, order-level discounts after them.

## Open Questions

None.
