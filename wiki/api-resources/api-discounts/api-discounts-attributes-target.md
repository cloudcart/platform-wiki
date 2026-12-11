---
type: api-resource
resource_path: /api/v2/discounts
http_methods: [GET, POST, PATCH, DELETE]
related_entity: discount
related_features: [marketing-discounts, marketing-discounts-flat, marketing-discounts-percent, marketing-discounts-shipping]
aliases: ["Discounts API target object", "discounts target.type", "target.products", "target.categories", "discount target order_over"]
tags: [api, json-api-v2, discounts, target]
plan_gates: ["discount_global", "discount_coupon", "discount_fixed"]
created: 2026-11-17
updated: 2026-12-11
source_count: 8
---
# Discounts API — target object

> Part of [[api-discounts-attributes]] (itself part of [[api-discounts]]).

## Purpose

The polymorphic `target` object on the `discounts` resource: which products / categories / vendors / collections a `flat`, `percent` or `shipping` discount applies to, or an *Orders over* threshold. The other attributes are on [[api-discounts-attributes]].

## Endpoint

- **URL base:** `<store-host>/api/v2/discounts/`
- **Methods covered here:** `GET` (collection), `GET /{id}`, `POST`, `PATCH /{id}`, `DELETE /{id}`.

Base URL, auth, headers: see [[json-api-v2]].

## Attributes

### Target object

The `target` object is required for `flat`, `percent`, and `shipping` discounts. Each target type validates the referenced IDs exist BEFORE the discount is created — invalid IDs return 422 with the corresponding `target.products` / `target.categories` / etc. pointer (see [[api-discounts-types]]).

| `target.type` | Additional required keys | Effect |
|---|---|---|
| `all` | — | Every product (*For every product in the cart*). With a code, a flat amount comes off each line once. Without a code, it comes off each unit of every product priced at or above the amount. See [[discount-stacking-amount-by-target]]. |
| `product` | `target.products[]` (product IDs) | These specific products. |
| `category` | `target.categories[]` (category IDs) | Products in these categories. |
| `vendor` | `target.vendors[]` (vendor IDs) | Products from these vendors. |
| `category_vendor` | `target.categories[]` + `target.vendors[]` | Products matching BOTH a category AND a vendor. |
| `selection` | `target.selections[]` (Smart Collection IDs — see [[products-smart-collections]]) | Products in these merchant-curated selections. |
| `order_over` | (uses top-level `order_over`) | One amount off the order (*Orders over*), when the subtotal is strictly above the threshold. Free shipping without a code applies at or above it. |

On `PATCH`, `target` is optional. A PATCH without it (only a new `date_start`, a name, …) keeps the discount's current target with its ids and per-product prices. A PATCH that does not send `customer_groups` or `customers` keeps the current ones.

A `fixed` discount IGNORES `target` entirely (per-variant overrides live on [[api-product-to-discount]]), so sending a `target` block on a `fixed` parent does not error — it is silently dropped at save time.

## Relationships

The target keys hold plain ID arrays; the resource declares no JSON-API relationships (see [[api-discounts-attributes]]).

## Filtering & sorting

None specific to `target`; see [[api-discounts-side-effects]].

## Side effects

As for every write to the resource; see [[api-discounts-side-effects]].

## Equivalent UI

- [[marketing-discounts-flat]] / [[marketing-discounts-percent]] / [[marketing-discounts-shipping]] — per-type edit screens where the target is chosen.

## Related

- [[api-discounts-attributes]] — attribute reference.
- [[api-discounts]] — hub.
- [[api-discounts-types]] — 422 pointers for invalid target IDs.
- [[api-product-to-discount]] — per-variant Fixed-price overrides (`target` ignored on `fixed`).
- [[discount-stacking-amount-by-target]] — what an amount comes off for each target.
- [[products-smart-collections]] — target type `selection`.

## Open questions

- Verify whether the `target` polymorphic descriptor is reflected verbatim in the GET response or whether reads only expose the internal `settings` column (forcing integrators to reconstruct the target shape from `settings` + the related products / categories tables).
