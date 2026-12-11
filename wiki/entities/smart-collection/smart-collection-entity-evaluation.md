---
type: entity
aliases: ["Smart Collection evaluation", "Collection membership refresh", "Selection cached product list", "Smart Collection status flag", "Pending vs Finished collection", "Преизчисляване на колекция"]
tags: [catalog, products, collections, smart-grouping, evaluation, entity]
created: 2026-06-10
updated: 2026-12-11
source_count: 1
---

> Part of [[smart-collection]]. See the hub for the other aspects (rule builder, storefront, discount link, vs category, management).

# Smart Collection — evaluation & caching

## Identity

**Evaluation** is the asynchronous process that turns a [[smart-collection|Smart Collection]]'s rules (see [[smart-collection-entity-rule-builder]]) into a concrete list of matching products and caches that list on the collection record. The merchant never sees rules being evaluated on a page load — the storefront reads a **cached product list**, and a background job keeps that cache current. Two record fields expose freshness to the merchant: a Status flag (`executing`) and a timestamp (`last_generated_at`).

## Aliases

- "Evaluation" / "membership refresh" / "re-generation" — the recomputation of which products match.
- "Cached product list" — the denormalised `products` field.
- "Status" / "Pending" / "Finished" — the merchant-facing surfacing of the `executing` flag.
- Bulgarian: "Преизчисляване на колекция".

## Key Attributes

### Cached product list — the storefront reads the cache, not the rules

The collection record stores the resolved product IDs in its `products` field. The storefront category-render and the landing page do **NOT** re-evaluate the rules on each request — they read the cached list. The evaluation job updates the cache, and pages rendered afterwards (landing page and any module showing the collection) use the new list. The `products` field is denormalised precisely so page loads stay cheap.

### Status flag tells the merchant when the collection is ready

The Status column on [[products-smart-collections]] exposes the `executing` flag as a badge:

- **Pending** (`executing = true`) — membership is being re-evaluated in the background.
- **Finished** (`executing = false`) — evaluation complete; the cached list is current. `last_generated_at` updates on completion.

The merchant should not assume a freshly-edited collection is settled until the badge reads Finished — for the discount-linking caveat see [[smart-collection-entity-discount-link]].

### Membership ignores the product's visibility

Evaluation matches the rules against **every** product of the store: inactive, draft, hidden and out-of-window products are members when their data matches, and the **Products** count on [[products-smart-collections]] counts them. The storefront collection page then shows only the members that pass the listing's visibility rules ([[product-visibility]]), so the storefront can list fewer products than the count.

### What triggers re-evaluation

- **Rule / metadata edit.** The merchant changes any criteria row, adds / removes a row, or edits the name / SEO / image. On save, the collection re-enters Pending until the job completes.
- **Underlying product change.** A product whose data is potentially relevant (price, category assignment, vendor, tags, properties, etc.) is created, edited, or deleted. The platform re-evaluates affected collections automatically:
  - Adding a product whose data matches → added on the next evaluation cycle.
  - Editing a product so it stops matching → removed on the next cycle.
  - Deleting a product → removed.
- **Discount changes.** A discount created or saved, or switched off by the expiry sweep, a sync scheduled for 00:05 store time on the discount's start day and the day after its end, and a nightly check re-evaluate **Sale** and **Discounts**-rule collections — see [[smart-collection-entity-discount-link]].

### Latency at scale

The evaluation job runs on the standard background queue alongside other catalog jobs. For stores with 50,000+ products, evaluation typically completes within **1–5 minutes**; longer for very complex rule combinations. For typical catalogs it is close to real-time. There is **no queue-depth indicator** visible to the merchant — the Status badge (Pending vs Finished) is the only signal. Until the first evaluation completes after creation, the storefront serves an **empty** list.

### Debounce on rapid catalog changes

A single product change re-evaluates only the affected collections, not every collection on the site. For rapid catalog imports (bulk-updates on hundreds of products), the platform **debounces** evaluation by collection — multiple product changes within a short window collapse into a single evaluation run.

### Side effects on save / delete

A save or delete triggers:

- **Search re-index** — products in the collection get search-index updates so storefront search reflects the new grouping.
- **Storefront pages** — pages rendered after the evaluation show the new list; the full-page cache is not cleared, so guests served a full-page copy see it when that copy expires, up to 20 minutes ([[storefront-arch-caching-invalidation]]).
- **Discount re-evaluation** — if discounts are linked, they are re-evaluated against the new product set. See [[smart-collection-entity-discount-link]].

## Where it appears

- [[products-smart-collections]] — the Status column and Products count read these fields.
- [[products-products]] — editing a product can trigger affected-collection re-evaluation.
- Storefront landing page at `/selection/<url-handle>` — reads the cached `products` list. See [[smart-collection-entity-storefront]].

## Related

- [[smart-collection]] — hub.
- [[smart-collection-entity-rule-builder]] — the rules that evaluation computes.
- [[smart-collection-entity-discount-link]] — discounts re-evaluate when membership settles.
- [[product]] — product changes drive re-evaluation.
- [[products-smart-collections]] — where the Status badge surfaces.

## Open Questions

None.
