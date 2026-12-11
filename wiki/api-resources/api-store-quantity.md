---
type: api-resource
resource_path: /api/v2/store-quantity
http_methods: [GET, POST, PATCH, DELETE]
related_entity: product
related_features: [products-inventory, apps-stores, apps-store-locations]
aliases: ["Store quantity API", "Per-warehouse stock API", "Multi-store stock API", "Shop quantity API", "JSON-API v2 store-quantity", "API наличности по магазин", "/store-quantity"]
tags: [api, json-api-v2, multistore, inventory]
plan_gates: [stores]
created: 2026-05-26
updated: 2026-12-11
source_count: 3
---
# Store quantity (JSON-API v2)

## Purpose

A `store-quantity` resource is one **per-warehouse stock row** — a single `(product, variant, store)` triple carrying the available `qty` at that store. External ERP / WMS systems write one row per triple. The triple is unique (a repeat POST returns 422 `Duplicate Entry`); to move stock between stores, DELETE the old row and POST a new one.

Single-warehouse stores write stock through the [[api-variants|variants]] `quantity` field instead and ignore this resource; multi-warehouse stores write per-store rows here.

## Endpoint

- **URL base:** `<store-host>/api/v2/store-quantity/`
- **Methods** — `GET` (collection and `/{id}`), `POST` (requires `qty` + the `store`, `product`, `variant` relationships), `PATCH /{id}` (only `qty`; the triple is frozen after create), `DELETE /{id}`. No custom action routes.
- **App-install requirement:** without the Stores app installed every request returns **HTTP 404** `"stores app not installed"`. See [[apps-stores]].

Auth, headers, rate limits: [[json-api-v2]].

## Attributes

| Attribute | Type | Writable POST | Writable PATCH | Required | Notes |
|---|---|---|---|---|---|
| `qty` | numeric (decimal 20,3, cast to float) | yes | yes | **POST: required**, PATCH: optional | Validation rule is `int`. Stored on `products_quantities.qty`. Fractional values depend on the [[apps-grocery-store-overview-new\|Grocery Store]] app's unit config; without it, treat `qty` as an integer. |
| `shop_id` | — | — | — | — | **Read-only.** Set via the `store` relationship. Frozen after create. |
| `product_id` | — | — | — | — | **Read-only.** Set via the `product` relationship. Frozen after create. |
| `variant_id` | — | — | — | — | **Read-only.** Set via the `variant` relationship. Frozen after create. |
| `created_at` / `updated_at` | timestamp | — | — | — | **Read-only.** System timestamps. |
| `id` | — | — | — | — | Exposed only as the JSON:API `id` member, not as an attribute. The row's natural key is the `(shop_id, product_id, variant_id)` triple. |

## Relationships

| Name | Type | Target | Writable | Notes |
|---|---|---|---|---|
| `store` | hasOne (belongsTo) | stores | **required at POST** | Wire name `store` maps to model relation `shop`. The physical store / warehouse. Frozen after create. |
| `product` | hasOne (belongsTo) | products | **required at POST** | The product. Frozen after create. |
| `variant` | hasOne (belongsTo) | variants | **required at POST** | The variant — must be specified explicitly even for single-variant products; no "default variant" auto-lookup. Frozen after create. |

## Filtering & sorting

**Allowed filtering parameters** — no named filters declared. All raw columns on `products_quantities` are auto-allowed (e.g. `filter[shop_id]=2`, `filter[product_id]=123`, `filter[variant_id]=456`).

**Allowed sort parameters** — `id`, `shop_id`, `qty`, `product_id`, `variant_id`. Prefix with `-` for descending.

**Allowed include paths** — auto-allowed from schema: `store`, `product`, `variant`.

## Side effects on write

POST:
- **Uniqueness guard** — duplicate `(shop_id, product_id, variant_id)` triples are rejected with 422 `Duplicate Entry`. Use PATCH to update an existing row.
- **Variant ↔ product consistency** — the API does not check that the `variant` belongs to the `product`; a mismatched pair is saved as sent.

PATCH:
- Only `qty` changes are accepted; the relationship triple is frozen.

DELETE:
- Removes the row. Deleting the parent product or shop cascades and drops their stock rows.

