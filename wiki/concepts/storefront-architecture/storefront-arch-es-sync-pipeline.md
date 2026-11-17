---
type: concept
nav_path: "Concept → Storefront architecture → the search index read-side → Sync pipeline and queue lag"
aliases: ["Search index sync pipeline", "searchable-import4", "searchable-import8", "cc-system7", "Queue lag storefront", "Queue lag, not bug", "Product page 404 missing from search index", "Re-index product"]
tags: [storefront, the search index, queues, sync, troubleshooting, concepts]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 5
---

> Part of [[storefront-architecture]], an aspect of [[storefront-arch-search-read-side]]. How a catalogue write reaches the search index, the queues involved, the "queue lag, not bug" diagnostic path, and how product pages recover from a missing search-index document.

# Storefront — search-index sync pipeline and queue lag

## Definition

Every catalogue write fires a catalogue-sync event; the platform then updates the search index synchronously (web context) or through a queued re-index job (CLI context). Until that job runs, the storefront's catalogue surfaces show the old data.

## Scope

Covered: the step-by-step sync pipeline, the three queues, the diagnostic path for *"I changed X and the storefront didn't update"*, and the product-page self-heal. Why the storefront reads from the search index, and which surfaces do, are on [[storefront-arch-search-read-side]].

## Contrasts

- **Queue lag vs a bug in the originating action** — the primary-database row is already updated; only the search index is behind.
- **Missing search-index document vs deleted product** — the product row is still valid and orderable; only its index document is gone.

## Where it applies

### The sync pipeline — keeping the search index in step with the primary database

1. Any code path that changes a product / variant / category / vendor / discount / order quantity / etc. fires a catalogue-sync event.
2. The platform catches the event.
3. It then chooses between two paths based on context:
   - **Web context** (admin save, JSON-API v2 write, storefront customer action): tries a **synchronous live-sync** first. If it succeeds the search-index update is in place before the HTTP response returns. If it errors (search index unreachable, connection timeout, etc.) it falls back to a fire-after-response dispatch — the sync runs after the response is emitted, semi-async.
   - **CLI context** (queue worker, scheduled task, command-line run, ALL import paths): **always dispatches** a re-index job onto the `searchable-import4` queue (or `searchable-import8` for nightly repeatables). No synchronous fast-path in this context.
4. The re-index job processes documents in **chunks of 100** and writes them into the search index for the affected site.
5. Subsequent storefront reads hit the updated search index and the change becomes customer-visible.

### Queues involved

| Queue | Purpose |
|---|---|
| `searchable-import4` | Per-write incremental sync (admin saves in CLI context, imports, syncs, ERP writes, order events). |
| `searchable-import8` | Bulk full re-index (run by support) + nightly repeatables (price refresh, orphan cleanup). |
| `cc-system7` | Search-index orphan cleanup (every 24h, removes search-index docs whose primary-database row was deleted). |

### The "queue lag, not bug" operational rule

Per the Definition on [[storefront-arch-search-read-side]], *"I changed X and the storefront didn't update"* is **usually queue lag on `searchable-import4`**, not a bug. Diagnostic path:

1. Confirm the primary-database row IS updated (admin shows it; JSON-API v2 returns it).
2. Check `searchable-import4` queue depth + worker health.
3. If the queue is healthy, check whether the synchronous live-sync errored (web context only) — the failure should have downgraded to the fire-after-response dispatch, which may itself have errored if the request was killed mid-response.
4. Force a re-sync: re-save the affected row (web context) or ask support to run a bulk re-index for the affected ID.

See [[background-queue-inventory]] for the operational catalogue + [[apps-csv-import]] / [[apps-xml-import]] / [[apps-xml-sync]] for the import-specific behaviour.

### Product pages self-heal a missing search-index document

A product row can stay valid and orderable in the primary database while its **search-index document goes missing** — a dropped or failed indexing job, a partial bulk-index failure, or a miss during a re-index. The catalogue surfaces (listings, search) read from the index, so such a product silently drops out of them; worse, a direct hit on its **product page** used to answer **404** for a product that is active and orderable. (Merchants learned to "fix" it by re-saving the product — which only worked because the save triggers a re-index.)

The product page now **recovers automatically**: when the index lookup for the requested product URL returns nothing, the platform falls back to resolving the product **straight from the database**. If that product is renderable, the page renders normally instead of 404-ing, the database↔index desync is **logged** for monitoring, and a **re-index is queued** so the document self-heals and the product reappears in listings and search too. So a one-off indexing miss no longer takes a live product offline — the only residual lag is the brief window before the queued re-index repopulates the catalogue surfaces.

## Related

- [[storefront-architecture]] — hub.
- [[storefront-arch-search-read-side]] — why and where the storefront reads from the search index.
- [[background-queue-inventory]] — the queue catalogue.
- [[apps-csv-import]] / [[apps-xml-import]] / [[apps-xml-sync]] — bulk import paths (all CLI context → always queued).
- [[storefront-arch-caching-invalidation]] — the other consistency lag (cache, not queue).

## Open Questions

- **Failure mode when the fire-after-response dispatch itself errors** — does the platform retry, log, or silently drop? (verify.)
- **Per-merchant search index vs shared index with site filter** — the pipeline writes "for the affected site" but whether this is per-site indices or a single multi-tenant index with a site filter is not documented (verify).
