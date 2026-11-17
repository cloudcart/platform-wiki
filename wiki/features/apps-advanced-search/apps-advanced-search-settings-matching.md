---
type: feature
nav_path: "Apps → Aura Search → Settings"
route_name: apps.advanced_search.settings
route_path: /admin/apps/advanced_search/settings
aliases: ["Aura Search Matching & AI", "searchable fields", "search description", "Search Relevance & Weights", "require all search words to match", "Fall back to broad search when nothing matches all words", "search properties", "search only product name", "търсене в описанието", "всички думи да съвпадат", "полета за търсене"]
tags: [apps, search, settings, matching, relevance]
plan_gates: ["advanced_search"]
created: 2026-11-17
updated: 2026-11-17
source_count: 7
---

> Part of [[apps-advanced-search]], a pane of [[apps-advanced-search-settings]].

# Aura Search — Matching & AI settings

## Purpose

The **Matching & AI** pane of the Settings tab decides which words a search must contain, which product fields are searched and how much each field weighs, and whether matching by meaning is on. It answers *"why does a word from my product description find nothing?"*.

## Where to find it

**Apps → Aura Search → Settings → Matching & AI** (`/admin/apps/advanced_search/settings?section=matching`). Saved with the bar at the top of the page, like the other panes ([[apps-advanced-search-settings]]).

## What the merchant can do here

- Require every word of a multi-word search to match, with an optional fallback to a broad search.
- Switch **AI Semantic Search** on or off.
- Switch each product field on as searchable and set its weight.

## Settings & fields

### Matching & AI

| Field | Default | Notes |
|---|---|---|
| **Require all search words to match** (`search.match_all_words`) | off | Only products containing **every** word of a multi-word search. *"red office chair"* then stops returning red things and chairs in general. Codes, SKUs and barcodes are unaffected. |
| **Fall back to broad search when nothing matches all words** (`search.match_all_words_fallback`) | off | Shown only when the above is on. If no product has every word, the search broadens to any word instead of showing nothing. |
| **AI Semantic Search** (`aiSemanticSearch`) | off | Matching by meaning as well as words ([[apps-advanced-search-ai]]). |
| **Search Relevance & Weights** — a switch per field (`filter.*`) and a weight (`weight.*`) | only **name** on | Fields: product name (always on), description, category name, vendor name, variants, properties, tags, and brand & model when [[brand-model]] is installed. |

**Weights are saved in the range 1–100** (defaults: name 10, description 2, the rest 5), although the pane's help text describes them as 0 to 10. With AI semantic search on, the field switches still govern the word-matching part. Matching by meaning looks at the product as a whole and cannot be limited to fields.

**What "properties" searches.** Each variant carries its product's property pairs as text, *"Material: Cotton"*: the property's name and the value's name, for active properties attached to the product's main category. A value's **Description**, **SEO title** and **SEO description** ([[products-property-values]]) are not in the index, so no search finds words that appear only there. **Description** searches the product's own short description and description (the first 1,000 characters each, without formatting).

## Business rules

### A new install searches the product name only

Out of the box only `filter.name` is on. Description, category, vendor, variants, properties and tags are **not searched** until switched on. That is the usual answer to *"a word from my product description finds nothing"*.

## Related

- [[apps-advanced-search]] — hub.
- [[apps-advanced-search-settings]] — the other panes of the Settings tab.
- [[apps-advanced-search-ai]] — semantic search and the field-weight sliders on the AI & relevance tab.
- [[apps-advanced-search-ai-counters]] — the *Empty results rescued* counter fed by the fallback.
- [[apps-advanced-search-vocabulary]] — synonyms, stopwords, typo tolerance.
- [[products-property-values]] — property values and their texts.
- [[brand-model]] — the brand & model field.

## Open questions

(None currently outstanding for this page.)
