---
type: feature
nav_path: "Products → Tags → Consumers, API & permissions"
route_name: products.tags
route_path: /admin/products/products/edit/:id (Tags section)
aliases: ["Product tag consumers", "Tags in cart rules", "Tags in smart collections", "Product tags API", "products.tags permission", "Tag plan gates"]
tags: [products, tags, classification, taxonomy, api, permissions]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 8
---

# Product Tags — consumers, API & permissions

> Part of [[products-tags]]. See the hub for the other aspects (assignment, data model, lifecycle).

## Purpose

This aspect documents **what consumes product tags** (the features that match on them), the **programmatic surface** (JSON-API v2 + the internal admin REST endpoint), and the **permission + plan-gate** picture. This is why a tag defined once becomes broadly powerful: many systems read it. For where tags are created see [[products-tags-assignment]]; for how they are stored see [[products-tags-data-model]].

## Where to find it

Each consumer has its own admin screen (linked below). The programmatic surface for tags is the Admin GraphQL API ([[admin-graphql-api]]); the JSON-API v2 products resource carries no tags.

## What the merchant can do here

- Use a tag as a **condition / population criterion** in several downstream features (see Business rules).
- Read a product's tags (`tags { id name }`) and add or remove tags programmatically through the Admin GraphQL API: `productsBulkSetTags` adds tags by name (new names are created), `productsBulkRemoveTags` takes tags off by id, and the bulk product create accepts tag names.
- Grant or restrict tag create / update / delete via the `products.tags` permission scope.

JSON-API v2 has no tags surface: the products resource has no `tags` attribute or relationship, ignores a `tags` value on write and returns no tags on read ([[api-products-attributes]]).

## Settings & fields

### Programmatic surface

- **JSON-API v2** — no tags resource, and the products resource ignores a `tags` value ([[api-products-attributes]]).
- **Admin GraphQL** — tags are read on the product and changed with the bulk tag operations above; adding a tag by name runs the same auto-create as the editor save ([[products-tags-lifecycle]]). No auto-prune of orphan tags happens on any path.

### Admin GraphQL

The Admin GraphQL API ([[admin-graphql-api]]) changes product tags in bulk, as background jobs:

- `productsBulkSetTags(ids, tags)` attaches tags by name to many products, keeps the tags they already carry, and creates names that do not exist yet.
- `productsBulkRemoveTags(ids, tagIds)` takes tags off by id, at most 250 products and 250 tags per call (since 2 December 2026). Every other tag stays. A product that does not carry the tag is skipped, and the tag itself is never deleted (`deleteTag` does that).

Both write the product's change log and re-index the changed products, so storefront tag filters see the change. Until 2 December 2026, a tag attached through `productsBulkSetTags` did not reach the search index, and storefronts could not filter by it until something else re-indexed the product.

### Internal admin REST endpoint

The internal admin endpoint `/admin/api/core/product-tags` supports full tag CRUD including the dormant SEO / image columns (`url_handle`, `description`, `seo_title`, `seo_description`, `image`) documented on [[products-tags-data-model]] — but that endpoint is **not** the merchant-facing JSON-API v2 surface. The search/autocomplete endpoint `/admin/api/core/product-tags/search` backs the editor picker (see [[products-tags-assignment]]).

## Business rules

### Consumers of product tags

Several systems read a product's tags:

- [[apps-cart-rules]] — `condition_type=product, filter_type=tag, record_type=tag` triggers (IN / NOT IN operator).
- [[products-smart-collections]] — collection auto-population by tag.
- [[apps-google-shopping-attributes]] — map a tag to a Google attribute.
- [[apps-size-chart-conditions]] — attach a size chart to all products with a specific tag.
- [[apps-olx-configuration]] — map an OLX category by CloudCart tag.
- Storefront browse filters + search relevance signals (see [[products-tags-data-model]] for the filter, [[products-list]] for the page).

This is why the lightweight tag concept is broadly powerful — the merchant defines a tag once, and many systems consume it. The flip side: a tag change ripples — Smart Collections re-evaluate, Cart Rules re-evaluate at next cart load, the storefront filter recomputes (cached).

### Permission

Tag CRUD lives under the `products` and `products.tags` API permission scopes. The search/autocomplete endpoint (`/admin/api/core/product-tags/search`) is **not** gated — any signed-in admin user can read tags for autocomplete in the product editor; only create / update / delete require the `products.tags` grant.

### Plan gates

The tag feature itself has **no plan-feature gate** — all plans (including the free / Start Up tier) can tag products. Tags are governed only by the standard `products` / `products.tags` permission scopes.

Caps that DO apply are NOT plan-gated — they are platform-wide validation rules (100 tags/product, 191 chars/tag, 191 chars/`url_handle`); see [[products-tags-lifecycle]].

**Downstream consumers have their OWN plan gates** — using a tag in a Smart Collection rule depends on the `product_collections` cap; using one in a Cart Rule depends on the `cart_rules_*` family; etc. The tag itself is plan-neutral. See [[plan-gates]] for the gating concept.

## Related

- [[products-tags]] — hub.
- [[api-products-attributes]] — the JSON-API v2 product fields (no tags).
- [[json-api-v2]] — auth, rate limit, side-effects principle.
- [[admin-graphql-api]] — the Admin GraphQL API and its bulk jobs.
- [[apps-cart-rules]] — uses tags in rule conditions.
- [[products-smart-collections]] — auto-population by tag.
- [[apps-google-shopping-attributes]] — maps tags to Google attributes.
- [[apps-size-chart-conditions]] — maps size charts via tags.
- [[apps-olx-configuration]] — maps tags to OLX categories.
- [[plan-gates]] — the gating concept (consumers gate, the tag does not).

## Open questions

None.
