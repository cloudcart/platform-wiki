---
type: feature
nav_path: "Design → Static pages → Dynamic page → Page-builder modules → Store locations"
route_name: admin.pages.builder
route_path: /admin/marketing/pages/builder/{page_id?}
aliases: ["Choice of delivery location", "Избор на локация за доставка", "Store locations block", "Delivery location picker block", "Модул локации"]
tags: [design, modules, page-builder, store-locations, marketing]
plan_gates: [storefront_builder]
created: 2026-06-10
updated: 2026-12-11
source_count: 3
---

# Store locations block (`store_locations`)

> Part of [[design-modules-page-builder]]. See the category page for the other page-builder modules.

## Purpose

The **Store locations** block, named **Choice of delivery location** (*Избор на локация за доставка*), puts the delivery-address picker of the [[apps-store-locations]] app on a Dynamic page. The shopper enters a delivery address; the store matches it to one of the app's geo zones and from then on shows the stock and catalogue of the location serving that zone. It is the page a store sends shoppers to before they browse ([[apps-store-locations-storefront]]). It does not list physical shops: a list of shops with addresses and opening hours is the Local Pickup app's public stores page ([[apps-stores]]).

## Where to find it

Open a Dynamic page in [[marketing-landing-pages]] → in a column click **+ Add new widget** (*+ Добави нов модул*) → pick **Choice of delivery location** from the block picker. The block is offered only when the Store Locations app is installed.

## What the merchant can do here

- Set a **Location selection title** (*Заглавие за избор на локация*) shown above the form.
- Pick an icon, when the theme supports icons on page-builder blocks.
- Switch the block on or off.

## Settings & fields

| Field | Default | Notes |
|-------|---------|-------|
| `enabled` | on | Master on/off. |
| `title` | empty | Heading above the form, up to 100 characters. |
| `icon` | empty | Theme icon, when the theme supports it. |

Save, history and publishing are the page builder's ([[marketing-landing-pages]]).

## Business rules

### What the shopper does

The block shows an address form (country, city and street, with Google address suggestions when the store has a Maps key, and an e-mail field for a guest where the store asks for one). On submit the address is matched to the app's geo zones. A match is remembered in the shopper's browser (the `store_location` cookie, for the period set in the app) and the shopper is sent back to the page they came from; the store then shows the stock of the location serving that zone ([[apps-store-locations-storefront]]).

### The app's settings decide when it is needed

Whether shoppers must pick a location before browsing, and which page they are sent to for it, are settings of the app ([[apps-store-locations-settings]]); this block is the form placed on that page.

### Languages

The title is one text per block. With the Multilang app each language is a sister store with its own pages, edited in that sister's admin ([[multi-language-sister-site-model]]).

## Related

- [[design-modules-page-builder]] — hub.
- [[apps-store-locations]] — Store Locations app (gates this block; locations and zones).
- [[apps-store-locations-storefront]] — the location cookie and the address picker on the storefront.
- [[apps-stores]] — Local Pickup: the physical shops list with addresses and hours.
- [[marketing-landing-pages]] — Dynamic pages — the surface this module appears in.

## Open questions

None.