Storefront / order pipeline side-effects (apply equally to writes from this endpoint and from the admin UI on [[apps-stores]]):
- **Variant `quantity`** — stored, not summed at read time. With the Sum switch on ([[apps-stores-settings]]), each write to a variant-level row recalculates that variant's `quantity` as the sum of its store rows; off (the default), the two are independent.
- **Storefront stock recompute** — the next storefront request for the affected product / variant re-reads per-store stock. With [[apps-store-locations]] installed, the customer's `store_location` cookie maps to one geo-zone-bound store and the storefront returns THAT store's `qty` (not a sum across stores).
- **`continue_selling` interaction** — when `qty <= 0` AND the parent product has `continue_selling = no`, the variant is hidden / disabled in the storefront for customers in that store's geo zone.
- **Order decrement / restore** — store rows move with orders only when [[apps-store-locations]] is installed: the order is tied to the store of the visitor's geo zone (or the app's default store), and when the store's stock-decrement point is reached that store's `qty` drops and the variant's `quantity` is re-set to the sum of its store rows; a move to a status that returns stock (cancel and the like) or removing the fulfillment puts the quantity back on the same row. With Local Pickup alone, a pickup or courier order decrements only the variant's `quantity` ([[inventory-decrement-timing]]); store rows are not touched.
- **No `store-quantity.*` webhook** — no per-row event exists in the platform catalogue (see [[settings-hooks]]); integrations needing change notifications must poll this endpoint OR subscribe to `order.created` / `order.updated` and read the stock delta there.
- **No platform-level audit log** beyond model timestamps.

## Example requests

All examples use `<store-host>` and `<YOUR_API_KEY>`. Requires the [[apps-stores|Stores]] app.

### GET collection (filter by store / product, sort, sideload)

```bash
curl -s -H "X-CloudCart-ApiKey: <YOUR_API_KEY>" \
     -H "Accept: application/vnd.api+json" \
     "https://<store-host>/api/v2/store-quantity?page[size]=50&filter[shop_id]=2&sort=-qty&include=store,product,variant"
```

### POST create (one stock row per `(store, product, variant)` triple)

```bash
curl -s -X POST \
     -H "X-CloudCart-ApiKey: <YOUR_API_KEY>" \
     -H "Content-Type: application/vnd.api+json" \
     -H "Accept: application/vnd.api+json" \
     "https://<store-host>/api/v2/store-quantity" \
     -d '{
       "data": {
         "type": "store-quantity",
         "attributes": { "qty": 25 },
         "relationships": {
           "store": { "data": { "type": "stores", "id": "2" } },
           "product": { "data": { "type": "products", "id": "42" } },
           "variant": { "data": { "type": "variants", "id": "101" } }
         }
       }
     }'
```

## Example responses

### Common failures

```
HTTP 404 Not Found
{"errors":[{"status":"404","title":"Not Found","detail":"stores app not installed"}]}
```

```
HTTP 422 Unprocessable Entity
{"errors":[{"status":"422","title":"Unprocessable Entity","detail":"Duplicate Entry","source":{"pointer":"/data/relationships/store"}}]}
```


## Equivalent UI

- [[apps-stores]] — the per-store **Products** tab → quantity-update modal. Manual per-store stock edits.
- [[products-inventory]] — bulk stock + price edits on `variants.quantity` (the sum across stores only with the Sum switch on).
- [[apps-store-locations]] — geo-zone routing layer that maps customer location → which store's stock to show.

## Related

- [[json-api-v2]] — protocol contract.
- [[api-stores]] — read-only enumeration of warehouses / pickup points. **Always pair these two.**
- [[api-variants]] — variant resource. `variants.quantity` is the single-warehouse counterpart.
- [[inventory-tracking]] — stock decrement / restore pipeline reference.
- [[settings-hooks]] — webhook subscriptions (no dedicated `store-quantity.*` event).
- [[settings-api-keys]] — authentication setup.

## Open questions

- Confirm the exact aggregation rule used for low-stock notifications on multi-warehouse stores (sum-across-all-stores vs per-store threshold).
- Document whether float `qty` values are accepted for products tied to a Grocery Store unit configuration with `decimals > 0` (validator says `int`; column cast is `float`).
- Confirm whether DELETE on a `store-quantity` row triggers any cart-level recompute for in-progress carts holding that variant.
