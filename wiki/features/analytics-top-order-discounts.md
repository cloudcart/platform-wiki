---
type: feature
nav_path: "Analytics → Order discounts"
route_name: analytics
route_path: /admin/analytics
aliases: ["Order discounts", "Top order discounts", "Most used order discounts", "Отстъпки за поръчка", "Най-използвани отстъпки за поръчка"]
tags: [analytics, ccanalytics, orders, discount, top-order-discounts]
plan_gates: []
created: 2026-05-22
updated: 2026-12-11
source_count: 9
---
# Order discounts

## Purpose

A ranked table of the merchant's **most-used cart/order-level discounts** for the selected time range. Answers: *"Which of my order-level discounts — threshold discounts, free shipping, payment-method discounts — are actually being redeemed, and how much money are they costing me?"* Shows the top 5 by total discount amount given out, with usage count, mobile/desktop split, and drill-down to per-order history.

It is paired with [[analytics-top-order-product-discounts]] — that sister box covers **product-level** discounts (per line-item), while this one covers **order-level** discounts (applied to the whole cart). A coupon for all or specific products lands on the product lines, so it appears in the sister box, not here ([[discount-stacking-amount-by-target]]). Both appear together in the default layout.

## Where to find it

Sidebar → **Analytics** dashboard. The box title is **"Order discounts"** (the BG localisation in `bg.json` is left as the English string). In the default sort (`navigationSort: 23`) it appears nested under the **Product discounts** parent; the merchant can flip the order via the box sort list of the Analytics settings panel.

From the box, the merchant can click a discount name to **edit the discount** (`/admin/marketing/discounts/edit/:id`, only for non-deleted, non-manual discounts), **View more →** for per-order usage history, or **See details** for the full paginated table.

## What the merchant can do here

### Dashboard card

Top 5 discounts ranked by **largest discount given out first**, then usage count descending. Each row shows the discount **Name** (code in parens when attached, e.g. `Summer sale (SUMMER20)`; nameless ones show `Manual discount`), a **"Uses {value}"** usage count, the total **Amount** as positive money, the **mobile/desktop split**, and a **drill-down** link — present only when the discount has a real id (hidden for manual / deleted) (verify).

### Tooltip (box-level)

**EN**: *"Most frequently used discounts to the total value of the order. The data is visualized according to the following statuses of orders - Paid, Completed, Pending, Authorized payment, Fulfilled."* (BG: *"Най-често използвани отстъпки към общата стойност на поръчката…"* with the same status list.)

### Help-link states per row (`PageHelp` icon)

- `exists` — **View discount** / **Виж отстъпката** — discount still active; click opens its edit screen at `/admin/marketing/discounts/edit/:id`.
- `deleted` — **Deleted discount** / **Изтрита отстъпка** — discount has been deleted; link disabled.
- `manual` — **Manually created discount** / **Ръчно въведена отстъпка** — a row with no discount name.

### Details — `/admin/analytics/details/top-order-discounts`

Paginated 100/page, 1 000-row hard cap, comparison disabled, default sort usage count desc. Columns: **Name** (Заглавие — discount + code), **Sales** (Поръчки — usage count), **Discount** (Отстъпка — total amount), plus the three-state help icon above.

### View More — per-order usage trail — `/admin/analytics/full/top-order-discounts/:discount_id`

Flat table (no time-bucketing, no comparison) listing every order that applied this discount. Columns: **Date** (Дата), **Order** (Поръчка — links to `/admin/orders/edit/:id`), **Discount type** (Тип отстъпка — `Global discount` / `Discount code` / `Free shipping`), and **Discount** (Отстъпка). Export adds a Name (Заглавие) column.

### Details / ViewMore toolbar

This box has the **most reduced toolbar** of any top-N box. The dashboard box itself shows none of these controls — they are page-wide on Details / ViewMore:

