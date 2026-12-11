---
type: concept
nav_path: "Concept → Multichannel & marketplace selling"
route_name: (none)
route_path: (none)
aliases: ["Multichannel selling", "Marketplace selling", "Sell on marketplaces", "Channel sync", "Product feeds", "Platform migration", "Многоканална продажба", "Маркетплейс", "OLX eMAG продажба", "Sell on OLX", "Sell on eMAG", "Google Shopping feed", "TikTok Shop"]
tags: [multichannel, marketplace, channels, feeds, migration, apps, integrations, concepts, hub]
plan_gates: []
created: 2026-06-11
updated: 2026-12-11
source_count: 2
---
# Multichannel & marketplace selling

## Definition

**Multichannel & marketplace selling** is selling the store's catalogue **beyond the merchant's own storefront** — listing products on external marketplaces, pushing product feeds to shopping / ad engines, and migrating an existing store into CloudCart. Each channel is a separate app from the [[apps]] App Store; this page is the map of which app does what and how orders / data flow.

## Scope

- **Marketplaces (listings go out, orders stay there):** [[apps-olx]] (OLX adverts) and [[apps-tiktok-shop]] (TikTok Shop) publish the store's products on the marketplace. A sale made there stays on the marketplace: no order is created in CloudCart.
- **eMAG** ([[apps-emag-sync]]) is a one-way product feed: no eMAG orders come back and eMAG sales do not lower CloudCart stock. **Etsy** ([[apps-etsy]]) is not available.
- **Shopping feeds & ads (advertise only, no order sync):** [[apps-google-shopping]], [[apps-google-dynamic]] (dynamic remarketing), [[apps-tiktok-ads]] — send a product feed so the channel can advertise; the customer still buys on the CloudCart storefront.
- **Generic product feeds:** [[apps-xml-feed-generator]] (build an XML feed to point anywhere), [[apps-xml-sync]] (recurring supplier feed sync).
- **Platform migration (one-time import INTO CloudCart):** [[apps-woocommerce]], [[apps-magento]], [[apps-shopify]].
- **Sync engine:** [[apps-listing-engine]] keeps the storefront search / listing index in step as the catalogue changes.

## Contrasts

- **Marketplace vs feed/ads.** A marketplace app ([[apps-olx]], [[apps-tiktok-shop]]) publishes the product so it is *sold* on the external site, and the order is handled there; eMAG gets a product feed. A feed/ads app ([[apps-google-shopping]], [[apps-tiktok-ads]]) only *advertises*, and the customer buys on the CloudCart storefront.
- **Channel vs migration.** OLX / eMAG / TikTok Shop are *ongoing* channels; the WooCommerce / Magento / Shopify importers are *one-time* migrations into CloudCart (you leave the old platform behind).
- **Generic feed vs marketplace API.** [[apps-xml-feed-generator]] produces a generic feed file; a marketplace app publishes products through that marketplace's own API.

## Where it applies

- Inventory / price kept consistent across channels — see [[inventory-tracking]].
- Orders in CloudCart go through the normal [[order-processing-pipeline]]; ERP and POS apps that exchange orders state their own behaviour on their app pages ([[erp-integrations]]).
- Product-data shape for feeds — see [[products]].

## Related

- [[apps]] — the App Store (install any channel).
- [[import-pipeline]] — the bulk-import mechanism migrations rely on.
- [[erp-integrations]] / [[fulfillment-and-warehouse]] — sibling integration categories.

## Open Questions

- Which marketplaces sync inventory bidirectionally vs one-way (verify per app).
