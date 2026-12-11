---
type: feature
nav_path: "Marketing → Discounts → Products → Row writes"
route_name: discounts-products
route_path: /admin/marketing/discounts/products/:id
aliases: ["Fixed discount auto-deactivation", "Fixed discount row deactivated after price change", "Fixed discount expiry products off", "Fixed discount side effects", "Fixed discount toggle events"]
tags: [marketing, discounts, fixed, persistence, side-effects]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 3
---

> Part of [[fixed-discount-row-writes]] (itself part of [[marketing-discounts-fixed]]).

# Fixed discount — row changes after the save

## Purpose

What happens to existing `product_to_discount` rows after a Fixed-discount price is saved: the row toggles and deletes, the auto-deactivation when the catalog price drops, rows switched off on expiry, and the events every change fires. How the rows are written is on [[fixed-discount-row-writes]].

## Where to find it

The row-write pipeline runs automatically whenever a Fixed-discount price is saved, toggled, or deleted from the Fixed-discount products page (`/admin/marketing/discounts/products/:id`). There is no "row inspection" UI — the rows are visible only via the JSON-API v2 `product-to-discount` resource (see [[fixed-discount-api-access]]) or as their storefront side effects (see [[fixed-discount-storefront-display]]).

## What the merchant can do here

- Switch a product's rows on or off (single or bulk) and bulk-delete them.
- Check the rows after editing catalog prices while a Fixed discount is live.
- Switch products back on, or re-save them, after extending and reactivating an expired discount.

## Settings & fields

No fields of its own; the `active` and `save` columns are described in the table on [[fixed-discount-row-writes]].

## Business rules

### Toggle and delete cascade events

Single-toggle (the row Active switch) and bulk-toggle flip the `active` column on every variant row for the product; bulk-delete removes the rows. All three fire product-updated + search-engine-sync events.

### Auto-deactivation on catalog price drop

When the merchant updates a product's catalog price elsewhere (Products → edit), the platform re-evaluates each fixed-discount row tied to the product:

- If the new catalog price ≤ the row's fixed price, the row is **deactivated** (`active = 0`).
- If the catalog price is now greater than the fixed price, the row's `save` field is re-computed (delta against the new catalog). A row with an MSRP keeps its saving, which is worked out against the MSRP.

This runs for every Fixed discount that holds the product — active, switched off, scheduled or expired — and for an inactive or draft product too, on each customer group's row. It runs on a save from the product form, JSON-API v2, the Admin GraphQL API, Google Sheets and imports.

This keeps fixed-prices honest relative to the moving catalog price without manual intervention. Once deactivated, a row stays deactivated until it is re-saved or switched back on — even if the catalog price later rises back above the fixed price. Merchants who edit catalog prices often while a Fixed discount is live should verify the rows after the edit — see [[fixed-discount-storefront-display]] for the storefront fallback when no active row is found.

### Expiry switches product rows off

When a Fixed discount expires, its products switch off too. After extending and reactivating it, switch the products back on or re-save them.

### Side-effect summary

| Event fired | When | Downstream effect |
|---|---|---|
| product-updated | After save / toggle / delete | Listing engine rebuilds the product's grid row; storefront page-cache invalidates. |
| search-engine-sync | After save / toggle / delete | Search indices re-index the product's effective price. |
| `discount.created` webhook | On parent discount create | See [[settings-hooks]]. |
| `discount.updated` webhook | On parent discount update only; product saves, toggles and deletes here send none | See [[settings-hooks]]. |

## Related

- [[fixed-discount-row-writes]] — the row layout and the save transaction.
- [[marketing-discounts-fixed]] — hub.
- [[fixed-discount-storefront-display]] — storefront fallback when no active row is found.
- [[products-products]] — catalog price changes here trigger the auto-deactivation pipeline.
- [[settings-hooks]] — `discount.created` / `discount.updated` webhook destinations.

## Open questions

No outstanding questions.
