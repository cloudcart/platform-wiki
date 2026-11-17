---
type: feature
nav_path: "Apps → Aura Search → AI & relevance"
route_name: apps.advanced_search.ai
route_path: /admin/apps/advanced_search/ai
aliases: ["Aura Search engine counters", "AI semantic searches counter", "Queries mapped to a category", "Typos corrected", "Empty results rescued", "What the AI did", "Try it", "test a search", "Aura Search test search", "Last update Not run yet", "тествай търсене", "броячи на AI търсенето"]
tags: [apps, search, ai, semantic, relevance, analytics]
plan_gates: ["advanced_search"]
created: 2026-11-17
updated: 2026-11-17
source_count: 8
---

> Part of [[apps-advanced-search]], on the tab described in [[apps-advanced-search-ai]].

# Aura Search — engine counters and test search

## Purpose

The lower part of the **AI & relevance** tab shows what the engine did beyond plain word matching (its counters and the **What the AI did** list) and lets the merchant run a test search (**Try it**) to see how a query is read and what it returns. The sliders and semantic search switch on the same tab are on [[apps-advanced-search-ai]].

## Where to find it

**Apps → Aura Search → AI & relevance** (`/admin/apps/advanced_search/ai`), the same tab as [[apps-advanced-search-ai]].

## What the merchant can do here

- **Try it** — type a query and see how the engine reads it and what it returns.
- Read the engine's counters and the **What the AI did** list for the period.

## Settings & fields

None of its own: the counters and the test search only read. The settings that shape what they show are on [[apps-advanced-search-ai]] and [[apps-advanced-search-settings]].

## Business rules

### The engine's counters

| Counter | Counts |
|---|---|
| **AI semantic searches** | Dropdown searches that ran the meaning-based path, and their share of all searches. |
| **Queries mapped to a category** | Share of searches whose words name one of the store's categories. |
| **Typos corrected** | Searches whose words matched nothing as typed but found products thanks to typo tolerance ([[apps-advanced-search-vocabulary]]). |
| **Empty results rescued** | Searches that would have found nothing under **Require all search words to match** and were broadened instead. Only possible with that setting and its fallback on. |

A counter the platform has never recorded for the store shows a dash, not a zero. **What the AI did** lists only the kinds that actually happened in the period. The rail's **Last update** always reads *Not run yet*: the index does not report when it was last written to.

### The test search (Try it)

Type a query, for example *quiet air conditioner for a 20 m² room under 1500*, and the panel shows: a one-line reading of the result (how many products match, how many can be bought now), **Matching** (*Meaning and wording* or *Wording only*), **Fields searched**, a **Category** if the words name one, the word-matching mode, and up to six products with an *In stock* / *Out of stock* dot and a match percentage relative to the best result.

Two limits apply. The test shows results **without pinned products**, and its **Also searched** and **Corrected from** lines are never filled, even though synonyms do shape the results it lists. A test search is not billed and is not recorded as a shopper's search.

## Related

- [[apps-advanced-search]] — hub.
- [[apps-advanced-search-ai]] — semantic search, the field weights and the ranking sliders on the same tab.
- [[apps-advanced-search-settings]] — "all words must match" and its fallback.
- [[apps-advanced-search-vocabulary]] — synonyms and typo tolerance.
- [[apps-advanced-search-pinned]] — pins, which the test search leaves out.
- [[apps-advanced-search-plans]] — which searches are billed.

## Open questions

(None currently outstanding for this page.)
