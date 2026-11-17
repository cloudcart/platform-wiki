---
type: feature
nav_path: "Apps → Pick and Pack"
route_name: apps.pick_and_pack.overview
route_path: /admin/apps/pick_and_pack, /admin/apps/pick_and_pack/create, /admin/apps/pick_and_pack/edit/:id
aliases: ["Pick and Pack order flow", "Pick and Pack terminal workflow", "Pick and Pack missing product", "Pick and Pack order statuses", "Pick and Pack order meta", "terminal packed dispatched", "Складова система поръчки", "Складова система липсващ продукт"]
tags: [apps, administration, fulfillment, warehouse, terminal, orders]
plan_gates: ["pick_and_pack_terminals"]
created: 2026-11-17
updated: 2026-11-17
source_count: 1
---

> Part of [[apps-pick-and-pack]].

# Pick and Pack — terminal order flow

## Purpose

How an order moves through a Pick and Pack terminal: the staff workflow from scan to dispatch, how a missing product is flagged, which order statuses a terminal shows, and the per-order records the terminal keeps for each action. Terminal configuration, types, access and plan limits are on the hub [[apps-pick-and-pack]].

## Where to find it

Sidebar → Apps → install → **Pick and Pack**. Admin configuration lives in [[apps-pick-and-pack-settings]]; warehouse staff use the dedicated terminal interface (served from a CloudCart URL).

## What the merchant can do here

The merchant-side actions (creating terminals, assigning staff, setting status transitions) are listed on the hub [[apps-pick-and-pack]]. This page covers what the warehouse staff do on the terminal and what it records on the order.

## Settings & fields

The integration tracks pick-and-pack state per order via these order-meta keys (complete list, each set by a matching terminal action key):

| Meta key | Action key | What it tracks |
|----------|-----------|----------------|
| `terminal_count_package` | COUNT_PACKAGE | Number of packages for the order. |
| `terminal_is_packed` | PACKED | Order is packed. |
| `terminal_is_unpacked` | UNPACKED | Order was unpacked (e.g. wrong items). |
| `terminal_id` | ID | Which terminal handled the order. |
| `terminal_dispatch_time` | ADD_MINUTE | When the order is dispatched. |
| `terminal_confirmation_time` | SEND_TO | When the dispatch is confirmed. |
| `terminal_for_pack` | COLLECTED | Order is in collection state. |
| `terminal_missing` | MISSING | Some products are missing. |
| `terminal_product_confirmation` | PRODUCT_CONFIRMATION | Per-product confirmation flag. |
| `terminal_shipping_job` | SHIPPING_JOB | Links the order to its shipping job in [[orders-shipping-waybill]]. |
| `terminal_mute_sound` | MUTE_SOUND | Per-terminal / per-order audio mute. |

## Business rules

### Terminal-driven workflow

Warehouse staff log into the terminal interface (typically on a tablet), which is optimised for touch + barcode scanners:

1. Scan an order barcode OR pick from a list.
2. Walk to product locations + scan each product.
3. Confirm count per item.
4. Mark order **Packed** → triggers [[orders-shipping-waybill]] generation via the configured courier (through the `terminal_shipping_job` linkage).
5. Mark **Dispatched** → triggers shipment notification.

### Missing-product handling

When staff find a product missing (out of stock not reflected in the system), they flag it via `terminal_missing`. The order's fulfillment workflow then routes to handling (refund line, substitute, etc.).

### Order-status scope

The terminal config picker adds two **synthetic statuses** to the standard list: `pending` and `paid`. They mean "the order's `paid` / `pending` parameter is met regardless of which custom status it sits in". Real merchant-defined statuses (anything starting `order-...`) also appear, so any status can be included or excluded. Typically merchants pick only paid orders.

## Related

- [[apps-pick-and-pack]] — the hub: terminals, types, access, plan gates.
- [[apps-pick-and-pack-settings]] — admin settings, including the order-statuses filter.
- [[orders-shipping-waybill]] — waybill auto-triggered on Pack confirm.
- [[orders]] — order source.
- [[fulfillment-and-warehouse]] — fulfillment & warehouse hub.

## Open questions

None moved with this aspect; see [[apps-pick-and-pack]].
