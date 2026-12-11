---
type: feature
nav_path: "Products → Smart Collections → Rule types"
route_name: selections
route_path: /admin/products/smart-collections
aliases: ["Smart Collections rule types", "Smart Collections value types", "Smart Collections operators", "Selection rule catalogue", "Selection conditions catalogue"]
tags: [products, collections, selections, rule-types, operators, validation]
plan_gates: ["product_collections"]
created: 2026-06-10
updated: 2026-12-11
source_count: 2
---

> Part of [[products-smart-collections]]. See the hub for the other aspects (list view, editor, rule builder, evaluation, storefront side-effects, rules and limits).

# Smart Collections — rule type catalogue

## Purpose

Every `value_type` a smart-collection rule row accepts, with its operators, its server-side validation and the gaps between the UI dropdown and what the backend accepts.

The row-layout UI lives on [[smart-collections-rule-builder]].

## Where to find it

The rules live inside the Add / Edit modal's General settings card — see [[smart-collections-editor]] and [[smart-collections-rule-builder]].

## What the merchant can do here

Per row: pick one of the 10 visible types, an operator valid for it, then the value(s); Save validates the combination.

## Settings & fields

### Complete 12-type catalogue (10 visible + 2 backend-only)

| Type | Visible in UI? | Operators | Value shape | Notes |
|---|---|---|---|---|
| **`product`** | Yes (Products) | `In` / `Not in` | Multi-record (tag select) | Records from `/admin/api/core/items/search`. |
| **`category`** | Yes (Categories) | `In` / `Not in` | Multi-record | Records from `/admin/api/core/product-categories/search`. **Matches the named category AND all descendants** (materialised path), by main or additional category. See [[products-categories]]. |
| **`discount`** | Yes (Discounts) | `In` / `Not in` | Multi-record | Records from `/admin/api/core/discounts/search`, server-filtered to the discounts written onto products: Fixed, Flat or Percent, with no code, not a container, no minimum order amount, not a Countdown, not for registered users only, aimed at all products, products, categories, manufacturers or a collection. Subject to anti-circular safeguard — see [[smart-collections-rules-and-limits]]. |
| **`vendor`** | Yes (Manufacturer) | `In` / `Not in` | Multi-record | Records from `/admin/api/core/vendors/search`. See [[products-vendors]]. |
| **`tag`** | Yes (Tags) | `In` / `Not in` | Multi-record | Records from `/admin/api/core/product-tags/search`. |
| **`category_property_option`** | Yes (Category property) | `In` / `Not in` | Multi-record | Records from `/admin/api/core/properties/value-autocomplete`. Matches by specific property value (e.g., Color = Red). See [[products-property]]. |
| **`selection`** | **No** (backend only) | `In` / `Not in` | Multi-record (other collections) | "Collection-of-collections" — references other smart collections by ID. Subject to anti-circular safeguard — see [[smart-collections-rules-and-limits]]. UI-hidden as a known gap. |
| **`price`** | Yes (Price) | `equal`, `not_equal`, `gt`, `gte`, `lt`, `lte`, `between`, `not_between` | Numeric currency input(s) | Integer **0 ≤ price ≤ 50,000** validated server-side. `between` / `not_between` use two inputs; the second must be **strictly greater than** the first. |
| **`digital`** | Yes (Digital product) | `is` / `is_not` | Yes / No dropdown | Product-flag boolean. |
| **`sale`** | Yes (Sale) | `is` / `is_not` | Yes / No dropdown | Not a flag: an active product discount, from a list rebuilt on discount saves, on the discount's start and end days, and nightly — see [[smart-collection-entity-discount-link]]. |
| **`new`** | Yes (New) | `is` / `is_not` | Yes / No dropdown | Product-flag boolean. |
| **`featured`** | **No** (backend only) | `is` / `is_not` | Yes / No dropdown | "Is featured" flag; hidden in the UI. |

### UI operator labels vs backend operator codes

The UI surfaces friendly labels for the price operators. The backend stores discrete codes:

