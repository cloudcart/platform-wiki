---
type: feature
nav_path: "Marketing → UpSell & Cross-sell → Cross-Sell List → Validation"
route_name: admin.cross_sell.list
route_path: /admin/marketing/cross-sell
aliases: ["Cross-Sell validation", "Cross-Sell required fields", "Cross-Sell offer field rules", "Cross-Sell number of offers", "Cross-Sell discount type validation"]
tags: [marketing, cross-sell, validation, fields]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 4
---

> Part of [[marketing-cross-sell-list]]. See the hub for the other aspects (grid & metrics, actions, plan budget).

# Cross-Sell List — validation & required fields

## Purpose

This aspect documents the **required-field set** the platform enforces when a merchant creates or edits a Cross-Sell offer from the diagram editor. Although the offer is built inside the diagram (see [[marketing-up-sell-diagram]]), the validation is what gates a successful save and what produces the error messages a merchant sees — so it is documented here against the list cluster. A rejected field shows its error under that field in the modal.

## Where to find it

The validation runs server-side on the Cross-Sell store / update endpoint reached when the merchant saves the offer in the editor (opened from the Cross-Sell List at `/admin/marketing/cross-sell`). Errors surface inline on the modal fields.

## What the merchant can do here

The merchant fills in the offer fields in the offer modal ([[cross-sell-offer-form]]); on save, each field below must pass validation or the save is rejected with the named error message. There are no partial saves — targets, actions, and meta are wired in a single DB transaction (see [[cross-sell-list-plan-budget]]).

## Settings & fields

### Field rules (create / edit)

| Field | Key | Rule |
|---|---|---|
| System title | `name` | Required, at most 191 characters. |
| Offer title | `offer_title` | Required, at most 255 characters. |
| Button text / Cancel button text | `button_name` / `cancel_button_name` | Optional, at most 255 characters. |
| Discount switch | `type` | `simple` or `extended`. |
| Event | `event` | One of the 6 events ([[cross-sell-trigger-events]]). |
| Display type | `display_type` | Popup or add to cart (the form offers these two). |
| Display effect | `popup_effect` | `confetti`, `fireworks` or `school_pride`. |
| Number of offers | `products_limit` | Whole number, 0 or more; the form offers 1–6, 8, 10. A value that is not a number is saved as 1. |
| Max views from customer | `max_user_views` | Whole number, 0 or more; `0` or empty means unlimited. |
| Discount type | `discount_type` | `percent`, `fixed`, `shipping` or `free_product`. |
| Discount value | `discount_percent` | Whole number, 0 or more. |
| Start / End date | `active_from` / `active_to` | Dates; the end date cannot be before the start date. |
| Targets / offered products | `targets` / `actions` | Condition groups ([[cross-sell-trigger-events]], [[cross-sell-display-discounts]]). |

## Business rules

### Number of offers is platform-wide, not plan-tiered

How many products one firing takes is chosen from the form's list (at most 10) and is the same for every store — it is not a plan-tier setting. (Contrast with the *number of offers* a store may have, which IS plan-gated — see [[cross-sell-list-plan-budget]].)

### Active window

An offer outside its start and end dates does not fire even when its Active toggle is on.

## Related

- [[marketing-cross-sell-list]] — hub.
- [[marketing-cross-sell]] — the engine; full semantics of events, targets, actions, and discount behaviour.
- [[marketing-discounts]] — discount records attached via `discount_percent` / `discount_type`.
- [[products-products]] / [[products-categories]] / [[products-vendors]] / [[products-smart-collections]] — record types used in targets and offered products.

## Open questions

No outstanding questions.
