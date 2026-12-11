---
type: concept
nav_path: "Concept → B2B & wholesale selling"
route_name: (none)
route_path: (none)
aliases: ["B2B", "Wholesale", "B2B selling", "Wholesale store", "Trade pricing", "Group pricing", "На едро", "B2B магазин", "Търговия на едро", "Фирмени клиенти", "Ценови групи", "Private store"]
tags: [b2b, wholesale, customer-groups, pricing, concepts, hub]
plan_gates: []
created: 2026-06-11
updated: 2026-12-11
source_count: 2
---
# B2B & wholesale selling

## Definition

**B2B & wholesale selling** is configuring the store for business buyers rather than (or alongside) retail shoppers — differentiated pricing, company / VAT invoicing, restricted access, and fast bulk ordering. The backbone is the [[customer-group]] entity: every customer belongs to exactly one group, and the group drives **pricing**, **checkout restrictions**, and **segmentation**.

## Scope

- **Customer groups** — define groups (Wholesale, VIP, B2B) on [[customers-custom-groups]]; assign each customer to one group (per-customer on [[customers-details]] or bulk on [[customers]]).
- **Group pricing** — express wholesale prices as group-targeted [[marketing-discounts]] (e.g. "15% off for Wholesale").
- **No checkout restriction by group** — payment ([[settings-payment-providers]]) and shipping ([[settings-shipping]]) methods carry no customer-group setting, so they cannot be shown per group; they can be restricted per product category only ([[products-categories-cart-restrictions]]).
- **Company / VAT invoicing** — B2B billing fields (company name, VAT ID) on the billing address feed the invoice — see [[invoicing-and-accounting]].
- **Restricted / trade-only storefront** — [[apps-private-store]] hides the store (or parts) behind login.
- **Fast ordering** — [[apps-fast-order]] places an order for one product or variant, with a chosen quantity, from a short form on the product page.

## Contrasts

- **Group vs tag/segment.** A customer belongs to exactly ONE [[customer-group]] (drives price + checkout); tags / segments are many and drive *marketing* only.
- **Private store vs customer group.** [[apps-private-store]] controls *visibility* (who can see the store); the group controls *price & checkout* once they are in.
- **Wholesale price = discount, not a second price column.** There is no separate B2B price field on the product — wholesale pricing is expressed as group-targeted [[marketing-discounts]], not a parallel price list. (Common misconception worth flagging.)

## Where it applies

- Group assignment per customer ([[customers-details]]) or in bulk ([[customers]]).
- Company / VAT invoices — see [[invoicing-and-accounting]].
- Group-targeted discounts and Cart Rules at checkout ([[customer-group-targeting]]).

## Related

- [[customer-group-targeting]] — the full set of levers a customer group drives (pricing, checkout-method gating, segments).
- [[customer-group]] — the entity at the centre of B2B.
- [[customers-custom-groups]] — where groups are created.
- [[marketing-discounts]] — group-targeted pricing.
- [[apps-private-store]] / [[apps-fast-order]] — trade-only access + one-product fast ordering.
- [[invoicing-and-accounting]] — company / VAT invoices.

## Open Questions

- **Not native:** a per-customer price list (a discount's customer list is read only for no-code Orders-over and free-shipping discounts, see [[discounts-eligibility]]), a customer credit limit, an account balance owed, or order approval against a limit. The [[virtual-wallet]] is prepaid store credit, not a credit line. There is no separate "B2B app", and ERP links are listed on [[erp-integrations]].
- The customer group record carries no price. A group's own prices come from group-targeted [[discount|Discounts]]: a Fixed discount restricted to a group sets an exact per-variant price for that group ([[marketing-discounts-fixed]]), and Percent, Flat, free-shipping and [[marketing-discounts-code-pro|Code PRO]] discounts can be restricted the same way. See [[customer-group-targeting]].
- New registered customers land in the Default group, and no group setting assigns by rule. An automated campaign can move the customers of a segment into a group with its **Set customer group** step ([[campaigns-edit-step-3-actions]]).
