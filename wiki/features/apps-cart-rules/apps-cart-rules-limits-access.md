---
type: feature
nav_path: "Marketing → Apps → Cart Rules"
route_name: apps.cart-rules.overview
route_path: /admin/apps/cart-rules
aliases: ["Cart Rules limits", "Cart Rules plan limits", "Cart Rules GraphQL", "Cart Rules API", "Generate with AI", "Cart rules permissions"]
tags: [apps, marketing, automation, rules-engine, discounts, limits, api]
plan_gates: ["cart_rules_total", "cart_rules_range", "cart_rules_conditions", "cart_rules_actions"]
created: 2026-11-17
updated: 2026-12-11
source_count: 9
---

> Part of [[apps-cart-rules]].

# Cart Rules — limits, access and programmatic access

## Purpose

The boundaries of the Cart Rules engine: what it cannot do, who can edit rules, the four plan caps, and how rules are reached programmatically (GraphQL, the AI generator). What it does is on [[apps-cart-rules]] and its aspect pages.

## Where to find it

**Sidebar → Marketing → Apps → Cart Rules** (the link, marked with the app icon, opens the rules list). The **Cart rules** card under Marketing → Discounts → **Add discount** opens the same list; on a store without the app, the app's install screen shows instead. The Overview lives at `/admin/apps/cart-rules` (route `apps.cart-rules.overview`); the rules list + editor lives at `/admin/apps/cart-rules/rules` (route `apps.cart-rules.settings`) — see [[apps-cart-rules-rules]] for the list/editor UI specifics. Routes are namespaced under `apps.cart-rules.*` (overview / settings / create / edit). Admin API endpoints are at `/admin/api/cart-rules/...`.

## What the merchant can do here

### What the merchant CANNOT do here

- Run actions other than discounts — `action_type` is fixed to **discount** (no auto-add free product, no upgrade shipping tier, no send notification).
- Trigger on browsing history, session length, or time-of-day. The filter taxonomy is fixed to cart / product / customer attributes (see [[cart-rules-conditions]]).
- Hide, force or re-price a shipping or payment method, add a cash-on-delivery fee, or condition a rule on the payment method. The only shipping effect is the free-shipping discount; which methods a cart sees is set on the methods themselves ([[shipping-provider-checkout-filters]]), and a COD fee is a payment fee ([[settings-taxes-fees]]).
- Test a rule against a fake cart before activating — no simulator. Workaround: save it Inactive, briefly activate, test, set it back to Inactive. (Draft cannot be set in the admin — see [[cart-rules-known-issues]].)
- Bulk-edit rules; export / import rules; clone a rule (no Clone action).

## Settings & fields

No settings of their own. The caps are plan features (`cart_rules_total`, `cart_rules_range`, `cart_rules_conditions`, `cart_rules_actions`), listed under *Business rules*.

## Business rules

- **Any admin can access** — no per-role gate; every staff member can create / modify / delete rules. **No audit log of edits** (only `created_at` / `updated_at` / `deleted_at`; no actor, no diff history). See [[cart-rules-known-issues]].
- **Plan-tier gating — FOUR distinct limits** — `cart_rules_total`, `cart_rules_range`, `cart_rules_conditions`, `cart_rules_actions`, each individually expandable via feature packs. See [[plan-features]] + [[plan-vs-feature-pack]].

## Programmatic access

- **GraphQL — fully supported** at `/api/gql` (queries + create / update / status / delete / sort mutations). Status enum: `INACTIVE=0, ACTIVE=1, DRAFT=2` (but Draft cannot be set via create/update — see [[cart-rules-cooldowns]]); condition-type enum `PRODUCT, CART, CUSTOMER`; action value-type enum `AMOUNT, PERCENT, FREE_SHIPPING`. Operations on a store without the app installed return *"Cart Rules app is not installed."*
- **JSON-API v2 — NOT exposed.** No `/api/v2/*` resource; integrations must use GraphQL.
- **AI generation** (*+ Generate with AI*, `POST /admin/api/cart-rules/ai`) — admin-session only; calls OpenAI directly, not [[apps-cloudio-overview|Cloudio]]. `question` max 255 chars; failures show *"Unexpected error. Please try again later"*.

## Related

- [[apps-cart-rules]] — Cart Rules hub.
- [[cart-rules-known-issues]] — Draft cannot be set in the admin; no audit log.
- [[cart-rules-cooldowns]] — Draft status via create/update; lifecycle.
- [[plan-features]] / [[plan-vs-feature-pack]] — the four `cart_rules_*` caps + feature-pack expansion model.
- [[apps-cloudio-overview]] — contrast: Cart Rules AI calls OpenAI directly, NOT Cloudio.
- [[json-api-v2]] — what the REST surface covers (Cart Rules is NOT there).

## Open questions

None.
