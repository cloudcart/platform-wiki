---
type: feature
nav_path: "Marketing → Discounts → Container codes → List view"
route_name: discounts-codes_list
route_path: /admin/marketing/discounts/codes
aliases: ["Container codes list view", "Container codes row actions", "Container codes bulk actions", "Container codes columns", "Списък с промо кодове", "Масови действия върху промо кодове"]
tags: [marketing, discounts, coupons, container, list-view, bulk-actions]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 3
---

# Container codes — list view, columns, row & bulk actions

> Part of [[marketing-discounts-codes]]. See the hub for the generator, redemption, parent-term inheritance, and the JSON-API.

## Purpose

The list view is what the merchant sees when they open **Promo code management** on a Container discount. It shows every code in the store's shared Container code pool, lets the merchant copy a code as a shareable cart link, toggle a code on/off, and run bulk status / delete operations. There is **no per-code edit form** — a code is generated, toggled, or removed, never edited in place.

## Where to find it

From any Container-discount row in the [[marketing-discounts]] table, click "Promo code management". The list loads at `/admin/marketing/discounts/codes`; the breadcrumb reads "Marketing → Discounts → Container codes".

## What the merchant can do here

- **See every Container code in the store** with columns: **Code** (the literal string, click-to-copy as a `/cart/discount:<code>` URL), **Value** (the code's percentage; the generator makes percent codes only), **Created At**, and an **Active** toggle per row. (There is no separate "Type" column in the modern list.)
- **Copy a code as a cart-link** — clicking the code icon copies a pre-built `<store-domain>/cart/discount:<CODE>` URL that auto-applies the code when shared (newsletter, SMS). The redemption mechanics are on [[discounts-codes-redemption]].
- **Filter** by **Active** state (Yes / No).
- **Sort** by Code, Value, Created At, or Active.
- **Search** the table to find a specific generated code by string.
- **Toggle a single code** active / inactive via the row switch. An inactive code can no longer be typed at checkout (the customer sees *"Invalid discount code"*) — see [[discounts-codes-redemption]].
- **Bulk-toggle status and bulk-delete** via the table action bar.
- **Generate a new batch** via the *Generate codes* action — opens the modal documented on [[discounts-codes-generator]].

### What the merchant CANNOT do here

- **Edit an existing code's type or value** — there is no per-code form. A wrong-value code can only be deleted (or deactivated) and replaced.
- **Choose the length, prefix, or character set** of generated codes — hard-coded at 10 characters, uppercase A-Z plus digits 0-9. For finer control use [[marketing-discounts-code-pro-generator]] (see [[discounts-codes-vs-code-pro]]).
- **Export the codes to a file** — the list has no export action. The codes can be read through the JSON-API v2 ([[discounts-codes-api]]); Code PRO codes have their own CSV export ([[marketing-discounts-code-pro-export]]).

## Settings & fields

### Listing columns

| Column | What it shows |
|--------|---------------|
| **Code** | The literal code string, click-to-copy as a cart-discount URL (`/cart/discount:<CODE>`). Sortable. |
| **Value** | The code's percentage, shown with two decimals ("15.00 %"). Sortable. |
| **Created At** | When the code was generated. Sortable. |
| **Active** | Inline toggle — calls `/admin/api/core/discounts/codes/change-status` with `{ids, status}`. Sortable. |
| (actions) | Per-row remove. |

### Filters & sort

| Filter | Options |
|--------|---------|
| **Active** | Yes / No |

Default sort is newest-first. Sortable columns: Code, Value, Created At, Active.

### Row & bulk actions

| Action | Endpoint | Method |
|--------|----------|--------|
| Toggle active (row) | `/admin/api/core/discounts/codes/change-status` | POST (`{ids, status: 1|0}`) |
| Bulk: Set status active | `/admin/api/core/discounts/codes/change-status` | POST (`status: 1`) |
| Bulk: Set status unactive | `/admin/api/core/discounts/codes/change-status` | POST (`status: 0`) |
| Bulk: Delete | `/admin/api/core/discounts/codes` | DELETE (`{ids}`) |
| Per-row Remove | `/admin/api/core/discounts/codes` | DELETE (single id) |

The per-row Remove confirmation message is *"Remove this code?"*.

## Business rules

- **Toggle stops typing, without deleting.** The per-row Active toggle flips the code's `active` flag, and an inactive code typed at checkout gets *"Invalid discount code"*. To retire a leaked code fully, delete it.
- **Delete is a direct removal.** Deleting a Container code removes the code row directly. No Container discount changes, and historical order-discount rows that reference the deleted code remain in place for accounting — see [[discounts-codes-parent-terms]].
- **No "uses" counter per code in this listing.** Use is not tracked per code and an order does not change a code's row; the active flag shows only the merchant's own toggle. A Container's aggregate `uses` counter is documented on [[discounts-codes-parent-terms]].
- **Permission.** The page and its endpoints are scoped under the same `marketing.discounts` permission as the rest of the Discounts engine.

## Related

- [[marketing-discounts-codes]] — hub.
- [[marketing-discounts]] — parent feature; the Container discount type lives there.
- [[discount-code]] — entity page for individual generated Container codes.

## Open questions

No outstanding questions.
