---
type: feature
nav_path: "Orders → Details → Right-rail actions → Customer card"
route_name: admin.orders.details
route_path: /admin/orders/details/:order_id
aliases: ["Customer card", "Notify customer toggle", "Edit customer info on this order", "Guest order customer card", "Customer-edit panel", "View customer profile"]
tags: [orders, order-details, sidebar, customer-card, notify-customer]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 5
---

> Part of [[orders-details]]. Aspect of [[orders-details-actions]] (the right-rail actions).

# Order details — Customer card & Notify customer

## Purpose

The **Customer card** at the top of the order-details sidebar: what it shows, when the settings cog (**Edit customer info on this order**, **View customer profile**) and the **Notify customer** switch appear, the reduced card on guest orders, the customer-edit panel fields, and the rules for notifying and for editing customer info.

## Where to find it

Sidebar: right column of `/admin/orders/details/<order_id>` — the **Customer** card is the first card in the column.

## What the merchant can do here

### Customer card

| Element | When visible | What it does |
|---|---|---|
| Customer name + group badge | Always | Display name + customer-group badge. |
| Google Maps thumbnail | Only when Google Maps API key is set on [[settings-cart]] | Static map of the shipping address (billing for digital-only orders). |
| Settings cog → **Edit customer info on this order** | Only on a **registered-customer** order whose status is `pending`, `paid`, or `disputed` | Opens a slide-in side-panel — see fields below. |
| Settings cog → **View customer profile** | Only on a registered-customer order | Opens [[customers-details]]. |
| **Notify customer** switch | Only on a registered-customer order (and DISABLED for drafts) | Gates ALL future automated emails for this order. See [[orders-notify-customer]]. |

### Guest orders show a reduced Customer card

When the order was placed **without a registered customer account** (a guest checkout), the Customer card falls back to a plain name + email block. It has **no settings cog** — so no **Edit customer info on this order**, no **View customer profile** — **no Notify-customer switch**, and none of the lifetime-spend tiles. There is nothing to configure: with no customer record behind the order there is nothing to edit or link to. To get those controls the merchant has to create a customer and place the order against it.

**Customer-edit panel** (POST to `admin.orders.customer.edit`). Fields prefilled:

| Field | Name | Notes |
|---|---|---|
| **First name** | `customer_first_name` | — |
| **Last name** | `customer_last_name` | — |
| **Email** | `customer_email` | — |
| **Update customer profile too?** | `update_info` | Yes/No switch, default OFF. ON updates the customer's master record; OFF keeps it order-scoped. |

### Notify-customer switch

The **Notify customer** switch toggles `admin.orders.notify-customer` and **gates ALL future automated customer emails** for this order. Default OFF for manual orders, ON for storefront orders. See Business rules below and [[orders-notify-customer]].

## Settings & fields

The **Notify customer** switch writes `notify_customer`; **Customer edit** optionally updates the customer's master record (gated by `update_info`).

- [[settings-cart]] — Google Maps API key.
- [[settings-statuses]] — the order-status taxonomy. There is no per-status notification toggle; the gates are this order-level Notify-customer flag and the mail template's own Active flag (the store-wide *Send notifications to customers* switch does not stop order emails — [[omnichannel-mails-toggles-gating]]).

## Business rules

### Notify-customer is a flag, not a manual re-send

The switch gates FUTURE automated emails — it does NOT re-send the current status's email. Choosing the current status again in the status pill sends nothing either; only a move to a different status sends the status email (see [[orders-details-header]]). The switch is greyed out for drafts (`is_draft = 1`): drafts default to `notify_customer = 0` and can't be flipped ON until committed (see [[orders-add]]).

### Customer-info edit uses its OWN gate — no invoice check, but archived blocks it

The **Edit customer info on this order** link is gated on the order status being `pending`, `paid` or `disputed`. Two things merchants get wrong about it:

- **`authorized` is NOT on the list.** An order sitting on a card pre-authorisation hold cannot have its customer name / email corrected until it moves to `paid` (or the authorisation is cancelled). This is different from the line-item gate, which *does* allow `authorized`.
- **An invoice number does not block it.** Unlike line items and the billing address, the customer block on the order stays editable after the invoice is issued — the invoice's own recipient details come from the billing address, not from this card.

Saving is separately refused for **archived** orders with *"Cannot perform this operation on archived order"* — unarchive first ([[orders-archive]]). Archived orders reject the **admin note** save for the same reason, even though the textarea and its **Save** link stay on screen.

## Related

- [[orders-details]] — hub.
- [[orders-details-actions]] — the other right-rail actions.
- [[orders-notify-customer]] — canonical Notify-customer detail page.
- [[customers-details]] — "View customer profile" target.
- [[orders-details-header]] — the status pill used to re-fire a status email.
- [[orders-archive]] — archived orders reject the customer-info save.
- [[orders-add]] — manual-order-add (drafts default to `notify_customer = 0`).
- [[settings-cart]] — Google Maps API key.

## Open questions

None.
