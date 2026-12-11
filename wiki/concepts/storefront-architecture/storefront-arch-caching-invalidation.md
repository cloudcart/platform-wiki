---
type: concept
nav_path: "Concept → Storefront architecture → Caching and invalidation"
aliases: ["Storefront caching", "Storefront invalidation", "Full-page cache", "Page cache", "X-Cache", "X-Cache-Expires", "Clear storefront cache", "Compiled Smarty cache", "Theme switch invalidation", "Theme Editor save invalidation", "Custom CSS save invalidation", "CcCache"]
tags: [storefront, cache, invalidation, themes, concepts]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 5
---

> Part of [[storefront-architecture]]. See the hub for related aspects (request lifecycle, theme inheritance, the search index read-side, JS bundles, Smarty plugins, CSS assets).

# Storefront — caching and invalidation

## Definition

Storefront pages can be cached at three layers, each with its own invalidation rules:

1. **The platform's full-page cache** — the finished HTML of the home page, product, category, listing, search, smart-collection (`/selection/...`), tag, vendor, bundle, blog and static / Dynamic pages (plus sitemap and feed), replayed to the next visitor. **Guests: 20 minutes** from the visit that rendered the copy. **Crawlers: a separate copy kept 1–2 days** (a random lifetime per page). Maintenance page: 5 minutes. No save in the admin clears it — the cached copy is served until it expires; the saves differ only in which internal caches they renew (see Contrasts). Every response carries `X-Cache`: `HIT` (served from the cache), `MISS` (rendered and stored now) or `BYPASS` (not cached); a cached page also carries `X-Cache-Expires`, the date and time (ISO 8601) the served copy expires, after which the next visit renders fresh. The store's whole cache, guests and crawlers, is dropped only by the Admin GraphQL `purgeStorefrontCache` mutation ([[admin-graphql-api]]), a logo change made through that API, or CloudCart staff; no admin screen has a clear-cache button.
2. **Per-theme compiled templates** — each (merchant, theme, template) is compiled and cached separately, and is rebuilt automatically the next time a request hits it after the theme author ships a new template file. One merchant's recompile never invalidates another's, so a theme switch on one store leaves other stores' compiled templates untouched.
3. **Browser + intermediate CDN** — driven by the asset URL's `?<last_build>` or `?<stylesheet_version>` query string (see [[storefront-arch-css-assets]]). Asset bytes are served with long-lived `Cache-Control`; cache-busting relies on the URL query string flipping, so the platform cannot purge a visitor's browser cache directly — it can only emit a different URL.

**Per-context cache keying (important).** The storefront full-page cache key is **not** just the URL — it is composed application-side from the **site (tenant)**, the **URL path**, the **query string**, the **customer group** (`cgid.<group_id>`), and the active **geo-zone** (`zone-<geo_zone_id>`, from the store-location cookie). So the *same* URL is cached **separately per customer group and per geo-zone**: a VIP and a retail shopper hitting the same product URL get different cached buckets. This keeps [[customer-group-targeting|group pricing]] and zone-dependent availability correct under the cache.

