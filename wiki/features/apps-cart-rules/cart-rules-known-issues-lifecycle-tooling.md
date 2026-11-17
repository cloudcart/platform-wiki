---
type: feature
nav_path: "Apps → Cart Rules → Known issues"
route_name: ""
route_path: ""
aliases: ["Cart rule draft status", "Restore deleted cart rule", "Cart rule audit log", "AI cart rule generator errors", "Cart rules REST API"]
tags: [apps, cart-rules, marketing, promotions, known-issues, lifecycle, ai]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 4
---

> Part of [[cart-rules-known-issues]] (itself part of [[apps-cart-rules]]).

# Cart Rules — Known issues: lifecycle and tooling

## Purpose

The known issues that concern a rule's lifecycle and the tools around it rather than how it matches a cart: status, deletion, edit history, the AI rule generator and the API surface. Each entry gives the symptom, cause, and mitigation. Matching and evaluation issues are on [[cart-rules-known-issues]].

## Where to find it

No admin screen surfaces these — they appear at evaluation time as *"the rule doesn't fire when it should"* / *"fires when it shouldn't"* tickets.

## What the merchant can do here

Identify which issue matches the symptom, then apply its mitigation. The implication line in each entry is what support should tell the merchant.

## Settings & fields

No merchant-editable settings live here — every entry is an engine-level constraint. The workarounds change the rule's configuration to **avoid** the problematic shape.

## Business rules — the catalogue

### By-design — Draft status exists internally but is unreachable

The lifecycle is binary at the merchant level: **Active / Inactive**. A third "Draft" state exists internally but cannot be set anywhere — the form, the status toggle, and the status-change endpoint accept only Active or Inactive. Use `status=Inactive` for "exists but doesn't fire". See [[cart-rules-cooldowns]] for the full lifecycle.

### By-design — Soft-deleted rules are not restorable through the UI

Deleting keeps the data, but there is **no Restore** in the UI and the list hides deleted rules; recovery needs CloudCart support with database access. Use Inactive for a pause, Delete only for "truly gone".

### By-design — No audit log of edits

Only created / updated / deleted times are kept — no actor, no diff, no revision history — so *"who disabled this?"* is unanswerable and a prior configuration cannot be restored.

**Mitigation:** merchants needing an audit trail must keep their own change log outside the platform. See [[cart-rules-cooldowns]] for the permission model that makes this worse on multi-admin plans (every admin can edit cart rules — no per-role restriction).

### By-design — AI-generated rules are NOT validated before the editor

The AI rule generator (`POST /admin/api/cart-rules/ai`) drops its output **straight into the create-rule form** without validating first; validation runs only on Save. So the merchant may see a partially-broken structure they must fix before Save accepts it (errors on Save are the standard schema errors). Review every AI-generated rule before saving — deviations are rare but possible.

### By-design — AI generation failures hide the upstream error

All AI failures (rate-limit, timeout, malformed output, etc.) return the generic *"Unexpected error. Please try again later"*. The real cause is logged on the server but not shown to the merchant — rate-limiting in particular is invisible. If it consistently fails, escalate to support with the timestamp.

### By-design — No JSON-API v2 surface

There is **no JSON-API v2 resource for Cart Rules** — the `/api/v2/*` REST surface has no cart-rule endpoint, unlike most other catalog / marketing entities. Programmatic CRUD must use the GraphQL API (`/api/gql`). See [[apps-cart-rules]] under *Programmatic access* for the operations, and [[json-api-v2]] for what REST covers.

## Related

- [[cart-rules-known-issues]] — known-issues hub (matching and evaluation).
- [[cart-rules-cooldowns]] — lifecycle, soft-delete, audit-log and permission model.
- [[apps-cart-rules]] — hub; *Programmatic access* operations.
- [[json-api-v2]] — what the REST surface covers (Cart Rules is NOT there).

## Open questions

None.
