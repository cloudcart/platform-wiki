---
type: feature
nav_path: "Apps → Cart Rules → Stacking"
route_name: ""
route_path: ""
aliases: ["Multi-row OR-fallback", "Cart rule rows order", "Bottom row fires first", "Cart rule message", "Dashed box in cart", "Upsell message row"]
tags: [apps, cart-rules, marketing, promotions, stacking, evaluation, rows, messages]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 4
---

> Part of [[cart-rules-stacking]] (itself part of [[apps-cart-rules]]).

# Cart Rules — Stacking: rows and messages

## Purpose

Inside one multi-row rule: which row fires (only one does, tested bottom-to-top) and which row's message the shopper sees as a dashed box in the cart. How rules compete with each other is on [[cart-rules-stacking-between-rules]].

## Where to find it

Stacking is **not configurable** — no per-rule "stack with others" toggle, no "exclusive" flag, no global `combine_rules` setting. The merchant controls it indirectly via `sort_order` and cart-level vs product-level scope ([[cart-rules-scoping]]).

## What the merchant can do here

- Order a rule's rows so the most generous tier sits on the bottom row.
- Write or clear a row's message, or set the rule Inactive, to control the dashed boxes.

## Settings & fields

The row `sorting` lever (the *Multi-row tier ordering* line in the table on [[cart-rules-stacking]]) is the only setting involved; messages are edited per row in [[apps-cart-rules-rules-editor]].

## Business rules

### Rows are an OR-fallback chain — highest-`sorting` row fires FIRST

Multi-row rules are an **OR-fallback ladder**, **NOT** accumulating deals on the same cart. The row with the **highest `sorting` value evaluates first** (`sorting=2` before `1` before `0`); the engine stops at the first row whose triggers all match, attaches that row's action, and **skips every other row of the rule**. So **only ONE row per rule fires**. Use this for tiered fallbacks (*"cart > 100 EUR → 10%; else cart > 50 EUR → 5%; else nothing"*).

**Which row is "first" — bottom-to-top:** the editor lists rows by `sorting` ascending, so Row 0 is at the **top** and each added row goes **below** it. The matcher tests the highest `sorting` first, so the **bottom (last-added) row is tested first** and the top row is the last-resort fallback. **Put the most generous tier on the bottom row.**

**Common merchant mistake** — putting the more generous tier on the **top** row thinking it fires "first". It fires **last**; the top row wins only when no other row matched.

> **Rules and rows run in opposite directions.** In the rules list the **top** rule is evaluated first; inside one rule the **top** row is evaluated last. Dragging a *rule* to the top makes it win first; dragging a *row* to the top makes it the fallback.

### Message-row precedence — the upsell pattern

A row's message is a nudge toward a row **not yet reached**; the matched row's own message never shows. Each message is a dashed box in the cart drawer, the cart page and the checkout summary; several are joined by `Or` / `Или`. No other feature writes these boxes.

- **When a rule matched**, it shows at most one message: from the first row below the matched one in the editor. Example: Row 0 cart > 25 EUR → 5%, Row 1 > 50 EUR → 10%, Row 2 > 100 EUR → free shipping. At 40 EUR Row 0 applies and Row 1's message shows; at the top tier none shows.
- **When no rule matched the cart**, every active rule shows its topmost message, to every shopper with items in the cart, including those its conditions exclude (another customer group, another category).
- **Once any rule matches**, rules that did not match show no message.
- A row whose conditions hold but whose action's target or gate fails counts as **not matched** ([[cart-rules-actions]]).

To remove a box, clear that row's message ([[apps-cart-rules-rules-editor]]) or set the rule Inactive.

## Related

- [[cart-rules-stacking]] — stacking hub (evaluation order, levers, ties).
- [[cart-rules-stacking-between-rules]] — how separate rules compete.
- [[apps-cart-rules-rules-editor]] — where rows and their messages are edited.
- [[cart-rules-actions]] — when a failed action target or gate counts as not matched.
- [[apps-cart-rules]] — Cart Rules hub.

## Open questions

None.