| UI label | Backend code |
|---|---|
| Equal | `equal` |
| Greater than | `gt` |
| Greater than or equal | `gte` |
| Lower than | `lt` |
| Lower than or equal | `lte` |
| Between | `between` |
| NOT Between | `not_between` |

`equal`, and `not_equal` through the API ([[smart-collections-admin-api]]), are accepted, but the step that fills the collection reads only the other six, so a collection with one does not fill. For one exact price, use a `gte` and an `lte` row.

## Business rules

### Price has a hard cap of 50,000

Smart-collection price rules are validated server-side as integer **0 ≤ price ≤ 50,000**. Higher-priced products cannot be targeted directly by a Price rule — the merchant must use Category, Vendor, Tag, or another non-price type instead.

### `between` requires the second value to be strictly greater than the first

For Price rules with the `between` (or `not_between`) operator, the platform enforces `sub_value > value` — the upper bound must be strictly greater than the lower bound. Saving "between 200 and 100" fails with the verbatim error *"Field must be greater than 200"*. Equal values (e.g., between 100 and 100) are rejected for the same reason.

### Multi-record types accept multiple values per row, AND-combined across rows

Within one row, a multi-record selector (e.g., `category` with operator `In` and three categories picked) treats the three categories as OR among themselves — a product matches the row if it belongs to any of the three. Across rows, the AND combination from [[smart-collections-rules-and-limits]] still applies — every row must match for the product to be in the collection.

### `category` matches descendants via materialised path

A `category` rule on a parent category includes products in all descendant categories (materialised path lookup on the category tree). See [[products-categories]] for the tree model.

The rule looks at both the product's main category and its additional ("Show also in") categories: with `In`, a product matches when either sits in the named subtree. With `Not in`, a product is left out when its main category or any additional category sits in the named category or one of its subcategories — `Not in` a parent excludes the whole subtree.

### Bundles

The rules apply to bundle products like to any other product. A bundle joins or leaves a collection when the whole collection is re-evaluated (its save, a discount change); saving the bundle itself does not re-check collections ([[smart-collections-evaluation]]).

### `discount` and `selection` types are subject to circular-reference guards

Because both `discount` (target products inside a specific discount) and `selection` (target products in another smart collection) reference other records that themselves reference collections, the platform validates against circular references on Save. The verbatim error strings and the `Not in` carve-out are catalogued on [[smart-collections-rules-and-limits]].

### UI-hidden types (`selection`, `featured`) are accepted from JSON-API v2

Even though the rule builder UI never lists `selection` or `featured`, both types are valid on the create / save POST and on JSON-API v2 writes. Collections imported via [[json-api-v2]] or created from legacy migrations may carry these types; opening such a collection in the rule builder renders the row with a blank Type dropdown (known UI gap). The merchant cannot reproduce the row by re-saving — the only path to add these rules is the API.

### A product metafield can be a rule too

Besides the 12 types, a rule can test a **product metafield** whose definition has the smart-collection condition on. True/false fields support equals. Integer, decimal and rating fields support equals, greater than and less than. Single-line text and metaobject-reference fields support equals. Only definitions whose values are prepared are offered. See [[smart-collections-rule-builder]].

### Operator-type compatibility is validated on Save

The server rejects mismatches like "operator `gt` on type `vendor`" or "operator `In` on type `price`" with a generic validation error. The UI prevents most of these by populating the Operator dropdown based on the Type — but API-direct writes are validated independently.

## Related

- [[products-smart-collections]] — hub.
- [[smart-collections-rule-builder]] — UI for picking these types.
- [[smart-collections-rules-and-limits]] — anti-circular safeguards on `discount` / `selection` types, the AND-combination rule, and the 10-row cap.
- [[products-categories]] — descendant matching on `category` type.
- [[products-vendors]] — `vendor` type.
- [[products-property]] — `category_property_option` type.
- [[products-products]] — `product` type.
- [[json-api-v2]] — programmatic creation surface where `selection` and `featured` types are reachable.

## Open questions

None.
