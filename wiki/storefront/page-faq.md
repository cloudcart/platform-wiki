---
type: storefront-page
route_name: page
route_path: /page/{slug}
themes_using: [all]
tags: [storefront, cms, faq, accordion]
created: 2026-06-08
updated: 2026-12-11
source_count: 3
---

# FAQ static page (storefront)

## Purpose

A special render mode of the [[page]] route used when the merchant marks a CMS page as `type = faq`. Renders an accordion of Q&A pairs instead of a single rich-text body.

## URL & route

- **Route name:** `page` (same as the standard static page)
- **Path:** `/page/{slug}` — the FAQ variant is triggered by the page record's `type` field, not by the URL.
- **Middleware:** `uuid_generate`, `subscriber_uuid`, `TSStatistic:page`.
- **Method:** `GET`.

## How it loads

1. The standard the request handler controller resolves the slug to a page record.
2. Inside the theme templates the dispatcher checks `{if $page->type != 'faq'}`; when `type == faq`, it includes `./faq.tpl` instead of rendering the rich-text body.
3. The FAQ template iterates `$page->questions` and `$page->answers` in lockstep (`{foreach $page->questions|default:[] as $idx => $question}` … `{$page->answers[$idx]|default nofilter}`).
4. Heading, breadcrumb, layout chrome, and SEO meta come from the outer `page.tpl` — identical to a normal [[page]].

## What the customer sees

- Breadcrumb: **Home › <FAQ page name>**.
- `<h1>` page name.
- A `<ul>` (class `_faq`) of `<li>` entries. Each entry has:
  - `_faq-title` `<h3>` with the question text.
  - `_faq-text` `<p>` with the answer (rendered `nofilter`, so HTML is allowed in answers).
- Whether the list opens and closes like an accordion depends on the theme (see Theme variations).

## Storefront behaviour

- Each question-and-answer pair is stored as its own record attached to the page ([[landing-pages-faq-editor]]); when the page is shown, these records are laid out as a list of questions and a matching list of answers.
- An empty `$page->questions` array renders an empty `<ul>` — no error notification.
- Like all static pages, an inactive (`active != yes`) FAQ page answers not found (404), with the message `sf.page.err.page_no_longer_active`.

## JavaScript behaviour

- The template itself ships no JS — the open/close interaction is added by theme-level scripts that target the `_faq` block or the `_faq-title` elements.
- Themes that make it an accordion mark it in their own FAQ template (see Theme variations).

## Customisations available to the merchant

- **Create an FAQ page** — Sidebar → Design → Static pages → **Add page** → the **FAQ** card ([[landing-pages-types]]).
- **Add / remove / reorder Q&A entries** — in the FAQ page's editor ([[landing-pages-faq-editor]]); there is no cap on the number of pairs.
- **HTML in answers** — supported (rendered `nofilter`); merchants can embed links, formatting, even small media.
- **Page-level fields** — name, slug, SEO title/description, active toggle, OG image — same as any [[page]].

## Theme variations

- **One open at a time** (an accordion: opening a question closes the open one): amber, gameofdrones, gameofdrones-living, hades, handie, happydreams, jeans, jeans-gameon, properties, properties-shadower, zooland.
- **Own click-to-toggle on each question**: construction, construction-inlabs, themex, virtuoso.
- **Every other theme**, flair and its family included, uses the plain list above: every question with its answer, with no accordion markup of its own.
- No theme's FAQ template marks an item as open in advance.
- Card or list look, animation and colours come from the theme's CSS.

## Known issues / by-design vs bug

- A question and its answer are saved together as one pair, and the editor refuses a pair with either field empty, so the two lists always match.
- HTML in answers is NOT escaped — by design — but means a malformed `<a>` tag could break layout.
- The route shows up in the storefront sitemap the same way as a regular page; nothing about the URL signals "FAQ".

## Related

- [[page]]
- [[private-page]]
- [[marketing-landing-pages]]
- [[storefront-architecture]]

## Open questions

- None at present.
