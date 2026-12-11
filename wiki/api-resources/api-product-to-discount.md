---
type: api-resource
resource_path: /api/v2/product-to-discount
http_methods: [GET, POST, PATCH, DELETE]
related_entity: discount
related_features: [marketing-discounts-fixed, marketing-discounts]
aliases: ["Product-to-Discount API", "Fixed-discount price overrides API", "JSON-API v2 product-to-discount", "API продукт-към-отстъпка", "/product-to-discount"]
tags: [api, json-api-v2, discounts, fixed-discounts]
plan_gates: ["discount_fixed"]
created: 2026-05-26
updated: 2026-12-11
source_count: 6
---
# Product-to-Discount (JSON-API v2)

## Purpose

`product-to-discount` is the JSON-API v2 resource for the **per-variant price overrides under a Fixed-type discount** — the pivot rows that bind one variant to one Fixed Discount at one override price. Integrations use it to push price overrides from an ERP, bulk-update sale prices, read the active override set, and remove an override when a product is no longer on sale.

A Fixed discount says *"this variant now costs exactly Z cents"*, so two variants of one product under the same Fixed Discount can carry different prices. Each row links the parent **Discount** (must be `type = fixed`), the **Product** and the **Variant** being repriced.

## Endpoint

- **URL base:** `<store-host>/api/v2/product-to-discount/`
- **Methods:** `GET` (collection), `GET /{id}`, `POST`, `PATCH /{id}`, `DELETE /{id}` — full CRUD. Not read-only. No custom routes. No app-installation requirement.

Base URL, auth, headers, and rate limits: see [[json-api-v2]].

```bash
# POST — attach a per-variant override price
curl -X POST 'https://<store-host>/api/v2/product-to-discount' \
  -H 'X-CloudCart-ApiKey: <YOUR_API_KEY>' \
  -H 'Content-Type: application/vnd.api+json' \
  -H 'Accept: application/vnd.api+json' \
  -d '{ "data": {
      "type": "product-to-discount",
      "attributes": { "price": 2999, "active": 1 },
      "relationships": {
        "discount": { "data": { "type": "discounts", "id": "17" } },
        "product": { "data": { "type": "products", "id": "101" } },
        "variant": { "data": { "type": "variants", "id": "5001" } } } } }'
```

`price: 2999` = the FINAL price for variant 5001 while parent Discount 17 is active (29.99 in cents). Expected `201 Created`. PATCH `/{id}` changes the price (recomputes `save`); DELETE `/{id}` returns `204`.

## Attributes

| Attribute | Type | Writable POST | Writable PATCH | Required | Notes / validation |
|---|---|---|---|---|---|
| `price` | int | yes | yes | POST yes / PATCH `sometimes` | Override price in cents — the FINAL price the customer pays for this variant while the parent is active. NOT a discount amount. On save derives `save = variant.price - price`. |
| `active` | int | yes | yes | no | Per-row enable flag. `0` skips the override (variant returns to catalog price); `1` fires it. |
| `discount_type` | string | **read-only** | **read-only** | — | From the parent's `type`; always `fixed` in practice. Appended accessor on GET. |
| `discount_id` | int | **read-only** | **read-only** | — | Parent Discount FK; set via the `discount` relationship at create. |
| `product_id` | int | **read-only** | **read-only** | — | Set via the `product` relationship at create. |
| `variant_id` | int | **read-only** | **read-only** | — | Set via the `variant` relationship at create. |
| `target_id` | int | **read-only** | **read-only** | — | Internal target-row reference, set on save. |
| `save` | int | **read-only** | **read-only** | — | Delta `variant.price - price` — the storefront *"you save X"* badge value. Saving the product refreshes it, and deactivates the override if the catalog price is at or below it. |
| `date_start`, `date_end` | date | **read-only** | **read-only** | — | Captured from the parent's date window on save. |
| `created_at`, `updated_at` | timestamp | **read-only** | **read-only** | — | Standard timestamps. |

A POST missing `price` returns 422 `"The price field is required."` (pointer `/data/attributes/price`).