- **Date range picker** — re-fetches; capped by `cc_analytics.compare_range` (default 12 months).
- **Compare select** and **Group select** — both **HIDDEN** on this box. Even when the dashboard compare selector is set to "previous period", Details / ViewMore ignore it; and ViewMore is a flat per-order trail, not a time-bucketed chart.
- **Export link** — goes **directly to 2FA modal** (no ExportModal — there's no compare option to ask about); hidden without `reports.reports_export`.
- **Status-filter alert** — permanent yellow alert: *"Data is visualized according to the default statuses in Settings and cannot be changed → Paid, Completed, Pending, Authorized payment, Fulfilled"*. **Misleading on THIS box** — changing Order statuses in the Analytics settings panel DOES affect it. See Business rules.
- **Force-limit banner** — *"This report shows up to {total} results…"*; fires when Details is capped at 1000 rows.

### Export flow (no compare modal)

Export goes straight to the **2FA modal** ([[account-cc2fa]]), then a single CSV is generated asynchronously, the merchant is e-mailed a download link, and the file appears in Settings → Files ([[settings-files-tabs]]) (limit **150 000** rows).

### Client-side 60-second cache

The dashboard box caches its result (keyed by route + box + date range + compare) for 60 seconds.

## Settings & fields

The box has no settings of its own. Its only inputs are the page-wide **date range**, **Compare** (locked to `no` on Details / View More), and **Group** (not applicable). The one external setting that affects it is the order-status list in the Analytics settings panel — see Business rules.

## Business rules

### Status filter IS merchant-configurable for this box

Unlike the by-sales product/category/brand boxes (and its own sister [[analytics-top-order-product-discounts]], which use a hardcoded ingest-time status filter), this box honours the merchant's **Order statuses in the Analytics settings panel** choice. The default fallback (when the choice is empty/invalid) is **Paid, Completed, Pending+not_fulfilled, Authorized payment, Fulfilled**. So changing that setting DOES affect this box — the permanent yellow alert claiming statuses "cannot be changed" is incorrect here.

### Discount name resolution

The display name is built conditionally: a discount with no name shows `Manual discount` (`order.Manual_discount`); with a code it shows `"{name} ({code})"` (e.g. "Summer sale (SUMMER20)"); without a code just `"{name}"` (global discounts). Rows are one per discount, not per code: a Code PRO discount with many generated codes is a single row, showing one of its codes in brackets. A renamed discount shows its **most recent** name even for older orders.

### Compare-disabled for Details and View More

Period-over-period comparison is explicitly disabled here, unlike most other table boxes. Reason inferred: discount usage reflects rules in place at the time, so prior-period comparison is ambiguous (the rule may not have existed earlier).

### Manual discounts; Free shipping label; positive amounts

A manual discount typed on an order (no rule attached) does not reach this box. In View More, a free-shipping discount is labelled "Free shipping" (using the **last** recorded free-shipping state in the period); otherwise the discount type is shown directly. Because a discount reduces the order total, the underlying amount is negative; the box flips the sign so merchants always see positive money values.

### Deleted discounts stay in the box

Deleting a discount does not filter its orders out of the box. Orders that used it keep their rows, with the last-known name.

### "Sales" = order count

One row exists per `(order, discount)` pair, so "Sales" is the number of **orders** that applied the discount.

### Empty state, Top-N, and caps

Stores with no discount usage show a "No data" placeholder (new merchants without discount rules see it permanently empty unless hidden). The dashboard shows the **top 5**; Details shows 100/page capped at **1 000** distinct discounts, above which the banner directs the merchant to Export.

## Related

- [[analytics]] — parent hub.
- [[analytics-top-order-product-discounts]] — sister box for product-level discounts.
- [[analytics-details]] / [[analytics-full]] — generic Details / View More sub-screens.
- [[discount]] / [[discount-code]] — entities.
- [[marketing-discounts]] — where the discounts are edited.
- [[analytics-overview-settings]] — the statuses this box follows.

## Open questions

_None._
