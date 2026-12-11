---
type: storefront-page
route_name: page
route_path: /page/{slug?}
themes_using: [all]
tags: [storefront, cms, static-page]
created: 2026-06-08
updated: 2026-12-11
source_count: 4
---

# Static page (storefront)

## Purpose

Generic CMS page used for any rich-text content the merchant needs: Terms of Service, Privacy Policy, Shipping Policy, About Us, Returns, etc. Slug-based routing makes the URL friendly (`/page/terms`, `/page/about`).

## URL & route

- **Route name:** `page`
- **Path:** `/page/{slug?}` with `where('slug', '(.*)')` — the slug regex accepts any characters, including `/`, so nested-looking paths like `/page/help/shipping` resolve to the same route with `slug = help/shipping`.
- **Middleware:** `uuid_generate`, `subscriber_uuid`, `TSStatistic:page` (analytics tracking).
- **Method:** `GET`.
- **Preview variant:** `/preview/page/{page_id}/{history_id?}` — route name `site.preview.page`, used by the page builder to preview drafts. It needs the builder's `signature` parameter; without it, or with a wrong one, the answer is the store's 404. The signature is derived from the page and version alone, so it **never expires**: anyone holding the link can open that version (even unpublished, or of an inactive page) for as long as the version is kept, with no login. A language prefix or extra parameters on the address do not break it.

## How it loads

1. Route resolves to the request handler.
2. Controller looks up the page by `slug`. If not found → `404`. If found but `active != yes` → also `404`: a 301 redirect set for the address applies first; otherwise the store's own 404 page is shown or, without one, the standard error page with the message *"Page is no longer active"*.
3. The page record has a `type` field. The template branches on it:
   - `type = faq` → includes [[page-faq]] template (`page/faq.tpl`).
   - `type = builder` → delegates to `preview` (renders the MyStore builder output).
   - `type = landing` → returns the page's raw HTML body verbatim (no header/footer wrap) — see [[marketing-landing-pages]].
   - Anything else → renders the body as `{$page->content nofilter}` inside the standard layout.
4. SEO meta and `Open Graph` come from the page record.

## What the customer sees

- Breadcrumb: **Home › <Page name>**. It is part of every theme's static page template, with no switch to turn it off at page, theme or module level.
- On themes that have it (about half of them, including the `knowledge` and `motivation` families), a **left sidebar box** with the links of the **Странично меню - Страници** module (EN *Page menu - Pages*, `navigationLinksPage`); the box shows only the links, not the module's title. Turning that module off (**Design → Modules → Други**) removes the box and the text takes the full width. Regular and FAQ pages only: Dynamic (builder) and External pages, the homepage and category pages never show it. See [[design-module-navigation-links]].
- `<h1>` page name.
- Rich-text body inside `_textbox`.
- When loaded via AJAX or as an iframe (the platform code), the template renders a modal-friendly variant (`_popup _popup-terms`) WITHOUT the header/footer — used by the checkout to pop ToS in an overlay.

## Storefront behaviour

- The page is edited in the admin at Sidebar → **Design** → **Static pages** (`/admin/design/pages`) — see [[marketing-landing-pages]].
- `nofilter` Smarty modifier means all admin-side HTML is output as-is — no escaping.
- Per-page `slug` is unique within the store. Renaming it keeps the old address working for 30 days: it answers a 301 to the new one ([[seo-301-redirects-auto-tracking]]); a rule on [[marketing-seo-301-redirects]] keeps it for longer.
- A form written into a page's HTML body (a Standard page or a Landing page) has no platform handler: its submissions are neither emailed to the store nor kept in the admin, unless the form's own action sends them to an outside service. The store's form that emails the merchant is the one on the Contacts page ([[contacts]]).

## JavaScript behaviour

- No page-specific JS hooks — the template is content-only.
- When opened as an AJAX modal from checkout, the parent page's modal framework handles open/close.

## Customisations available to the merchant

- Page name, slug, body (WYSIWYG), SEO title, SEO description, OG image — all editable per page.
- Active toggle (`yes`/`no`).
- Page `type`:
  - **Standard** — default, rich-text body.
  - **FAQ** — see [[page-faq]].
  - **Builder** — MyStore drag-and-drop page (see [[design]] / [[design-themes]]).
  - **Landing** — raw HTML landing page (see [[marketing-landing-pages]]).
- Private flag for membership-gated pages — see [[private-page]].

## Theme variations

- All Smarty themes use `templates/page/page.tpl` with the same controller contract. Visual differences are limited to typography and breadcrumb styling.
- A Liquid-engine theme, the site's theme engine, renders via a different pipeline — see [[storefront-architecture]].
- Headless storefronts read pages through the [[headless-storefront-api]]: `page` answers null for an inactive page, as this route answers 404, for a page the Membership app made private, and for a page-builder page, which that API never serves because only this storefront can render the builder's layout; `pages` lists none of them. See [[headless-catalogue-reads]]. A signed-in member opens a private page with `Customer.privatePage` ([[headless-account-pages]]).

## Known issues / by-design vs bug

- The `(.*)` slug regex means `/page/anything/at/all` matches; if the merchant intentionally uses slashes in slugs (`help/shipping`), the page resolves but breadcrumbs may not reflect the nesting.
- Inactive pages return `404`, not `200`: the store's own 404 page, or the error page saying *"Page is no longer active"*. A 301 redirect set for the address still applies.
- The AJAX/iframe variant strips header & footer; embedding it inside a non-modal context will look unstyled.

## Related

- [[page-faq]]
- [[private-page]]
- [[marketing-landing-pages]]
- [[design]]
- [[storefront-architecture]]
- [[storefront-known-issues]]

## Open questions

- Confirm the maximum supported slug length and whether unicode slugs are accepted.
