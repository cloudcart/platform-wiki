---
type: feature
nav_path: "Apps → XML Sync → Discontinued handling"
route_name: apps.xml_sync
route_path: /admin/apps/xml_sync (disable_missings + cross-feed scoping)
aliases: ["XML Sync discontinued products", "XML Sync disable_missings", "XML Sync missing items", "XML Sync deactivate missing", "XML Sync re-activate returned", "XML Sync imports relation", "XML Sync imports_active", "XML Sync cross-feed scoping"]
tags: [apps, imports, xml, sync, recurring, deactivation, discontinued]
plan_gates: ["xml_sync_limit"]
created: 2026-06-10
updated: 2026-12-11
source_count: 3
---

> Part of [[apps-xml-sync]]. See the hub for the other aspects (job pipeline, update policy, fetch transport, side effects).

# XML Sync — discontinued / missing-product handling

## Purpose

When a supplier drops a product from their feed, the merchant decides what happens to the matching CloudCart product. XML Sync's answer is the **Disable missing products** switch (`disable_missings`): a matching product no longer in the feed is made **inactive** (never deleted). A separate switch, **Enable exists products** (`active_disabled`), makes products in the feed active again. Each switch has its own **XML import** multi-select that limits it to products from chosen [[apps-xml-import]] tasks.

## Where to find it

- Step 1 of the [[apps-xml-sync]] wizard: **Disable missing products** with its **XML import** list (`imports`), and **Enable exists products** (tooltip *"When this option is turned on, all products in the XML feed will be activated"*) with its own **XML import** list (`imports_active`).
- Deactivations show in [[products-products]] and in the run stats on [[apps-xml-sync-status]].

## What the merchant can do here

- Make missing products inactive (switch on) or leave them as they are (default).
- Have products present in the feed with stock made active again.
- Limit either switch to products from chosen XML Import tasks.

What the merchant **cannot** do here:

- Delete missing products — the outcomes are inactive or unchanged.

## Settings & fields

| Field | Where | Effect |
|-------|-------|--------|
| `disable_missings` | Step 1 switch **Disable missing products** | ON: eligible products absent from the feed are made inactive (rule below). OFF (default): nothing happens to them. |
| `imports` | **XML import** list under it | Limits the sweep to products created by the chosen import tasks. Empty: every product in the store is in scope. |
| `active_disabled` | Step 1 switch **Enable exists products** | ON: a product whose feed row has a quantity above 0 is made active. OFF by default. |
| `imports_active` | **XML import** list under it | Limits reactivation to products created by the chosen import tasks. Empty: every matching product in the store. |

## Business rules

### Disable missing products — which products, and what changes

The sweep runs after a run that read a **changed** feed. An unchanged file, a failed download, an empty feed or invalid XML sweeps nothing. It takes every product with a variant whose compare value (SKU or barcode, the task's `product_map`) is not in the feed. A product is made inactive only when all of these hold:

- it is active and published, tracks stock and does not **continue selling**;
- none of its variants still in the feed has stock (their quantities add up to 0), or it has no variant left in the feed.

Only the product's active state changes: **no quantity is written**. The merchant gets a notification linking to the product list filtered to those products. The sweep is not tied to the **Status** row's *Update for existing* box: it runs whenever the switch is on. A feed row dropped by a Step 3 *Check value* rule still counts as present, so its product is neither updated nor swept ([[apps-xml-sync-step3]]). Each deactivation re-indexes the product, with the lag described on [[apps-xml-sync-side-effects]].

### Scope when no import task is chosen

With the **XML import** list empty, the sweep and the reactivation look at every product in the store whose variant has a compare value — products created by hand or by another supplier's feed included. Choosing import tasks limits them to products carrying those tasks' Task ID numbers; a list whose tasks no longer exist matches nothing.

### Enable exists products — reactivation

Reactivation is its own switch, not a consequence of the sweep. With **Enable exists products** on, every feed row with a quantity above 0 whose compare value matches a product in scope makes that product **active** at each run that reads a changed feed, whatever made it inactive (the sweep, the merchant or the feed's Status value), and whether or not the Status row's *Update for existing* box is ticked. With the switch off, a product made inactive by the sweep stays inactive when it returns to the feed. A returning product's price and quantity are written like any other matched row's, by the Update boxes ([[apps-xml-sync-update-policy]]); the sweep itself changed neither.

## Related

- [[apps-xml-sync]] — hub.
- [[apps-xml-sync-update-policy]] — what a run changes on products that ARE present (the other half).
- [[apps-xml-sync-side-effects]] — the search index re-index + storefront lag triggered by each deactivation.
- [[apps-xml-sync-status]] — run stats showing how many products were deactivated.
- [[apps-xml-import]] — the import tasks that `imports` / `imports_active` link to.
- [[apps-xml-import-wizard]] — the sibling import's `disable_missings` toggle.
- [[products-products]] — products deactivated / reactivated.
- [[inventory-tracking]] — inventory model.

## Open questions

_None._
