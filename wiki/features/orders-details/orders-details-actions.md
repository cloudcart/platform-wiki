---
type: feature
nav_path: "Orders → Details → Right-rail actions"
route_name: admin.orders.details
route_path: /admin/orders/details/:order_id
aliases: ["Order sidebar", "Информация за източника", "Customer card", "Notify customer toggle", "Admin note", "Recalculate lock", "Convert to EUR", "Banned IP add", "ERP rows", "Fiscal printer rows", "SmartBill", "FGO", "Profisc"]
tags: [orders, order-details, sidebar, notify-customer, admin-note, recalculate-lock, eur-conversion, erp]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 5
---

> Part of [[orders-details]]. See the hub for the other aspects.

# Order details — Right-rail actions + convenience surfaces

## Purpose

The right-hand sidebar of the order details page groups the convenience actions: the **Customer card** (Notify-customer switch + Edit customer info / View customer profile), info cards (**Order source**, IP info, cart time life), the **Convert to EUR** button, and the **Banned IP add** action. Below the products table sit the **admin Note** textarea and the **Recalculate lock** toggle. Conditional ERP / fiscal-printer rows (SmartBill, FGO, Profisc) appear when those apps are installed. **Customer address** cards are covered in [[orders-details-addresses]]; detail pages for each major action are linked inline.

## Where to find it

Sidebar: right column of `/admin/orders/details/<order_id>`. Cards stack vertically: **Customer**, **Customer address** (see [[orders-details-addresses]]), **Order source**, **Customer IP info**, **Other info**, **Cart time life**, then **Convert prices to EUR** when applicable. On cash-on-delivery orders, a **Nekorekten** card closes the column while that app is enabled. Below the products table: the **Comments** textarea (admin note) and the **Totals** box with the **Recalculate lock** icon next to the shipping subtotal.

## Aspect pages

- [[orders-details-actions-customer-card]] — the Customer card, guest-order card, customer-edit panel, Notify-customer switch and their rules.
- [[orders-details-actions-accounting]] — Convert to EUR, invoice / receipt / credit-note back-references, manual invoice number, ERP / fiscal-printer rows.

## What the merchant can do here

### Customer card and Notify customer

The **Customer** card shows the customer name + group badge, an optional map, the settings cog (**Edit customer info on this order**, **View customer profile**) and the **Notify customer** switch; a guest order gets a reduced card with none of these controls. Visibility rules, the customer-edit panel fields and the switch's behaviour are on [[orders-details-actions-customer-card]].

### Admin-note textarea (in the totals area)

Free-form textarea at the bottom-left of the order summary, saved via `admin.orders.edit-note` (**Save** link to its right). **Visible to admin staff only** — NOT shown to the customer. Distinct from `note_customer`, the customer's checkout note shown above it in a yellow bubble.

### Recalculate-lock toggle (totals → shipping row)

A small lock icon next to the shipping subtotal, toggled via `admin.orders.recalculatele.lock` (`value=0` / `value=1`). When LOCKED (red filled lock) the **shipping price** is not re-quoted on save — used after a manual shipping-price adjustment to stop it reverting. Lines, discounts, fees, VAT and the order total are still recomputed on every edit ([[order-pipeline-recalculation]]). The icon's tooltips: *"Allow recalculation of shipping price"* (*"Разреши преизчисляване на цената за доставка"*) / *"Disallow recalculation of shipping price"* (*"Забрани преизчисляване на цената за доставка"*). Default is locked (=1) when the order's payment is `completed`, unlocked otherwise. Toggling writes a history entry: `order_lock` (action code 54) or `order_unlock` (action code 55) — see [[orders-details-history]].

### Banned-IP add (sidebar — IP info card)

Visible only when the order has a `customer_ip`. Each IP-info row has a **Banned IP add** button that opens the banned-IP form panel (see [[settings-banned-ip]]) prefilled with the order's IP — a fast path for blocking fraudulent buyers.

