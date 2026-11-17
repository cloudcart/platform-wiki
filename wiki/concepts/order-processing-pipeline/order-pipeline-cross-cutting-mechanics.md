---
type: concept
nav_path: "Concept → Order processing pipeline → Cross-cutting mechanics"
aliases: ["When does stock move", "3 stock decrement moments", "Order pipeline settings", "Order webhook payload", "order.created payload", "Order background processes", "Webhook retry schedule", "Кога се намалява наличността", "Съдържание на уебхук за поръчка"]
tags: [orders, lifecycle, stock, webhooks, background-jobs, settings, concepts]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 10
---

> Part of [[order-processing-pipeline]]. See the hub for the per-stage aspects (placement, status, payment, fulfillment, edits, recalculation, edge cases).

# Order pipeline — Cross-cutting mechanics

## Definition

The mechanics that run across every stage of the order pipeline rather than inside one: the three moments at which stock can be decremented, the merchant settings that shape what fires, the shape of the `order.created` / `order.updated` webhook payload, and the four background processes that run after pipeline events.

## Scope

Covered: the 3 stock-decrement moments; merchant-configurable settings (and the fact that the pipeline is not plan-gated); the webhook payload; discount usage sync, customer income update, webhook delivery retry and search-index quantity sync.

Not covered here: the per-stage chains — see [[order-pipeline-stage-1-place]] / [[order-pipeline-stage-2-status]] / [[order-pipeline-stage-3-payment]] / [[order-pipeline-stage-4-fulfillment]] / [[order-pipeline-stage-5-edit]]; non-obvious behaviour — see [[order-pipeline-known-edge-cases]].

## Contrasts

- **This page vs the stage pages** — a stage page answers *"what fires when X happens?"* step by step; this page collects what applies to every stage (when stock moves, which settings change behaviour, what the payload and the background processes look like).

## Where it applies

### Stock decrement — the 3 distinct moments

The most common merchant question — *"when does my stock count actually move?"* — has three answers because there are three independent moments where decrement can fire. The platform's stock-counter logic is **idempotent** — it tracks whether a given order has already been counted against inventory and won't double-decrement.

| Moment | Trigger | Source |
|---|---|---|
| **At first status-bearing transition** | Order reaches a status that counts as "stock is out" under its own snapshotted decrement setting — `paid` / `authorized` / `completed` always, plus `pending` when that setting is `pending` ([[order-pipeline-stage-2-status]] step 1) | Most common for storefront orders that go straight from cart to `pending` on a `pending`-configured store |
| **When payment is confirmed** | Payment row status flips to `completed` ([[order-pipeline-stage-3-payment]] step 1) | Most common for online-payment orders where placement happens before payment confirmation |
| **At fulfillment** | Waybill generated ([[order-pipeline-stage-4-fulfillment]] step 1) | Falls back here if the prior two skipped |

See [[inventory-decrement-timing]] for the `order_status_for_quantity_decrease` setting and the per-(status × fulfillment × setting) matrix; see [[inventory-restock]] for the per-line decrement-tracking flag that prevents double-counting.

### Merchant-configurable settings

The pipeline is **NOT plan-gated** — every event fires regardless of plan. But several merchant settings shape what fires: `order_status_for_quantity_decrease`, `guest_to_customer`, `product_threshold` on [[settings-cart]]; `administrator_email_notifications` + per-template flags on [[settings-admin-notifications]]; `customer_email_notifications` on [[marketing-omnichannel-mails-list|Customer mails settings]] (separate page); the `test_mail` plan-feature kill switch (see [[order-pipeline-known-edge-cases]]); `invoicing` + numbering on [[settings-invoicing]]; custom statuses on [[settings-statuses]] (second-class — see [[order-pipeline-stage-2-status]]); per-provider settings on [[settings-payment-providers]] and [[settings-shipping]]; geo-zone attachment on [[settings-geo-zones]].

### Webhook payload + background machinery

The `order.created` / `order.updated` payload is the order serialised flat: identifiers + timestamps + `status` + issued document numbers + `email_sent` + `abandoned` + `note_administrator` + `customer` + `products[]` + addresses + `payments[]` + `discounts[]` (real Discount rows AND Cart-Rule modifications, distinguished by `group: discount` vs `group: modification`) + tax / fees + totals + currency / language. Same shape for both events; receiver detects via webhook-header type.

Four background processes run after pipeline events: **discount usage sync** (10s delay; up to 15× retry on duplicate-key); **customer income update**; **webhook delivery retry** (up to 5× with a *linear* delay of 120s / 180s / 240s / 300s / 360s, then a final-failure alert via [[settings-hooks]]; a failed synchronous delivery gets one retry after 60s); **search-index quantity sync** (updates [[apps-advanced-search]] / built-in search). See [[background-queue-inventory]] for the queue catalogue.

## Related

- [[order-processing-pipeline]] — hub.
- [[order-pipeline-stage-2-status]] / [[order-pipeline-stage-3-payment]] / [[order-pipeline-stage-4-fulfillment]] — the three stock-decrement moments.
- [[order-pipeline-known-edge-cases]] — the `test_mail` kill switch.
- [[inventory-decrement-timing]] — the `order_status_for_quantity_decrease` setting.
- [[inventory-restock]] — per-line decrement-tracking flag.
- [[settings-cart]] / [[settings-admin-notifications]] / [[marketing-omnichannel-mails-list]] / [[settings-invoicing]] / [[settings-statuses]] — the settings that shape the pipeline.
- [[settings-payment-providers]] / [[settings-shipping]] / [[settings-geo-zones]] — per-provider and geo-zone settings.
- [[settings-hooks]] — webhook subscription + final-failure alert.
- [[apps-advanced-search]] — search-index quantity sync.
- [[background-queue-inventory]] — queue catalogue.

## Open Questions

None.
