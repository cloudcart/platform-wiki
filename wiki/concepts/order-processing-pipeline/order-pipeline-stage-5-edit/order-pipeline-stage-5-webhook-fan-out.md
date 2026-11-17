---
type: concept
nav_path: "Concept → Order processing pipeline → Stage 5 Edit → Webhook fan-out"
aliases: ["order.updated per edit", "Edits webhook fan-out", "Order edit not sent to ERP", "Edits without webhook", "Product added to your order email", "Уебхук при редакция на поръчка", "Имейл добавен продукт към поръчката"]
tags: [orders, lifecycle, edits, webhooks, notifications, concepts]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 3
---

> Part of [[order-processing-pipeline]] — split from [[order-pipeline-stage-5-edit]], which keeps the edit-to-side-effect matrix.

# Order pipeline — Stage 5: webhook fan-out and customer-visible effects

## Definition

How manual edits on a placed order reach external integrations and the customer: each qualifying edit fires its own `order.updated` webhook inline on save, some edits fire none, and only one edit emails the customer at edit time.

## Scope

Covered: per-edit `order.updated` fan-out (no batching); the edits that do NOT fire it; the one edit with an immediate customer email.

Not covered here: the full edit-to-side-effect matrix and the payment-method recalculation path — see [[order-pipeline-stage-5-edit]] and [[order-pipeline-recalculation]].

## Contrasts

- **Per-line edit vs status change** — a per-line edit fires its own `order.updated`; a status change (Stage 2) runs the full status chain on top of the same `order.updated`.
- **Edit vs customer email** — every qualifying edit fires a webhook, but only **Add product line** emails the customer at edit time.

## Where it applies

### How edits fan out webhooks

Each qualifying edit fires its **own** `order.updated` webhook to any **active** `order.updated` subscriber ([[settings-hooks]]) — there is no batching. So a merchant who edits 5 lines, removes 2 discounts, and changes the shipping method produces **8 separate `order.updated` events**, not one deferred broadcast. **All** of them fire inline on save — product-line edits are not routed onto a separate queue; whether a given delivery then happens synchronously or is handed to a background job is a property of the individual **subscription**, not of the kind of edit. The event leaves the platform only when an active `order.updated` webhook actually exists — with no subscriber, nothing is dispatched.

What does **NOT** fire `order.updated`: **archive / unarchive**, **change customer**, **change payment method**, and any edit on a **draft** order. For those, an external integration sees the change only at the next status change (Stage 2) or by polling [[json-api-v2|JSON-API v2]].

The history rows are written immediately and visible on [[orders-details]] under the History tab regardless of webhook delivery.

### Edits that DO have an immediate customer-visible effect

The only edit that queues a customer email at edit time is **Add product line** — the "product added to your order" template. All other edits are silent to the customer; they only learn about the change if and when a subsequent status email is queued (Stage 2 step 10) and the template body summarises the new totals.

## Related

- [[order-pipeline-stage-5-edit]] — the edit-to-side-effect matrix.
- [[order-processing-pipeline]] — hub.
- [[order-pipeline-stage-2-status]] — the next status change, when the customer learns of other edits.
- [[settings-hooks]] — `order.updated` subscriptions.
- [[json-api-v2]] — polling fallback for integrations that need to see edits.
- [[orders-history]] — where the edit history rows render.

## Open Questions

None.
