---
type: concept
nav_path: "Concept → Cart vs Order lifecycle → Cart-to-order handoff → What gets frozen"
aliases: ["Cart vs order data shape", "What gets frozen on an order", "Order snapshot at checkout", "Currency freeze", "Locale freeze", "Address snapshot", "Convert prices to EUR on an order", "Замразени данни на поръчката", "Валута на поръчката"]
tags: [cart, order, lifecycle, snapshot, currency, concepts]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 3
---

> Part of [[cart-vs-order-lifecycle]] — split from [[cart-to-order-handoff]], which covers the Place-order pipeline itself.

# Cart-to-order handoff — What gets frozen

## Definition

What the **Place order** click freezes onto the new [[order|Order]] and what stays live on the [[cart|Cart]]: the side-by-side data-shape diff, the address snapshot, and the currency / locale lock with its one BGN → EUR exception.

## Scope

Covered: the cart-vs-order data-shape diff; address snapshot semantics; currency / locale immutability and the one-way BGN → EUR conversion on [[orders-details]].

Not covered here: the 9-step Place-order pipeline, draft-order handoff, banned-IP auto-cancel and the `abandoned = 1` flag — see [[cart-to-order-handoff]].

## Contrasts

- **Currency on Cart vs Currency on Order**: the cart inherits the store's CURRENT currency and changes if the setting changes; the order's `currency` is snapshotted at creation and is immutable.

## Where it applies

**Cart → Order data-shape diff.** Similar but NOT identical:

| Aspect | Cart | Order |
|--------|------|-------|
| Mutability | Fully mutable by customer anytime | Gated by status; many fields immutable after creation |
| Currency | Inherits store's CURRENT setting; changes with store | Snapshotted at creation; immutable forever |
| Locale | Inherits storefront's active language | Snapshotted; immutable |
| Customer | Optional — guests have no customer record | Snapshot of name + email + group at submit |
| Line item prices | Dynamic — re-evaluated vs current prices on load | Frozen — what the customer saw at checkout |
| Discounts | Live — attached / detached by current conditions | Frozen at submit; later changes don't affect existing |
| Cart Rules | Live | Frozen |
| Tax | Live — recomputed on every cart change | Frozen at submit; later rate changes don't affect existing |
| Shipping | Live — recomputed on address / cart changes | Frozen — the cost paid |
| Status | Active / Abandoned / Recovered / Converted (cart-internal) | 11 canonical statuses + fulfillment status |
| Audit log | None | Full history on [[orders-history]] |
| Invoice / receipt | Cannot issue | Can issue ([[orders-invoice]]) |
| Visible in [[orders]] | NO | YES |

**Address snapshot — not propagated back.** The order's addresses are a SNAPSHOT taken at checkout, independent of the customer's saved profile addresses. Editing via [[orders-address-edit]] does NOT update the saved profile, and editing the saved profile does NOT change existing orders.

**Currency and locale lock — historical integrity.** A locked `currency` and `locale` keep the confirmation email in the language the customer saw, the invoice in the agreed currency, and historical totals consistent — a 2024 BGN order is still 100 BGN after the store moves to EUR. The one exception is the BGN → EUR transition: the **"Convert prices to EUR"** button in the [[orders-details]] sidebar **permanently rewrites** the order's amounts at the fixed rate and sets its currency to EUR. It cannot be undone, and it is **refused once the order has an invoice number**. See [[orders-details-actions]].

## Related

- [[cart-to-order-handoff]] — the Place-order pipeline this snapshot is taken in.
- [[cart-vs-order-lifecycle]] — hub.
- [[cart-state-machine]] — the live cart side of the diff.
- [[order-state-machine]] — the order side: status-gated mutability.
- [[orders-details]] / [[orders-details-actions]] — the "Convert prices to EUR" button.
- [[orders-address-edit]] — address snapshot edits.
- [[orders-history]] — the order audit log.
- [[orders-invoice]] — invoice issuance.
- [[multi-currency]] — currency freeze.
- [[multi-language]] — locale freeze.

## Open Questions

None.
