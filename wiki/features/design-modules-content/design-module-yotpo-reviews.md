---
type: feature
nav_path: "Design → Static pages → Dynamic page → Page-builder modules → Yotpo reviews"
route_name: admin.pages.builder
route_path: /admin/marketing/pages/builder/{page_id?}
aliases: ["Yotpo reviews module", "Yotpo module", "extra.yotpoReviews", "yotpoReviews", "Yotpo рейтинги", "Yotpo ревюта"]
tags: [design, modules, content, yotpo, reviews, app-dependent]
plan_gates: [storefront_builder]
created: 2026-06-10
updated: 2026-12-11
source_count: 3
---

# Yotpo reviews module (`extra.yotpoReviews`)

> Part of [[design-modules-content]]. See the category page for the other content modules.

## Purpose

The **Yotpo reviews** module surfaces Yotpo's review UI on the storefront — either a site-wide reviews carousel (showing all aggregated reviews from across the store) or a per-product reviews block (showing reviews tied to a single product). It is a thin proxy module — the actual review storage and review-collection workflows live in Yotpo's cloud; this module configures WHERE on the storefront the Yotpo blocks render.

It is a block of the Dynamic page builder. The product page's own Yotpo reviews do not come from this block: every built-in theme's product page has a Yotpo place, where the Yotpo app draws them by itself.

The block is inert until the Yotpo app is installed and the merchant has entered their Yotpo App Key in [[apps-yotpo-settings]].

## Where to find it

Edit a Dynamic page in [[marketing-landing-pages]] and drop the **Yotpo reviews** block from the module palette. The block is offered only while the Yotpo app is installed. The builder is open on plans with the `storefront_builder` feature ([[landing-pages-builder-rules]]).

No built-in theme declares a Yotpo card on the **Design → Modules** screen.

## What the merchant can do here

- Pick **Reviews type** — site-wide reviews carousel OR per-product reviews block.
- For **per-product**, pick the specific product (autocomplete picker).
- Toggle the block on / off.
- Save / Reset / Cancel.

What the merchant CANNOT do here:

- Configure the Yotpo App Key or Secret — those live in [[apps-yotpo-settings]]. Without them the module is a no-op.
- Style the Yotpo review block — Yotpo renders its own iframe-style markup with Yotpo's own styling. CloudCart cannot override.
- Turn off the product-page reviews — those follow the Yotpo app itself ([[apps-yotpo-settings]]).

## Settings & fields

### Block fields

| Field | Type | Restriction | Default | What it controls |
|-------|------|-------------|---------|------------------|
| `enabled` | toggle | `bool` | on | Master on / off. |
| `reviews` | select | `char:1,30` | empty | Mode — `for_site` (site-wide reviews carousel) or `for_product` (one product's reviews). |
| `product_id` | product picker | `char:0,30000` | empty | The product, picked by typing its name; the field shows only with `for_product`. |

## Business rules

### Yotpo app installation is REQUIRED

The module is a no-op unless the Yotpo app is installed. The render code checks the platform code first — if false, the module returns nothing. The builder offers the block only when Yotpo is installed.

### Yotpo App Key is REQUIRED

After installation, the merchant must enter their Yotpo App Key in [[apps-yotpo-settings]]. The render code reads the platform code — without it, the module returns nothing. Yotpo's own JS will not even attempt to load.

### Two render modes — site vs product

When `reviews=for_site`, the module renders Yotpo's site-wide reviews carousel template (`site-reviews`). When `reviews` is anything else and a `product_id` is set, the module renders Yotpo's per-product reviews template (`product-reviews`) for that product. If `product_id` is empty AND `reviews` is not `for_site`, the module renders nothing.

### Per-product mode loads product on render

The render code calls the platform code and passes the formatted product (with price + discounted price) into Yotpo's per-product template. A non-existent product silently renders nothing — there is no error to the merchant.

### Default settings inherit Yotpo app's `active` flag

When the module asks for its default settings, the platform reads the Yotpo app's `active` flag from the platform code — if the app is installed but marked inactive, the module defaults to `enabled=false`.

### Cache invalidation on save / reset

Both **Save** and **Reset** regenerate the per-site cache key; pages rendered afterwards use the new setting, while guests may get a cached page for up to 20 minutes ([[storefront-arch-caching-invalidation]]).

### Reviews data lives in Yotpo's cloud

This module does NOT store reviews. Reviews are submitted to and stored by Yotpo. The module only triggers the Yotpo JS embed that pulls reviews live. For the review-collection emails, review moderation, and review responses, the merchant uses the Yotpo dashboard directly.

## Theme-specific notes

- **Product page.** Every built-in theme's product page has a place for Yotpo (on many themes inside the comments tab): with the Yotpo app enabled, the app shows the product's reviews there without any block.
- **No reviews page.** No theme ships a separate reviews page. For a page listing the store's reviews, build a Dynamic page holding this block in `for_site` mode.
- **Yotpo's UI is iframe-style.** Yotpo's JS injects its own DOM — the theme stylesheet has limited ability to restyle it. Star colours, fonts, and layout come from Yotpo's settings, not the theme.

## Related

- [[design-modules-content]] — hub.
- [[design-modules]] — parent module catalogue.
- [[apps-yotpo-settings]] — Yotpo app settings (App Key / Secret + activation).
- [[apps-yotpot]] — Yotpo app overview (verify exact slug — possible typo in existing wiki).
- [[marketing-landing-pages]] — Dynamic page builder, where the block is placed.

## Open questions

- 📡 **Yotpo app slug consistency.** The existing wiki has both `apps-yotpo-settings.md` and `apps-yotpot.md` — which is canonical. (verify) and possibly consolidate.
- 📡 **Yotpo module instance + page-builder block in the same page.** Whether they coexist cleanly or compete for the same DOM mount point. (verify) by testing.