**Only guests and crawlers are full-page-cached — signed-in customers always render fresh.** Because the key is per customer *group* (`cgid`), not per individual customer, a logged-in customer (and any browser signed in to the store's admin) **bypasses the full-page cache entirely** and gets a freshly rendered page on every request. The reason is leak-avoidance: per-customer content in the HTML (wishlist hearts, the header wishlist, the cart) is *not* part of the key, so a shared group copy would show one shopper's state to another.

**A cached copy carries no visitor's cookies** (since 13.11.2026). The cache neither stores nor replays the cookies a page sets, and every guest served a cached copy gets their own visitor identity.

## Scope

Covered: the three cache layers, what each save renews, and the response headers.

Not covered here:

- The search index read-side queue lag — that's a separate consistency lag, not a cache — see [[storefront-arch-search-read-side]].
- The asset URL emission with `last_build` — see [[storefront-arch-css-assets]].
- the platform edge internals (TLS termination and caching) — see [[platform-rate-limits]].

## Contrasts

- **Cache vs queue lag** — the full-page cache and the search-index queue ([[storefront-arch-search-read-side]]) are two separate lags. The index lag affects product cards and listings; the cache lag affects whole pages and asset URLs.
- **Theme switch vs Theme Editor save** — theme switch is the aggressive cascade: it recompiles the merchant's CSS, regenerates storefront translations, re-seeds the theme's demo landing pages, clears `CcCache`, and bumps `stylesheet_version` (so the browser re-fetches `theme.css`); guests get the new theme once their cached copy expires. Theme Editor save is much lighter: it only recompiles the merchant's `theme.css`, stamps `stylesheet_version`, and clears the `front_theme` per-merchant cache — the theme-author-shipped JS/CSS bundles are left alone and other storefront caches are untouched.
- **Theme Editor save vs Custom CSS/JS save** — a Theme Editor save flips `stylesheet_version`, but the stylesheet address is written into the page HTML, so a guest gets the new file once the cached page expires. A Custom CSS/JS save renews only the internal cache stamp; the code sits inside the cached HTML, so guests see it within 20 minutes. To check a change at once, view the store while signed in to the admin (those visits skip the cache); a private window shows what a guest sees, cached copy included.

## Where it applies

- **Full-page cache** — the page types listed above, for guests and crawlers; never the cart, checkout, account pages or a non-GET request.
- **Compiled Smarty cache** — every (merchant, theme, template) triple, cached per merchant.
- **Browser cache** — every visitor's browser.
- **CDN** (if the merchant fronts the storefront with a CDN) — depends on CDN config.

**Who gets the crawler copy.** A request whose browser identification is on the standard list of search-engine and other crawlers, or comes from the GTmetrix or WebPageTest page-speed services, gets the crawler copy (1–2 days); UptimeRobot checks are never answered from the cache. Every other visitor, a third-party verification service included unless the list knows it, gets the guest copy.

**Response headers.** `X-Cache` and `X-Cache-Expires` are written by the platform's own full-page cache. Storefront pages carry no caching instruction of their own, so they go out with the default `Cache-Control: no-cache, private`: a browser or shared cache may not reuse them without asking again. That header does not describe the platform's full-page cache.

Invalidation triggers:

- Product, price, discount, smart collection, category, vendor, page (including switching it on or off), blog, menu, module or Custom CSS/JS save → a page rendered after the save is built from current data (signed-in customers, a signed-in admin, an uncached page; search-index lag aside). The full-page copy already stored is not cleared: guests served it see the change once it expires (up to 20 minutes), crawlers within 1–2 days.
- `purgeStorefrontCache`, or a logo change through the Admin GraphQL API → the store's whole full-page cache is dropped.
- Theme switch → all-layers cascade.
- Theme Editor save → `stylesheet_version` flip + `front_theme` cache clear.
- Platform deploy → `last_build` flip (asset URLs).

## Related

- [[storefront-architecture]] — hub.
- [[storefront-arch-css-assets]] — `last_build` and `stylesheet_version` cache-busters.
- [[storefront-arch-request-lifecycle]] — where compiled Smarty templates fit in the lifecycle.
- [[storefront-arch-search-read-side]] — the OTHER consistency lag (queue, not cache).
- [[platform-rate-limits]] — the edge in front of the store (the full-page cache itself lives in the platform).
- [[design-themes]] — the theme switch trigger.
- [[design-theme-editor]] — the Theme Editor save trigger.
- [[design-custom-assets]] — the Custom CSS/JS save trigger.
- [[theme-customization-layers]] — the 3-layer customisation stack whose saves invalidate caches differently.

## Open Questions

- **Whether theme switch regenerates translations for all locales or just the current locale** (verify).
- **The exact set of demo landing pages re-seeded on theme switch** — verify by reading the theme-switch routine.
