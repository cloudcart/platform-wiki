---
type: feature
nav_path: "Marketing → Discounts → Code PRO codes → Fields & validation"
route_name: discounts-code_pro-edit
route_path: /admin/marketing/discounts/code-pro/:id/:codeId
aliases: ["Code PRO conditions", "Code PRO condition fields", "Code PRO targets", "Code PRO order_over", "Code PRO several conditions"]
tags: [marketing, discounts, code-pro, fields, validation, conditions]
plan_gates: ["discount-code-pro"]
created: 2026-11-17
updated: 2026-12-11
source_count: 3
---

> Part of [[code-pro-fields]] (itself part of [[marketing-discounts-code-pro]]).

# Code PRO — condition fields and targets

## Purpose

The citation-level reference for the `condition[]` array on a Code PRO code: the fields of each condition, what each target does with a flat or percent value, and how several conditions in one code combine. The code's top-level fields are on [[code-pro-fields]].

## Where to find it

The fields documented here are submitted by the form at `/admin/marketing/discounts/code-pro/:id/:codeId` (see [[code-pro-form]]). The validation strings come from the `code_pro.validation.*` translation keys; the listing columns are rendered by the `CcTable` on `/admin/marketing/discounts/code-pro/:id`.

## What the merchant can do here

Look up the key, validation and effect of any field in a code's conditions, and predict what a code with several conditions takes off.

## Settings & fields

### Per-condition fields

Each entry in the `condition[]` array is one discount term. The export reserves 5 columns; in practice **up to 5 conditions per code** is the documented design (the form only shows the first 5 even if more exist).

| Field | Backend key | What it does | Validation |
|-------|-------------|--------------|------------|
| **Type** | `condition.*.type` | Discount type for this row: `flat` / `percent` / `shipping`. | Required. |
| **Value** | `condition.*.value` | Amount (flat) or percentage. | Required if type=`flat`/`percent`; numeric, min 0.01. A percent above 100 is refused: *"Percent value cannot be more than 100"*. |
| **Setting** | `condition.*.setting` | Target type: `all`, `order_over`, `product`, `category`, `vendor`, `selection`, `category_vendor`. | Required. |
| **Order-over amount** | `condition.*.order_over` | On `order_over`: the order subtotal threshold, at or above. On any other target: a minimum unit price per line, at or above (for `all`, lines are checked in cart order and the first below the minimum stops that condition). | Required if setting=`order_over` (or with `allow_price`); numeric, min 0.01. Error: *"Amount is required"* (`code_pro.validation.condition.order_over.required_if`). |
| **Product targets** | `condition.*.product` | Product IDs (select2 multi-pick). | Required if setting=`product`. |
| **Category targets** | `condition.*.category` | Category IDs. | Required if setting=`category` or `category_vendor`. |
| **Vendor targets** | `condition.*.vendor` | Vendor IDs. | Required if setting=`vendor` or `category_vendor`. |
| **Selection targets** | `condition.*.selection` | Smart-collection IDs. | Required if setting=`selection`. |

## Business rules

### What each target does with the value

What a target's amount comes off, across all discount kinds, is on [[discount-stacking-amount-by-target]]. For a Code PRO condition:

| Target (`setting`) | Flat value | Percent value | Rounding difference |
|---|---|---|---|
| `all` ("For every product in the cart") | Full amount off every matched line, once per line, whatever the quantity. | Off each line, with its options, after any product discount. | None; no split. |
| `order_over` ("Orders over") | One amount off the order, as a totals row, when the subtotal of the lines is at or above the threshold. | Percent of that subtotal (without option prices), as a totals row. | None. |
| `product`, `category`, `vendor`, `selection` | One amount per condition, split proportionally over its matched lines. | Off each line. | Put on the first matched line, so the split adds up to the amount. |
| `category_vendor` | Same split. | Off each line. | Not corrected; the split can end a cent off. |

A flat value is cut to what it comes off: each line saves at most what it costs (unit price × quantity), and an `order_over` condition at most the subtotal. A percent counts as at most 100 %, also on a code saved with more before this check existed. A code never takes the total below zero.

**Several conditions in one code:**

- A line takes the first specific condition that matches, in stored order, not the best one.
- `all` reaches only lines no specific condition matched; with two `all` conditions the later one overwrites.
- Each flat condition is split on its own, except when all specific conditions are smart collections with the same value: they act as one pool, and one line at the minimum price opens the collection for all its lines.
- Among `order_over` conditions, only the largest passing saving applies.
- Line conditions, one `order_over` amount and free shipping add up on the same order. The `order_over` minimum is checked on the subtotal of **every** cart line before the code, not only the lines a condition matched: after product discounts, or at regular prices with **Apply to base price** on.

## Related

- [[code-pro-fields]] — top-level fields, listing columns, table filters.
- [[marketing-discounts-code-pro]] — hub.
- [[discount-stacking-amount-by-target]] — what a target's amount comes off, for every discount kind.
- [[code-pro-form]] — the conditions row builder and per-target sub-forms.
- [[products-smart-collections]] / [[products-categories]] / [[products-vendors]] — records referenced by targets.

## Open questions

No outstanding questions.
