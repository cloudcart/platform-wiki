---
type: feature
nav_path: "Marketing → Discounts → Quantity → Form"
route_name: discounts-create
route_path: /admin/marketing/discounts/create/quantity
aliases: ["Quantity discount form", "Volume discount form", "Quantity discount fields", "Quantity discount editor"]
tags: [marketing, discounts, quantity, form, validation]
plan_gates: ["discount_quantity"]
created: 2026-06-10
updated: 2026-12-11
source_count: 3
---

> Part of [[marketing-discounts-quantity]]. See the hub for the other aspects (tier evaluation, stacking, uniqueness constraint, plan gating, storefront display).

# Quantity discount — form layout, fields, validation

## Purpose

This aspect documents the **create / edit form** for a Quantity discount — which blocks render, every visible field with its key + validation, the activate toggle, the delete confirmation, and the fields the Quantity type **omits** versus the other discount types.

## Where to find it

Path:

- From [[marketing-discounts]] → **+ Add discount** → pick the **Quantity discount** card.
- The card routes to `discounts-create` with the URL `/admin/marketing/discounts/create/quantity` (`type` URL param `quantity` drives the layout).
- After save, the merchant lands on `/admin/marketing/discounts/edit/{id}` (same component, route-name `discounts-edit`).

The card's blurb on the type-picker modal is quoted on the [[marketing-discounts-quantity]] hub.

## Aspect pages

- [[quantity-discount-form-validation]] — what happens on save, the verbatim EN + BG validation messages, and the form's endpoints.

## What the merchant can do here

The Quantity form is the narrowest of the discount types. Only five blocks render.

1. **General settings** — `active` switch + `name` input. No discount-type picker; type is implicit. No `type_value`.
2. **Discount conditions** — the quantity-configuration module:
   - **Customer buys** — single-product searchable picker (API: `/admin/api/core/products/search`).
   - **Tier rows** (product with one variant) — Quantity input (unit "pcs.", min 0) + Unit price (currency, min 0) + remove-row X.
   - **Tier table** (product with more than one variant) — one row per tier: **Quantity** ("N pcs."), **Unit price** (one price, a from–to range, *"N without discount"* for variants left without a price, or *"Set prices"*) + remove. Clicking the price opens the **Quantity price** modal: **Quantity** (pcs., min 1), then **Common price** (one **Unit price** for **All variants**) or **Multiple price** (a table of **Variant options** / **Current price** / **Unit price**, one row per variant); **Save** / **Close**.
   - **+ Add new condition** / remove tier — see the table below (12-tier cap for one variant; an emptied list gets a blank tier).
3. **Quantity counting** — switch **Count the quantity from all cart lines of the product** (`quantity_count_all_lines`). It shows on the form, but saving does not store it, so each line counts alone. See [[quantity-discount-line-counting]].
4. **Customer groups** — shared block (`All groups` switch + multi-pick on OFF).
5. **Date range** without timer fields — `date_start` + `date_end` + **No expiration** switch.

**Activate / deactivate row toggle** — inline list-row switch. It takes effect immediately, any number of times.

**Delete confirmation** — generic table delete-confirm dialog. Deleting removes the tiers too, so the product can take a new Quantity discount — see [[quantity-discount-uniqueness-constraint]].

## Settings & fields

### Top of form (always present)

| Field | Backend key | What it does | Validation |
|-------|-------------|--------------|------------|
| **Discount status** | `active` | `yes` = evaluated at checkout, `no` = saved but skipped. | Required. |
| **Discount name** | `name` | Internal label visible in the list and reports. | Required. |

### Discount conditions box