### Order source / Customer IP info / Other info / Cart time life

Read-only info cards: **Order source**, headed *"Source information"* (*"Информация за източника"*) (UTM source / medium / campaign + referer), **Customer IP info** (IP + geo-lookup), **Other info** (miscellaneous fields), and **Cart time life** (how long the session was active before checkout).

### Nekorekten card (app, cash-on-delivery orders)

Shown only on orders paid by Cash on delivery, while the **Nekorekten** app is installed and enabled. It carries the buyer's risk verdict from nekorekten.com (**High risk** / **Low risk** / **Not checked**), the reports behind it, and the **Check again** and **Block customer** / **Unblock customer** buttons. See [[apps-nekorekten-order-check]].
### Convert to EUR, invoice / receipt actions, ERP rows

The **Convert prices to EUR** button (BGN orders on a EUR store, one-way, refused once an invoice number exists), the **Create invoice** / **Generate receipt** back-references, the manual-invoice-number modal and the SmartBill / FGO / Profisc / IMOS-3D rows are on [[orders-details-actions-accounting]].

## Settings & fields

The **Notify customer** switch writes `notify_customer`; the admin **Note** writes the order note; the **Recalculate lock** writes the order meta; **Customer edit** optionally updates the customer's master record (gated by `update_info`).

Settings that affect this surface:

- [[settings-cart]] — Google Maps API key.
- [[settings-general-operational-toggles]] — `lock_orders` + `lock_orders_time`, on **Settings → General** (moderator-lock: [[orders-details-known-issues]]).
- [[settings-invoicing]] — invoice numbering mode (auto / manual / external), driving the manual-number modal.
- [[settings-banned-ip]] — banned-IP form panel for the Banned-IP add button.
- [[settings-statuses]] — the order-status taxonomy. There is no per-status notification toggle; the gates are this order-level Notify-customer flag and the mail template's own Active flag (the store-wide *Send notifications to customers* switch does not stop order emails — [[omnichannel-mails-toggles-gating]]).
- [[settings-hooks]] — `order.updated` webhook fired by the note and address edits.

## Business rules

### Customer-card rules and Convert-to-EUR

Notify-customer gates future emails and never re-sends; customer-info edit has its own status gate (no `authorized`, no invoice check, archived blocks it) — see [[orders-details-actions-customer-card]]. Convert-to-EUR is one-way — see [[orders-details-actions-accounting]].

### Admin note save runs the full pipeline

Every save of the order — even editing just the admin note — runs the full save pipeline. So editing the note on a `paid + fulfilled` order can inadvertently trigger auto-promotion to `completed` and its customer email. See [[orders-details-known-issues]].

### Which sidebar actions fire `order.updated`

The admin-note save and the address edits fire the `order.updated` webhook ([[settings-hooks]]). The Notify-customer toggle and the customer edit ([[orders-customer-change]]) do not. Receivers must be idempotent.

## Related

- [[orders-details]] — hub.
- [[orders-notify-customer]] — canonical Notify-customer detail page.
- [[orders-invoice]] — invoice creation flow.
- [[orders-credit]] — credit-note flow.
- [[orders-receipt]] — receipt + Print order flow.
- [[orders-user-files]] — per-order file attachments.
- [[customers-details]] — "View customer profile" target.
- [[settings-banned-ip]] — Banned-IP form panel.
- [[apps-nekorekten-order-check]] — the Nekorekten risk card on cash-on-delivery orders.
- [[settings-cart]] — Google Maps API key.
- [[orders-details-returns]] — the Returns box, which now issues credit notes.
- [[orders-archive]] — archived orders reject the customer-info and admin-note saves.
- [[settings-invoicing]] — invoice numbering mode.
- [[settings-statuses]] — status names; the customer email is one shared template ([[order-status-side-effects-customer-email]]).
- [[settings-hooks]] — `order.updated` webhook.
- [[orders-add]] — manual-order-add (drafts default to `notify_customer = 0`).

## Open questions

None.
