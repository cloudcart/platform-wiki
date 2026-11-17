---
type: feature
nav_path: "Apps → Cart Rules → Stacking"
route_name: ""
route_path: ""
aliases: ["Cart rule stacking", "Cart-level stacking", "Product-level stacking", "Winner-takes-all", "Rule evaluation order", "Multi-row OR-fallback", "Products consumed across rules", "Cart rule message", "Dashed box in cart"]
tags: [apps, cart-rules, marketing, promotions, stacking, evaluation]
plan_gates: []
created: 2026-06-10
updated: 2026-11-17
source_count: 4
---

> Part of [[apps-cart-rules]]. See the hub for the other aspects.

# Cart Rules — Stacking and evaluation order

## Purpose

When a cart matches multiple rules — or a multi-row rule has several matching rows — the engine decides **which discounts apply** and **in which order**. Short version (each detailed under *Business rules*):

1. Rules evaluate in **descending `sort_order`** (highest priority first).
2. Within a rule, **only ONE row fires** (OR-fallback ladder, highest-`sorting` row first).
3. **Products are consumed across rules** — once a rule matches a product, no later rule can.
4. **Cart-level matches are winner-takes-all** — only the highest-`value` cart-level match applies.
5. **Product-level matches accumulate** per line, subject to the negative-price guard.

Cart Rules also stack with the simpler [[marketing-discounts]] system: product discounts and line-level codes first, then Cart Rules on the discounted basis, then order-level discounts.

## Where to find it

Stacking is **not configurable** — no per-rule "stack with others" toggle, no "exclusive" flag, no global `combine_rules` setting. The merchant controls it indirectly via `sort_order` and cart-level vs product-level scope ([[cart-rules-scoping]]).

## Aspect pages

- [[cart-rules-stacking-rows-messages]] — why only one row of a multi-row rule fires (bottom row first), and which row's message shows as the dashed box in the cart.
- [[cart-rules-stacking-between-rules]] — how rules compete with each other: products consumed by the first rule that matches them, and only the highest-`value` cart-level match applying.

## What the merchant can do here

Stacking is an engine behaviour, not a configured setting. The merchant influences which rules apply, and in which order, through three indirect levers (detailed in *Settings & fields*): distinct `sort_order` priorities; cart-level vs product-level scope via the action-triggers (see [[cart-rules-scoping]]); and deliberate sequencing — put narrow / specific rules first, broad / catch-all rules last, so broad rules don't starve narrow ones.

If the merchant needs *"these two rules must both apply on the same product"*, the answer is **not possible**: a line taken by one rule is out of the pool for every later rule (see *Products consumed across rules* on [[cart-rules-stacking-between-rules]]).

## Settings & fields

No user-editable settings on this aspect. The merchant influences it via:

| Lever | Where | Effect |
|---|---|---|
| `sort_order` | Drag-and-drop on the rules list | Higher first; decides which rule gets first dibs on overlapping products. |
| Action-trigger configuration | Each row's action block | Empty → cart-level (winner-takes-all). Any product-targeting trigger → product-level (accumulating). |
| Multi-row tier ordering | Row `sorting` integer | Highest-`sorting` row fires FIRST — that's the **bottom / last-added** row in the editor (evaluation runs bottom-to-top). Put the most generous tier there. |

## Business rules

### Evaluation order and basis

Every time the cart's product list is read, active rules evaluate in **descending `sort_order`** (highest priority first). Two basis facts:

- **Matching sees the post-discount price** — a rule matches the price per line **after** product discounts and line-level codes from [[marketing-discounts]] have applied (or the regular price if none). "Orders over", Countdown and payment-method discounts come after the rules, so a rule does not see them, and their thresholds are checked after the rule's product-level reductions. See [[discount-stacking-evaluation-order]].
- A matching rule contributes a **discount action** (cart-level or per line). Messages come from rows **not** reached — see *Message-row precedence* on [[cart-rules-stacking-rows-messages]].

Within one rule only one row fires, the bottom (last-added) row being tested first; row messages nudge toward rows not yet reached — see [[cart-rules-stacking-rows-messages]]. Across rules, a product line taken by one rule is out of the pool for later rules, and only the highest-stored-`value` cart-level match applies — see [[cart-rules-stacking-between-rules]].

### Identical `sort_order` ties are non-deterministic

Two active rules with the same `sort_order` have **no tiebreaker** (not id, creation date, or name) — order between them is unspecified. **Set distinct priorities** when evaluation order matters.

### Drag-reorder normalises priorities to 1..N

Drag-dropping in the rules list reassigns `sort_order` to `1, 2, 3, …` (highest = top). Manually-edited gaps like `100, 50, 25` flatten to `3, 2, 1` after the first drag-reorder.

## Related

- [[apps-cart-rules]] — hub.
- [[cart-rule]] — Cart Rule entity.
- [[cart-rules-conditions]] — the filter taxonomy each row evaluates against.
- [[cart-rules-actions]] — where the cents-vs-percent value scale is set.
- [[cart-rules-scoping]] — what makes an action cart-level vs product-level.
- [[cart-rules-cooldowns]] — date / status / priority gating that precedes stacking.
- [[marketing-discounts]] — product discounts and line-level codes evaluate before Cart Rules, order-level discounts after them.
- [[discount-stacking]] — cross-system stacking matrix.
- [[cart-rules-known-issues]] — sort_order non-determinism; empty-row-trigger bug; A/B testing not supported.
- [[cart-rules-stacking-rows-messages]] — row OR-fallback ladder and message-row precedence.
- [[cart-rules-stacking-between-rules]] — products consumed across rules; cart-level winner-takes-all.

## Open questions

None.
