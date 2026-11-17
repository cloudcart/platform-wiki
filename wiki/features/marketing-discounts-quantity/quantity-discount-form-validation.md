---
type: feature
nav_path: "Marketing → Discounts → Quantity → Form"
route_name: discounts-create
route_path: /admin/marketing/discounts/create/quantity
aliases: ["Quantity discount validation errors", "Quantity discount save flow", "Quantity discount endpoints", "All conditions must be fulfilled", "The quantity discount price cannot be higher than the variant current price", "Всички условия трябва да се попълнят", "Цената на количествената отстъпка не може да бъде по-висока от текущата цена на разновидността", "Грешки при запис на количествена отстъпка"]
tags: [marketing, discounts, quantity, form, validation, save-flow]
plan_gates: ["discount_quantity"]
created: 2026-11-17
updated: 2026-11-17
source_count: 3
---

> Part of [[quantity-discount-form]], in the [[marketing-discounts-quantity]] cluster. The form page covers the blocks, fields and omitted fields; this page covers what happens on save and the exact error strings.

# Quantity discount form — save flow, validator strings, endpoints

## Purpose

What the Quantity create / edit form does when the merchant clicks save: the endpoints the form calls, how the tier list is written, and every verbatim validation message (English + Bulgarian) a merchant may quote in a ticket — *"why won't my volume discount save?"*.

## Where to find it

Same form as [[quantity-discount-form]]: [[marketing-discounts]] → **+ Add discount** → **Quantity discount** card (`/admin/marketing/discounts/create/quantity`); after save, `/admin/marketing/discounts/edit/{id}`. The messages appear on the tier rows and the **Customer buys** field of the **Discount conditions** box.

## What the merchant can do here

- Read a save error and match it to the tier row or field that caused it (strings below).
- Know that saving replaces the whole tier list, so a re-save is the way to rewrite tiers.
- Know which list-level actions (status toggle, delete) go through the shared discount endpoints rather than the Quantity form.

## Settings & fields

### Endpoints

| Action | Method | URL pattern |
|--------|--------|-------------|
| Load form (edit mode) | GET | `/admin/api/core/discounts/{id}` |
| Create | POST | `/admin/api/core/discounts/quantity` |
| Edit (update) | PATCH | `/admin/api/core/discounts/{id}/quantity` |
| Toggle status (list-level) | POST | shared `change-statuses` endpoint (see [[marketing-discounts]]) |
| Delete | DELETE | shared discounts destroy endpoint (see [[marketing-discounts]]) |

## Business rules

### Save flow

On submit, the discount is saved with `type = quantity`. The standard target-attachment step is skipped (no category/brand/collection targets). Every save fully replaces the tier list: prior tiers are cleared and, for each submitted tier, one row is written per variant that has a price (a common price is written for every variant of the product). Listings and smart collections then refresh; the `discount.created` / `discount.updated` webhooks fire when the discount record itself is saved — see [[settings-hooks]].

### Per-row validator strings (verbatim)

- *"All conditions must be fulfilled"* — emitted when any tier has either `quantity` OR `discount_value` empty (with **Multiple price**: when no variant of the tier has a price). BG: *"Всички условия трябва да се попълнят"*.
- *"The quantity discount price cannot be higher than the variant current price"* — a tier price above the variant's current price; a common price must not exceed the cheapest variant's. BG: *"Цената на количествената отстъпка не може да бъде по-висока от текущата цена на разновидността"*.
- *"Quantity is required"* — per-row error on `conditions[].quantity`.
- *"Discount value is required"* — per-row error on `conditions[].discount_value`.
- *"Product is already in use"* — form-validator on the `product_id` field when another Quantity discount targets the same product. See [[quantity-discount-uniqueness-constraint]].
- *"A volume discount with this product already exists"* — server-side error on save. BG: *"Вече съществува количествена отсъпка с този продукт"*.

## Related

- [[quantity-discount-form]] — parent page: the form's blocks, fields and omitted fields.
- [[marketing-discounts-quantity]] — cluster hub.
- [[quantity-discount-tier-evaluation]] — why `0` counts as empty, and how saved tiers are matched at cart-time.
- [[quantity-discount-uniqueness-constraint]] — the one-Quantity-discount-per-product rule behind the product errors.
- [[marketing-discounts]] — shared list / change-statuses / delete endpoints.
- [[settings-hooks]] — `discount.created` / `discount.updated` webhooks fire when the discount record is saved.

## Open questions

None.
