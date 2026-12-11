---
type: feature
nav_path: "Apps → XML Feed"
route_name: apps.{consumer}.overview / apps.{consumer}.settings / apps.{consumer}.status / apps.{consumer}.mapping (per-consumer routes — {consumer} = facebook, google, skroutz, glami, pazaruvaj, etc.)
route_path: /admin/apps/xml_feed/{consumer} (e.g. /admin/apps/xml_feed/facebook, /admin/apps/xml_feed/google/settings), /admin/apps/xml_feed, /admin/apps/xml_feed/tiktok/status, /admin/apps/xml_feed/tiktok/mapping, /admin/apps/xml_feed/tiktok/frame
aliases: ["XML Feed", "Predefined feed exports", "Price comparison feeds", "Pricerunner feed"]
tags: [apps, exports, xml, feed, marketplace, price-comparison]
plan_gates: []
created: 2026-05-22
updated: 2026-12-11
source_count: 3
---
# XML Feed (predefined marketplace feeds)

## Purpose

**XML Feed** integration — generates **pre-built XML feeds** for major price-comparison sites and marketplaces. Unlike [[apps-xml-feed-generator]] (where the merchant designs custom XML), this app ships ready-made feed formats for the most-common consumers in the merchant's market.

Each pre-built sub-feed targets a specific marketplace's required XML structure. The merchant just activates the relevant ones; the platform generates the feed at a known URL.

## Pre-built sub-feeds

Each predefined consumer has the app key `app.xml_feed.<consumer_name>`.

- **XML**: Google (Merchant Center / Shopping), FaceBook (product catalog for Dynamic Ads), Skroutz (Greece), Glami (fashion — BG/CZ/RO/HU/SK), [[apps-xml-feed-pazaruvaj|Pazaruvaj]] (Bulgaria), Arukereso (Hungary), Compari (compari.hu), ShopMania (Romania), ShopZilla (international), Sravni (Russia), Criteo (dynamic ads), Emag (marketplace), ChannelSight, Trendo (fashion), CloudCart (native format), and [[apps-tiktok-catalog-feed|TikTok]] (TikTok Catalog Manager, part of the TikTok Dynamic Ads app).
- **JSON**: Retargeting (behavioural retargeting), Hotdeals (hotdeals.bg).
- **CSV**: GoogleAdWords (Google Ads dynamic remarketing — also at the vanity URL `/google-adwords.csv`), AdScout, CommerceConnector, ProfitShare (Romania affiliate network), Retargeting (CSV variant, separate from the JSON one).

## Where to find it

Sidebar → Apps → install → **XML Feed**.

## What the merchant can do here

- Start / stop each sub-feed on its Status tab ([[apps-xml-feed-status-tab]]).
- Configure per-sub-feed settings (product filter, category mapping, UTM tags).
- Copy the public feed URL to provide to the consumer (Google Merchant Center, Skroutz dashboard, etc.).

### What the merchant CANNOT do here
- Modify the XML structure of pre-built feeds — they're designed to match the consumer's required schema exactly. For custom XML, use [[apps-xml-feed-generator]].
- Combine multiple consumers in one feed (one feed per consumer).

## Settings & fields

Each sub-feed has its own settings page; activation toggles per sub-feed; no global settings — every consumer is independent. Per-consumer controls:

- **Product filter** — `filter` (`category`, `vendor`, `product`, `tag`, `selection`, or `all`) plus `filter_value`. Scopes the feed to a subset of products.
- **Filter products** (`stock`) — **Include only available products** (`in_stock`, the default) or **All products**. Available means the variant can be sold: stock not tracked, **continue selling** on, an empty quantity, or a quantity that reaches the minimum order. A product listed once is kept while any of its variants is available; on per-variant rows each variant is judged on its own.
- **Hidden products** (`hidden_products`) — **Append hidden products**, off by default.
- **Category mapping** — a per-row mapping tab **only for [[apps-xml-feed-glami|Glami]] and [[apps-xml-feed-shopzilla|ShopZilla]]**: left column = internal CloudCart category path, right column = the consumer's external category. Google, FaceBook and Criteo read the category's Google taxonomy instead (see *Category handling at a glance*). Add / Edit / Delete per row, explicit per category. **Every other feed sends the product's own store category *path*; nothing is excluded for being "unmapped"** (e.g. [[apps-xml-feed-pazaruvaj]]).
- **Consumer-specific toggles** — each template declares its own fields the merchant fills in (e.g., Facebook's pixel and Conversions API token; Google AdWords has none).

**Currency and language** are the store's own; a feed in another language comes from that language's store ([[apps-multilang]]).

## Business rules

### Each sub-feed is independent

Activating Skroutz doesn't activate Glami; each sub-feed has its own settings and Start/Stop state.

### Public feed URL per sub-feed

Each active sub-feed exposes a unique URL the merchant pastes into the consumer's portal (Google Merchant Center "Pull from this URL", Facebook Catalog Feed URL, etc.). The public endpoint is `/{type}_feed/{xml_feed}/{page?}` where `type ∈ {xml, json, csv}`.

**The feed address is public**, so a shopping service can fetch it without signing in. Share it only with the service it is meant for. The same goes for the short address `/google-adwords.csv`.

### Refresh cadence (fixed per consumer)

Each consumer regenerates on a fixed interval the merchant cannot override:
- **Facebook, Google, TikTok**: every **2 hours** (`7200s`).
- **All other consumers** (CloudCart, Pazaruvaj, Sravni, ShopMania, ShopZilla, Compari, Arukereso, Google AdWords, Trendo, Criteo, ChannelSight, Emag, Retargeting, ProfitShare, CommerceConnector, Glami, Skroutz, Hotdeals, AdScout): every **4 hours** (`14400s`).

Only saving the sub-feed's Settings or starting it on the Status tab queues an extra build. A product, price or stock save does not: the change reaches the feed with the next scheduled build.

### Bundles, expired plan, maintenance

- **Bundles** are in every sub-feed except Retargeting. Gift card and wallet products are in none.
- While the store's plan is **Expired**, or the store is in **maintenance**, no build runs and the feed address answers with the store's unavailable page instead of the file. The feed comes back with the store.

### Variant representation (template default + the `parameter_type` setting)

`parameter_type` is CloudCart's own per-feed definition, with no field on any merchant screen. When it is **"main" only**, a feed emits **one item per product**, and the same product id flows into the feed `<id>` and the post-order conversion scripts. Otherwise:

| Feed | Rows |
|---|---|
| TikTok, ChannelSight | One row per variant on **any plan**, with a per-variant id. |
| Pazaruvaj | One row per variant, including options not shown in listings, with the `variants.listing` plan feature, since its conversion id must match the feed id. |
| Emag, Glami, Skroutz, Trendo, Retargeting, CloudCart | One row per product; the template expands the variants, so none is emitted twice. |
| Other feeds (Google, Facebook, …) | One row per product when main-only, as CloudCart defines most of them (verify); otherwise, with `variants.listing`, one row per combination of the options shown in listings, with `item_group_id` binding siblings. |

A one-row-per-product row carries the product's plain name.

### Per-sub-feed plan-gating

Plan-gating is per consumer: one sub-feed may need an upgrade while another is unlocked on the same plan.

### Related to apps-google-shopping

[[apps-google-shopping]] is the OAuth-based direct integration with Google Merchant Center (uploads via API). XML Feed's **Google** sub-feed ([[apps-xml-feed-google]]) is the URL-pull alternative: Merchant Center fetches the file on its own schedule. The **Google AdWords** sub-feed is something else, a CSV for Google Ads dynamic remarketing ([[apps-xml-feed-googleadwords]]).

## Per-consumer pages

Every predefined consumer has its own page. Drill into the one the merchant asks about:

- **Price comparison:** [[apps-xml-feed-pazaruvaj]] (BG), [[apps-xml-feed-arukereso]] (HU), [[apps-xml-feed-compari]] (HU), [[apps-xml-feed-skroutz]] (GR), [[apps-xml-feed-shopmania]] (RO/intl), [[apps-xml-feed-shopzilla]] (intl), [[apps-xml-feed-sravni]] (RU).
- **Fashion:** [[apps-xml-feed-glami]], [[apps-xml-feed-trendo]].
- **"Where to buy":** [[apps-xml-feed-channelsight]], [[apps-xml-feed-commerceconnector]].
- **Shopping / search / ads:** [[apps-xml-feed-google]] (Merchant Center), [[apps-xml-feed-googleadwords]] (Google Ads remarketing), [[apps-xml-feed-facebook]] (Meta catalog + CAPI), [[apps-tiktok-catalog-feed]] (TikTok catalog), [[apps-xml-feed-criteo]] (dynamic ads).
- **Marketplace:** [[apps-xml-feed-emag]].
- **Retargeting / affiliate / deals:** [[apps-xml-feed-retargeting]], [[apps-xml-feed-profitshare]], [[apps-xml-feed-adscout]], [[apps-xml-feed-hotdeals]].
- **Native:** [[apps-xml-feed-cloudcart]].

**Category handling at a glance:** the per-feed category-mapping tab applies ONLY to [[apps-xml-feed-glami|Glami]] and [[apps-xml-feed-shopzilla|ShopZilla]]; [[apps-xml-feed-google|Google]] / [[apps-xml-feed-facebook|FaceBook]] / [[apps-xml-feed-criteo|Criteo]] read the category's Google taxonomy ([[products-categories-taxonomy]]); every other feed sends the store category **path**.

## Related

- [[apps]] — App Store.
- [[apps-xml-feed-generator]] — custom XML for arbitrary consumers.
- [[apps-google-shopping]] — direct OAuth Merchant Center integration (alternative to the Google sub-feed).
- [[apps-facebook-pixel]] — Facebook Pixel + Conversions API (shares the same app key `app.xml_feed.facebook` and the same Settings page as the Facebook product catalog sub-feed).
- [[apps-facebook-pixel-settings]] — Pixel ID / Access Token / Test Event Code / Enable CAPI settings.
- [[apps-facebook-comments]] — Facebook sister integration.
- [[apps-tiktok-shop]] — TikTok marketplace alternative.
- [[products-products]] — feed source.
- [[products-categories]] — category mapping per sub-feed.

## Open questions

_None._
