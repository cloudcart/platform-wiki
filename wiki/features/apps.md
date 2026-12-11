---
type: feature
nav_path: "Apps"
route_name: apps.all
route_path: /admin/apps/:all?, /admin/apps
aliases: []
tags: [apps, hub]
plan_gates: []
created: 2026-05-21
updated: 2026-12-11
source_count: 2
---

# Apps

## Purpose

Hub page for the **Apps** area of the CloudCart admin panel. Lists the screens that live under this section.

## Where to find it

Top-level sidebar entry **Apps** (with the grid `fal fa-th` icon). The page URL is `/admin/apps`.

## What the merchant can do here

- Browse the full App Store catalog and filter by **My apps** (installed) vs **All apps** (everything available for the store's country).
- Search apps by name, mapping, description text, or category (search supports Cyrillic-to-Latin substitution — typing `плагин` matches `plagin`).
- Filter by category and toggle a **Recommended** flag.
- View Featured apps in a hero swiper at the top.
- Click any app card to open its Overview / Install / Settings flow.

## Catalog layout and install / uninstall

The screen shows breadcrumbs, a Featured swiper, the search bar and category filter, the **My apps** / **All apps for <Country>** tabs and the app grid. Every card shares one install / uninstall flow: required apps first, **Start N days trial** or **Buy** for a paid app, **Install** for a free one, **Request** for request-only apps, and **Uninstall**.

Aspect pages:

- [[apps-catalog-layout-install-flow]] — the screen's sections top-to-bottom and each step of the per-card install / uninstall flow, with its messages.

## Settings & fields

Not applicable — this is a navigation hub, not a screen with its own settings. (Per-app settings live on each app's Settings sub-page.)

## Business rules

- The Apps sidebar entry shows only to staff with the `apps` permission, with a "New" badge until first opened.
- **Permission gate** — the Apps API endpoints are gated by `hasApiPermission:apps`. A moderator needs the **Apps** (`apps`) permission grant from [[settings-staff]] to list, install, configure, or uninstall apps. Owners always pass. The purchase checkout behind **Buy** / **Start N days trial** has no permission of its own, so a moderator who can open Apps can also pay there. An app's own settings page may need a narrower permission (e.g. `store.shipping` for a shipping app, `reports.analytics_settings` for an analytics app), so a moderator with `apps` alone can browse but may not save a specific app's settings.
- Search text and selected categories stay in the URL (`?search=...`, `?category=cat1,cat2`), so a refresh keeps the filter.
- The Recommended toggle filters to apps where `other.recommend = true`.
- Category filter and search compose with AND — both must match for an app to show.
- The grid is sorted: apps whose name matches the keyword come first, then alphabetical.
- **Apps on the storefront.** Apps that run in the shopper's browser share one script loaded on every storefront page; each adds its part while active: the Google, Meta, TikTok, Glami, Skroutz, Profitshare, Retargeting and TheMarketer tracking apps, live chat, click to call, Aftercare, Fast Order, Google Tags, the GDPR cookie banner, BGN to EUR, Aura Chat and Subscriptions.

## Related

- [[apps-catalog-layout-install-flow]] — the screen's layout and the per-card install / uninstall flow.
- [[erp-integrations]] — directory of ERP / accounting integrations (concept hub).
- [[fulfillment-and-warehouse]] — directory of fulfillment / warehouse / 3PL apps (concept hub).
- [[multichannel-selling]] — sell on marketplaces / feeds / migrate in (concept hub).
- [[b2b-wholesale]] — B2B & wholesale selling (concept hub).
- [[digital-products]] — digital / downloadable products (concept hub).
- [[food-restaurant-grocery]] — food / restaurant / grocery (concept hub).
- [[import-pipeline]] — the bulk-import mechanism behind the CSV / XML / JSON import apps (concept hub).
- [[shipping-provider-mechanism]] — the courier-integration mechanism behind the shipping / courier apps (concept hub).
- [[payment-provider-mechanism]] — the payment-integration mechanism behind the payment apps (concept hub).
- [[invoicing-and-accounting]] — the accounting-integration mechanism behind Szamlazz / SmartBill / FGO / Profisc (concept hub).
- [[multi-language]] — the translation mechanism behind the Multilang app (concept hub).
- [[apps-advanced-search]] — **Aura Search** (internal name Advanced Search): the paid storefront search app.
- [[apps-aura-chat]] — **Aura Chat**: the AI sales and support assistant in a storefront chat window, run on prepaid credit.
- [[apps-nekorekten]] — **Nekorekten**: checks cash-on-delivery buyers against nekorekten.com, flags the order and can withhold cash on delivery at checkout.
- [[apps-bulk-print]] — **Bulk print**: order slips, waybill generation and A6 / A4 labels for many orders at once, as a mode inside Orders; free app with paid daily packs.
- [[apps-image-health]] — **Image Health**: checks and scores product images for quality and Google / Meta rules; free score and details for the 50 best sellers, a flat scan plan or AI packs for the rest.
- [[apps-mydata]] — **myDATA (Greece)**: sends invoices and credit notes to AADE.
- [[apps-wolt]] — **Wolt Drive**: same-day courier delivery.
- [[apps-garan-label]] — **GARAN Label**: the official EU durability-guarantee label.
- [[apps-gift-card]] — **Gift Card** (`Подаръчен ваучер`): sell gift cards whose codes redeem into the customer's [[virtual-wallet|Virtual Wallet]].
- [[apps-loyalty]] — **Loyalty Program** (`Лоялна програма`): points on orders that turn into Virtual Wallet money after the return period; Levels and Campaigns add-ons.
- [[apps-social-feed]] — **Social Feed**: the store's latest Instagram, Facebook and TikTok posts in a storefront section or a page-builder block.
- [[apps-aftercare]]
- [[apps-algolia]]
- [[apps-algolia-settings]]
- [[apps-also]]
- [[apps-barsy]]
- [[apps-bgn2eur]]
- [[apps-blog-csv-import]]
- [[apps-bumpcart]]
- [[apps-bumpcart-settings]]
- [[apps-cart-rules]]
- [[apps-cart-rules-rules]]
- [[apps-click-to-call]]
- [[apps-cloudio-details]]
- [[apps-cloudio-history]]
- [[apps-cloudio-overview]]
- [[apps-cloudio-settings]]
- [[apps-colibri]]
- [[apps-csv-import]]
- [[apps-datalayer]]
- [[apps-deprecated]]
- [[apps-dexpress]]
- [[apps-disqus-comments]]
- [[apps-domain-redirect]]
- [[apps-domain-redirect-settings]]
- [[apps-drop-shipping]]
- [[apps-e-store-content]]
- [[apps-e-store-content-settings]]
- [[apps-elslogistic]]
- [[apps-emag-sync]]
- [[apps-etsy]]
- [[apps-evropat]]
- [[apps-facebook-comments]]
- [[apps-facebook-comments-settings]]
- [[apps-fast-order]]
- [[apps-fast-order-settings]]
- [[apps-fedex]]
- [[apps-fgo]]
- [[apps-fgo-settings]]
- [[apps-finaleinventory]]
- [[apps-flix-facts]]
- [[apps-flix-facts-settings]]
- [[apps-frisbo]]
- [[apps-frisbo-orders]]
- [[apps-frisbo-settings]]
- [[apps-gdpr-acceptance]]
- [[apps-gdpr-address]]
- [[apps-gdpr-cookies]]
- [[apps-gdpr-overview]]
- [[apps-gdpr-policy]]
- [[apps-gdpr-requests]]
- [[apps-gdpr-settings]]
- [[apps-gensoft]]
- [[apps-glovo]]
- [[apps-google-analytics]]
- [[apps-google-analytics-settings]]
- [[apps-google-connect]]
- [[apps-google-dynamic]]
- [[apps-google-dynamic-settings]]
- [[apps-google-search-console]]
- [[apps-google-search-console-settings]]
- [[apps-google-sheets]]
- [[apps-google-sheets-settings]]
- [[apps-google-sheets-tasks]]
- [[apps-google-shopping]]
- [[apps-google-shopping-attributes]]
- [[apps-google-shopping-products]]
- [[apps-google-shopping-settings]]
- [[apps-google-shopping-status]]
- [[apps-google-tags]]
- [[apps-google-tags-settings]]
- [[apps-google-workspace]]
- [[apps-grocery-store-overview-new]]
- [[apps-grocery-store-settings]]
- [[apps-imos3d]]
- [[apps-imos3d-settings]]
- [[apps-it4profit]]
- [[apps-json-import]]
- [[apps-lets-encrypt]]
- [[apps-listing-engine]]
- [[apps-live-chat]]
- [[apps-live-chat-settings]]
- [[apps-load-bee]]
- [[apps-load-bee-settings]]
- [[apps-magento]]
- [[apps-mailchimp]]
- [[apps-mailchimp-settings]]
- [[apps-mikmik]]
- [[apps-mpl]]
- [[apps-multilang]]
- [[apps-multilang-create-step]]
- [[apps-multilang-products]]
- [[apps-multilang-progress]]
- [[apps-multilang-settings]]
- [[apps-multilang-stores]]
- [[apps-n18-audit]]
- [[apps-n18-audit-settings]]
- [[apps-ntclogistics]]
- [[apps-olx]]
- [[apps-olx-adverts]]
- [[apps-olx-configuration]]
- [[apps-olx-history]]
- [[apps-olx-parameters]]
- [[apps-olx-parameters-values]]
- [[apps-olx-products]]
- [[apps-olx-settings]]
- [[apps-pick-and-pack]]
- [[apps-pick-and-pack-settings]]
- [[apps-pigeonexpress]]
- [[apps-private-store]]
- [[apps-private-store-settings]]
- [[apps-product-review]]
- [[apps-profisc]]
- [[apps-profisc-settings]]
- [[apps-request]]
- [[apps-rkeeper]]
- [[apps-seo-spinner]]
- [[apps-seo-spinner-settings]]
- [[apps-shipping-hours]]
- [[apps-shipping-hours-settings]]
- [[apps-shipping-hours-shipping-list]]
- [[apps-shopify]]
- [[apps-size-chart]]
- [[apps-size-chart-conditions]]
- [[apps-smart-bill]]
- [[apps-smart-bill-settings]]
- [[apps-smtp]]
- [[apps-smtp-settings]]
- [[apps-store-locations]]
- [[apps-store-locations-settings]]
- [[apps-stores]]
- [[apps-stores-settings]]
- [[apps-stores-sync]]
- [[apps-stores-sync-settings]]
- [[apps-subscriptions]]
- [[apps-suppliers]]
- [[apps-suppliers-overview]]
- [[apps-suppliers-supplier-products]]
- [[apps-szamlazz]]
- [[apps-szamlazz-orders-credit-note]]
- [[apps-szamlazz-orders-invoice]]
- [[apps-szamlazz-orders-receipt]]
- [[apps-szamlazz-settings]]
- [[apps-tcscourier]]
- [[apps-the-marketer]]
- [[apps-tiktok-ads]]
- [[apps-tiktok-ads-settings]]
- [[apps-tiktok-pixel]]
- [[apps-tiktok-pixel-settings]]
- [[apps-tiktok-shop]]
- [[apps-tiktok-shop-products]]
- [[apps-tiktok-shop-settings]]
- [[apps-ultracep]]
- [[apps-universum]]
- [[apps-up-cross-sell]]
- [[apps-vali-computers]]
- [[apps-versus-erp]]
- [[apps-video-slider-widget]]
- [[apps-woocommerce]]
- [[apps-xml-feed-generator]]
- [[apps-xml-feed-generator-features]]
- [[apps-xml-import-features]]
- [[apps-xml-import-overview]]
- [[apps-xml-import-settings]]
- [[apps-xml-import-status]]
- [[apps-xml-import-step2]]
- [[apps-xml-import-step3]]
- [[apps-xml-sync-features]]
- [[apps-xml-sync-overview]]
- [[apps-xml-sync-settings]]
- [[apps-xml-sync-status]]
- [[apps-xml-sync-step2]]
- [[apps-xml-sync-step3]]
- [[apps-yotpo-settings]]
- [[apps-yotpot]]
- [[apps-zeron]]
- [[apps-zopim]]
- [[apps-zopim-settings]]

- [[apps-ad-scout]]
- [[apps-brands-distribution]]
- [[apps-workflow]]

## Open questions

(none)
