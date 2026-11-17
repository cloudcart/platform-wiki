---
type: concept
nav_path: "Concept → Plan gates and limits → Plan gates vs other restrictions"
aliases: ["Plan gate vs role permission", "Plan gate vs validation error", "402 vs 422", "Plan gate vs trial restriction", "Plan gate vs app installation", "Plan gate vs cart rule", "Ограничения на плана"]
tags: [billing, plans, gating, permissions, troubleshooting, concepts]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 2
---

> Part of [[plan-gates]]. How a plan gate differs from the other things that can stop a merchant's action: role permissions, app installation, trial / sandbox restrictions, cart rules and validation errors.

# Plan gates vs other restrictions

## Definition

A plan gate restricts what the *store* can do, based on what was paid for. Other restrictions look similar to the merchant but come from a different rule, show a different message and have a different recovery path.

## Scope

Covered: the five restrictions most often confused with a plan gate. How gates themselves are enforced is on [[plan-gates-enforcement-points]].

## Contrasts

- **Plan gates vs. role permissions**: plan gates restrict what the *store* can do (based on what was paid for). Role permissions ([[merchant-roles]]) restrict what an individual *staff member* can do (based on their assigned role). A Pro-plan store with a "Stock manager" staff role: the plan allows discounts, the role does not allow that staff member to edit them. Both gates must pass for the action to succeed.
- **Plan gates vs. feature flags / app installation**: plan gates are paywalls (paid services), while feature flags / apps are install-toggles. A feature can be both — e.g., the Multi-warehouse app must be installed *and* the plan must have `multi-warehouse: true`. Apps without plan gates work on every plan; gated apps redirect to the paywall when installed on a non-supporting plan.
- **Plan gates vs. trial / sandbox restrictions**: a plan-gate failure says "this isn't included in your plan, upgrade or buy a pack." A trial / sandbox restriction says "your free Start Up plan is about to expire because you haven't logged in for 30 days" — a different message, a different recovery path. See [[plan-gates-trial-and-catalogs]].
- **Plan gates vs. cart-rule restrictions / discount stacking**: those are storefront-side promotion rules (see [[discount-stacking]]). Plan gates are admin-side paywalls — they decide whether the merchant can even *create* a Code-PRO discount, not whether one will stack at checkout.
- **Plan gates vs. validation errors**: a plan-gate response is HTTP 402 (Payment Required) with a paywall payload — the frontend renders the "Upgrade your quota from here" link. A validation error is HTTP 422 with field-level messages. The merchant sees a different modal for each. See [[plan-gates-enforcement-points]].

## Where it applies

- [[merchant-roles]] — staff role restrictions; both gates must pass.
- [[plan-gates-trial-and-catalogs]] — trial / sandbox expiry.
- [[discount-stacking]] — storefront-side promotion rules.
- [[plan-gates-enforcement-points]] — the 402 response and paywall.

## Related

- [[plan-gates]] — hub.
- [[plan-features]] — the paywall screen.
- [[plans]] — the plan catalog.

## Open Questions

None.
