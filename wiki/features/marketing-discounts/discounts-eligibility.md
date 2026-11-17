---
type: feature
nav_path: "Marketing → Discounts → Eligibility & stacking"
route_name: ""
route_path: ""
aliases: ["Discount eligibility", "Discount stacking", "Customer-group discount restriction", "Geo zone discount", "Per-customer discount cap", "Discount max uses per customer", "Discount only for registered users", "code_apply", "apply_regular_price", "force_save discount", "Allow stacking on discounted products", "Ограничение по клиентска група", "Ограничение по регион", "Стак на промо кодове"]
tags: [marketing, discounts, promotions, eligibility, stacking, customer-groups, geo-zone]
plan_gates: []
created: 2026-06-10
updated: 2026-11-17
source_count: 3
---

# Discount eligibility, stacking & per-customer caps

> Part of [[marketing-discounts]]. See the hub for the other cross-cutting aspects (lifecycle, tax/VAT, storefront display, audit trail, known issues) plus per-type details.

## Purpose

This aspect covers **who** a discount applies to and **how it composes** with other discounts: customer-group / geo-zone restrictions, the only-registered-users gate, per-customer caps (`maxused_user`), stacking semantics (`code_apply`, `apply_regular_price`), and the save-on-edit flag (`force_save`). Which of these a form offers depends on the discount type.

## Where to find it

**Sidebar → Marketing → Discounts → Edit form.** Field-blocks, depending on the type: **Customer groups** (all types), **Regions** (geo zone; code, Container and Code PRO), **Registered users only** (Global, code, Code PRO, Countdown), **Discount limits** (`max_uses` + `maxused_user`), and **Generate a discount code** (which holds `code_apply` + `apply_regular_price` for code-types).

## Aspect pages

- [[discounts-eligibility-stacking]] — `code_apply` / `apply_regular_price` fields and rules, several no-code Orders-over discounts, Cart Rules ordering.

## What the merchant can do here

- Restrict a discount to customer groups (loyalty tiers, VIPs, wholesale) and/or a geo zone.
- Limit a discount to registered customers (`only_customer`).
- Cap total uses (`max_uses`) and per-customer uses (`maxused_user`).
- Decide how a promo code stacks on product-discounted lines (`code_apply`, `apply_regular_price`) — see [[discounts-eligibility-stacking]].
- Keep a discount deducting on a saved order after admin edits (`force_save`).

## Settings & fields

| Field / Control | Backend key | What it does | Validation |
|---|---|---|---|
| **All groups** → **Customer groups** | `customer_groups_target` / `customer_groups[]` | An **"All groups"** switch (`customer_groups_target`, default ON); turning it OFF reveals the `customer_groups[]` multi-select to restrict to specific [[customers-custom-groups]]. | Group-list is **not** force-validated: turning "All groups" off and leaving the list empty saves without error (and behaves as no group filter). |
| **Make it Global** → **Region (Geo zone)** | `all_regions` / `geo_zone_id` | A **"Make it Global"** switch (`all_regions`, default ON); turning it OFF reveals the `geo_zone_id` select to restrict to carts shipping inside one [[geo-zone]]. | Nullable; must exist. |
| **Only registered users** | `only_customer` | Limits the discount to logged-in customers, see below. | 1 / 0. |
| **Discount limits** | `max_uses` | Total cap across all customers. NULL = unlimited. | Integer 1–100 000. |
| **Discount limit for customer** | `maxused_user` | Per-customer cap. NULL = unlimited. | Integer 1–100 000. |
| **Save the discount on your order** | `force_save` | Preserves discount on saved order despite admin edits. Rendered inside the **Discount target** block, shown only when target = "Orders over" (`order_over`) or for a Free-shipping discount on all orders. | 1 / 0. The merchant's own switch; it can be off. |

## Business rules

### Customer-group / region matching

The cart engine evaluates against the cart's customer (or the guest group if no customer). `customer_groups[]` requires membership in one of those groups; `geo_zone_id` requires the shipping address to be inside the [[geo-zone]]. Customer groups and regions compose with **AND** semantics — a discount restricted to "VIP + Bulgaria" requires both.

`only_customer = 1` is enforced for codes at entry (*"The code is valid only for registered users"*) and for no-code Orders over and Countdown discounts in the totals. The customer list applies to no-code Orders over and no-code free shipping; codes use customer groups.

### Per-customer cap

When `maxused_user` is set, the platform counts this customer's uses on orders in counted statuses (see [[discounts-lifecycle]]). On Code PRO it counts across the whole campaign. A cancelled order that was already fulfilled still counts here. The limit applies to logged-in customers, on codes at entry and on no-code Orders over and Countdown discounts. When the limit is reached, the cart engine **clears the code from the cart entirely** and returns *"You have used this discount code the maximum number of times"*. Distinct from `max_uses` (global cap, deactivates for everyone): `maxused_user` only clears it for **this customer**.

### Stacking

How a code composes with product-discounted lines (`code_apply`, `apply_regular_price`), which no-code Orders-over discount wins when several qualify (the highest threshold the subtotal passes), and where Cart Rules sit (after line-level, before order-level discounts) are on [[discounts-eligibility-stacking]].

### Strictly-greater subtotal check on `order_over`

When a code requires `order_over`, the cart subtotal must be **strictly greater than** the threshold. A 50 EUR threshold rejects a cart at exactly 50 EUR with: *"The discount could not be applied because the minimum total price of the products has not been reached."* The merchant either sets the threshold slightly below the intended minimum (e.g., 49.99) or accepts the strict-greater semantic. See [[discounts-known-issues]].

### `force_save` — discount survives an order edit

When `force_save = 1` and an admin edits a saved order on [[orders-details]], the discount stays on the order even if the new cart contents no longer meet the conditions. Critical for shipping discounts (keep free shipping when the qualifying product is removed) and `order_over` discounts (when admin edits push the cart below threshold). Without it, the discount stays listed on the order, but stops being deducted while the conditions are not met. It is the merchant's own switch and can be off. Each [[marketing-discounts-code-pro]] child code has its OWN `force_save` flag.

### Resolution order at checkout

A code at entry is checked in this order, and failing any step refuses it: **active scope** (see [[discounts-lifecycle]]) with **customer group** and **region** → **registered-only** (`only_customer`) → **per-customer cap** (`maxused_user`) → **threshold** (`order_over`) → **stacking** (`code_apply`) and **target check**. Code-types return a customer-facing message; no-code types silently don't fire.

## Related

- [[marketing-discounts]] — hub.
- [[discounts-lifecycle]] — the active-scope check (status + date + `max_uses`) that runs FIRST.
- [[discounts-known-issues]] — the strict-greater `order_over` check + Container codes + free-shipping resolution.
- [[customers-custom-groups]] — the customer-group entity used by `customer_groups[]`.
- [[geo-zone]] — the geo-zone entity used by `geo_zone_id`.
- [[discounts-eligibility-stacking]] — stacking rules and the two stacking fields.
- [[apps-cart-rules]] — the more flexible composable engine.
- [[orders-details]] — admin-side order edit; `force_save` controls whether the discount survives.

## Open questions

None.
