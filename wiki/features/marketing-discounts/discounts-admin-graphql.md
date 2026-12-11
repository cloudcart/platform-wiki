---
type: feature
nav_path: "Marketing → Discounts → Admin GraphQL API"
route_name: ""
route_path: /api/gql
aliases: ["Discounts GraphQL", "Admin GraphQL discounts", "createDiscount", "updateDiscount", "discountsBulkDelete", "addFixedDiscountProducts", "updateFixedDiscountProduct", "GraphQL discount whole units", "GraphQL discount type_value", "Отстъпки през GraphQL"]
tags: [marketing, discounts, api, graphql, integrations]
plan_gates: ["total_discounts", "discount_global", "discount_fixed", "discount_coupon", "discount_quantity"]
created: 2026-12-11
updated: 2026-12-11
source_count: 1
---

> Part of [[marketing-discounts]]. See the hub for the list screen, the per-type pages and the other cross-cutting aspects.

# Discounts — Admin GraphQL API

## Purpose

How an integration (an ERP, an AI agent, a custom tool) reads and writes discounts through the Admin GraphQL API: the operations, the units the amounts are in, what a write checks, what an update keeps, and what a delete or a price change does to the storefront. The JSON-API v2 resource is a separate path with its own rules, see [[api-discounts]].

## Where to find it

There is no screen for it. The API answers at `<store-host>/api/gql` ([[admin-graphql-api]]). The store owner creates a personal access token at **Settings → PAT Tokens** ([[settings-pat-tokens]]); the integration sends it with each call. The admin login session works too.

## What the merchant can do here

- Read one discount (`discount`) or a paged, filtered list (`discounts`).
- Create, edit, bulk-delete and bulk-switch discounts: `createDiscount`, `updateDiscount`, `discountsBulkDelete`, `changeDiscountsStatus`.
- Manage a Fixed discount's prices: `addFixedDiscountProducts`, `updateFixedDiscountProduct`, `changeFixedProductsStatus`, `deleteFixedDiscountProducts`, read with `fixedDiscountProducts` / `fixedDiscountProduct`.
- Manage Code PRO codes and Container codes (`createCodeProCode`, `generateCodeProCodes`, `generateLegacyCodes` and their edit, status and delete mutations), see [[code-pro-generator-api]] and [[discounts-codes-api]].
- Create the two types JSON-API v2 does not take: Quantity and Countdown.

## Settings & fields

### Amounts are in whole units

| Field | Unit | Example |
|---|---|---|
| `type_value` on a Percent or Countdown discount | Whole percent | `10` = 10 %, `12.5` = 12.5 % |
| `type_value` on a Flat discount | The store's main currency | `5.50` = 5.50 EUR |
| `order_over` (Orders over threshold) | The store's main currency | `76.69` = 76.69 EUR |
| Fixed prices: `price`, `msrp`, `fixed_price` | The store's main currency | `39.90` = 39.90 EUR |

Reads return the same units: `typeValue`, `orderOver`, and a Fixed row's `priceInput`, `discountPrice` and `msrpPrice`. This differs from JSON-API v2, which stores `type_value` exactly as sent (hundredths: `1000` = 10 % or 10.00 EUR), see [[api-discounts-attributes]].

### What a write checks

The amounts are checked as the admin form checks them; a refused value is answered with the field and the reason, for example *"type_value must be greater than 0."* or *"type_value: Invalid percentage value."*

- **Percent** (Percent and Countdown): above 0, at most 100, up to two decimals.
- **Flat amount and Orders over threshold**: above 0, in the currency's format (up to two decimals; whole numbers for a currency without cents), with *"Invalid price format…"* otherwise. There is no upper limit on the amount.
- **Fixed prices**: `price` and `msrp` above 0 and at most the variant's regular price (*"… is above the regular price … of variant …"*), `fixed_price` above 0; `msrp` counts only on a discount with MSRP switched on. The variant must belong to the product sent. Every row is checked before anything is written, so one bad row saves nothing. `updateFixedDiscountProduct` replaces the product's prices on that discount: variants left out lose theirs.

Plan limits are checked as in the admin, see [[marketing-discounts-plan-gates]].

### Choosing the target

`settings` names the target and a matching list carries the ids: `all` and `order_over` (no list), `product` with `products`, `product_category` with `product_categories`, `product_vendor` with `vendors`, `selection` with `selections` (smart collection ids), `category_vendor` with `product_categories` and `vendors`. The value is singular: `selection`, not `selections`. Send `date_start` in full form, `"2026-07-17 00:00:00"`; a bare date is refused.

## Business rules

### An update changes only what it sends

`updateDiscount` keeps every field it is not sent. The target and its lists, the customers, the customer groups and the Countdown settings stay as they are unless one of their fields is in the input, and a Quantity discount keeps its tiers unless a tier field is sent. A change of only the name, dates, value or status leaves the discount's reach untouched.

### The list returns the full discount

`discounts` returns each discount with its `targets`, `customers`, `customerGroups`, `quantityDiscounts`, `codesProCount` and Countdown settings, the same as `discount(id)`.

### Deleting

`discountsBulkDelete` runs as a background bulk operation and deletes the discounts one by one: each one sends a `discount.deleted` webhook ([[discounts-audit-trail]]), and a deleted Quantity discount releases its product for a new one ([[quantity-discount-uniqueness-constraint]]).

### A variant's sale price

`discount_price` on `createProduct` variants, `createVariant`, `updateVariant` and `productVariantsBulkUpdate` is the variant's sale price in the main currency, the same price the product editor's discount block writes into the store's default Fixed discount ([[discounts-products-business-rules]]). It must be below the variant's regular price; `null` or `0` removes it; a percent (`discount_type: percent` or `discount_percent`) is refused. `Variant.discountPrice` reads it back; prices from other discounts are not included there.

### Price changes keep the sale prices in step

A price changed through the Admin GraphQL API (a product create, a variant create, edit or delete, a bulk variant update, the bulk price, adjust and round operations) rebuilds the sale prices of the product's no-code Flat, Percent and Fixed discounts, as a product save does, see [[discounts-storefront-display]].

### No audit log

Writes through GraphQL send the same `discount.created` / `discount.updated` webhooks as the form, with nothing marking the source. There is no internal audit log, see [[discounts-audit-trail]].

## Related

- [[marketing-discounts]] — hub.
- [[admin-graphql-api]] — the API itself: address, sign-in, limits.
- [[settings-pat-tokens]] — the personal access token for the API.
- [[api-discounts]] — the JSON-API v2 path, with its own units and checks.
- [[percent-discount-programmatic-access]] / [[flat-discount-programmatic-access]] / [[fixed-discount-api-access]] / [[countdown-discount-programmatic-access]] — per-type notes on the programmatic paths.
- [[discounts-audit-trail]] — webhooks.
- [[discount-stacking-amount-by-target]] — what an amount comes off for each target.

## Open questions

- None known.
