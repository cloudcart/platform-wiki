---
type: concept
nav_path: "Concept → Storefront architecture → the search index read-side"
aliases: ["Storefront the search index read-side", "ES read-side", "ProductsSearchEnginesSync", "MakeSearchable", "searchable-import4", "Queue lag storefront", "ListingEngineManager"]
tags: [storefront, the search index, queues, sync, concepts]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 5
---

> Part of [[storefront-architecture]]. See the hub for related aspects (request lifecycle, theme inheritance, JS bundles, Smarty plugins, CSS assets, caching).

# Storefront — the search index read-side

## Definition

The storefront's catalogue surfaces — product cards, category listings, search results, filter sidebars, sort dropdowns, in-stock badges, "X left" counters, vendor / brand pages — **read from the search index (the search index), not from the primary database**. The primary database remains the source of truth for writes; the search index is the denormalised read-side copy that the storefront queries on every page render.

The sync pipeline catches every write that affects the catalogue (admin saves, JSON-API v2 writes, imports, ERP syncs, order events) and propagates the change into the search index. The path depends on the runtime context: **web context** tries a synchronous live-sync first and falls back to a fire-after-response dispatch if the search index is unreachable; **CLI context** always dispatches a queued re-index job onto the `searchable-import4` queue (no synchronous fast-path).

This produces the **single most-misunderstood operational rule on the storefront**: when a merchant says *"I changed X (or ran import / sync / API write) and the storefront didn't update"*, the answer is **usually queue lag on `searchable-import4`**, not a bug in the originating action.

## Scope

Covered:

- Why the storefront reads from the search index instead of the primary database.
- The sync pipeline triggers (the catalogue-sync event).
- The web-vs-CLI context branch.
- The chunked re-index job (chunks of 100).
- The three queues involved (`searchable-import4`, `searchable-import8`, `cc-system7`).
- The "queue lag, not bug" operational rule.

Not covered here:

- Per-feature triggers of the catalogue-sync event (product save, variant edit, stock change) — see [[products-products]] + [[inventory-tracking]].
- Queue-worker provisioning and concurrency — see [[background-queue-inventory]].
- Full background queue catalogue — see [[background-queue-inventory]].

## Contrasts

- **Search-index read-side vs primary-database source of truth** — the primary database is authoritative for writes; the search index is denormalised + queryable in single-digit ms. The storefront does not query the primary database for catalogue surfaces. Admin and JSON-API v2 read the primary database.
- **Web sync path vs CLI sync path** — Web (admin save, JSON-API v2 write, storefront customer action) tries synchronous live-sync first and falls back to a fire-after-response dispatch if the search index is unreachable. CLI (queue worker, scheduled task, command-line run, imports) **always** dispatches a queued re-index job — no synchronous fast-path.
- **`searchable-import4` vs `searchable-import8`** — `import4` is per-write incremental sync (admin saves in CLI context, imports, ERP writes, order events). `import8` is the bulk full re-index (run by support) + nightly repeatables (price refresh, orphan cleanup).
- **Catalogue primary-database query vs search-index query** — a typical category page with attribute filters + price slider + sort by best-selling would require a multi-join query across product, variant, attribute, parameter, vendor, discount, stock, and sort-score tables (tens to hundreds of ms). The search index has all this data denormalised onto each variant document (single-digit ms, scales horizontally).

## Where it applies

Every storefront read of catalogue / product / vendor data:

- Catalogue: [[home]], [[storefront-category]], [[product-detail]], [[products-list]], [[search]], [[tag]], [[storefront-vendor]], [[vendors-list]], [[selection]], [[showcase]], [[storefront-bundles-list]].
- AJAX product listings: `/ajax/<entity>/<slug>`, `/ajax-products/<entity>/<slug>`, `/filters-ts/<entity>/<slug>`, `/ajax/latest-viewed`, `/module/search/autocomplete`.
- Filter sidebars + sort dropdowns + in-stock badges + "X left" counters everywhere they appear.

Writes that fire the catalogue-sync event (non-exhaustive): product save, variant save, stock change, category save, vendor save, discount save, order-driven stock decrement / re-credit, [[apps-csv-import]] / [[apps-xml-import]] / [[apps-xml-sync]], every JSON-API v2 write.

## How it works

### Why the search index instead of the primary database

A typical category page (attribute filters + price slider + sort by best-selling) needs a multi-join query across many tables (tens to hundreds of ms per request); the same query against a search index with that data denormalised onto each variant document returns in single-digit ms and scales horizontally — see the Contrasts above.

### Engine module

The active engine is resolved through a listing-engine driver layer and is set **per store** on the store's platform record: `the search index` (the search index, on the search cluster assigned to the store) or `mysql` (the database driver). A store with no engine set uses the platform default, `PRODUCT_LISTING_DRIVER` ([[apps-listing-engine-embeddings]]), which is `mysql` in the code and in the shipped configuration. When a store's search cluster cannot be reached, the request falls back to the database driver. The engine is not shown or changed in the merchant admin. The storefront goes through this driver layer rather than the search index directly.

### Sync pipeline, queues and queue lag

A catalogue write fires a catalogue-sync event: the web context tries a synchronous live-sync, the CLI context always queues a re-index job (chunks of 100) on `searchable-import4`. A product page whose search-index document is missing now renders from the database and queues a re-index instead of answering 404.

Aspect pages:

- [[storefront-arch-es-sync-pipeline]] — the step-by-step sync pipeline, the three queues, the "queue lag, not bug" diagnostic path and the product-page self-heal.

## Related

- [[storefront-architecture]] — hub.
- [[storefront-arch-es-sync-pipeline]] — sync pipeline, queues, queue-lag diagnostics, self-heal.
- [[storefront-arch-request-lifecycle]] — where search-index reads happen in the page-dispatch step.
- [[background-queue-inventory]] — the `searchable-import4` / `searchable-import8` / `cc-system7` queue catalogue.
- [[products-products]] — product editor; every save fires the sync.
- [[inventory-tracking]] — stock changes fire the sync (most operationally relevant case).
- [[apps-csv-import]] / [[apps-xml-import]] / [[apps-xml-sync]] — bulk import paths (all CLI context → always queued).
- [[json-api-v2]] — admin writes that trigger the sync.
- [[order-processing-pipeline]] — order events that cause re-index of affected products.

## Open Questions

The open questions on the sync pipeline (a failed fire-after-response dispatch; per-site vs shared index) are on [[storefront-arch-es-sync-pipeline]].
