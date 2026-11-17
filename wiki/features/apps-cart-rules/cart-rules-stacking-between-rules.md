---
type: feature
nav_path: "Apps → Cart Rules → Stacking"
route_name: ""
route_path: ""
aliases: ["Products consumed across rules", "Cart-level stacking", "Winner-takes-all", "Highest value cart rule wins", "Free shipping rule dropped"]
tags: [apps, cart-rules, marketing, promotions, stacking, evaluation]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 4
---

> Part of [[cart-rules-stacking]] (itself part of [[apps-cart-rules]]).

# Cart Rules — Stacking between rules

## Purpose

What happens when several rules match the same cart: a product line goes to the first rule (by `sort_order`) that matches it, and only one cart-level match applies, the one with the highest stored `value`. Row order inside one rule is on [[cart-rules-stacking-rows-messages]].

## Where to find it

Stacking is **not configurable** — no per-rule "stack with others" toggle, no "exclusive" flag, no global `combine_rules` setting. The merchant controls it indirectly via `sort_order` and cart-level vs product-level scope ([[cart-rules-scoping]]).

## What the merchant can do here

- Raise a more specific rule above a broad one so it claims its products first.
- Avoid overlapping cart-level rules of different kinds (percent, amount, free shipping).

## Settings & fields

The levers are `sort_order` and cart-level vs product-level scope, listed in the table on [[cart-rules-stacking]].

## Business rules

### Products consumed across rules

When a rule matches (any one row fires), its matched products are **removed from the pool** before the next rule evaluates: Rule A consumes its matches, so Rule B sees only the remainder, and so on. Consequences:

- A product line cannot be discounted by 2 rules — **first rule to match it wins it**.
- Rule priority (`sort_order` descending) decides first pick of overlapping products; a broad, high-priority rule starves later, more-specific rules.

**Merchant impact:** "5% off Brand X" at priority 10 and "10% off Brand X RED variants" at priority 5 → every Brand X item (including RED) gets the 5% first; the RED rule never sees them. Fix: **raise the more specific rule above the broad one** so it claims the RED items first.

### Cart-level stacking — only the HIGHEST-`value` cart match wins

When multiple rules produce a cart-level (whole-cart) match, the engine keeps **only the one with the highest stored `value`** — it does NOT sum them and does NOT split by `value_type`. Only ONE cart-level match applies even if 3 matched, **regardless of percent / amount / free_shipping**:

- **Two percent-off cart rules** (e.g. 50% and 30%): only the higher % wins; the lower silently doesn't fire.
- **Cart-level percent + cart-level amount**: the winner is the highest **raw stored `value`** (`matches->sortByDesc('value')->first`). Both are stored ×100 but in **different units** — amount in cents (10 EUR → `1000`), percent ×100 (50% → `5000`). The comparison is therefore cross-unit and arbitrary: a percent rule's raw value is usually the larger number, so **a 50% rule (`5000`) outranks a 10 EUR amount-off (`1000`)** — even on a small cart where 50% is only a couple of EUR and the 10 EUR rule would take off more. Avoid mixing the two on overlapping triggers.
- **Cart-level `free_shipping` vs another cart-level rule**: a free-shipping rule's stored `value` is null/zero, so any matching cart-level percent or amount rule outranks it — **free shipping is silently dropped** whenever another cart-level match exists. It survives only as the ONLY cart-level match. A *"free shipping over 50 EUR"* rule can quietly stop firing once any other cart-level percent / amount rule starts matching.
- **Product-level percent-off + product-level amount-off on the same line**: both apply (line matches accumulate, subject to the negative-price guard on amount-off — see [[cart-rules-actions]]).

There is **NO merchant-toggleable setting** for this.

## Related

- [[cart-rules-stacking]] — stacking hub (evaluation order, levers, ties).
- [[cart-rules-stacking-rows-messages]] — row order and messages inside one rule.
- [[cart-rules-scoping]] — what makes an action cart-level vs product-level.
- [[cart-rules-actions]] — negative-price guard on amount-off.
- [[discount-stacking]] — cross-system stacking matrix.
- [[apps-cart-rules]] — Cart Rules hub.

## Open questions

None.
