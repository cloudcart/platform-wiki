---
type: concept
nav_path: "Concept → Order status workflow → Action gates"
aliases: ["Order action gates", "What can I do per status", "Edit gate", "Refund gate", "Invoice gate", "Credit note gate", "Mark as completed gate", "Cancel order gate"]
tags: [orders, statuses, gates, actions, concepts]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 4
---

> Part of [[order-status-workflow]]. See the hub for the other aspects (taxonomy, custom statuses, transitions, auto-transitions, side-effects, negative semantics).

# Order status — action gates

## Definition

Separately from the rules that block certain *transitions* ([[order-status-transitions]]), the platform gates **what the merchant can do with the order at each step**. The status pill controls which buttons / actions appear on [[orders-details]] and which API calls succeed against [[api-orders]]. This page covers those surrounding actions — line-item edits, refund, invoice issuance, credit note, cancel — once the order is in a given state.

This page is the canonical reference for "which actions are available in which status".

## Scope

Covered:

- The action-availability table per status.
- The credit-note gate (status + invoice number combination).
- The refund gate (driven by payment status, not order status).
- The bulk-action UI vs the underlying endpoint.

Not covered here:

- The status taxonomy itself — see [[order-status-taxonomy]].
- The transitions that move the order between gates — see [[order-status-transitions]].
- The side-effects fired when a gated action is taken — see [[order-status-side-effects]].
- The credit-note issuance flow in detail — see [[orders-credit]].

## Contrasts

- **Action gate vs transition rule** — transitions ([[order-status-transitions]]) are blocked by five specific rules; actions are gated per current status, which is the tighter constraint.
- **Order-status-driven gate vs payment-status-driven gate** — Edit / Cancel / Mark as Completed / Issue credit note are gated by **order** status; **Refund** and **Mark as Paid** are gated by **payment** status ([[payment-status]]).
- **Credit-note gate (compound)** — requires BOTH the order to be in `cancelled` / `refunded` AND `invoice_number` to be populated. Either condition alone is insufficient.
- **UI bulk action vs underlying endpoint** — the bulk ribbon exposes only "Mark as completed"; the endpoint behind it accepts the same merchant-pickable set the dropdown shows, and rejects the 5 gateway-driven statuses.
- **Cancel that restocks vs cancel that doesn't** — Cancel is never refused for stock reasons; but a deleted product / `tracking = no` line is skipped silently, so the cancel succeeds with no stock returned.

## Where it applies

Action gates apply on every order-management surface — the per-order action buttons on [[orders-details]], the bulk ribbon on [[orders]], and the [[api-orders]] mutation endpoints. Same gates, three entry points.

### Action-availability table

| Action | Status required |
|--------|----------------|
| **Edit line items** | `pending`, `paid`, `authorized`, while the order has no invoice number |
| **Edit customer info** | `pending`, `paid`, `disputed`; an invoice does not block it — see [[orders-customer-change]] |
| **Edit addresses** | Shipping: until the order is `completed` or fulfilled. Billing: also blocked once an invoice number exists — see [[orders-details-addresses]] |
| **Mark as Paid** | Gated by the **payment**: an offline method whose payment is still `requested` / `pending` — see [[orders-payment-mark-paid]] |
| **Capture authorisation** | `authorized` |
| **Refund** | `paid` (or any status where a payment record is in `completed` state — see [[order-status-action-gates-refund-credit-note]]) |
| **Mark as Completed** | `paid` **OR** `status_fulfillment = fulfilled` — either one is enough. Only an order that is *neither* is refused (auto-promotion handles the `paid` + `fulfilled` case if `order_complete = 1` — see [[order-status-auto-transitions]]) |
| **Cancel order** | Status pill: any status except `paid` / `completed`, never stock-gated. One-click menu item: `pending` with enough stock only — see [[order-status-transitions]] |
| **Issue invoice** | Order is `paid` / `completed`, fulfilled, or digital-only, with invoicing on ([[settings-invoicing]]) — see [[orders-invoice-single-eligibility]] |
| **Issue credit note** | `invoice_number` is populated; the whole-order note also needs `cancelled` OR `refunded` — see [[orders-credit-eligibility]] |
| **Issue receipt** | Any status with payment captured |
| **Any status change at all** | Blocked outright while the order is archived, and while it is a cancelled / refunded order carrying a return or credit number (the reversal lock) — see [[order-status-negative-semantics]] |
| **Bulk status change (from list)** | UI ribbon exposes "Mark as completed"; the endpoint accepts the merchant-pickable set only |

Once the order is `completed` or in a negative status ([[order-status-negative-semantics]]), much of the merchant's editing surface locks down.

### Aspect pages

- [[order-status-action-gates-refund-credit-note]] — the refund gate (driven by payment status, not order status) and what a refund changes; the compound credit-note gate (`cancelled` / `refunded` + invoice number) and the reversal lock it arms.
- [[order-status-action-gates-cancel-bulk]] — why Cancel is never stock-gated (and when it silently restocks nothing), the real refusals on Cancel, and the bulk-action ribbon vs the endpoint behind it.

### Useful examples

- **Credit note for a refunded order.** Order is `paid` with an invoice issued → merchant clicks **Refund** → status flips to `refunded` → the **Issue credit note** button on [[orders-credit]] is now enabled (status `refunded` + invoice number present).
- **Line-item edit lockout.** Adding a line to a `completed` order is refused (edits need `pending`, `paid`, or `authorized`, and no invoice number). The merchant either moves the order back to `paid` (allowed — no rule blocks `completed → paid`, see [[order-status-transitions]]), edits (only if the order has no invoice number yet), and re-marks `completed`; or cancels and creates a new order for the extra items. Note that "cancel and redo" is not available once a credit note or return exists on the order — the reversal lock has closed it.
- **Refund without invoice.** A refund on an order that never had an invoice succeeds (the refund gate is payment-driven), but the credit-note button stays disabled — the gate requires `invoice_number` populated. The merchant must issue an invoice first (itself possibly blocked per [[settings-invoicing]]), then the credit note.

## Related

- [[order-status-action-gates-refund-credit-note]] / [[order-status-action-gates-cancel-bulk]] — the refund, credit-note, cancel and bulk gates in detail.
- [[order-status-workflow]] — hub.
- [[order-status-transitions]] — how the status changes that drive gate availability.
- [[order-status-negative-semantics]] — the reversal lock that closes a committed cancellation / refund.
- [[order-status-side-effects]] — what fires when a gated action succeeds.
- [[orders-details]] — where the action buttons live.
- [[orders-credit]] — credit-note flow.
- [[orders-invoice]] — invoice issuance.
- [[orders-receipt]] — receipt issuance.
- [[payment-status]] — separate field that gates the refund button.
- [[settings-invoicing]] — invoice / credit-note numbering scheme.
- [[inventory-restock]] — stock-restore mechanics referenced by Cancel.
- [[api-orders]] — JSON-API v2 with the same gates applied.

## Open Questions

None.
