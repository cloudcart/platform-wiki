---
type: feature
nav_path: "Orders → open an order → Returns → Lifecycle"
route_name: admin.core.orders.returns
route_path: ""
aliases: ["Return lifecycle", "Return states", "Return status", "pending returned cancelled return", "Issue return flow", "full vs partial return", "credit note locks full", "return source", "receive return", "cancel return", "refunded return cannot be cancelled"]
tags: [orders, returns, lifecycle, status, credit-note]
plan_gates: []
created: 2026-07-24
updated: 2026-12-11
source_count: 2
---

> Part of [[orders-returns]]. See the hub for the other aspects (refund methods, refund an amount).

# Order returns — lifecycle & states

## Purpose

How a return is created, the states it moves through, and the two rules that most often surprise merchants: receiving a return restocks the goods but does **not** issue the credit note (that is a separate manual step), and a **partial** credit note locks the order out of a later **full** reversal.

## Where to find it

On the order — open it from [[orders-details]] and use its **Returns** panel.

## What the merchant can do here

- **Issue** a return (full, partial or an amount), **receive** it, or **cancel** it while pending and not refunded.
- Read the return's state and history from the order.

## Settings & fields

### Types

| Type | What it covers |
|---|---|
| **`full`** | The whole order — header-only (no frozen line items); the amount is read live from the order (goods + shipping + fees), exactly like a full reversal. |
| **`partial`** | Selected lines only — the return **freezes** those lines' totals (goods, apportioned cart-rule discount, tax) at creation, so the refund amount is fixed. The original shipping fee is never part of a partial return; only a full return refunds the delivery. Every product **without** the delivery or fees is partial too (a single-unit order can take one, to keep the shipping the store paid for), and so is an amount refunded on its own ([[orders-returns-amount-refund]]). |

### Sources

A return records **where it came from**: `manual` (the merchant's **Issue return** action), `withdrawal` (mirrored from an [[apps-aftercare|EU withdrawal]] — see [[aftercare-order-return-sync]]), or **`refund`** — a return the platform creates **automatically** (see below).

### Full returns and system returns

A **full** return reverses the whole order at once: the order moves to `refunded` or `cancelled`, the return is recorded straight as `returned`, and there is no receive step. Moving a committed order to `cancelled` or `refunded` by any route records such a return automatically (source `refund`). Both are on [[orders-returns-full-reversal]]; the states below concern partial returns.

## Business rules

### Statuses — `pending → returned / cancelled`

| Status | Meaning |
|---|---|
| **`pending`** | The return is raised and awaiting processing. Nothing has committed yet — no restock, no credit note — so it can still be **cancelled**. |
| **`returned`** | The goods were **received / processed**: the quantities are **restocked**, the return is complete, and the customer is notified. The **credit note is not issued here** — it is a separate manual action (see below). |
| **`cancelled`** | The return was reversed. Only reachable **from `pending`**, **before a credit note exists**, and **while its money has not been refunded** — a reversing entry is written (the record is never hard-deleted), and the order's `return_status` is re-derived. |

### A refunded return cannot be cancelled

A wallet credit is made when the return is issued, and a card refund can run then too. Once a return's money has gone back, cancelling it is refused: *"The money of this return has already been refunded - it can no longer be cancelled."* The return's page hides **Cancel return** for such a return.

### How a return is created

**Issue return** is available only for a **committed order** — one that is **invoiced** (or ready to be invoiced) and is not already fully returned or in a reversed / [[order-status-workflow|negative]] status (the order's `allow_return` gate). A not-yet-committed, directly-editable order is edited in place instead of through a return. The merchant then picks **Full return**, **Partial return** (lines and quantities) or **Refund an amount** ([[orders-returns-amount-refund]]), and the form shows a **live total** of what will be refunded before saving. **Partial return** is offered whenever a line is left, single-unit orders included. The [[apps-aftercare|Withdraw-from-contract]] app creates the same kind of return automatically from a confirmed withdrawal ([[aftercare-order-return-sync]]).

### Receiving = goods back in stock. The credit note is a SEPARATE, manual step

Moving a `pending` return to **`returned`** (**Mark received**, *Получи*) is the *"goods received"* step: it **restocks** the returned quantities, marks the return `returned`, and notifies the customer. A return that is not `pending` can no longer be received.

**What is restocked.** Each line of a partial return has the tick *Връща се* (on by default); unticking it makes the line a price reduction with the goods kept by the customer, and that line is not restocked. A ticked line is added back to its variant's stock when the product tracks inventory and the variant still exists. The receive restock does not look at the store's stock-decrease setting or at whether the line's stock was ever taken, unlike the cancel / refund restock ([[inventory-restock]]). A partial return with no ticked line has nothing to receive and completes at once.

**It does NOT issue the credit note.** That is a **separate action** on the return, so a received return can sit `returned` with **no credit note yet**; the order is not fiscally credited until the merchant issues it ([[orders-credit]]).

### A partial credit note locks the order out of a full reversal

Once a **partial** return's **credit note** exists, the fiscal base for those lines is committed, so the order can **no longer be reversed as a whole** — every further return must be a **partial remainder**. The editor warns before issuing when this lock is about to apply (and only when something is still returnable).

### The order's derived `return_status`

Separately from its real (payment-derived) status, the order carries a **derived `return_status`** flag — **`null`** (none), **`partial`** (some quantity returned), or **`full`** (every line fully returned) — re-derived from the order's **issued** returns whenever one changes. It is only an indicator and **never overwrites** the order's status. A partial return leaves the order's status as it was; a full return moves the order itself to `refunded` or `cancelled` ([[orders-returns-full-reversal]]).

### Each return keeps its own history log

Every return has its **own** audit log — `created` (with type + refund method), `received`, `refunded`, `cancelled`, and `credit-note-issued` entries, each stamped with the actor — separate from the order-level [[orders-history]].

## Related

- [[orders-returns]] — hub.
- [[orders-returns-refunds]] — the money side (methods + side-effects).
- [[orders-credit]] — the credit note, issued by a separate action after receipt.
- [[orders-returns-full-reversal]] — what a full return does to the order.
- [[inventory-tracking]] — the restock a received return performs.
- [[aftercare-order-return-sync]] — how an EU withdrawal becomes one of these returns.

## Open questions

None.
