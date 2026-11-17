---
type: feature
nav_path: "Customers → Customer details"
route_name: customers-details
route_path: /admin/customers/details/:id
aliases: ["Customer API side effects", "Customer details JSON-API", "Customer record plan limit", "customers plan gate"]
tags: [customers, profile, api, plan-gates]
plan_gates: ["customers"]
created: 2026-11-17
updated: 2026-11-17
source_count: 14
---

> Part of [[customers-details]]. What an integration can do to a customer record through JSON-API v2 compared with this page, and how the `customers` plan cap applies to the customer details page.

# Customer details — API access and plan gates

## Purpose

Maps the customer details page's actions to their JSON-API v2 equivalents and side effects, and states which actions the `customers` plan-feature can block.

## Where to find it

From [[customers]] → click any row → opens `/admin/customers/details/:id`.

## What the merchant can do here

Every action on the page is listed on [[customers-details]]; this page covers which of them an integration can also do, and which a plan limit can block.

## Settings & fields

None of its own — see [[customers-details]].

## Business rules

The rules are the two sections below.

## Programmatic access

Customer records can be read and updated via **JSON-API v2** — see [[api-customers]] for endpoints, attributes, and validation. Related resources have their own endpoints: shipping/billing addresses ([[api-customer-shipping-address]], [[api-customer-billing-address]]) and tags ([[api-customer-tags]]).

**Side effects.** A PATCH fires the `customer.updated` webhook, as the identity-card Edit panel does. An email change through the API goes through a pending-confirmation flow (see [[customer-details-email-verification]]). The 191-char note cap is enforced server-side, a tag change is propagated to the Subscriber record, and a marketing toggle triggers a segment recompute.

**"Confirm email address" and "Send confirmation email"** (manual overrides) are NOT in JSON-API v2 — they have admin-only endpoints. See [[customer-details-email-verification]].

**DELETE mirrors the dropdown**: cart cascade-deleted, Subscriber record removed, `customer.deleted` webhook fires, past orders kept (orphaned with snapshot data), no soft delete. See [[customer-details-delete]].

See [[json-api-v2]] for authentication, rate limit, and the side-effects principle.

## Plan gates

This feature is gated by these plan-features (see [[plan-gates]], [[plan-vs-feature-pack]], [[plan-features]]):

| Mapping | Shape | What it controls |
|---|---|---|
| `customers` | Numeric (max customer records) | Same store-wide customer-record cap as [[customers]]. Viewing/editing existing customers is NOT gated. The cap only blocks creating NEW customers (**+ Add customer**, storefront registration, or JSON-API v2 POST); visiting the detail page for an existing customer never trips it. |

Read/update/delete of an EXISTING customer is permission-gated only; plan gating is enforced at creation. Numeric gates extend via packs ([[plan-vs-feature-pack]]).

## Related

- [[customers-details]] — the customer details hub.
- [[api-customers]] — the customers API resource.
- [[customer-details-email-verification]] — pending-confirmation flow and manual overrides.
- [[customer-details-delete]] — the delete cascade.
- [[customers]] — the store-wide customer cap.
- [[json-api-v2]] — authentication, rate limit and the side-effects principle.

## Open questions

None.
