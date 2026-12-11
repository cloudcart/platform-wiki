---
type: concept
nav_path: "Concept → Headless storefronts → Listing filters and offers → Offers: marketingFilters and anyOf"
aliases: ["marketingFilters", "MarketingFilterGroup", "anyOf", "smartFacetCounts", "Offers page", "Promotions page", "Filter by label", "Filter by banner", "Filter by discount campaign", "Filter by tag", "Филтър по етикет", "Филтър по банер", "Филтър по отстъпка", "Страница Оферти", "Страница Промоции"]
tags: [nitrogen, headless, storefront-api, filters, labels, banners, discounts, tags, concepts]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 16
---

> Part of [[headless-storefront]], an aspect of [[headless-listing-filters]]. How a Nitrogen storefront counts the merchant's labels, banners, discount campaigns and tags, and combines them as "any of" for an "Offers" or "Promotions" page.

# Headless — listing offers: marketingFilters and anyOf

## Definition

`marketingFilters` answers, as filter groups with counts, which of the merchant's own labels, banners and campaigns (and named tags) a listing's products carry; `anyOf` lists the products matching at least one of them. Together they build an "Offers" or "Promotions" page from the API alone.

## Scope

Covered: `marketingFilters`, `anyOf`, and how counts behave while values are ticked (`smartFacetCounts`).

Not covered: the full list of listing filters and a store on the older listing engine — see [[headless-listing-filters]]; the sidebar's own facets and categories with products — see [[headless-listing-filters-facets-categories]].

## Contrasts

- **Inside vs outside `anyOf`** — a label, banner or campaign inside `anyOf` adds its products; sent as a filter of its own it narrows the list and every count.
- **`marketingFilters` vs `filters`** — `filters` are the merchant's sidebar groups; `marketingFilters` are labels, banners, campaigns and the tags a storefront names ([[headless-listing-filters]]).

## Where it applies

### The merchant's offers: `marketingFilters`

`marketingFilters`, on a listing and on search results, answers which of the merchant's labels, banners and campaigns its products carry, as filter groups. Each value has the number of products behind it and an `input`, the filter that lists them. Asked on an unfiltered `products`, it answers for the whole store.

| Group | Id | Name, in the store's language | Value's filter | Made in |
|---|---|---|---|---|
| `LABEL` | `filter.v.label` | Продуктови етикети / Products labels | `productLabel` | [[products-banners-labels]] |
| `BANNER` | `filter.v.banner` | Продуктови етикети - банер / Products banners | `productBanner` | [[products-banners-labels]] |
| `CAMPAIGN` | `filter.v.campaign` | Отстъпки / Discounts | `productDiscount` | [[marketing-discounts]] |
| `TAG` | `filter.v.tag` | Тагове / Tags | `tag` | [[products-tags]] |

- A group appears only when the listing holds something of its kind: a store with no banners answers without that group.
- Values carry the merchant's own names, most products first, then alphabetically, up to 200 a group. A label carries its colour, a banner its image.
- A label, banner or campaign deleted in the admin is left out, even while products still carry it.
- **Tags are counted only when named.** A store's tags are too many to list, so `tags:` names up to 100, by text or handle. The group answers those the listing holds, under the store's spelling. `TAG` without `tags` is refused (*"TAG counts the tags `tags` names: send them with it."*), and so are more than 100 (*"At most 100 tags can be sent."*).
- **Tags need the `read_product_tags` scope.** Without it the `TAG` group answers no tag and a `tag` filter lists nothing, each with one `ACCESS_DENIED` error. A new storefront has the scope for its private token only ([[headless-storefront-api-scopes]]).
- `groups:` counts only the groups asked for, in the order labels, banners, campaigns, tags. An empty list answers nothing. Left out, it answers the three groups and any tags named.
- It costs one request to the listing engine, and only when asked for.

### Combining offers with "any of": `anyOf`

`anyOf` lists the products with at least one of its filters, while the other filters still narrow. A storefront's "Offers" group, where each ticked campaign, banner, label or tag adds its products instead of narrowing the list, sends the ticked values in one `anyOf`. Next to a brand filter, an `anyOf` of a campaign and a label lists that brand's products that are in the campaign or carry the label, each once.

- Each filter inside names `productLabel`, `productBanner`, `productDiscount` or `tag`. A filter naming two of them asks for both.
- Anything else inside is refused: *"anyOf takes only productLabel, productBanner, productDiscount and tag; its filter N names …"*. So is a filter naming none of the four (*"Each filter in anyOf names productLabel, productBanner, productDiscount or tag; its filter N names none."*), and an `anyOf` inside an `anyOf`.
- Several `anyOf` narrow each other. An empty one restricts nothing.
- Its filters count towards the cap of 100 filters a call.
- `totalCount`, `filters` and the cursors are of the products it lists.

### Counts while values are ticked

`smartFacetCounts`, on by default, counts as a sidebar does: each value shows how many products it would list on its own.

- **On:** `marketingFilters` counts each label, banner, campaign and tag as if `anyOf` were not there. The listing's own `tag` filters are left out of the tags' counts too, so ticking a tag leaves the other tags' counts as they were, while the other groups count under it.
- **Off:** every count is under every filter, `anyOf` included.

A label, banner or campaign sent as a filter of its own, outside `anyOf`, narrows every count. An "Offers" group that should keep its counts uses `anyOf`.

## Related

- [[headless-storefront]] — hub.
- [[headless-listing-filters]] — every listing filter, how filters combine, the older listing engine.
- [[headless-listing-filters-facets-categories]] — the sidebar's facets and categories with products.
- [[headless-storefront-limits]] — the 100-entry caps.
- [[products-banners-labels]] — where labels and banners are made.
- [[marketing-discounts]] — discount campaigns.
- [[products-tags]] — tags.

## Open Questions

None.
