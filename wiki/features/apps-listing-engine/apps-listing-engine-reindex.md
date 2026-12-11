---
type: feature
nav_path: "Apps → Listing Engine → Re-index"
route_name: apps.listing_engine.overview
route_path: /admin/apps/listing_engine
aliases: ["Listing Engine re-index", "Re-index", "Synchronize categories", "Synchronize vendors", "Rebuild search index", "Reactive indexing", "Nightly price patch", "the search index cleanup"]
tags: [apps, search, infrastructure, the search index, indexing]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 3
---

> Part of [[apps-listing-engine]]. See the hub for the other aspects (statistics, embeddings).

# Listing Engine — Re-indexing

## Purpose

This aspect covers how the index gets built and kept current: how a full re-index is started, what the storefront does during a full re-index, how a re-index batch is managed, the reactive event-driven indexing that keeps the index fresh without merchant action, and the two built-in nightly housekeeping jobs. It is the operational side the merchant must understand before triggering a re-index on a live store.

## Where to find it

Sidebar → Apps → **Listing Engine** → Overview (`/admin/apps/listing_engine`, route `apps.listing_engine.overview`). The Statistics dashboard ([[apps-listing-engine-statistics]]) is the signal that tells the merchant whether a re-index is needed.

## What the merchant can do here

- **Start a full re-index** — the Listing Engine screen has no Re-index button. A full re-index (every variant, category and vendor re-sent, entries of deleted records removed) starts from the **Update CloudCart search engine index** button of the search app ([[apps-advanced-search-indexing]]), or by itself when the store's main language changes.
- **Re-sync categories or vendors** — on the Statistic tab, a **Synchronize {type}** icon appears on the Categories or Vendors card only while that card reads **Out of sync**; it re-sends that type at once. Variants have no such icon ([[apps-listing-engine-statistics]]).
- **Rely on automatic indexing** — product / category / vendor changes re-index reactively; the merchant does not normally trigger anything.

### What the merchant CANNOT do here

- Schedule additional periodic re-indexes from the admin — beyond the built-in nightly jobs, full re-indexing is on-demand only.
- Queue two full re-indexes — starting another cancels the in-flight batch and starts a new one.

## Settings & fields

| Field | Notes |
|---|---|
| **Synchronize {type}** icon | Categories and Vendors cards only, shown while the card is Out of sync. |
| `batch_id` (app setting) | Persists the active batch ID. Used to cancel a previous run on retry. |

The full upload routes through the `listing_engine_upload_content` queue mapping for the upload job.

## Business rules

### A full re-index keeps the storefront open

When a full upload starts (from the search app's button, or after a change of the store's main language), the platform queues one upload job per searchable type (variants, categories, vendors). Each re-sends its records to the index and removes entries whose records no longer exist. **The storefront stays open and search keeps answering throughout**; nothing is taken offline and the index is not emptied first. On completion a success notification is shown.

Earlier versions of the platform put the store into maintenance mode for the length of a re-index. That was removed; only staff-run migrations between search clusters or engines still close the store while they run. See [[apps-advanced-search-indexing]] for the same rebuild from the search app's side.

### Re-index cancels the previous batch on retry

The active batch ID is persisted in the app's `batch_id` setting. If a full upload is started while a previous batch is still in flight, the platform reads the previous `batch_id`; if that batch isn't finished and isn't already cancelled, it cancels it, clears `batch_id`, and starts a new batch. So clicking Re-index twice in a row **replaces** the in-progress run rather than queueing both.

### Reactive event-driven indexing keeps the index fresh

Product / category / vendor changes dispatch indexing jobs via subscribers the moment the change is persisted. So the platform actively keeps the index current with each change — a merchant editing a single product does not need to re-index manually; the change flows to the search index within seconds once the queue processes it. The "Out of sync" badge on [[apps-listing-engine-statistics]] is the fallback signal for when reactive indexing has drifted (failed jobs, bypassed hooks).

### Two built-in nightly jobs

Beyond reactive indexing, two scheduled jobs run daily without merchant action:

- **Nightly price/discount patch** runs once per day at **00:10 UTC**. It re-applies price / discount values into the index so price-driven facets stay accurate automatically.
- **the search index cleanup** runs at **05:00 UTC** daily to remove orphaned the search index documents (records that exist in the index but no longer in the database).

### Patch jobs pause while the site is in system maintenance

Every reactive patch job (review patches, smart-collection patches, brand-model patches, category-property patches, product-column patches, vendor patches, etc.) checks the site's system `maintenance` flag early and aborts if it is set. That flag is set only by staff-run migrations now, not by a re-index, so during an ordinary re-index incoming changes keep flowing to the index. It is also separate from the merchant's own maintenance switch ([[settings-general-maintenance]]).

### Completion notification — admin alert + success toast

When the batch finishes, the manager fires a notification labelled `listing_engine_upload_content` with the message *"Content indexing has been completed successfully."* This appears in the admin's notifications panel; there is **no email by default**. After a re-index, the merchant should refresh the [[apps-listing-engine-statistics]] dashboard to confirm the indexed counts match the database counts.

## Related

- [[apps-listing-engine]] — hub.
- [[apps-listing-engine-statistics]] — the dashboard that signals when a re-index is needed and confirms it succeeded.
- [[apps-advanced-search-indexing]] — the same re-index described from the search app's side.
- [[brand-model]] — brand/model changes that fire reactive patch jobs into this index.

## Open questions

(None currently outstanding for this page.)
