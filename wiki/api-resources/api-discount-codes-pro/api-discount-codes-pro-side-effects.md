---
type: api-resource
resource_path: /api/v2/discount-codes-pro
http_methods: [POST, PATCH, DELETE]
related_entity: discount-code
related_features: [marketing-discounts-code-pro, marketing-discounts]
aliases: ["Discount Codes PRO side effects", "Code PRO uses recompute", "discount-codes-pro plan gating", "Code PRO cart exclusivity", "discount-codes-pro webhooks"]
tags: [api, json-api-v2, discounts, code-pro]
plan_gates: ["discount-code-pro", "discount-code-pro-generator"]
created: 2026-06-10
updated: 2026-12-11
source_count: 7
---
# Discount Codes PRO API — side effects, plan gating & cart exclusivity

> Part of [[api-discount-codes-pro]]. See the hub for the other aspects (attributes, generator, examples).

## Purpose

This aspect documents everything that happens **around** a Code PRO write that isn't captured in the request/response shape: the per-code `uses` recompute pipeline and parent-aggregate roll-up, the transactional link-table rewrites, the absence of dedicated webhooks and audit history, the plan-feature gating, the per-customer cap enforcement, and the Container-vs-PRO mutual exclusivity in the cart.

## Endpoint

Applies to all write methods on `<store-host>/api/v2/discount-codes-pro/` (`POST`, `PATCH /{id}`, `DELETE /{id}`) and `POST /api/v2/discount-codes-pro/generate`. Base URL, auth, headers: see [[json-api-v2]].

## Attributes

This aspect does not introduce new attributes; it describes the behaviour of the read-only `uses` counter and the write hooks that fire on save. The attribute reference lives on [[api-discount-codes-pro-attributes]].

## Relationships

The parent `discount` relationship is central to the side-effect behaviour: the per-code `uses` recompute also rolls up to the parent Discount's `uses`, and the bulk generator's save touches the parent (see Side effects below). Relationship definition: see [[api-discount-codes-pro-attributes]].

## Filtering & sorting

Not applicable — this aspect covers write-time behaviour. Query reference: see [[api-discount-codes-pro-examples]].

## Side effects

- **Discount-uses recompute pipeline (per code)** — each code's `uses` counter is **recomputed (not incremented)** on every related order's status change via a 10-second-delayed job on the `order-events6` queue. The **parent Code PRO Discount's `uses` is then set to `SUM(uses)`** across all child codes — one order status change triggers a per-code re-tally + parent-aggregate update. Cancelled orders free the slot back up — see [[discount-stacking]].
- **Targets and customer-groups are written transactionally in `saved`** — every `conditions[]` write deletes existing `targets` rows then re-inserts; same for `customer_groups[]`. A PATCH that omits `conditions` leaves them intact; `conditions: []` clears them; an array replaces the entire set. (Detailed PATCH semantics on [[api-discount-codes-pro-attributes]].)
- **Bool fields are cast to int on save** — `active`, `code_apply`, `apply_regular_price`, `barcode_prefix`, `only_customer` are cast via `(int)` in the adapter's `saving` hook regardless of input shape.
- **`name` defaults to `code`** — when `name` is supplied but empty, the adapter falls back to the code string itself.
- **No dedicated webhook event** for Code PRO CRUD. The platform exposes only `discount.created` / `discount.updated` / `discount.deleted`, fired from the parent Discount record. A write on Code PRO codes, `generate` included, fires none of those. See [[settings-hooks]].
- **Per-customer caps (`maxused_user`)** enforce per `customer_id` at checkout. Guest checkouts typically create one customer record per email — see [[discount-stacking]] for the edge cases.
- **No per-product attachment regeneration** — Code PRO codes are code-based, with no storefront listing badges.
- **No audit log** — no actor, no diff history, no created_by / updated_by. Only the row's `created_at` / `updated_at`.
- **Store-wide uniqueness by validation** — the API checks `code` against the store's other Code PRO codes on create and on edit and returns 422 on a collision. The check is validation only (the column has a plain index, no database UNIQUE constraint), so the admin, which checks only on create, can still produce a duplicate by editing — see [[code-pro-overview]].
- **Container vs Code PRO mutually exclusive in cart** — at checkout, a customer cannot mix a Code PRO code with Container codes in the same cart. The cart's `discount_code` and `discount_container_code` slots are mutually exclusive — entering a Code PRO code clears the Container array and vice-versa.

## Plan-feature gating

- **Code PRO availability** — creating the parent Code PRO Discount on [[api-discounts]], creating a code here (POST) and generating codes all need `discount-code-pro` on the plan; a PATCH of an existing code is not plan-checked, so codes kept after a downgrade stay editable.
- **Generator batch size** — `POST /generate` caps a call at the plan's `discount-code-pro-generator` value (5,000 when the plan sets none), never more than 10,000 per call, in random and range mode, exactly like the admin generator on [[marketing-discounts-code-pro-generator]] and the Admin GraphQL API. See [[api-discount-codes-pro-generator]].
- When a plan-feature gate fails on a parent-Discount create through [[api-discounts]], the exception surfaces as **HTTP 402 Payment Required** at the api2 handler — not 403.

## Equivalent UI

- [[marketing-discounts-code-pro]] — admin-panel per-code edit; the same recompute pipeline updates the redemption counts shown there.
- [[marketing-discounts-code-pro-generator]] — admin-panel generator (the same plan-feature cap as the API).

## Related

- [[api-discount-codes-pro]] — hub.
- [[json-api-v2]] — API hub.
- [[api-discounts]] — parent Code PRO Discount endpoint; carries the rolled-up `uses`.
- [[discount-stacking]] — uses-recompute, parent-aggregate, per-customer cap edge cases, mutually-exclusive cart slots.
- [[settings-hooks]] — `discount.*` events (no dedicated `discount_code_pro.*` event exists).

## Open questions

None.
