---
type: feature
nav_path: "Orders → Enable Bulk print"
route_name: orders.bulk-print.list
route_path: /admin/orders/bulk-print
aliases: ["Bulk print mode", "Orders - Bulk print", "Enable Bulk print", "Exit Bulk print", "bulk print screen", "Not printed count", "Last sync", "Printed today", "Групов печат", "Поръчки — групов печат", "Включи Масов печат", "Излез от групов печат", "Неотпечатани", "Последна синхронизация"]
tags: [apps, bulk-print, orders, printing]
plan_gates: ["bulk_print_daily_orders"]
created: 2026-10-05
updated: 2026-12-11
source_count: 11
---

# Bulk print — the Bulk print screen in Orders

> Part of [[apps-bulk-print]]. See the hub for the other aspects (order slips, waybills, labels, runs, daily allowance).

## Purpose

Bulk print adds a **mode** to the Orders section rather than a page under Apps: a separate screen with its own order lists for turning many orders into PDFs or waybills. This page covers the frame of that screen: entering and leaving it, the cards and banners, the tabs, the lists' selection and paging, and who may use it.

## Where to find it

- **Orders** → the **Enable Bulk print** (Включи Масов печат) button at the top of the Orders list, next to **+ Add order** ([[orders-list-columns]]). The button is shown only while the app is installed.
- **Apps → Bulk print → Open**, or opening the installed app from the Apps list.
- Directly: `/admin/orders/bulk-print`; `?tab=waybills` opens **Waybills print** and `?tab=documents` **Documents**, so a tab can be bookmarked, and the browser's Back button walks the tabs.

The breadcrumb reads **Orders → Bulk print** and the title **Orders - Bulk print** (Поръчки — групов печат).

## What the merchant can do here

- Switch between **Orders print**, **Waybills print** and **Documents**.
- **Choose a plan** / **Change plan** at the top right, at any time ([[apps-bulk-print-quota]]).
- **Exit Bulk print** (Излез от групов печат) — back to the normal Orders list.
- Watch the run that is in progress in the **Bulk print** panel: under the filters on **Orders print** and **Waybills print**, above the tabs on **Documents** ([[apps-bulk-print-runs]]).

## Settings & fields

### Header card

| Figure | Meaning |
|---|---|
| **Total** (Общо) | Every order in the store. |
| **Not printed** (Неотпечатани) | Orders with no slip printed through Bulk print yet ([[apps-bulk-print-order-slips]]). Label runs do not change it. |
| **Last sync** (Последна синхронизация) | When the most recent run last changed. Hidden until the first run. |
| **Printed today** | `used / limit (resets at 00:00)`. On the top pack only the used number is shown ([[apps-bulk-print-quota]]). |

### Banners

- Blue, always: *"You are now in Bulk print mode. You can bulk print orders and waybills here. Click Exit Bulk print to return to the main Orders list."* (В режим „Групов печат“ си. Тук можеш да печаташ групово поръчки и товарителници. Натисни „Излез от групов печат“, за да се върнеш към списъка с поръчки.)
- Orange, when nothing is left for today: *"You have printed {used} of {limit} orders allowed today. The limit resets at 00:00."* with **Choose a plan** / **Change plan**.

### Tabs

| Tab | What it lists | Aspect |
|---|---|---|
| **Orders print** (Печат на поръчки) | All orders except drafts | [[apps-bulk-print-order-slips]] |
| **Waybills print** (Печат на товарителници) | Orders with physical products and a courier | [[apps-bulk-print-waybills]] |
| **Documents** (Документи) | Past runs and their files | [[apps-bulk-print-runs]] |

The screen opens on **Orders print**. Neither list has a filter set when it opens. Changing tab carries over the filters the two lists share (number range, status, search term, products), the page size and the sorting; each tab's own filters and page come back as they were left, for the browser session. The page number is kept only while the shared filters are unchanged.

### The filter bar

Both order tabs have the same bar, always open: labelled boxes, **Filter** (Филтър), and **Clear filters** (Изчисти филтрите) once something is set. The last box, **Products**, takes a row of its own: a search that picks one or several products and keeps the orders containing any of them, in any variant ([[apps-bulk-print-order-slips]]). Neither list has the **Tools** menu other lists have, so orders cannot be deleted from this screen. The bar fills back in from the address after a reload. It is separate from the Orders list's filters, and unlike the Orders list it does not hide cancelled orders until a filter is set ([[orders-list-default-visibility]]).

## Business rules

### Getting in when the app is not installed

Opening `/admin/orders/bulk-print` without the app installed sends the merchant to **Apps → Bulk print**, where the install button is. The screen never shows the "expired subscription" page for this reason.

### Who can use it

Every list and action on the screen needs the staff member's **Orders** permission ([[merchant-roles]]). Without it the request is refused with *"Forbidden! You do not have permission to access this page."*

### One run panel for all tabs

The **Bulk print** progress panel sits right under the filters, above the list, on **Orders print** and **Waybills print**, and above the tabs on **Documents**. The same run stays in it across tabs, a finished run is announced once, and the browser remembers the run in progress across a reload. While a run advances, the open tab reloads its rows, so waybill numbers and the **Printed** flag appear as they are written ([[apps-bulk-print-runs]]).

### The order cell links out

Each row starts with **Order #N** and **From** *customer name (number of orders)*. The order link opens the normal order page ([[orders-details]]) in the same tab, leaving Bulk print; the customer name opens the customer; the number in brackets opens the Orders list filtered to that customer ([[orders-list-filters]]).

### Status and Printed columns

The **Status** column shows each order's status with the same name and colour as the Orders list, the store's renamed and own statuses included ([[orders-list-status-taxonomy]]). The **Printed** column is plain text, **Yes** or **No**, with no colour.

### Selecting, paging and sorting

On **Orders print** and **Waybills print** the ticked orders stay ticked while the merchant moves to another page of the same list, so orders from several pages can go into one run. The checkbox in the column header ticks the rows of the page on screen and replaces the selection. **Print selected**, **Generate waybills**, **Print waybills** and **Cancel waybills** clear the selection once the run is on its way; the list stays on the page it was on. **Order #**, **Date** and **Amount** sort: the first click on a column sorts it ascending, the next click on the same column reverses it. Page sizes: 10, 15, 20, 25, 50 or 100 rows.

## Related

- [[apps-bulk-print]] — hub.
- [[orders]] — the Orders list this mode sits beside.
- [[orders-list-columns]] — the Orders list header where **Enable Bulk print** appears.
- [[merchant-roles]] — the Orders permission.

## Open questions

- A moderator restricted to certain orders on the Orders list ([[settings-staff]]): the Bulk print lists apply no such restriction in the code read (verify whether such a moderator sees all orders here).
- Whether archived orders appear in the two lists. The code excludes only drafts (verify).
- **Total** counts every order, drafts included, so it can be higher than the **Orders print** list (verify).
