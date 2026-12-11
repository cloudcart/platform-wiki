---
type: feature
nav_path: "Marketing → Discounts → Storefront display"
route_name: ""
route_path: ""
aliases: ["Discount storefront display", "From/Now pricing", "Discount badge", "Discount label", "Strikethrough price", "Discount banner", "Countdown timer", "Discount popup effect", "Hide discounted price", "MSRP display", "Display effect", "Confetti", "Fireworks", "Per-product attachment regeneration", "Listing engine", "Изобразяване на отстъпки на сайта", "Стара цена нова цена"]
tags: [marketing, discounts, promotions, storefront, ui, listing-engine]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 4
---

# Discount storefront display

> Part of [[marketing-discounts]]. See the hub for the other cross-cutting aspects (lifecycle, eligibility, audit trail, known issues) plus per-type details.

## Purpose

**What the customer sees** when a discount is active (was / now pricing, badge, timers, popup effect) and the per-variant price rows behind it.

## Where to find it

**Sidebar → Marketing → Discounts → Edit form.** Three blocks: **Color settings** (background + text colour), **Discount's amount in label** (its radio is labelled **Show discount amount in label as:**, with **two** choices — As percent / As fixed amount), and **Date range** (timer switches `timer_list` + `timer_details`). These appear only on the **Global** (Flat / Percent / Free shipping) and **Fixed** forms. For the Countdown celebration effect, see [[marketing-discounts-countdown]].

## What the merchant can do here

- Set the badge colours, show its amount as a percent or a fixed amount, and show or hide the countdown on product cards and the product page.
- (Countdown only) Pick the celebration animation — see [[marketing-discounts-countdown]].

## Settings & fields

| Field / Control | Backend key | What it does | Validation |
|-----------------|-------------|--------------|------------|
| **Background color** | `color` | Hex colour of the on-product badge background. | String (hex). |
| **Text color** | `text_color` | Hex colour of the badge text. | String (hex). |
| **Show discount amount in label as:** (block *Discount's amount in label*) | `discount_amount_type_in_label` | **As percent** (`in_percent`) or **As fixed amount** (`in_flat`). Defaults to the discount's own type. | A third value, `dont_change`, is not offered; it is set on the Default Fixed Discount and Container discounts. |
| **Show timer in product listing** | `timer_list` | Countdown on product cards (category, collection, vendor and search pages). | 1 / 0. Disabled until an end date is set. |
| **Show timer in product details page** | `timer_details` | Renders countdown badge on the product detail page. Disabled until an end date is set. | 1 / 0. |
| **Banner position** | `position` | Where a label / banner appears on the product card. | `top-left` / `top-right` / `bottom-left` / `bottom-right`. |
| **Display effect** (Countdown) | `countdown_popup_effect` | The celebration animation type that fires at trigger. | `confetti` / `fireworks` / `school_pride` / null. |

## Business rules

### Per-product attachment regeneration — the listing-engine pipeline

When a no-code Flat or Percent discount or a Fixed discount is **created, edited, or has its target list changed**, the platform regenerates its per-variant rows. These rows are what the storefront reads to render "From X / Now Y" pricing on category and product detail pages. The list switch, bulk status and list delete start no rebuild; when each page follows a switch-off or an end date is on [[discounts-lifecycle]].

The rows are written during the save; listings and smart collections refresh afterwards.

Triggers: a discount saved → rows for its matching products; target list edited → rows recomputed. A product saved from its form, the JSON-API, the Admin GraphQL API (a product create, a variant create, edit or delete, bulk variant and price updates, adjust and round), Google Sheets or an import rebuilds its own no-code Flat / Percent rows from the new price and re-checks its Fixed rows (`save = catalog − fixed`; a catalog price at or below the fixed price **deactivates** the row). A price changed on the **Inventory** screen rebuilds nothing, except a discount aimed at a smart collection, rebuilt whenever that collection re-evaluates. A bulk **Change main category** or **Change vendor** on the products list rebuilds nothing either: until the product or the discount is saved, the product keeps the rows of its old category's or vendor's discount and gets none from the new one.

### Storefront cache invalidation

A page rendered after a discount save shows the new price once the affected products are re-indexed. A discount save does not clear the full-page cache: guests served a full-page copy see it when that copy expires, up to 20 minutes ([[storefront-arch-caching-invalidation]]).

### Strikethrough rules

By default the storefront renders ~~10.00 EUR~~ **8.50 EUR** when a discount is on, with `save = variant.price − fixed_price` on a Fixed discount. The badge / label is rendered separately if `discount_amount_type_in_label` is `in_percent` or `in_flat`.

The **Discount price options** box (show MSRP as the "was" price, hide the discounted price) is not available on standard stores.

### After a price change that rebuilt nothing

Until the product is saved again through one of the paths above, or the discount is saved (rebuilding all its rows), a no-code Percent or Flat discount shows mixed values:

- **Now** price, on the product page and listings: the stored row, worked out from the old price.
- **Was** (struck-through) price: the current price.
- **You save** (*Спестяваш*): current price minus the stored row on the product page; listings show the saving stored with the row.
- The cart takes the percent off the current price, so the charge is right.

### Badge, SALE ribbon and countdown

What the badge shows and in which number format, the separate SALE ribbon, and which discount's countdown a product shows and where are on [[discounts-badge-and-countdown]]. A Countdown discount has no listing or product-page switches: its timer runs at **checkout**, via the countdown popup, and the merchant cannot disable it.

When the countdown popup first shows at checkout, the `countdown_popup_effect` animation fires (`confetti`, `fireworks` or `school_pride`); preview it on the Countdown edit form. See [[marketing-discounts-countdown]].

### Label / Banner — visual only

A Label or Banner only decorates the product card and does not change the price; see [[products-banners-labels]].

### Smart-collection refresh on discount save

Saving a discount also refreshes [[products-smart-collections]] that use it or the **Sale** rule, in the background. A discount starting on a later date joins a Sale collection at 00:05 store time on its first day, and leaves it the day after its last — see [[smart-collection-entity-discount-link]].

## Related

- [[marketing-discounts]] — hub.
- [[discounts-lifecycle]] — status switch and date window.
- [[discounts-audit-trail]] — webhook events.
- [[discounts-known-issues]] — shipping-discount tie-break at checkout.
- [[marketing-discounts-fixed]] — per-variant fixed-price configuration.
- [[marketing-discounts-countdown]] — countdown timer + popup effect picker.
- [[products-banners-labels]] — Label / Banner visual-only discount type.
- [[products-smart-collections]] — "On sale" smart collections refreshed on discount save.
- [[storefront-architecture]] — the read-side architecture (the search index + DB caches).

## Open questions