| Field | Backend key | What it does | Validation |
|-------|-------------|--------------|------------|
| **Customer buys** | `product_id` | The single product the discount targets (searchable picker). | Required; must exist in `products`; must not already be on another Quantity discount — see [[quantity-discount-uniqueness-constraint]]. |
| **Quantity** (per tier) | `conditions[].quantity` | Minimum number of pieces to unlock this tier, counted per cart line ([[quantity-discount-line-counting]]). Integer in pieces. | Required, integer, min 0. **Note**: `0` rejected as empty — see [[quantity-discount-tier-evaluation]]. |
| **Unit price** (per tier) | `conditions[].discount_value` | The per-piece price the customer pays once the counted pieces reach this tier — one price for all variants, or one per variant (**Multiple price**); see [[quantity-discount-stacking]] when the variant also has a Fixed or no-code discount. Currency value. Stored as integer minor units (cents) — 10 EUR = 1000. | Required, numeric. `0` rejected as empty; with **Multiple price**, a variant left empty gets no discount at this tier (at least one variant needs a price). Not higher than the variant's current price. |
| **+ Add new condition** | (UI control) | Appends an empty tier row. Hidden once 12 tiers exist (product with one variant); with more than one variant there is no cap and the new tier opens in the **Quantity price** modal. | — |
| **Remove tier** (trash icon) | (UI control) | Removes the tier. If the list becomes empty, a fresh blank tier is auto-inserted. | — |

### Customer groups

| Field | Backend key | What it does |
|-------|-------------|--------------|
| **Customer groups** | `customer_groups[]` | Allow-list of [[customers-custom-groups]]. Empty = "All groups" (guests get it via the store's default guest group). |

### Date range

| Field | Backend key | What it does | Validation |
|-------|-------------|--------------|------------|
| **Date start** | `date_start` | First day the discount applies. | Required. |
| **Date end** | `date_end` | Last day the discount applies. | Required unless **No expiration** is on; must not be before `date_start`. |
| **No expiration** | `no_expire` | Sets `date_end` to null — discount runs indefinitely. | Boolean. |

## Business rules

Save flow, verbatim validator strings and endpoints: [[quantity-discount-form-validation]].

### Fields the Quantity form does NOT render

Compared to other discount types, Quantity intentionally omits:

- **Discount target block** — no "Apply to category / brand / smart collection". Strictly one product per discount.
- **Regions / geo-zone block** — no audience filter beyond customer groups.
- **Discount limits block** — `max_uses` / `maxused_user` not shown; not validated. See [[quantity-discount-plan-gating]].
- **Color settings / banner / label color / "Discount amount in label" radio** — storefront renders the tier list itself.
- **Registered-users-only block**.
- **Code-generator helper / code field** — Quantity discounts are always automatic.
- **Timer-in-listing / timer-in-details switches** — no storefront countdown.
- **`force_save`** flag.
- **`code_apply`** checkbox — not shown; a discount saved from this form has it on. See [[quantity-discount-stacking]].
- **`apply_regular_price`** flag.
- **Per-variant tier quantities** — the tier quantities are shared by all variants of the chosen product; only the price can differ per variant (**Multiple price**).
- **Per-tier customer-group** — the allow-list is on the parent Discount; all tiers share it.

### Tier price does not auto-adjust on catalog price changes

Unlike Fixed-discount per-variant rows (which auto-deactivate when catalog price drops at or below the fixed price), Quantity tier values are **independent** of catalog price. A "buy 5, pay 8 EUR" tier stays at 8 EUR even if the catalog price drops to 7 EUR — the tier would now be MORE expensive than catalog. The merchant must manually adjust tiers when changing catalog prices.

### `discount_value` is the replacement unit price, not an amount off

`discount_value` is **NOT** an amount off and **NOT** a percent off. The Quantity type is internally `fixed`: the platform replaces the cart-line price with this number per piece, less the saving of the variant's active Fixed or no-code Flat/Percent discount when there is one ([[quantity-discount-stacking]]). Savings versus catalog are computed at cart-time. See [[quantity-discount-tier-evaluation]].

## Related

- [[marketing-discounts-quantity]] — hub.
- [[quantity-discount-form-validation]] — save flow, validator strings, endpoints.
- [[marketing-discounts]] — parent feature; shared list / change-statuses / delete endpoints.
- [[customers-custom-groups]] — `customer_groups[]` allow-list source.
- [[settings-hooks]] — `discount.created` / `discount.updated` webhooks fire when the discount record is saved.

## Open questions

None.
