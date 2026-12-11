---
type: entity
nav_path: "Entity → Discount → Business rules"
aliases: ["Discount business rules", "Discount validation", "Discount plan-gating", "Discount limits"]
tags: [marketing, discounts, entity, validation, plan-gates]
created: 2026-06-10
updated: 2026-12-11
source_count: 6
---

# Discount — Business rules

> Part of [[discount]]. See the hub for related aspects (fields, lifecycle, stacking, webhooks/API).

## Identity

The validation, plan-gating, restriction, and save-time normalisation rules the platform applies to a Discount row. The admin form, JSON-API v2 and GraphQL have separate validation; GraphQL checks the amounts as the form does, JSON-API v2 does not. Stacking-specific rules live separately on [[discount-entity-stacking-evaluation]].

## Aspect pages

- [[discount-entity-business-rules-codes]] — rules for codes: the store-wide Container code pool and how Containers apply it, the cart's stand-alone XOR Container code slots, Code PRO per-code terms, barcode-as-code mode, and case-insensitive lookup.

## Aliases

- "Discount validation" — the per-field error messages surfaced to the merchant.
- "Plan-gating" — the per-type feature counters that determine availability.

## Key Attributes

### Countdown, Quantity and code limits

- **Countdown discount** — a second one can be saved. Checkout uses the first active one found, and tries no other.
- **Per-product Quantity discount** — a product can be in only one Quantity discount, active or not. Validation: *"Product is already in use"*.
- **Unique code** — every code is unique across all `discounts.code` per store.

### Plan-gating per type

The check runs on create only, and differs by path. See [[discount-stacking-plan-gating]].

| Plan feature | Counts | Used by |
|--------------|--------|---------|
| `discount_global` | No-code flat, percent and free-shipping discounts with `code_apply` off, which includes Countdown and Container discounts. Labels and banners do not count. | JSON-API v2 create. |
| `discount_fixed` | Fixed-type discounts. | JSON-API v2 and GraphQL create. |
| `discount_coupon` | Discounts holding their own code. Container and Code PRO discounts are not in it. | JSON-API v2 create. |
| `discount_quantity` | Quantity discounts. | GraphQL create. |
| `discount-code-pro` | Boolean enable. | Code PRO type availability. |
| `discount-code-pro-generator` | Numeric cap. | Max codes per bulk-generator run. |

In the admin form, a kind not enabled on the plan (`discount-<type>`) returns HTTP 403 *"This feature is not enabled for your plan. To access it, please upgrade your plan."* JSON-API v2 returns **402 Payment Required** over a quota. Usage counts discounts whether active or not; only deleting lowers it.

### Customer-group, region, and per-customer restrictions

A discount evaluates against the cart's customer (or guest group if no customer):

- `customer_groups[]` set → the cart's customer must be in one of those groups (else skipped).
- `geo_zone_id` set → the cart's location must fall within the [[geo-zone]] (else skipped): the cart's delivery address, else its billing address, else the visitor's IP country and region ([[discounts-eligibility]]). A code typed outside the region is refused with the generic *"Invalid discount code"* (BG *„Невалиден код за отстъпка“*), the same as for a code that does not exist; the shopper is not told it is the region.
- `only_customer = 1` → enforced for codes at entry and for no-code Orders over and Countdown in totals.
- `maxused_user` set → the platform counts this customer's uses on orders in counted statuses. For logged-in customers on codes at entry and on no-code Orders over and Countdown.

### Force-save preserves discount on order edit

When `force_save = 1`, the discount stays attached to an order even if admin-side edits make the cart no longer meet the conditions (e.g., removing the qualifying product from an order with a shipping discount). Without `force_save`, the discount stays listed on the order, but stops being deducted while the conditions are not met. It is the merchant's own switch, *"Save the discount on your order"*, and can be off.

### Save-time field normalisation (on every create / edit)

Two normalisations run every time the Discount row is saved:

- **`code_prefix` defaults to 0** — when the merchant leaves the barcode-prefix flag null (the form omits it for non-barcode discount types), the hook sets it to `0`. This prevents a null value from breaking the storefront's barcode-scanner check.
- **`msrp` cleared for non-fixed types** — when the discount's `type` is anything other than `fixed`, the hook forces `msrp = 0`. The MSRP flag has meaning ONLY for fixed-price overrides; clearing it on `percent` / `shipping` / `quantity` / `countdown` discounts prevents the display layer from picking up a stale flag and showing a misleading "Now / Was" badge.

### Date-window propagation to fixed variants

When a `fixed` discount is edited and either `date_start` or `date_end` changes, the new dates propagate in one bulk UPDATE to every linked fixed-discount-variant row. This keeps the variant-level "active window" in sync with the parent — a merchant who shortens a 7-day Promo to 24 hours doesn't have to also manually update each of the 50 variants tied to the discount. Runs only on `type = fixed` (no-op on other types since they don't carry per-variant rows).

### Deleting a discount

A discount used in a smart collection or an XML import / sync task cannot be deleted from the list: *"This discount cannot be deleted because it is still used in: ..."*. Deleting a Code PRO discount removes its codes (verify). Container codes belong to no Container, so they stay in the pool. Historical per-order audit rows are preserved (the order's stored discount snapshot is independent of the live Discount row).

### Amount limits

- `flat` and `order_over`: no maximum amount.
- `percent`: limited to **100%** in the admin form and the Admin GraphQL API, which both take the whole percent. JSON-API v2 does not limit it and stores values as sent, so percent is percent × 100 (1000 means 10%). A Code PRO percent condition above 100 is refused in the admin and counted as 100 % at checkout.
- A code never takes a line or the order total below zero: see [[discount-stacking-amount-by-target]].

Code-specific rules (Container pool, cart code slots, Code PRO, barcodes, case-insensitive lookup) are on [[discount-entity-business-rules-codes]].

## Where it appears

- [[marketing-discounts]] — surfaces validation errors and the plan response (HTTP 403).
- [[plan-gates]] — the cross-cutting plan-feature catalogue.
- [[settings-hooks]] — `discount.*` webhooks fire after these rules pass.
- [[api-discounts]] — JSON-API v2 has its own validation — see [[discount-entity-webhooks-api]].

## Related

- [[discount]] — hub.
- [[discount-entity-fields]] — the fields these rules validate.
- [[discount-entity-lifecycle]] — delete behaviour.
- [[discount-entity-stacking-evaluation]] — stacking-specific rules (`code_apply`, `apply_regular_price`, where Cart Rules sit).
- [[discount-code]] — Container and Code PRO code rows.
- [[customer-group]] / [[geo-zone]] — restriction targets.
- [[plan-gates]] — per-type plan-feature catalogue.
- [[products-banners-labels]] — pure-visual rows, not counted against `discount_global`.
- [[discount-entity-business-rules-codes]] — code-specific business rules.

## Open Questions

- None. (The Container codes list has no export: [[discounts-codes-list-view]].)
