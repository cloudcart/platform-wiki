---
type: feature
nav_path: "Apps → Szamlazz → Settings (automation)"
route_name: apps.szamlazz.overview
route_path: /admin/apps/szamlazz
aliases: ["Szamlazz automation", "Szamlazz auto invoice", "Szamlazz auto generate", "Szamlazz manual vs auto", "Szamlazz order events", "Szamlazz generate_status", "Szamlazz Fulfilled trigger", "Generate invoice", "Create invoice", "Not issued automatically", "Számlázz.hu automatic invoice on fulfilment"]
tags: [apps, erp, invoicing, hungary, accounting]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 2
---

> Part of [[apps-szamlazz]]. See the hub for the other aspects (settings, per-order invoice / credit-note / receipt flows, document mechanics, localization).

# Szamlazz — automation from order events

## Purpose

This aspect documents how CloudCart can **drive Szamlazz automatically from order events** so the merchant never has to click "Create document" by hand. It covers the per-document-type automation settings, the three order events that can trigger issuance, the conditions that must all be true, and the automatic pay / cancel flows on status change — plus how to switch a document type back to manual review.

## Where to find it

The automation switches live on the Settings tab (Sidebar → **Apps** → **Szamlazz** → Settings — see [[apps-szamlazz-settings]]). Once configured, the behaviour fires from the order side with no further merchant action.

## What the merchant can do here

- Turn auto-generation on or off **per document type** (invoice, receipt).
- Choose, per document type, the triggers at which the document should be generated: the order statuses **Pending**, **Paid**, **Completed**, and **Fulfilled** (the order's fulfilment).
- Keep a document type in **manual** mode so a human reviews each order before issuance.
- Let invoices be marked paid and documents be cancelled automatically as the order moves through `paid` / `completed` / `refunded` / `cancelled`.

## Settings & fields

Automation is configured per document type via three settings (`<type>` is `invoice` or `receipt`):

| Setting | Meaning |
|---|---|
| `<type>.active` | `1` = this document type is enabled at all. |
| `<type>.generate` | **Create invoice** / **Create receipt**: `auto` = generate automatically from order events; `manual` = merchant clicks to generate. |
| `<type>.generate_status` | **Generate invoice** / **Generate receipt** (shown in auto mode, required there): one or more triggers — **Pending**, **Paid**, **Completed** (order statuses) and **Fulfilled** (the order's fulfilment status). |

These are set on [[apps-szamlazz-settings]].

## Business rules

### Auto-generation triggers (invoice + receipt)

The platform watches three order events: **order created**, **order status change**, and **fulfillment added**. On each event, and for each document type, it auto-generates the document only when **all** of these hold:

- `<type>.active == 1` — the document type is enabled, AND
- `<type>.generate == 'auto'` — auto mode is on, AND
- the order matches a trigger in `<type>.generate_status`: its order status is one of the chosen statuses, or **Fulfilled** is chosen and the order is fulfilled while its status is pending, authorized, paid or completed (a fulfilled order that was later cancelled, refunded or failed gets no new document), AND
- no document of that type already exists on the order.

**Fulfilled** fires when the fulfilment is added, even though the order status does not change then. The background task checks again before issuing, so two events close together never produce two documents.

When all are true, the platform queues a background task (on the order-events queue, retried up to 5 times) that issues the invoice or receipt. Because issuance runs as a queued background task rather than inline, a busy queue can introduce a short delay before the document appears on the order; a Szamlazz error is retried automatically up to the attempt limit and otherwise surfaces as `szamlazz_<type>_error` (see [[apps-szamlazz-operations]]).

### Skipped orders show why

When an event comes for an order in auto mode that matches none of the triggers, the app's order list (**Response** column of Apps → Szamlazz → Orders → Invoice / Receipt, [[apps-szamlazz-orders-invoice]]) shows the reason in place of a document: *"Not issued automatically. Order: {current}. Trigger: {triggers}."* — for example *"Order: Paid, Not fulfilled. Trigger: Fulfilled."* The note disappears once the document is issued, automatically or by hand.

### Auto pay-invoice on status change

When an order's status becomes `paid` or `completed` and the order already has an invoice that isn't yet marked paid, the platform automatically runs pay-invoice (sets the Szamlazz invoice to PAID). See [[apps-szamlazz-operations]] for the pay-invoice mechanics.

### Auto cancel on status change

When an order's status becomes `refunded` or `cancelled` and the order has an issued document, the platform automatically cancels the invoice / receipt. For invoices, the cancel result follows the `credit_note.active` branching described in [[apps-szamlazz-operations]] — a credit note is created when that setting is `1`.

The net effect: with both document types in `auto` mode and sensible `generate_status` lists, the merchant can let CloudCart fully drive the Szamlazz document lifecycle (issue → pay → cancel/credit-note) end-to-end with no manual action for typical orders.

### Manual mode (per document type)

Setting `<type>.generate = 'manual'` disables all auto-creation for that document type. The merchant then issues the document by hand from [[apps-szamlazz-orders-invoice]] / [[apps-szamlazz-orders-receipt]]. This is the right choice when the merchant wants to review each order (e.g., confirm the buyer's tax number) before a legally-numbered document is committed. The auto pay / cancel behaviours above still depend on a document already existing, so manual issuance + automatic pay/cancel is a valid mix.

## Related

- [[apps-szamlazz]] — hub.
- [[apps-szamlazz-settings]] — where `active` / `generate` / `generate_status` are configured.
- [[apps-szamlazz-operations]] — what issuance / pay / cancel actually record on the order.
- [[apps-szamlazz-orders-invoice]] — manual invoice issuance.
- [[apps-szamlazz-orders-receipt]] — manual receipt issuance.
- [[orders-status-change]] — order status transitions that trigger automation.
- [[order]] — entity page.

## Open questions

(none — resolved against backend)
