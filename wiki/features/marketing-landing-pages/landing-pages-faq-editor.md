---
type: feature
nav_path: "Design → Static pages → FAQ editor"
route_name: admin.pages.edit
route_path: /admin/design/pages/edit/{page_id}
aliases: ["FAQ page", "FAQ editor", "Q&A editor", "Question/answer pairs", "FAQ страница", "Често задавани въпроси"]
tags: [marketing, content, pages, faq, editor]
plan_gates: ["faq_page"]
created: 2026-06-10
updated: 2026-12-11
source_count: 3
---

> Part of [[marketing-landing-pages]]. See the hub for the other aspects (list view, page types, editor, system slots, builder rules, plan gates).

# Landing Pages — FAQ questions-and-answers editor

## Purpose

A page of type `faq` (one of the four types from [[landing-pages-types]]) has no single body field. Its form holds a **Questions and answers** card: a list of question-and-answer pairs, each with its own rich-text answer, that can be added, removed and reordered. The storefront renders them as an accordion ([[page-faq]]).

FAQ pages are plan-gated by the `faq_page` plan feature (see [[landing-pages-plan-gates]]) — lower plans can't pick the FAQ type from the type-picker modal at all.

## Where to find it

Sidebar → **Design** → **FAQ** (opens the add form directly), or **Design** → **Static pages** → **Add page** → pick **FAQ**.

Direct routes:

| Action | Route name | Path |
|--------|------------|------|
| Add FAQ page | `admin.pages.add` | `/admin/design/pages/add/faq` |
| Edit FAQ page | `admin.pages.edit` | `/admin/design/pages/edit/{page_id}` (when the page's type is `faq`) |

## What the merchant can do here

The **Questions and answers** card shows one card per pair, titled **Question 1**, **Question 2** and so on. Per card:

- **Question** — a plain text input.
- **Answer** — a rich-text editor.
- A grip icon (tooltip *Drag to reorder*) at the top right — drag the card to a new position; the numbering follows the new order.
- A trash icon (tooltip *Remove*) — removes the pair. It is disabled while only one pair is left.

Below the list, **Add question** adds an empty pair at the end. A new FAQ page starts with one empty pair.

The rest of the form (Title, Advanced settings with SEO and URL, Status, Open Graph image) is the same as for a Regular page — see [[landing-pages-editor]]. Nothing is stored until the form is saved with **Save changes**.

## Settings & fields

### Per-pair inputs

| Input | Type | Check |
|-------|------|-------|
| Question | Plain text | Required, at most 10 000 000 characters. |
| Answer | Rich text | Required, at most 10 000 000 characters. |

An empty Question or Answer is refused with *"Field is required"*. The limit applies to each field separately. There is no cap on the number of pairs.

### Storage shape

Each pair is stored as its own record attached to the page (the question as its name, the answer as its content), in the order of the list. The page's own content field stays empty for FAQ pages. The storefront reads these records and lays them out as the list of questions and the list of answers ([[page-faq]]).

## Business rules

### Every save replaces the whole list

On every save the existing pairs of the page are deleted and the submitted list is written again, in its new order. Reordering is therefore just a save of the list in the new order. The page's own fields and the pairs are written in one database transaction: a save that fails part way leaves the page and its previous pairs as they were.

### FAQ pages have the SEO and Open Graph fields

Unlike External pages, FAQ pages have the Open Graph image, SEO page title, SEO meta description, URL and Canonical URL. See [[landing-pages-editor]].

## Related

- [[marketing-landing-pages]] — hub.
- [[landing-pages-types]] — the FAQ type card on the **Choose page type** modal.
- [[landing-pages-editor]] — common form fields (Title, URL, Active, Private, etc.).
- [[page-faq]] — how the storefront renders the pairs.
- [[landing-pages-plan-gates]] — the `faq_page` plan-feature access gate.

## Open questions

- 📡 **Translations of FAQ pairs** on stores with the multi-language app. (verify)
