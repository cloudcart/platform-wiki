---
type: feature
nav_path: "Marketing → Seo → 301 Redirects → Middleware & cache"
route_name: seo-301-redirects
route_path: /admin/marketing/seo/301-redirects
aliases: ["When does a 301 redirect fire", "Redirect skip conditions", "Indexable routes for redirects", "301 overrides live page", "Redirect on 404 fallback", "301 rule not firing", "Redirect PDF URL", "Кога сработва 301 пренасочване", "Пренасочването не работи"]
tags: [marketing, seo, redirects, middleware, precedence, storefront]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 5
---

> Part of [[seo-301-redirects-middleware]], in the [[marketing-seo-301-redirects]] cluster. The middleware page covers the `has_301_redirects` setting, the 24-hour cache and bulk delete; this page covers when a rule fires and what it wins over.

# 301 Redirects — when a rule fires (skip conditions & precedence)

## Purpose

When the storefront runs the redirect lookup at all, and what a matching rule wins over: the four skip conditions, the indexable-route list, why a rule **overrides a live page** on those routes, the second activation path on a 404, and the requests (AJAX, physical files) that never reach the lookup. This is the page for *"my 301 rule doesn't fire"* tickets.

## Where to find it

The redirect middleware runs invisibly in front of every storefront request — no merchant UI. Rules themselves are managed on [[marketing-seo-301-redirects]].

## What the merchant can do here

- Point a rule at any indexable storefront path, including a live page, and expect it to redirect before that page renders.
- Catch a path that no longer exists with a rule (the 404 fallback).
- Not redirect from non-indexable pages (cart, checkout, account, search, …), AJAX requests or physical files with a 301 rule.

## Settings & fields

No fields of its own. The lookup depends on the `has_301_redirects` site setting and the `redirects301` cache documented on [[seo-301-redirects-middleware]], and on the rule's `old_url` (see [[seo-301-redirects-wildcards]]).

## Business rules

### The redirect middleware skips the lookup when ANY of:

The middleware sits in front of storefront requests. It SKIPS the redirect lookup when any of these conditions is true:

1. **The current request is not a storefront request.** Admin / API routes never hit the redirect middleware.
2. **The request is AJAX.** XHR requests get their natural response (404 for missing endpoints, 200 for found, etc.) — no 301 substitution.
3. **The current route is not one of the "indexable" routes.** The full list:
   ```
   site.home, selection, site.showcase, site.vendors, site.vendor.view,
   site.tag, category.view, category.list, blog.list, blog.view,
   blog.article.view, page, site.preview.page, bundles.list.list,
   bundles.list.category, product.view, products.list, contacts
   ```
   Other routes — checkout, account, search, etc. — never trigger a redirect lookup. This is by design: a 301 from `/checkout` makes no SEO sense.
4. **The store has zero redirects** (`setting('has_301_redirects')` is `false`).

This means redirect lookups don't hammer the DB on every page load — they only run when (a) the store has at least one redirect, AND (b) the requested route is one where a 301 redirect would make sense.

### A matching rule OVERRIDES a live page — it is NOT a 404-only fallback

This is the load-bearing precedence fact. The redirect middleware sits in the **`storefront` route-middleware group**, so it runs **before the page controller renders** and **returns the 301 immediately on a rule match** — it does not wait for the page to fail. So when an **indexable** route resolves to a **live, HTTP-200 page** (the home page, `/blog`, a live category, a live product / vendor / page, contacts, …) **and** a rule's `old_url` matches the requested URI, the **301 fires and pre-empts that live page**. A manual rule on `/blog` therefore *does* redirect away from the working blog page — the manual 301 manager is **not** consulted "only when the path would otherwise 404".

There is a **second activation path** for genuinely missing paths: the storefront's exception handler runs the same redirect lookup **on a 404**. On a 404 there is no resolved route, so the indexable-route gate is bypassed and the lookup runs for **any** non-existent path (not just the indexable list). So a manual rule catches a path that resolves to nothing, too.

Net precedence:

- **Indexable route → live 200 page:** a matching rule **overrides** the page (301 before render).
- **Any path → 404 (no route):** a matching rule fires as a **fallback** via the exception handler.
- **Non-indexable route → live page** (cart, checkout, account, search, …): the middleware **skips**, and since the page isn't a 404 the handler fallback doesn't apply either — so a manual rule on these paths **never fires**. This is the one place a rule is silently ignored.

So for a *"my 301 rule on a live page (e.g. `/blog`) doesn't fire"* ticket, the cause is **not** "rules can't override live pages" (they can, on indexable routes) — look instead at: `has_301_redirects` actually on, the `old_url` matching the exact requested URI (trailing slash / query string / encoding / `*`-wildcard — see [[seo-301-redirects-wildcards]]), and whether the source path is a **non-indexable** route. The 24-hour cache is **not** a cause, because every CRUD flushes the `redirects301` tag (see [[seo-301-redirects-middleware]]). This differs from the auto-tracked URL-handle history ([[seo-301-redirects-auto-tracking]]), which is fallback-on-404 only.

### The primary-domain 301 comes first

A request on a domain that is not the store's primary domain (or on the wrong scheme) is answered with a 301 to the same path and query string on the primary domain before any rule is looked up ([[settings-domains-primary]]). The rules on [[marketing-seo-301-redirects]] are then checked on the request that arrives at the primary domain. So an old-domain address whose path has a rule takes two hops: old domain → same path on the primary domain → the rule's target.

### Physical files bypass the middleware

URLs to physical files served directly by the web server (`.pdf`, `.jpg`, `.css`, `.js`) bypass the application framework routing layer entirely — the redirect middleware never runs for them. A merchant who wants to redirect an old PDF URL has to do it at the host / infrastructure layer — CloudCart staff configure web-server / edge rules; there is no merchant-facing native rule for physical-file URLs (and [[apps-domain-redirect]] is *not* it — it is own-stores geo-routing, see the whole-domain boundary on [[seo-301-redirects-types]]).

### AJAX requests bypass the middleware

The AJAX skip means XHR requests to a redirected URL get the natural response (404 for missing) — not a 301. This is correct behaviour for fetch / the request validator flows, where the client expects a JSON or HTML payload, not a redirect.

## Related

- [[seo-301-redirects-middleware]] — parent page: `has_301_redirects`, the `redirects301` cache, bulk delete, CDN caveats.
- [[marketing-seo-301-redirects]] — cluster hub.
- [[seo-301-redirects-wildcards]] — how `old_url` is matched against the requested URI.
- [[seo-301-redirects-auto-tracking]] — the URL-handle history, which is fallback-on-404 only.
- [[seo-301-redirects-types]] — the whole-domain boundary.
- [[apps-domain-redirect]] — own-stores geo-routing, not a physical-file redirect.
- [[storefront-architecture]] — the broader storefront request pipeline.

## Open questions

None.
