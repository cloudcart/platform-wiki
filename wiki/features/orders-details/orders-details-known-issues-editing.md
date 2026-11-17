---
type: feature
nav_path: "Orders → Details → Known issues + by-design → Editing & invoicing"
route_name: admin.orders.details
route_path: /admin/orders/details/:order_id
aliases: ["Why can't I edit an invoiced order", "Invoice edit-lock", "Order locked after invoice", "Add product after invoice", "Address not saved to customer profile", "Manual invoice generation modes"]
tags: [orders, order-details, known-issues, by-design, invoice-lock, editing]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 5
---

> Part of [[orders-details]]. Topic page of [[orders-details-known-issues]].

# Order details — Known issues: editing & invoicing

## Purpose

The by-design entries about **what can still be edited on an order** and how invoicing affects it: the invoice edit-lock and the withdrawn "un-fulfil and re-issue" workaround, the invoice number that arrives on its own, the three different edit gates, the customer-edit status list, address propagation, and the three manual invoice-generation rules.

## Where to find it

These behaviours surface on `/admin/orders/details/<order_id>`. Use this page when an order on that screen behaves unexpectedly; each entry names the surprise, the mechanism, and the canonical settings or aspect page.

## What the merchant can do here

Match the merchant's "I can't change this order" report to the entry below and follow its correction path (return / credit note, new order, or the setting named).

## Settings & fields

- [[settings-invoicing]] — invoice numbering mode (`invoice_generate`).
- [[settings-statuses]] — status taxonomy.

## Business rules

### Invoiced orders cannot be edited — un-fulfilling does not help (by-design, top confusion)

Once an **invoice number** exists on the order, the line-item editing UI is gone: no per-row cog, no **Add product**, no quantity / price / discount change. This is fiscal (Наредба Н-18) — the fiscal document is already issued, so corrections belong on a **credit note / return**, not on the order.

**The frequent merchant report:** *"we used to mark the order as not shipped, add a product, and re-issue the waybill keeping the same invoice number — now we can't."* That workflow is intentionally closed: the block keys on the **invoice**, not on fulfilment, so **Mark as unfulfilled** does **not** re-open editing, and it applies whether the order is paid or unpaid. The paths now are: issue a **return** for what changes ([[orders-details-returns]] → [[orders-returns]] / [[orders-credit]]), or create a **new order** for an additional item. See [[orders-details-products]].

**That workaround was also handed out as advice, and has been formally withdrawn.** The instruction *"void the waybill → add the product → issue a new waybill under the same invoice number"* circulated in support answers. It does not work once an invoice exists, and it should not be offered — the lock is deliberate, not an oversight to route around. After invoicing, the only correct correction path is a **credit note / return**, never an edit of the order itself.

### …and the invoice arrives on its own, before the merchant clicks anything (by-design, top confusion)

The compounding half of the rule above. With the **default** invoicing settings — `invoice_generate = 1` (automatic numbering) and `invoicing = yes` — the platform issues the invoice number **without any merchant action**, the moment the order:

- becomes `paid`, **or**
- becomes `completed`, **or**
- becomes fulfilled, **or**
- is fully digital (every line is a digital product).

(With `billing_invoicing = yes`, also the default, it waits until the order has a billing address.)

So the wiki's description of `paid` as an "editable" status is only true in theory: on a default store a `paid` order is **already invoiced**, so its line items and billing address are **already frozen**. The practical editing window is *pending, before payment*. Merchants who need a longer window switch invoice numbering to manual (`invoice_generate = 2`) on [[settings-invoicing]], which stops the automatic issuance.

### The three edit gates are NOT the same rule (by-design, top confusion)

Line items, customer info and addresses each use their own condition — which is why an order can have frozen line items but an editable shipping address. The comparison table is on [[orders-details]]; the details are on [[orders-details-products]], [[orders-details-actions]] and [[orders-details-addresses]].

### Customer-edit only allowed for some statuses (by-design)

The **Edit customer info on this order** link in the customer-card cog menu appears ONLY for status `pending`, `paid`, or `disputed`; other statuses hide it. See [[orders-details-actions]].

### Address-change does NOT propagate to the customer's saved addresses (by-design, gotcha)

Saving a new address from the Address-edit panel updates ONLY the order snapshot — not the customer's saved-address list. To also update the master record, tick **Update address in customer's profile** (`update_address_in_profile`) first (default OFF). See [[orders-details-addresses]]. Same on the Customer-edit panel: `update_info` controls whether first / last / email writes propagate (default OFF).

### Manual invoice generation routes through three different rules (by-design)

Manual invoice generation behaves DIFFERENTLY based on `invoice_number_type` in [[settings-invoicing]]:

- Type 1 (auto-numbered) — silently generates the next number.
- Type 2 (manual) — opens a modal to type the number (see [[orders-details-actions]]).
- Type 3 (external) — fetches the number from the external invoicing app; errors if it returns nothing.

After generating, the invoice email is queued to the customer.

## Related

- [[orders-details]] — hub (edit-gate comparison table).
- [[orders-details-known-issues]] — the rest of the catalogue.
- [[orders-details-known-issues-status]] — status and lifecycle entries.
- [[orders-details-editability]] — the three edit gates side by side.
- [[orders-details-products]] — line-item gate.
- [[orders-details-actions]] — customer-info gate and manual-invoice modal.
- [[orders-details-addresses]] — address gates and propagation.
- [[orders-details-returns]] — the correction path after invoicing.
- [[settings-invoicing]] — invoice-numbering modes.

## Open questions

None.
