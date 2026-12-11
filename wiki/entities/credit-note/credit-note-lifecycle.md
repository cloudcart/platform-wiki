---
type: entity
nav_path: "Entity → Credit Note → Lifecycle"
aliases: ["Credit Note lifecycle", "Credit Note states", "Credit Note eligibility", "Create credit note", "One credit note per order", "Cancel credit note"]
tags: [entity, finance, invoicing, refund, credit-note, lifecycle]
created: 2026-06-10
updated: 2026-12-11
source_count: 0
---

> Part of [[credit-note]]. See the hub for the other aspects (attributes, numbering, send flow, template rendering, external providers).

# Credit Note — Lifecycle

## Identity

The Credit Note state machine runs from eligibility check, through issuance and stamping, into the permanent audit trail. The lifecycle described here is the **whole-order** one, gated by the active Invoicing provider's readiness check and single-shot per Order. (A **partial** Credit Note has its own path, on a return — see [[orders-returns-lifecycle]].) Issuance is **permanent**: the number is never reassigned, even if the Order is later deleted, and it **locks the Order's status**. The PDF re-renders fresh from current Order data on every download — only the number + date stamp is frozen.

## Aliases

- **Eligible** — the state where **Issue credit note** shows on a return row but no Credit Note exists yet.
- **Issued** — Credit Note number has been consumed and stamped on the Order.
- **Returns & exchanges** — the order-sidebar box where a credit note is issued, viewed and re-sent ([[orders-details-returns]]); the order-level **View credit note** dropdown was removed.
- **No cancel** — an issued Credit Note cannot be cancelled from the admin; corrections go through a debit note issued outside CloudCart ([[credit-note-lifecycle-business-rules]]).

## Key Attributes

| State | Trigger | Visible UI | Side effects |
|-------|---------|------------|--------------|
| **Eligible** | Order has an Invoice; for the whole-order note also status `cancelled` or `refunded` (or provider-specific) | **Issue credit note** (*Генерирай кредитно*) on the return's row in **Returns & exchanges** | None |
| **Issued** | Merchant clicks **Issue credit note** and the checks succeed | The row shows the note's number, a **View credit note** icon and a **Send credit note to the customer** icon | `credit_number` consumed; `credit_date` stamped; the Order's status is locked against returning to a non-reversal status |
| **Downloaded** | Merchant clicks the **View credit note** icon | PDF opens in new tab | None (read-only — see [[credit-note-template-rendering]]) |
| **Sent to customer** | Sent on issue, and again with **Send credit note to the customer** | Toast: *"The credit note was sent to the client."* | Email queued with PDF attachment — see [[credit-note-send-flow]] |
| **Permanent in audit trail** | After successful issuance | Number stays frozen on the Order forever | Tax-audit-compliant retention |

## Lifecycle in detail

### 1. Eligible

The active Invoicing provider's readiness check decides eligibility. Typical conditions:

- A parent [[invoice|Invoice]] is attached to the Order.
- For the whole-order note (Full return) only: the Order's status is `cancelled` or `refunded`. A partial return's note does not depend on it.
- Some external Apps add provider-specific rules (e.g., the original invoice must be at least X days old) — see [[credit-note-external-providers]].

Until eligibility is met, **Issue credit note** does not show on the return's row ([[orders-details-returns]]). The merchant has no way to issue a Credit Note out-of-band — the UI is the only entry point and it's provider-gated.

### 2. Issued

The merchant clicks **Issue credit note** on the return's row ([[orders-credit-actions]]). The platform performs **three checks in sequence**:

1. An invoicing provider must be active (configured on [[settings-invoicing]]).
2. The provider must report the order as eligible.
3. The actual issuance must succeed.

On success: the next number is consumed from the configured sequence (per [[credit-note-numbering]]) and stamped onto the Order. Success toast: *"The credit note was created."*, and the customer is emailed the note. After success the row shows the number with the **View** and **Send** icons.

### 3. Downloaded

Clicking the **View credit note** icon opens the PDF in a new tab. Re-downloading re-renders fresh from the current Order data, with only the number / date frozen — implications detailed on [[credit-note-template-rendering]].

### 4. Sent to customer

Clicking **Send credit note** queues a notification email through the platform's standard send pipeline with the PDF attached. Toast: *"Credit note sent"*. Details — including the **bypass of the `notify_customer` flag** and the issue-and-send chain — are on [[credit-note-send-flow]].

### 5. Permanent in audit trail

See *Once issued, the number is permanent* on [[credit-note-lifecycle-business-rules]].

## Business rules

The rules that bound the lifecycle — one whole-order note per Order (partial credits go through returns), the over-credit ceiling, the status lock issuing puts on the Order, permanence of the number, no cancel and no debit notes, and the per-action side effects — are on [[credit-note-lifecycle-business-rules]].

## Aspect pages

- [[credit-note-lifecycle-business-rules]] — one whole-order Credit Note per Order, the order-total ceiling, the status lock, number permanence, no cancel and no debit-note document, permissions and side effects.

## Where it appears

- [[orders-credit]] — the per-order Credit Note issue + view + send flow.
- [[orders-details-returns]] — the Returns & exchanges box where the credit-note controls live.
- [[orders-history]] — per-order audit log records Credit Note issuance.
- [[settings-statuses]] — order statuses; the whole-order Credit Note requires `cancelled` or `refunded`.

## Related

- [[credit-note-lifecycle-business-rules]] — the lifecycle's business rules.
- [[credit-note]] — hub.
- [[order]] — eligibility depends on the Order's status + payment state.
- [[invoice]] — eligibility typically requires a paid Invoice attached.
- [[orders-returns-lifecycle]] — the partial-Credit-Note lifecycle.
- [[orders-details-products]] — the invoiced-order edit lock.
- [[orders-credit-numbering]] — the over-credit ceiling and the post-reversal status lock in merchant terms.
- [[orders-credit]] — the per-order Credit Note action where the lifecycle plays out.
- [[orders-details]] — the order page.
- [[settings-statuses]] — the status taxonomy that gates eligibility.
- [[orders-payment-refund]] — sister action that often pairs with Credit Note issuance.

## Open Questions

None.
