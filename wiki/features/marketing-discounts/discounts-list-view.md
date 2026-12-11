---
type: feature
nav_path: "Marketing → Discounts"
route_name: ""
route_path: /admin/marketing/discounts
aliases: ["Discounts list", "Discount list filters", "Find a discount", "Discount search", "Discounts list sort", "Списък с отстъпки"]
tags: [marketing, discounts, list, filters]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 1
---

# Discounts — the list view

> Part of [[marketing-discounts]]. See the hub for the discount types and the other aspects (lifecycle, eligibility, storefront display).

## Purpose

The Discounts list at `/admin/marketing/discounts` shows the store's discounts, one row each, with search, filters, sort, a status switch per row and bulk actions. This page covers what the list shows, how it opens and how a discount is found in it.

## Where to find it

Sidebar → **Marketing** → **Discounts**.

## What the merchant can do here

- Search by discount name or code.
- Filter by **Active** (Yes / No), **Type** (Flat, Percent %, Free shipping, Fixed discount, Quantity discount, Countdown, Code), **Has customer group**, **Only customer**, **Free shipping**, **Code**, **Time used**, **Uses left**, **Start date** and **End date**.
- Sort by the **Discount**, **Starts/Expires**, **Uses**, **Limit** or **Active** column.
- Switch a discount on or off with the row's **Active** switch, or several at once with **Set status active** / **Set status unactive** ([[discounts-lifecycle]]).
- Delete a row, or several with the bulk delete.

## Settings & fields

### Columns

| Column | Content |
|---|---|
| **Discount** | Name; a tooltip *"Latest update: {time}"* when the discount holds a stored rebuild time ([[discounts-lifecycle]]) |
| **Action** | By kind: **Products** on a Fixed discount (its product prices, [[marketing-discounts-products]]); the code with a copy click on a code discount (a barcode-prefix code shows without copy); **Manage promo codes** on a container or a Code PRO discount (with its number of codes) |
| **Starts/Expires** | The date window |
| **Uses** | Orders that used it; on a plain code above 0 it opens the orders filtered by that code |
| **Limit** | Max uses |
| **Active** | The status switch |

### Filters on numbers and dates

**Time used** and **Uses left** take *Exactly*, *Not equal to*, *More than* or *Less than*. **Start date** compares the discount's start date and **End date** its end date, each with *Exactly*, *Before*, *Before or equal*, *After* or *After or equal*.

## Business rules

### How the list opens

The list opens with no filter, newest discount first, 25 rows per page. Filters, sort and page are held in the page address only, not remembered between visits: opening **Discounts** from the sidebar again shows every discount. Scheduled (future start date), running, expired and switched-off discounts are all listed; there are no status tabs, and the state of a row is read from its **Starts/Expires** dates and its **Active** switch. Label and banner discounts are not listed here ([[products-banners-labels]]).

### The Default Fixed Discount's switch

The row switch is greyed out on the **Default Fixed Discount**, the discount that holds products' sale prices ([[discounts-products-business-rules]]). The bulk status actions still switch it.

### Finding the discount that holds a product

The list has no product column and no product filter. The products a discount targets are shown in the discount itself (for a Quantity discount, its **Customer buys** field); a Fixed discount's products open from its **Products** button.

## Related

- [[marketing-discounts]] — hub.
- [[discounts-lifecycle]] — status switch, date window, counted statuses.
- [[discounts-products-business-rules]] — the Default Fixed Discount.
- [[marketing-discounts-type-cards]] — the **+ Add discount** cards.

## Open questions

- None.
