---
type: feature
nav_path: "Apps → Aura Search → AI & relevance"
route_name: apps.advanced_search.ai
route_path: /admin/apps/advanced_search/ai
aliases: ["AI & relevance", "AI semantic search", "semantic search", "search by meaning", "relevance signals", "ranking signals", "boost in stock products", "Recently added", "Product labels weight", "Discount amount", "search ranking", "test a search", "Match the intent", "working mode", "Typos corrected", "Empty results rescued", "семантично търсене", "търсене по смисъл", "подредба на резултатите", "тествай търсене"]
tags: [apps, search, ai, semantic, ranking, relevance]
plan_gates: ["advanced_search"]
created: 2026-09-23
updated: 2026-11-17
source_count: 8
---

# Aura Search — AI & relevance

> Part of [[apps-advanced-search]]. See the hub for the other aspects (plans, overview, searches, pins, vocabulary, settings, indexing).

Aspect pages:

- [[apps-advanced-search-ai-counters]] — what the engine's counters count, and what the **Try it** test search shows and leaves out.

## Purpose

The AI & relevance tab is where the merchant controls **how a search is understood** (by words, by meaning, or both) and **which products are ranked first** among those it finds. It also shows what the engine did beyond plain word matching, and lets the merchant run a test search.

## Where to find it

**Apps → Aura Search → AI & relevance** (`/admin/apps/advanced_search/ai`). Changes are saved with the bar at the top of the page, like the Settings tab.

## What the merchant can do here

- Switch **AI semantic search** on or off.
- Choose a **Working mode**.
- Move the sliders under **Where the words are matched** and **What pushes a product up**.
- **Try it** — type a query and see how the engine reads it and what it returns.
- Read the engine's counters and the **What the AI did** list for the period.

## Settings & fields

### Where the words are matched

| Slider | Setting | Range, default |
|---|---|---|
| **Match the intent** | `sort.weight.intent_match` | 0–100, **100** — how much meaning counts against wording |
| **Product title** | `weight.name` | 1–100, 10 |
| **Category** | `weight.category_name` | 1–100, 5 |
| **Brand** | `weight.vendor_name` | 1–100, 5 |
| **Product features** | `weight.properties` | 1–100, 5 |
| **Description** | `weight.description` | 1–100, 2 — long text matches easily, so a high weight buries exact title matches |

These weights only count for fields that are switched on as searchable ([[apps-advanced-search-settings]]).

### What pushes a product up

| Slider | Setting | Lifts |
|---|---|---|
| **Sales** | `sort.weight.bestselling` | products with more orders |
| **Popularity** | `sort.weight.views` | products with more views |
| **In-stock quantity** | `sort.weight.quantity` | better-stocked products |
| **In stock** | `sort.weight.availability` | products that can be bought now, above sold-out ones; marked *Recommended* |
| **New products** | `sort.weight.new` | products marked as new |
| **Recently added** | `sort.weight.recency` | the newer the product, the higher |
| **Discount amount** | `sort.weight.save` | a bigger saving in money, among products whose name matches the search |
| **Discount %** | `sort.weight.save_percent` | a bigger percentage off, among products whose name matches the search |
| **Product labels** | `sort.weight.label` | products carrying a label, among products whose name matches the search |
| **Price** | `sort.weight.price` | more expensive products |
| **Promoted** | `sort.weight.manual` | products marked as featured |
| **Category relevance** | `sort.weight.category` | products whose category matches the search |

All run **0–100** and start at **0**. With every one at 0 the results stay in pure relevance order. *"Weights compete with each other — raising one lowers the rest in practice."* The Settings tab's **Sorting** pane shows the same weights in the same order, and is where the labels and discounts that count are chosen ([[apps-advanced-search-settings]]).

## Business rules

### Every slider is kept when saved; the working mode is not

All the sliders on this tab, **Match the intent**, **In stock** and **Recently added** included, are kept by the save bar and used by search. Until 2026-11-04 the save dropped those three, which went back to 100, 0 and 0.

The **Working mode** choice is still not kept: after saving or reloading it shows **Manual**, the default. Nothing depends on it (below).

The *Out-of-stock products rank first* card's **Adjust the signal** button leads to this tab, where **In stock** is the slider that answers it ([[apps-advanced-search-overview]]).

### In stock is hidden when sold-out products already go last

When the store pushes out-of-stock products to the end of listings ([[design-module-product-filters]]), in-stock products already lead. The **In stock** slider is then hidden here and on the Settings tab, and search ignores any value it had.

### Discounts and labels lift only products whose name matches

**Discount amount**, **Discount %** and **Product labels** lift a product only when its name matches the search, so a discounted or labelled product of another kind never jumps above the one searched for. By default any discount or label counts. **Settings → Sorting** can limit them to chosen labels and chosen product discounts, in an order of priority: the first gets the full weight, each next one less ([[apps-advanced-search-settings]]).

A note for questions about early November 2026: from 04.11 to 12.11.2026 a **Recently added** weight above 0 made every search on the store return nothing. Fixed on 12.11.2026.

### Working mode

Three options: **Automatic** (*Aura tunes the weights on its own. Not available yet.* — cannot be selected), **With recommendations** (*Aura suggests, you approve*) and **Manual** (*Full manual control*). Nothing changes weights on its own in any mode; the suggestions a merchant acts on are the Overview's opportunity cards.

### How AI semantic search works alongside words

With **AI semantic search** on, a search is matched two ways at once — by its **words** (with the field weights above) and by its **meaning**. The results are combined, so *running shoes* can also bring back *athletic sneakers*. Switched off, only the words are matched.

Meaning-based matching is **not used**:

- once the shopper narrows the `/search` page with **filters** (category, vendor, price, property…) — by-meaning matching would return the whole filtered set;
- for searches that look like a **code** — SKUs, barcodes, model numbers — which are matched against codes only;
- in the **dropdown after the monthly quota is used up** ([[apps-advanced-search-plans]]). The `/search` page keeps it.

It needs no separate purchase: any active plan includes it.

### How the ranking sliders apply

They reorder results on **search** only, in the dropdown and on the `/search` page — not on category or vendor pages. They are skipped:

- when a **pin list** fires for the search — pins lead, and the rest stay in plain relevance order ([[apps-advanced-search-pinned]]);
- when the shopper picks a sort order themselves (the optional sort dropdown, [[apps-advanced-search-settings]]).

### The engine's counters and the test search

Below the sliders the tab shows the engine's counters (semantic searches, queries mapped to a category, typos corrected, empty results rescued), the **What the AI did** list, and the **Try it** test search. What each counter counts and the limits of the test search are on [[apps-advanced-search-ai-counters]].

## Related

- [[apps-advanced-search]] — hub.
- [[apps-advanced-search-settings]] — searchable fields, "all words", the Sorting pane.
- [[apps-advanced-search-vocabulary]] — synonyms, stopwords, typo tolerance.
- [[apps-advanced-search-pinned]] — pins, which override the ranking sliders.
- [[apps-advanced-search-overview]] — the opportunity cards that send merchants here.
- [[apps-advanced-search-ai-counters]] — the engine's counters and the test search.
- [[apps-listing-engine-embeddings]] — the embedding service behind matching by meaning.

## Open questions

(None currently outstanding for this page.)
