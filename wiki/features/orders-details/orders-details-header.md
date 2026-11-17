---
type: feature
nav_path: "Orders → Details → Header"
route_name: admin.orders.details
route_path: /admin/orders/details/:order_id
aliases: ["Order header", "Order details header", "Order breadcrumb", "Order toolbar", "Header actions toolbar", "Draft alert", "Issue return button", "Why does my paid order show Fulfilled"]
tags: [orders, order-details, header, toolbar, status-pill, draft, returns]
plan_gates: []
created: 2026-06-10
updated: 2026-11-17
source_count: 5
---

> Part of [[orders-details]]. See the hub for the other aspects (products, addresses, payment, shipping, history, actions, known issues).

# Order details — Header

## Purpose

The top strip of the order details page: breadcrumb + status pill on the left, prev / next navigation, and a right-hand toolbar of header-level actions. When the order is in draft state, a yellow guidance banner sits directly under the breadcrumb explaining what's missing before the order can be "created".

## Where to find it

Always visible at the top of `/admin/orders/details/<order_id>` — the merchant doesn't need to scroll. Status changes happen here (via the pill) and most "one-shot" order-level actions (print, copy link, cancel, archive) live in the right-hand toolbar.

## Aspect pages

- [[orders-details-header-draft-alert]] — the draft banner, why **Create order** is disabled, other button states, the manual-order checkout link.
- [[orders-details-header-status-badge]] — statuses the pill omits, the draft-only **Cancelled** option, the **Fulfilled** badge substitution, the badge colour scheme.

## What the merchant can do here

### Breadcrumb area

- **Breadcrumb**: `Orders` → `#<order_number>` → `<order date>` → `<order status>` chip.
- **Prev / Next** navigation buttons (with neighbouring order IDs) — walk through orders without going back to [[orders]].

### Status pill — inline change

The breadcrumb's status chip is loaded async (`admin.orders.status.load`). Clicking it opens a popover with the available statuses; selecting one calls `admin.orders.change-status` with the new status. Allowed transitions depend on the merchant's [[settings-statuses]] taxonomy. The full status-change flow + side effects is on [[orders-status-change]].

### Header actions toolbar (right side)

The toolbar's contents are state-conditional and app-conditional. **A draft order has no toolbar at all** — the whole strip is suppressed until the draft is committed via **Create order**, so there is no Print, no Copy checkout link and no 3-dot menu on a draft.

| Action | When visible | What it does |
|--------|--------------|--------------|
| **View invoice** | Only when an Invoicing app is active AND a raw invoice number exists on the order | Opens the invoice PDF in a new tab. Full flow: [[orders-invoice]]. |
| **Issue return** | Only when the order is returnable — see below | Opens the return modal (Full return / Partial return). Full flow: [[orders-details-returns]] → [[orders-returns]]. |
| **Print order** | Always | Opens the print dialog (uses the merchant's `print_body` setting from [[settings-invoicing]] if configured, otherwise the default body). Full flow: [[orders-receipt]]. |
| **Copy checkout link** | Only when order is NOT completed / paid / refunded AND fulfillment is not fulfilled | Copies an encrypted checkout-resume URL — used to send a payment link to the customer if the order is still pending. |
| **imos3d XML download** | Only when imos3d app is installed AND the order has imos3d metadata | Downloads the XML feed for the imos3d / furniture pipeline. |
| **3-dot dropdown** | Always when at least one of the below is allowed | Conditional menu — see next table. |

### 3-dot dropdown menu

| Menu item | When visible | What it does |
|---|---|---|
| **Cancel order** | Menu item: `pending` + `quantity_enough` only (pill: see below) | Confirmation *"Are you sure?"* dialog → status transitions to `cancelled`. Restocks lines per [[inventory-restock]]. |
| **Archive / Unarchive** | Only for `completed` / `cancelled` orders | Toggles the archived flag. Archived orders are filtered out of default views unless **Archived = Yes**. |
| **Mark as completed** | Only when `order.status == 'paid'` AND `status_fulfillment == 'fulfilled'` | Promotes status to `completed`. Fires the Completed status's customer notification email if the per-status email toggle is ON in [[settings-statuses]]. |

### There is no longer a "Credit note" dropdown

The old order-level **Credit note** menu (Create / Download / Send credit note) has been **removed from the toolbar**. Whole-order credit notes are now issued **per return**, from the **Returns & exchanges** box — see [[orders-details-returns]]. Credit notes created under the old flow remain downloadable from the returns list and from [[orders-invoices]]; the accounting model itself is unchanged ([[orders-credit]]).
### Draft alert and Create order

On a draft (`is_draft = 1`) a yellow banner names each missing piece — products, payment, shipping — and **Create order** stays disabled while **any one** of them is missing. The per-fragment rules, the two data traps, the other button states and the copy-to-clipboard checkout link are on [[orders-details-header-draft-alert]].

## Settings & fields

The header itself has no editable fields — every control is an action button or a navigation chip. The behaviour of those controls is configured elsewhere:

- Status taxonomy: [[settings-statuses]].
- Invoice / credit-note numbering: [[settings-invoicing]].
- Print body template (`print_body`): [[settings-invoicing]].
- Lock-orders timing (governs when the page is accessible to another moderator): `lock_orders` + `lock_orders_time` on **Settings → General** ([[settings-general-operational-toggles]]) — see [[orders-details-known-issues]].

## Business rules

### Status pill and badge rules

The pill omits five statuses, a draft only offers **Cancelled**, the badge reads **Fulfilled** on a fulfilled non-completed order, and its colour follows the combined state. Detail on [[orders-details-header-status-badge]].

### Cancel-order conditions

The one-click **Cancel order** menu item shows only for a `pending` order with enough stock (`quantity_enough`). It is a shortcut, not the rule: the status pill cancels any order except `paid` / `completed` ([[order-status-action-gates]]). Paid orders: Refund ([[orders-payment-refund]]) or a return ([[orders-details-returns]]).

### When "Issue return" is shown

The action appears only when the order is **returnable**: it has not already been fully returned, its status is not one of the negative statuses (cancelled / refunded / voided / failed / chargebacked / disputed / timeouted), and it has either an **invoice number** already or has reached the point where one would be issued (`paid` / `completed` / fulfilled / fully digital). A pending, un-invoiced order is therefore NOT returnable and shows no Issue-return button — cancel it instead.

### Side effects of save

Any header-level action that changes status runs the platform's full save pipeline — see [[orders-details]] business rules and [[order-processing-pipeline]] for the chained effects (stock recompute, invoice numbering, customer income totals, webhook, audit log).

## Related

- [[orders-details]] — hub.
- [[orders-status-change]] — full status-change flow + per-transition side effects.
- [[orders-invoice]] — View invoice action.
- [[orders-details-returns]] — the Issue-return action + the Returns box that replaced the credit-note dropdown.
- [[orders-credit]] — the credit-note document itself (now issued from a return).
- [[orders-receipt]] — Print order action.
- [[orders-add]] — manual-order-add (produces the draft state).
- [[orders-archive]] — archive / unarchive flow.
- [[settings-statuses]] — status taxonomy + per-status customer-email toggle.
- [[settings-invoicing]] — invoice / receipt / `print_body` config.
- [[settings-general-operational-toggles]] — `lock_orders` + `lock_orders_time` (governs moderator-lock).

## Open questions

None.
