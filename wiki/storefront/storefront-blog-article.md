---
type: storefront-page
route_name: blog.article.view
route_path: /article/{slug}
themes_using: [all]
tags: [storefront, blog, article, comments]
created: 2026-06-08
updated: 2026-12-11
source_count: 3
---

# Blog article (storefront)

## Purpose

Full page for a single blog article. Renders the cover, body, metadata, tags, related-article sidebar, and (optionally) the comments thread and submission form. Reached from any article card on [[blog-list]] / [[blog-filter]], from the recent-articles sidebar module, from in-content links, or from search engines.

## URL & route

- **Route name:** `blog.article.view`
- **Path:** `/article/{slug}`
- **Middleware:** `uuid_generate`, `subscriber_uuid`.
- **Method:** `GET`.
- **Comment submission:** `POST /blog/article/create-comment/{article_id}` — route name `article.create.comment`.

## How it loads

1. The article is found by its address handle, whether it is published or not, plus its author, tags and parent blog. An address that matches no article gives the storefront's 404; a renamed article's old address redirects to the new one.
2. The parent blog sets the sidebar context; the per-article SEO and schema.org `Article` markup are emitted.
3. If the article is not published (`active` is not `yes`), the page still answers 200 and shows, in place of the article, the notice **Тази статия вече не е активна** / *The article is no longer active* (`sf.widget.blog.article.err.article_no_longer_active`).

## What the customer sees

- Breadcrumb: **Home › Blog › <Blog name> › <Article title>**.
- Cover image (`800x800`, lazy-loaded, orientation class `lazyload-<portrait|landscape>`).
- Publish date in the corner of the cover (or above the title if no image).
- The article title — its heading level depends on the theme (see Theme variations).
- Rich-text body (`{$article->content nofilter}`).
- Comments section when the article allows comments (the platform code):
  - List of approved comments, AJAX-refreshed.
  - Submission form — see below.
- Falls back to the notification `sf.article.warn.comments_disabled` when comments are turned off.
- Right-hand sidebar identical to [[blog-list]] (categories, recent articles, recent comments, tag cloud).
- Breadcrumb microdata.

## Storefront behaviour

- **Comment submission:**
  - Form ID: `#comment-form`, classes `blog-articles-comment-form-js js-form-submit-ajax`.
  - Action: `route('article.create.comment', $article->id)`.
  - Fields: `name` (only when not logged in), `email` (only when not logged in), `comment` (required textarea).
  - Submits via AJAX (no full reload). On success a `cc.blog.article.comment.posted` event fires; the handler resets the form.
  - GDPR/captcha not embedded in the form template by default (verify whether reCAPTCHA is injected at the form-component level on stores that enable it).
- **Schema.org:** `Article` JSON-LD-equivalent microdata is emitted; recommended for SEO and rich snippets.
- **Share buttons:** Many themes inject share buttons (Facebook, Twitter, LinkedIn, Email) via a separate include — verify presence in the active theme.

## JavaScript behaviour

- `js-form-submit-ajax` — generic AJAX form submitter (storefront framework).
- Event `cc.blog.article.comment.posted` — fired after a successful post; the inline `<script>` in `comment_form.tpl` resets the form.
- Comment list is wrapped in `data-ajax-box="{$article->url}"` so a successful post can trigger a partial refresh of the comments block.
- `js-loading` on the submit button shows a spinner while posting.

## Customisations available to the merchant

- **Comments globally / per-article** — toggled via the article record and the blog record (see [[marketing-blog-comment]]).
- **Article cover / SEO title / SEO description / slug** — editable per article in [[marketing-blog-articles]].
- **Tags & category** — assigned per article; drive the related-articles sidebar.
- **Body content** — full WYSIWYG, rendered via `nofilter` so all admin-side HTML is preserved.

## Theme variations

- All themes share the same controller + module contract; the templates differ in markup (typography, image ratios, share buttons) and in the page's headings:
  - **Article title is the H1** — amber, delicious, handie, jeans, jeans-gameon, the Knowledge, Motivation and Summer families, jobs, technoarena, themex, virtuoso; happydreams, properties and properties-shadower (title in the page header).
  - **H1 is the blog heading Блог / Blog (`sf.global.blog.title`), the article title an H2** — the flair family, the echappe family, mdl, patriciarado.
  - **No H1; article title an H2** — construction, construction-inlabs, freshionista, gameofdrones, gameofdrones-living, hades, zooland; **an H3** — bond, motion, one, wonderland.
- No setting changes the heading level; an H1 written into the article body adds to the theme's own.
- Some themes show an author bio block beneath the article (verify per theme).

## Known issues / by-design vs bug

- An unpublished article (`active` not `yes`) answers `200` with the notice *The article is no longer active*, not `404`; only an address that matches no article (deleted, or never existed) gives `404`.
- Anonymous comments require `name` + `email` filled in; logged-in customers skip these fields and inherit the account identity.
- Comments are NOT auto-published — moderation happens in admin under [[marketing-blog-comment]].

## Related

- [[blog-list]]
- [[blog-filter]]
- [[marketing-blog-articles]]
- [[marketing-blog-comment]]
- [[marketing-blog-category]]
- [[marketing-blog-tags]]
- [[storefront-architecture]]

## Open questions

- Confirm whether reCAPTCHA is bound to the comment form on stores with the **apps-google-recaptcha**-style app enabled.
- Verify the share-buttons block — present in all themes or theme-specific?
