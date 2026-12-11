---
type: feature
nav_path: "Marketing → Discounts"
route_name: discounts-list
route_path: /admin/marketing/discounts, /admin/marketing/discounts/edit/:id
aliases: ["Discount plan limits", "Discount plan gates", "How many discounts can I create", "This feature is not enabled for your plan", "total_discounts", "discount_global", "discount_coupon", "Лимит на отстъпките по план"]
tags: [marketing, discounts, plan-gates, limits]
plan_gates: ["total_discounts", "discount_global", "discount_fixed", "discount_coupon", "discount_quantity", "discount_banner", "discount-code-pro", "discount-code-pro-generator"]
created: 2026-11-17
updated: 2026-12-11
source_count: 8
---

> Part of [[marketing-discounts]]. Per-type plan details are on each type's own plan-gate page (see Related).

# Discounts — plan gates

## Purpose

The plan counters that limit how many discounts of each kind a store can have, which counter each kind uses, when the check runs (create, and an edit that changes the kind) and what each path answers at the limit. Use it for *"why can't I create another discount?"*.

## Where to find it

**Sidebar → Marketing → Discounts.** The Discounts list and the **+ Add discount** cards show no "used / limit" figure; a limit shows only as the refusal of a save that goes over it, and only the **Discount code** (Code PRO) card checks the plan before its form opens. The model behind them is on [[plan-gates]], [[plan-vs-feature-pack]] and [[plan-features]].

## What the merchant can do here

- Free a slot by deleting a discount — usage counts discounts whether active or not; only deleting lowers it.
- Keep editing discounts kept after a downgrade, as long as the edit keeps the discount's kind.

## Settings & fields

### Plan gates

Plan counters on discounts track how many discounts of a kind a store has (see [[plan-gates]], [[plan-vs-feature-pack]], [[plan-features]]). Usage counts discounts whether active or not; only deleting lowers it:

- `total_discounts` — the overall count of the discounts in the Discounts list; once it is reached, creating any of them is refused, on every path. Labels and banners are kept apart and count only in their own counters.
- `discount_global` — no-code Flat / Percent / Shipping with `code_apply` off, which includes Countdown. A Container is saved with `code_apply` on, so it does not count here, and a full `discount_global` does not stop creating one.
- `discount_coupon` — discounts holding their own code.
- `discount_fixed` — Fixed per-product discounts.
- `discount_quantity` — Quantity discounts.
- `discount_multi_coupon` — Container discounts and the codes generated for them (on / off).
- `urgency_timers` — switching an end-date countdown timer on, in listings or on the product page (on / off). A timer already on keeps showing on the storefront after a downgrade.
- `discount_banner` / `discount_labels` — visual Banner / Label (see [[products-banners-labels]]).
- `discount-code-pro` (boolean) — whether Code PRO is available at all.
- `discount-code-pro-generator` (numeric) — max codes per bulk-generator run.

## Business rules

### When the check runs and what it answers

**The same check runs on every path** (the admin form, the Admin GraphQL API and JSON-API v2), when a discount is **created** and when an edit **turns it into another kind** (adds a code, makes it a Container, changes its type). The feature checked is: Code PRO → `discount-code-pro`; a Container → `discount_multi_coupon`; any other discount with its own code → `discount_coupon`; Fixed → `discount_fixed`; Quantity → `discount_quantity`; Flat / Percent / Shipping / Countdown without a code → `discount_global`; Label → `discount_labels`; Banner → `discount_banner`. An on/off feature blocks while it is off; a numeric one once usage has reached the limit. Switching a countdown timer on also needs `urgency_timers` (a timer already on, e.g. kept after a downgrade, can be re-saved), and every new discount except labels and banners counts toward `total_discounts`. An edit that keeps the discount's kind is never refused, so discounts kept after a downgrade stay editable. For a per-kind feature the admin answers HTTP 403 *"This feature is not enabled for your plan. To access it, please upgrade your plan."* (Bulgarian: *"Тази функционалност не се поддържа от вашия план. За да я достъпите, повишете плана си."*) with the plans that include it, and the admin then opens its 403 page (`/admin/error-403`, *"You don't have permissions to visit this page"*), which does not repeat that message. At the `total_discounts` limit the form stays open and shows the error notice *"Maximum number for your current plan is reached! Upgrade to add more."* (*"Максималният брой за настоящия абонаментен план е достигнат. Повишете плана, за да добавите още."*). Either way nothing is saved; the Admin GraphQL API answers with a plan error and JSON-API v2 with **HTTP 402 Payment Required** ([[plan-gates-enforcement-points]]). Code PRO batches are capped by `discount-code-pro-generator` (at most 10,000 codes per call) and Container code generation by 1,000 codes per call, on every path.

## Related

- [[marketing-discounts]] — hub.
- [[marketing-discounts-type-cards]] — the kinds of discount the counters map to.
- [[plan-gates]] / [[plan-vs-feature-pack]] / [[plan-features]] — the plan-feature model.
- [[plan-gates-enforcement-points]] — what each path answers at the limit.
- [[percent-discount-plan-gates]] / [[fixed-discount-plan-gates]] / [[quantity-discount-plan-gating]] / [[marketing-discounts-countdown-plan-gates]] / [[shipping-discount-plan-gates-api]] — per-type plan pages.
- [[products-banners-labels]] — Banner / Label counters.

## Open questions

None.
