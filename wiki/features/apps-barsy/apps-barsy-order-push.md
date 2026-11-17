---
type: feature
nav_path: "Apps → Barsy"
route_name: apps.barsy.overview
route_path: /admin/apps/barsy, /admin/apps/barsy/settings, /admin/apps/barsy/orders, /admin/apps/barsy/modificators
aliases: ["Barsy order export", "Barsy order push", "Barsy order export trigger", "Barsy allow send order", "Barsy cancel reason", "Barsy close order", "Barsy modificators", "Barsy link modificators", "Barsy modifiers"]
tags: [apps, erp, retail, orders, modificators]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 3
---

> Part of [[apps-barsy]].

# Barsy — order export and modificators

## Purpose

How CloudCart pushes storefront orders to Barsy: the **Order export** settings (when an order is sent, pausing, cancelling, closing), the **Delivery method** (Glovo or not), the rules that govern each push, and the **Modificators** mapping that lets an order's chosen product options arrive in Barsy as the right modifier selections.

## Where to find it

Sidebar → **Apps** → install → **Barsy** (`/admin/apps/barsy`). The order-export fields are on the **Settings** tab; the modifier mapping is the **Link modificators** tab (shown only when the **Product Options** app is installed and active).

## What the merchant can do here

- Choose when CloudCart pushes an order to Barsy, or pause all pushes.
- Pre-pick the cancel reason sent to Barsy and decide whether paid orders are closed on Barsy's side.
- Link each Barsy modificator to a CloudCart product option.

## Settings & fields

### Order export

- **Order export trigger** — when CloudCart pushes an order to Barsy: **New Order** (on creation), **Order complete** (at "Complete" status), or **Paid or Sent** (when paid or marked as sent).
- **Allow send order** — toggle to pause all order pushes without uninstalling.
- **Cancel reason** — pre-pick a reason sent to Barsy when an order is cancelled.
- **Close order** — when enabled, a paid/completed order with a Barsy order ID is finalised on Barsy's side with payment details (only paid orders with payment details are closed).

### Delivery method

- **All suppliers without Glovo** — non-Glovo delivery options.
- **Delivery with Glovo** — orders are forwarded to Glovo for last-mile delivery. Requires the **Glovo** app with locations configured; otherwise *"You have no locations added in the Glovo app"* shows.

## Business rules

- **Order export timing follows the chosen trigger:** New Order fires on order creation; Paid fires when payment is reported as `completed`; Sent fires when a fulfilment is added.
- **No duplicate pushes.** Once an order has been sent to Barsy (or a push is already in flight), clicking Send again or repeated status changes will not create a second Barsy order.
- **Cancellation** — when a CloudCart order that was already sent to Barsy becomes `cancelled`, the cancellation (with the chosen cancel reason) is pushed to Barsy automatically.
- **Sync results in order history** — successful syncs log `send_erp_success`; failures log `send_erp_error` with the upstream error message, visible in [[orders-history]].

## Modificators (restaurant modifier mapping)

Barsy is a POS / restaurant system, so its products carry **modificators** — modifier groups (e.g. *"Size"*, *"Extras"*, *"Sauce"*) attached to an item. Gensoft-style catalogue fields aren't enough for this, so Barsy has a dedicated **Modificators** area:

- A **Get modificators** sweep pulls Barsy's modifier groups into a local table (`modificator_id` keyed), kept fresh by a **Sync** action.
- The merchant then **links** each Barsy modificator to a CloudCart **product option** (the *Link modificators* tab) — mapping Barsy modifier groups → CloudCart option values. This tab is gated by the **Product Options** app ([[products-options-overview]]); without it the linking UI isn't available.
- Linked modificators let an order placed on the storefront (with its chosen options) translate into the right Barsy modifier selections when the order is pushed.

## Related

- [[apps-barsy]] — the hub: credentials, tabs, sync settings, the catalogue pull schedule.
- [[barsy-sync-modes]] — how the order-export trigger combines with the inbound modes.
- [[products-options-overview]] — the Product Options app; gates the "Link modificators" tab.
- [[apps-glovo]] — required when "Delivery with Glovo" is chosen.
- [[orders-history]] — Barsy sync `send_erp_success` / `send_erp_error` events appear here.
- [[order-processing-pipeline]] — the order events (create / paid / fulfilled / cancelled) that trigger the order push to Barsy.

## Open questions

_None — see the hub._
