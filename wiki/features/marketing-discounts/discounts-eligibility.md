---
type: feature
nav_path: "Marketing → Discounts → Eligibility & stacking"
route_name: ""
route_path: ""
aliases: ["Discount eligibility", "Discount stacking", "Customer-group discount restriction", "Geo zone discount", "Per-customer discount cap", "Discount max uses per customer", "Discount only for registered users", "code_apply", "apply_regular_price", "force_save discount", "Allow stacking on discounted products", "Ограничение по клиентска група", "Ограничение по регион", "Стак на промо кодове"]
tags: [marketing, discounts, promotions, eligibility, stacking, customer-groups, geo-zone]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 3
---

# Discount eligibility, stacking & per-customer caps

> Part of [[marketing-discounts]]. See the hub for the other cross-cutting aspects (lifecycle, tax/VAT, storefront display, audit trail, known issues) plus per-type details.

## Purpose

This aspect covers **who** a discount applies to: customer-group and region restrictions, the registered-users gate, the per-customer cap (`maxused_user`) and the save-on-edit flag (`force_save`). Which a form offers depends on the discount type, and each is enforced on only some kinds of discount. Stacking is on [[discounts-eligibility-stacking]].

## Where to find it

**Sidebar → Marketing → Discounts → Edit form.** Field-blocks, depending on the type: **Customer groups** (all types), **Regions** (geo zone; code, Container and Code PRO), **Registered users only** (Global, code, Code PRO and Countdown forms, shown only when the target, or a Code PRO condition, is **Orders over**), **Discount limits** (`max_uses` + `maxused_user`), and **Generate a discount code** (which holds `code_apply` + `apply_regular_price` for code-types).

## Aspect pages

- [[discounts-eligibility-stacking]] — `code_apply` / `apply_regular_price` fields and rules, several no-code Orders-over discounts, Cart Rules ordering.

## What the merchant can do here

- Restrict a discount by customer group, region and registered status, cap its uses in total and per customer, and keep it on an edited order (fields below).
- Decide how a promo code stacks on product-discounted lines — see [[discounts-eligibility-stacking]].

## Settings & fields

| Field / Control | Backend key | What it does | Validation |
|---|---|---|---|
| **All groups** → **Customer groups** | `customer_groups_target` / `customer_groups[]` | An **"All groups"** switch (`customer_groups_target`, default ON); turning it OFF reveals the `customer_groups[]` multi-select to restrict to specific [[customers-custom-groups]]. | An empty list saves and acts as no group filter. |
| **Make it Global** → **Region (Geo zone)** | `all_regions` / `geo_zone_id` | A **"Make it Global"** switch (`all_regions`, default ON); turning it OFF reveals the `geo_zone_id` select to restrict to carts shipping inside one [[geo-zone]]. | Nullable; must exist. |
| **Only registered users** | `only_customer` | Limits the discount to logged-in customers, see below. | 1 / 0. The block appears only when the target is **Orders over**; for other targets the switch is not on the form. |
| **Discount limits** | `max_uses` | Total cap across all customers. NULL = unlimited. | Integer 1–100 000. |
| **Discount limit for customer** | `maxused_user` | Per-customer cap. NULL = unlimited. | Integer 1–100 000. |
| **Save the discount on your order** | `force_save` | Preserves discount on saved order despite admin edits. Rendered inside the **Discount target** block, shown only when target = "Orders over" (`order_over`) or for a Free-shipping discount on all orders. | 1 / 0. The merchant's own switch; it can be off. |

## Business rules

### Customer-group / region matching

The cart engine evaluates against the cart's customer (or the guest group if no customer). `customer_groups[]` requires membership in one of those groups; `geo_zone_id` requires the cart's location to be inside the [[geo-zone]]. That location is the **delivery address chosen for this cart**, else (or when the cart has nothing to ship) its billing address; before either is given, it is the visitor's country and region read from their IP, with no city, post code or coordinates. Customer groups and regions compose with **AND** semantics — a discount restricted to "VIP + Bulgaria" requires both. The Region block is on the code, Container and Code PRO code forms only; those discounts apply in the cart, so product pages, listings and search never show a region-restricted price (their discounted prices come from no-code discounts, which carry no region).

`only_customer = 1` is enforced for codes at entry (*"The code is valid only for registered users"*) and for no-code Orders over and Countdown discounts in the totals. The customer list applies to no-code Orders over and no-code free shipping; codes use customer groups.

### Per-customer cap

When `maxused_user` is set, the platform counts this customer's discount records on orders in counted statuses (see [[discounts-lifecycle]]). It counts records, not orders: a line-level code adds 1 for the order plus 1 per discounted line, so a limit of 2 on it is used up by one order. On Code PRO it counts across the whole campaign. A cancelled order that was already fulfilled still counts here. It counts the orders of the cart's customer record: the signed-in account, or for a guest the record of the email given at checkout ([[checkout-flow-guest-vs-registered]]). It is checked on a code at entry for a signed-in customer, and in the cart totals on every recalculation for Orders-over codes and no-code Orders over and Countdown discounts. When the limit is reached, the cart engine **clears the code from the cart entirely** and returns *"You have used this discount code the maximum number of times"*. Distinct from `max_uses` (global cap, deactivates for everyone): `maxused_user` only clears it for **this customer**.

### Strictly-greater subtotal check on `order_over`

When a code requires `order_over`, the cart subtotal must be **strictly greater than** the threshold. A 50 EUR threshold rejects a cart at exactly 50 EUR with: *"The discount could not be applied because the minimum total price of the products has not been reached."* See [[discounts-known-issues]].

### `force_save` — discount survives an order edit

When `force_save = 1` and an admin edits a saved order on [[orders-details]], the discount stays on the order even if the new cart contents no longer meet the conditions. Without it, the discount stays listed on the order, but stops being deducted while the conditions are not met. Each [[marketing-discounts-code-pro]] child code has its OWN `force_save` flag.

### Resolution order at checkout

A code at entry is checked in this order, and failing any step refuses it: **active scope** (see [[discounts-lifecycle]]) with **customer group** and **region** → **registered-only** (`only_customer`) → **per-customer cap** (`maxused_user`) → **threshold** (`order_over`) → **stacking** (`code_apply`) and **target check**. A discount link (`/cart/discount:<CODE>`) skips these entry checks: it stores the code and shows the accepted message. The stored code is looked up again, with customer group and region, each time the cart is read, so it lowers the price only while the cart passes them; a region is then decided by the cart's location at that moment (the IP country before an address, the delivery address after it). For an Orders-over code the totals also apply the registered-only rule and the per-customer cap on every recalculation, so a link takes neither a guest nor a capped customer past them, and the cart clears the code once the cap is reached. Code-types return a customer-facing message; no-code types silently don't fire.

## Related

- [[marketing-discounts]] — hub.
- [[discounts-lifecycle]] — the active-scope check (status + date + `max_uses`) that runs FIRST.
- [[discounts-known-issues]] — the strict-greater `order_over` check + Container codes + free-shipping resolution.
- [[customers-custom-groups]] — the customer-group entity used by `customer_groups[]`.
- [[geo-zone]] — the geo-zone entity used by `geo_zone_id`.
- [[apps-cart-rules]] — the more flexible composable engine.
- [[orders-details]] — admin-side order edit; `force_save` controls whether the discount survives.

## Open questions

None.
