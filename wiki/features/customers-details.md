---
type: feature
nav_path: "Customers → Customer details"
route_name: customers-details
route_path: /admin/customers/details/:id
aliases: ["Customer details", "Customer profile", "Профил на клиент", "Детайли на клиент"]
tags: [customers, profile, detail]
plan_gates: ["customers"]
created: 2026-05-21
updated: 2026-11-17
source_count: 14
---

# Customer details

## Purpose

The **per-customer profile page** — opens when the merchant clicks a row in [[customers]]. A two-column layout with a tab strip beneath; the single source of truth for one customer: identity, lifetime KPIs, internal notes, tags, ban state, default address, full order / payment / address history.

Used when the merchant needs to look up an order someone phoned about, update preferred shipping addresses, check lifetime value before granting a discount, ban / unban, manually confirm an unverified email, or delete the record.

It is a **hub-and-tabs container**: the detail page owns the insights, identity card, note, Metafields card, tags picker, ban-reason card, and default-address card; every other surface lives on its own sub-tab. If the URL points to a non-existent customer ID, the page shows an error toast and no customer data.

## Sub-pages (in this cluster)

This page is split into 7 aspect pages, each covering one well-scoped slice. Drill into the aspect that matches the question — do not read every page.

- [[customer-details-identity-card]] — left-column identity card, insights KPI module, note card, Metafields card, tags picker, edit-pencil dropdown actions.
- [[customer-details-tab-strip]] — the sub-tab navigation; which tabs render, route names, conditional Wallet and Reviews tabs.
- [[customer-details-ban-flow]] — Ban customer modal (required reason), one-click Remove ban, ban-reason card on the right column.
- [[customer-details-email-verification]] — *Email not verified* indicator, Confirm email address (bypass), Send confirmation email (regenerate code).
- [[customer-details-default-address]] — right-column default address card with Google Map preview, separate query, empty state vs filled state, edit modal entry point.
- [[customer-details-delete]] — Delete customer dropdown action, cascade effects (cart, subscriber, webhook), auto-redirect, hard-delete-only.
- [[customer-details-api-and-plan-gates]] — JSON-API v2 access and side effects, admin-only actions, the `customers` plan gate.

## Where to find it

From [[customers]] → click any row → opens `/admin/customers/details/:id`.

The page is hosted inside the Customers wrapper, so the page header still shows the customer's full name, the **Ban / Remove ban** button, the dropdown with **Delete customer**, and the **"Banned"** chip when applicable.

## What the merchant can do here

The detail page surfaces six interaction zones, each documented on its own aspect page:

- **Insights + Identity + Note + Metafields + Tags** (left column) — lifetime KPI panels with the wallet balance, identity card with pencil-dropdown, conditional 191-char-capped note, the customer's metafields with their own save bar, and a tags picker that adds tags (a picker squeezed to a few pixels after visiting the Dashboard was a display fault fixed on 16.11.2026; a reload clears it, see [[dashboard]]). See [[customer-details-identity-card]].
- **Ban-reason card** (right column, conditional) — visible only when banned; the reason the merchant typed at ban time. See [[customer-details-ban-flow]].
- **Default address card** (right column) — field table + Google Map preview, or empty-state *+ Add address*. See [[customer-details-default-address]].
- **Sub-tab navigation** — Overview / Shipping / Billing / Orders / Products / Payments / [[virtual-wallet-customers|Wallet]] (+ conditional Reviews). See [[customer-details-tab-strip]].
- **Page-header actions** — Ban customer, Remove ban, Delete customer (inherited from the Customers wrapper). See [[customer-details-delete]].
- **Email verification overrides** — manual Confirm email / Send confirmation email on the identity-card pencil dropdown. See [[customer-details-email-verification]].

### What the merchant CANNOT do here

- View login history / device sessions for the customer.
- Sign in as the customer from this page. The login icon is on the row in the customers list; see [[customers-sign-in]].
- Roll back the customer's email change history.

## Settings & fields

The detail page is primarily a layout / navigation container. Editable fields live in:

- The identity-card pencil-dropdown → opens the **Create / Edit Customer panel** (see [[customers-create-modal]] for the full field list and [[customer-details-identity-card]] for entry points).
- The customer note card → opens the same panel with the note field focused.
- The **Metafields** card (inline, with its own save bar).
- The customer tags picker (inline, no modal).
- The per-sub-tab forms — addresses ([[customers-details-shipping-addresses]] / [[customers-details-billing-addresses]]) allow address CRUD.

## Business rules

### Real-time customer data sharing across sub-tabs

The detail page loads the customer record once and shares it across all sub-tabs (Overview, Orders, Addresses, etc.). So when the merchant edits the customer in the modal, every sub-tab shows the new data without a page reload.

The default-address card refreshes independently — an address-only change updates just that card, not the whole customer record. See [[customer-details-default-address]].

### Notes are admin-only

Notes are NEVER shown to the customer. They're for internal record-keeping (e.g., *"called complaining about late delivery 2026-04-12 — refunded 50 EUR as goodwill"*, *"wholesale customer — always 30-day NET payment"*). Hard-capped at 191 characters server-side — see [[customer-details-identity-card]].

### Ban reason

The ban reason shows to admins on this page. The customer sees it in the message when they try to log in or check out. See [[customer-details-ban-flow]].

### Reviews tab is conditional

The Reviews sub-tab appears only when the [[apps-product-review]] app is installed AND active. See [[customer-details-tab-strip]].

### Permission

This page requires the **customers** permission section. Per [[settings-staff]] restrictions, moderators may see only customers in specific groups depending on their permission grants.

## Programmatic access and plan gates

Customer records can be read, updated and deleted through JSON-API v2 with the same webhooks and cascades as this page; the manual email-verification overrides are admin-only. The `customers` plan cap blocks only creating new customers, never viewing or editing an existing one.

Aspect pages:

- [[customer-details-api-and-plan-gates]] — the API endpoints, side effects and admin-only actions, and the `customers` plan gate.

## Related

- [[customers]] — parent list page.
- [[customer-details-identity-card]] — identity, insights, note, tags.
- [[customer-details-tab-strip]] — sub-tab navigation.
- [[customer-details-ban-flow]] — ban / remove-ban flows.
- [[customer-details-email-verification]] — verification + manual override flows.
- [[customer-details-default-address]] — default address card.
- [[customer-details-delete]] — delete customer cascade.
- [[customer-details-api-and-plan-gates]] — API access and plan gates.
- [[customers-details-overview]] — Overview tab.
- [[customers-details-shipping-addresses]] — Shipping addresses tab.
- [[customers-details-billing-addresses]] — Billing addresses tab.
- [[customers-details-orders]] — Orders history tab.
- [[customers-details-products]] — Products bought tab.
- [[customers-details-payments]] — Payments tab.
- [[virtual-wallet-customers]] — Wallet tab.
- [[customers-details-reviews]] — Reviews tab (conditional).
- [[metafields-definitions]] — the definitions behind the Metafields card.
- [[customer]] — entity page.
- [[customer-group]] — customer-group definitions used in the identity card.
- [[settings-staff]] — permission grants for the Customers section.
- [[settings-hooks]] — `customer.updated` webhook fires on edits made here.
- [[marketing-segments]] — segments built from customer tags shown here.
- [[subscriber-vs-customer]] — the customer-record vs marketing-subscriber distinction behind the Marketing flag + tag propagation.
- [[apps-product-review]] — gates the Reviews sub-tab.

## Open questions

None.