## Relationships

All three are **required at create** and **immutable thereafter** (the validator marks all three FK columns read-only on update). To re-target an override (different variant / product / parent Discount), DELETE the row and POST a new one.

| Name | Cardinality | Target | Notes |
|---|---|---|---|
| `discount` | `hasOne` | [[api-discounts]] | **MUST point to a Fixed-type Discount.** A non-fixed parent returns 422 *"The discount type of discount {id} is not fixed"* (pointer `/data/relationships/discount`). Missing returns 422 *"The discount field is required."* |
| `product` | `hasOne` | [[api-products]] | The parent product the variant belongs to. |
| `variant` | `hasOne` | [[api-variants]] | The specific variant being repriced. |

## Filtering & sorting

**Filtering** — no named filters declared; the framework auto-allows `filter[<column>]` for every column on the `product_to_discount` table (equality only). Common: `filter[discount_id]` (all overrides under one Fixed Discount), `filter[product_id]`, `filter[variant_id]`, `filter[active]`, `filter[type]` (always `fixed`), `filter[customer_group_id]`, `filter[date_start]`, `filter[date_end]`.

**Sorting** — `id`, `date_start`, `date_end`, `created_at`, `updated_at`; prefix with `-` for descending.

**Include paths** — `discount`, `product`, `variant` (auto-merged from the schema's relationships).

**Sparse-field append** — none; `?append[product-to-discount]=...` returns 422. The `discount_type` accessor is appended unconditionally.

## Side effects

- **Fixed-only parent on every save** (POST and PATCH) — 422 if the parent's `type` isn't `fixed`; rows of a parent whose type was changed later fail their next PATCH.
- **Duplicate-row dedup on save** — after save, any other row with the same `(discount_id, product_id, variant_id)` triple is deleted: one override per variant per Fixed Discount. POSTing the "same" override twice keeps the new row, with its own id and `created_at`, and deletes the prior one.
- **Customer group follows the parent** — a row's `customer_group_id` is not taken from the request; the save copies it from the parent discount's customer groups. A parent with no group restriction gives a row for everyone. A parent restricted to several groups still ends with one row per variant, carrying the last of those groups: each group is written onto the same row in turn. The admin save of a group-restricted Fixed discount writes one row per group instead ([[marketing-discounts-fixed]]).
- **Per-product target materialisation** — on save the platform writes the per-product target row feeding the storefront's "from X / now Y" pricing display.
- **Storefront search re-index** — every save re-indexes the affected product; the search engine reflects it within a few minutes ([[apps-listing-engine]]).
- **No webhook event** — writes here fire none of the `discount.*` events ([[settings-hooks]]).
- **Plan gate on the parent only** — the `discount_fixed` check runs when the parent is created on [[api-discounts]]; this endpoint runs no per-row gate.
- **No audit log** — no actor, no diff history; only `created_at` / `updated_at`.
- **No-op override allowed** — a `price` equal to the variant's price is stored with `save = 0`; no *"you save X"* badge renders, and the next product save deactivates the row.

## Equivalent UI

- [[marketing-discounts-fixed]] — admin-panel Fixed discount edit + per-product price-override sub-page (mirrors GET / POST / PATCH / DELETE on this endpoint).
- [[marketing-discounts]] — admin-panel master discount list (set `discount_type = fixed` on [[api-discounts]] for API parity).
- [[discount]] — entity attribute reference (covers Fixed-type semantics).

## Open questions

- Confirm whether parent-and-child category Fixed-discount conflict validation (per [[marketing-discounts]]: *"Parent and Child product categories can not be included"*) applies to per-row writes here or only to the parent create-flow on [[api-discounts]].

## Related

- [[json-api-v2]] — API hub.
- [[api-discounts]] — parent Fixed Discount endpoint (`discount_type = fixed`).
- [[api-products]] — product resource (pivot's `product` relationship).
- [[api-variants]] — variant resource (pivot's `variant` relationship). Override prices are per-variant.
- [[discount-stacking]] — where Fixed rows sit in the evaluation order.
