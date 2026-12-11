---
type: feature
nav_path: "Marketing → Discounts → Lifecycle"
route_name: ""
route_path: ""
aliases: ["Discount lifecycle", "Discount scheduling", "Discount start date", "Discount end date", "No expiration", "Auto-disable expired discounts", "Discount status toggle", "Жизнен цикъл на отстъпки", "Активиране на отстъпка", "Изтичане на отстъпка"]
tags: [marketing, discounts, promotions, lifecycle, scheduling]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 4
---

# Discount lifecycle, scheduling & activation

> Part of [[marketing-discounts]]. See the hub for the other cross-cutting aspects (eligibility, tax/VAT, storefront display, audit trail, known issues) plus per-type details.

## Purpose

This aspect covers **when** a discount can fire: its `active` flag, its `date_start` / `date_end` window, the **"No expiration"** toggle, and the **hourly sweep** that disables expired discounts, all for **every** discount type.

## Where to find it

**Sidebar → Marketing → Discounts → row toggle / Edit form → Date range block.** The activation switch is the per-row toggle on the list (`/admin/marketing/discounts`). The date window is set in the form's **Date range** block.

## What the merchant can do here

- Schedule a start and an end date, or run it open-ended with **"No expiration"**.
- Switch it on or off from the row switch or the bulk action bar.
- Show the end-date countdown on product cards and the product page ([[discounts-badge-and-countdown]]).

## Settings & fields

| Field / Control | Backend key | What it does | Validation |
|-----------------|-------------|--------------|------------|
| **Discount status** | `active` | `yes` = fires when in window. `no` = skipped even if in window. | `yes` / `no`. |
| **Start date** | `date_start` | When the discount begins applying. | Required. |
| **End date** | `date_end` | When the discount stops applying. Nullable. | Cannot be before `date_start`. Asked for unless **No expiration** is on. Past dates and today save. |
| **No expiration** | (toggle) | Wipes `date_end` and clears any date-end errors. | — |
| **Show timer in product listing** | `timer_list` | Countdown on product cards. Global (Flat, Percent, Free shipping) and Fixed forms only ([[discounts-badge-and-countdown]]). | 1 / 0. Disabled until an end date is set. |
| **Show timer in product details page** | `timer_details` | Countdown on the product page. Same forms. | 1 / 0. Disabled until an end date is set. |

## Business rules

### "Active for evaluation" — four-part gate

A discount is considered active at checkout when **ALL** of these hold:

- `active = 'yes'`.
- `date_start <= today` (in store timezone).
- `date_end IS NULL OR date_end >= today` (in store timezone).
- `max_uses IS NULL OR max_uses > uses` — strictly greater. A discount with `max_uses = 100` is still active at `uses = 99` and flips inactive when `uses = 100`. See [[discounts-eligibility]] for the per-customer cap counterpart.

Failing any one of these makes the discount invisible to the checkout lookup.

### Auto-disable on expiry — hourly background sweep

A platform-wide job runs **every 3 600 seconds (60 minutes)** and **toggles `active = no`** on an expired discount at the first run after 00:00 UTC on the day after its `date_end`. Skipped for plan-expired stores. Nothing ends a discount when a product runs out of stock: only the end date, the uses limit or switching it off.

### Status switch — immediate

The switch in the Discounts list, the bulk action, the edit form and GraphQL take effect immediately, any number of times. The list switch is greyed out on system-created discounts such as the Default Fixed Discount ([[discounts-products-business-rules]]); the bulk action still switches them. At checkout, in the cart and on a product page built afterwards the new status applies at once, since the price rows are read only while their discount is active (a guest's cached page: when it expires, up to 20 minutes). The list switch and the bulk action send no webhook and no change event, so listings, filters and search keep the old price until the nightly price / discount patch at 00:10 UTC or the next save of the discount; see [[discounts-audit-trail]].

### After a save

Saving a discount writes its per-variant rows during the save. The listing engine and smart collections are refreshed afterwards, so listings can take a moment to catch up. See [[discounts-storefront-display]]. A discount that holds a stored rebuild time shows *"Latest update: {time}"* as a tooltip on its name in the list; a save does not set that time.

### Scheduling vs activation — independent switches

The `active` flag and the date window are independent:

- `active = yes` + `date_start` in the future → checkout skips until the date arrives. No timer fires at midnight; the discount just starts being eligible.
- `active = no` + dates valid → configured but never fires (useful to "stage" a discount).
- `active = yes` + `date_end` in the past → skipped at checkout immediately; next hourly sweep flips `active = no`.

When the start date arrives, the cart and the product page read the price rows (written at save, carrying the dates) directly, so they switch on that day in store time; a guest served a page cached before then sees it when that copy expires (up to 20 minutes). Listings, filters and search follow at the nightly price / discount patch at 00:10 UTC ([[apps-listing-engine-reindex]]), and **Sale** smart collections at a sync scheduled for 00:05 store time that day ([[smart-collection-entity-discount-link]]).

### At the end date

The cart, checkout and a product page built afterwards stop applying the discount, and its countdown, after the end date in store time. Listings, filters and search drop it when the hourly sweep switches it off (its first run after 00:00 UTC the next day removes the discount from the listing data and takes its per-product rows out of use) and at the nightly patch at 00:10 UTC. A Fixed discount's per-variant rows follow the same timing.

### Orders already placed are not changed

Switching a discount off, its end date passing or deleting it leaves placed orders as they are: each order keeps its own copy of the discount's name, value and amount ([[api-order-discount]]). Only an admin edit of the order recalculates it, as described for `force_save` on [[discounts-eligibility]].

### Counted statuses — when `uses` ticks

The `uses` counter only counts orders in one of the **counted statuses**, configured store-wide via `discounts_used_statuses`. Defaults: **`paid`, `completed`, `fulfilled`**. A `pending` order does not consume a `max_uses` slot until it reaches `paid` (or the configured status), or until it is marked fulfilled under the defaults. A merchant can add Cancelled or Refunded to the set, and those orders then count. The merchant changes the set via the **Statuses** modal on the list page. The set is intersected with the live status dropdown so **renamed** statuses still work via their CODE (not their label).

### Bulk operations + delete

A discount used in a smart collection or an XML import / sync task cannot be deleted: *"This discount cannot be deleted because it is still used in: ..."*. Otherwise bulk-delete removes the discount; its targets, customer_groups, customers, per-variant fixed rows and Code PRO codes go with it (verify). Historical order-discount rows survive for analytics — [[analytics-top-order-discounts]] / [[analytics-top-order-product-discounts]]. Each deleted discount sends a `discount.deleted` webhook, and a deleted Quantity discount frees its product; see [[discounts-audit-trail]].

## Related

- [[marketing-discounts]] — hub.
- [[discounts-eligibility]] — the other half of the "is this discount eligible?" check (customer, region, stacking).
- [[discounts-storefront-display]] — what fires when a discount is saved (per-variant rows, cache invalidation).
- [[discounts-audit-trail]] — webhook events on create / update / delete.
- [[discounts-known-issues]] — the strict-greater-than `max_uses` check.
- [[settings-statuses]] — the order statuses the counted set is picked from.
- [[order-processing-pipeline]] — status transitions that drive the `uses` counter.

## Open questions

None.
