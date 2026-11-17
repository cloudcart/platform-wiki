---
type: concept
nav_path: "Concept → Order status workflow → Transitions"
aliases: ["Order status transitions", "Status change", "Manual status change", "Bulk status change", "Status dropdown", "Archived order lock", "Status rename", "API status change"]
tags: [orders, statuses, transitions, bulk, api, concepts]
plan_gates: []
created: 2026-06-10
updated: 2026-11-17
source_count: 3
---

> Part of [[order-status-workflow]]. See the hub for the other aspects (taxonomy, custom statuses, auto-transitions, side-effects, negative semantics, action gates).

# Order status — transitions

## Definition

A status transition is any change to the order's `status` field. The platform supports **three ways** to initiate a transition — manual (per-order via the status pill), bulk (multiple orders from the list view), and programmatic (JSON-API v2 or auto-rules — see [[order-status-auto-transitions]] for the auto cases). It is not a full state machine, but it is **not** "any status to any other" either: five validation rules refuse specific transitions outright (see [[order-status-transitions-enforced-rules]]), the status pill and the endpoints behind it only accept the merchant-pickable set, and the 5 gateway-driven statuses are rejected as invalid.

## Scope

Covered:

- Manual single-order changes via the status pill.
- Bulk changes from the list.
- JSON-API v2 status changes ([[api-orders]]).
- The dropdown (merchant-pickable) subset vs the full 11-status list.
- The enforced rules that DO block transitions (`completed` / `cancelled` gates, archived lock, reversal lock, shipping integration lock, authorised-amount check).
- The status-rename safety guarantee.

Not covered here:

- Automatic transitions (auto-promote, banned-IP, gateway events, draft state) — see [[order-status-auto-transitions]].
- What side-effects fire on a successful transition — see [[order-status-side-effects]].
- Per-status action availability (refund, edit, etc.) — see [[order-status-action-gates]].

## Contrasts

- **Manual single-order vs bulk vs JSON-API v2** — three entry points, same validate-then-apply pipeline. The bulk UI ribbon defaults to "Mark as completed"; the endpoint behind it accepts only the same merchant-pickable set the dropdown offers, not "any status".
- **Dropdown subset vs full 11-list** — the merchant-facing dropdown intentionally hides 5 statuses (`chargebacked`, `disputed`, `timeouted`, `failed`, `voided`); they still apply internally (audit log, exports, payloads). Both the single and the bulk status endpoints validate against the same filtered set and reject anything outside it with *"Invalid status"*.
- **Validation rule vs side-effect** — rules BLOCK a transition (the `completed` / `cancelled` gates, archived lock, reversal lock, shipping lock); side-effects ([[order-status-side-effects]]) fire AFTER a rule-passed transition succeeds.
- **Status code vs label** — transitions operate on the code; renaming the label via [[settings-statuses]] never breaks downstream integrations.

## Where it applies

Every status change in the system flows through the same pipeline regardless of source — admin click, bulk action, JSON-API v2 call, or auto-rule. The three transition paths are on [[order-status-transitions-paths]] and the enforced gates on [[order-status-transitions-enforced-rules]].

### Aspect pages

- [[order-status-transitions-paths]] — the three transition paths: manual (the status pill), bulk (the list ribbon and the endpoint behind it) and programmatic (JSON-API v2: settable subset, "API" in the history, single `order.updated` on auto-promotion), plus the `manual` flag that stops gateways from moving the order.
- [[order-status-transitions-enforced-rules]] — the rules that DO refuse a transition: `completed` needs `paid` or `fulfilled`, no `cancelled` from `paid` / `completed`, the reversal lock, the archived lock, shipping-integration locks, and the under-authorised order.

### Dropdown vs full status list

The merchant-facing dropdown on [[orders-status-change]] and the bulk list intentionally hide 5 statuses (`chargebacked`, `disputed`, `timeouted`, `failed`, `voided`). `chargebacked` and `voided` come from payment events, and `failed` and `timeouted` remain on older orders only; exposing them in the merchant's quick-pick list would lead to confusion.

So the dropdown shows:

- The 6 merchant-pickable built-ins: `authorized`, `pending`, `paid`, `completed`, `cancelled`, `refunded`.
- The 2 **fulfillment** values, `fulfilled` and `not_fulfilled`, appended into the SAME list — picking one changes `status_fulfillment`, not `status`.
- Any merchant-added custom statuses ([[order-status-custom]]).

The full 11-status list still applies internally (audit log, webhook payloads, exports, status translation map) — only the **picker** is filtered. `abandoned` is **not** in the list and is not a status at all: it is a separate flag on the order, and asking any status endpoint for it comes back as *"Invalid status"*.

### Status rename doesn't break integrations

When the merchant renames `pending` to "Awaiting confirmation" via [[settings-statuses]], the change applies to the admin UI, customer-facing order tracking, and emails. The underlying CODE stays `pending`. Webhooks ([[settings-hooks]]), API responses ([[api-orders]]), exports, and external integrations all see `pending`. Renaming is safe for downstream tooling — see [[order-status-custom]] for the full guarantee.

## Related

- [[order-status-transitions-paths]] / [[order-status-transitions-enforced-rules]] — transition paths and enforced rules in detail.
- [[order-status-workflow]] — hub.
- [[orders-status-change]] — the single + bulk change flow.
- [[orders-details]] — per-order status pill.
- [[orders]] — list with bulk action.
- [[orders-archive]] — archive state preventing status changes.
- [[orders-shipping-waybill]] — courier waybill flow that locks direct fulfillment edit.
- [[settings-statuses]] — rename / add custom.
- [[api-orders]] — JSON-API v2 endpoint.
- [[json-api-v2]] — API overview.
- [[order-status-side-effects]] — the cascade fired by every successful transition.
- [[order-status-auto-transitions]] — automatic transitions (auto-promote, banned-IP, draft).
- [[order-status-action-gates]] — per-status action availability.
- [[order-status-negative-semantics]] — the reversal lock that permanently closes a committed cancellation / refund.

## Open Questions

None.
