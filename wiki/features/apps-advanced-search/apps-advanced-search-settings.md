---
type: feature
nav_path: "Apps → Aura Search → Settings"
route_name: apps.advanced_search.settings
route_path: /admin/apps/advanced_search/settings
aliases: ["Aura Search settings", "Advanced Search settings", "search engine settings", "searchable fields", "search description", "require all search words to match", "instant search results settings", "autocomplete settings", "highlight matched terms", "search result sorting", "sort dropdown on search page", "property filters on all listings", "recommended settings", "настройки на търсачката", "търсене в описанието", "всички думи да съвпадат"]
tags: [apps, search, settings, autocomplete, ranking]
plan_gates: ["advanced_search"]
created: 2026-06-10
updated: 2026-12-11
source_count: 7
---

> Part of [[apps-advanced-search]]. See the hub for the other aspects (plans, overview, searches, pins, vocabulary, AI, indexing).

Aspect pages:

- [[apps-advanced-search-settings-matching]] — the Matching & AI pane: "all words", semantic search, searchable fields and weights, and why a new install finds only product names.

# Aura Search — the Settings tab

## Purpose

The Settings tab configures how search behaves, what it returns, and how products are shown in the dropdown. It is split into panes chosen from a sub-menu on the left, with a status rail on the right.

## Where to find it

**Apps → Aura Search → Settings** (`/admin/apps/advanced_search/settings`). Each pane has its own address (`?section=matching`, `results`, `autocomplete`, `sorting`, `plan`), so a link can point at one pane.

## What the merchant can do here

Change any field below and save with the bar at the top of the page. The panes are **Basic**, **Matching & AI**, **Results & filters**, **Autocomplete**, **Sorting** and **Plan & usage**.

## Settings & fields

### Basic

A short summary of the most-used controls, plus a live **Preview**:

- **Search engine** (`searchBarEngine`) — **CloudCart**, or Algolia when that app is installed and active; with a *Connected* / *Not active* badge.
- **Word matching** — the two "all words" switches ([[apps-advanced-search-settings-matching]]).
- **AI semantic search** (`aiSemanticSearch`).
- **Product features** — the property-filters switch below.
- **Search results** — a read-only summary with **Edit**, which opens Results & filters.
- **Preview** — type a query to see what shoppers get, using the **saved** settings. Unsaved changes show once saved.

### Matching & AI

The "all words" switches, **AI Semantic Search**, and which product fields are searched with what weight. A new install searches the product name only. Fields, defaults and what "properties" and "description" search are on [[apps-advanced-search-settings-matching]].

### Results & filters

| Field | Default | Limit |
|---|---|---|
| **Show products prices** (`showPrice`) | on | |
| **Show strikethrough (old) price** (`showOldPrice`) | on | shown when prices are on |
| **The number of the products to be displayed** (`limit.products`) | 9 | 0–20 |
| **… categories …** (`limit.categories`) | 5 | 0–20 |
| **… vendors …** (`limit.vendors`) | 5 | 0–20 |
| **Show categories from product results** (`search.categories_from_products`) | off | categories of the matched products, instead of a separate category search |
| **Show vendors from product results** (`search.vendors_from_products`) | off | the same for vendors |
| **Show property filters on all listing pages** (`showPropertiesOnAllListings`) | off | property filters on search, vendor, tag and collection pages, not only on categories |

A limit of **0** hides that block from the dropdown. The instant-results settings apply only while **CloudCart** is the search engine.

### Autocomplete

- **Highlight matched terms in suggestions** (`search.highlight`, on) — marks the typed words in each suggestion.
- **Show product … in suggestions** (`search.display.*`, all on) — description, category, vendor, variants, properties, brand & model. A switch appears only for a field that is searched, or for every field when AI semantic search is on. These control **display only**; matching is set under Matching & AI. Name and image are always shown; price follows **Show products prices**.

### Sorting

- **Show sort dropdown on the search results page** (`search.sort_ui.enabled`, off) — lets shoppers re-order `/search` themselves. A shopper's choice replaces the weights below for that page. The dropdown has a fixed set of its own, not the category sort options: **Relevance** (**По съвпадение**, the default), **Best selling** (**Най-продавани**), **Most viewed** (**Най-разглеждани**), and price and name each ascending and descending (**Подреди по цена**, **Подреди по име**). It has no newest-first option.
- Weights **0–100**, all **0** by default, the same list in the same order as the AI & relevance tab: **Best-selling**, **Most-viewed**, **In-stock quantity**, **In-stock** (hidden when the store already lists sold-out products last), **New products**, **Recently added**, **Discount amount**, **Discount %**, **Product label**, **Sale price** (more expensive first), **Featured**, **Category relevance**. All at 0 = pure relevance order. All are kept on save. How they apply, and when they are skipped, is on [[apps-advanced-search-ai]].
- **Discounts that count for the discount weights** (under **Discount %**, empty = **Any discount**) — limits both discount weights to the chosen discounts. Only product discounts can be picked: no code, container, countdown or order-total condition, and not one for chosen customers only.
- **Labels that count for the label weight** (under **Product label**, empty = **Any label**) — limits the label weight to the chosen labels.
- In both pickers the order is the priority: the first gets the full weight, each next one less. Discounts and labels lift only products whose name matches the search.

### Plan & usage

The plan, packs and monthly count — see [[apps-advanced-search-plans]].

## Business rules

### The rail: System status, Recommended settings, Plan & usage

- **System status** — *Products in the index*, *Categories*, *Vendors*, refreshed every 30 seconds, and the rebuild button ([[apps-advanced-search-indexing]]). The headline reads *The app is turned off* when it is off, *The index is empty* when nothing is indexed, and otherwise *Everything is running normally*.
- **Recommended settings** — a gauge of how many of seven recommended switches are on: AI semantic search, searching categories, features and variants, highlighting, prices in suggestions, and feature filters on all pages. **Review** opens the pane of the first one that is off. Nothing is enforced.
- **Plan & usage** — plan name, searches per month, Used, Left, and a bar.

### Settings not on this tab

Typo tolerance is automatic and not adjustable ([[apps-advanced-search-vocabulary]]). Click tracking is on whenever analytics is on ([[apps-advanced-search-analytics]]).

### A Nitrogen storefront reads the same settings

A headless (Nitrogen) storefront can read **Highlight matched terms in suggestions**, **Show products prices**, **Show strikethrough (old) price**, **Show sort dropdown on the search results page** and whether clicks are tracked, and follow them as the classic storefront does. Whether it does is up to the storefront's code. See [[headless-search]].

## Related

- [[apps-advanced-search]] — hub.
- [[apps-advanced-search-ai]] — semantic search and the ranking sliders in detail.
- [[apps-advanced-search-settings-matching]] — the Matching & AI pane.
- [[apps-advanced-search-vocabulary]] — synonyms, stopwords, typo tolerance.
- [[apps-advanced-search-indexing]] — the engine choice and the rebuild button.
- [[apps-advanced-search-plans]] — the Plan & usage pane.
- [[apps-algolia]] — the alternative engine.
- [[brand-model]] — the brand & model field.

## Open questions

(None currently outstanding for this page.)
