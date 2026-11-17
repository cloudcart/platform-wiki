---
type: feature
nav_path: "Orders → Order details → Status → Transition rules → Bypass & authorised amount"
route_name: admin.orders.change-status
route_path: /admin/orders/action/status/:order_id/:status
aliases: ["Order amount cannot exceed the authorized payment", "Authorised-amount check", "Under-authorised order", "Custom status bypass", "Status change blocked by authorization"]
tags: [orders, status, validation, rules, authorization, custom-statuses]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 3
---

> Part of [[orders-status-change]]. Aspect of [[orders-status-change-transition-rules]] (the hard target gates, archived block and reversal lock).

# Order status change — custom-status bypass & authorised-amount check

## Purpose

Two rules that sit beside the hard target gates: which statuses are not subject to the `Completed` / `Cancelled` gates at all, and the authorised-amount check that refuses every transition on an order whose payment authorisation is smaller than its total.

## Where to find it

The gates are surfaced as errors when the merchant attempts a blocked transition — either as a toast on the order-details page, in the bulk-action error banner on [[orders]], or as a JSON-API v2 422 error response. There is no dedicated "allowed transitions" UI.

## What the merchant can do here

### Custom statuses and the remaining canonical statuses — bypass the target-specific gates

Custom statuses (merchant-defined in [[settings-statuses]]) and these canonical statuses bypass the `Completed` / `Cancelled` gates:

- `Paid`
- `Refunded`
- `Failed` (settable only via gateway / API; not in the admin dropdown — see [[orders-status-change-pill]])
- `Voided` (same)
- `Disputed` (same)
- `Chargebacked` (same)
- `Timeouted` (same)
- `Authorized`

So the merchant CAN freely move an order between Paid / Refunded / Authorized / Pending / custom statuses without hitting a target-specific gate — but the archived block, the reversal lock and the authorised-amount check still apply. Note that `Failed` / `Voided` / `Disputed` / `Chargebacked` / `Timeouted` are not reachable from the pill, the bulk action, or JSON-API v2: those endpoints validate the requested status against the merchant-pickable set and reject anything outside it.

## Settings & fields

The transition rules are NOT configurable. Custom statuses themselves are defined in [[settings-statuses]].

## Business rules

### Authorised-amount check — blocks EVERY transition, not just paying ones

If the order carries a payment authorisation, the platform compares the **authorised amount against the order total** before doing anything else. There is exactly one failure reason: the authorisation does not cover the total. The error names both figures — *"The order amount is `<total>` and cannot exceed the authorized payment `<amount>`."*

Two things about this check matter in practice:

- **It runs before the target status is looked at.** So an under-authorised order cannot be moved to `Cancelled` either — the check fires first and refuses everything. The merchant has to edit the order down to the authorised amount (or remove the line they added after the authorisation) before any status change goes through.
- **It is one check, not a family of gateway reasons.** There is no separate "authorisation expired", "card on file unavailable", "chargeback hold" or "fraud review" rejection at this layer; those, if they happen, surface from the gateway during the capture itself — see [[orders-payment-capture]].

The check runs identically from the admin pill, the bulk action, and JSON-API v2.

## Related

- [[orders-status-change]] — hub.
- [[orders-status-change-transition-rules]] — the hard target gates, archived block, reversal lock.
- [[orders-status-change-pill]] — the statuses the pill offers.
- [[orders-status-change-api]] — same validation via JSON-API v2.
- [[orders-status-change-bulk]] — under-authorised orders roll back a bulk.
- [[orders-payment-capture]] — what happens at capture time, after this check passes.
- [[settings-statuses]] — status taxonomy; canonical-status-vs-custom-status distinction.

## Open questions

None.
