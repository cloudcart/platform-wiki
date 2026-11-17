---
type: feature
nav_path: "Orders → + Add order → Wizard structure → Side panel"
route_name: admin.orders.add
route_path: /admin/orders/add
aliases: ["Add order side panel", "Add order side panel structure", "Add order panel layout", "Manual order panel regions", "Add order legacy entry point"]
tags: [orders, manual, smarty, draft, wizard, side-panel]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 4
---

> Part of [[orders-add]]. Aspect of [[orders-add-wizard]] (the two-step wizard, the offline vs online **Create order** branches, the after-save redirect).

# Add order — step-1 side panel

## Purpose

Step 1 of the manual-order wizard is a slide-in side panel that captures only the **who** and the **where** (customer + delivery target). This page documents that panel: its layout regions, how it opens, closes and saves, the two entry-point templates behind it, and the stack it is built on.

## Where to find it

The wizard opens from [[orders]] → header **+ Add order** button. The panel slides in from the right edge of the screen (not a full-page navigation). Route: `/admin/orders/add` (GET to load the form, POST to `/admin/orders/add/save` for step 1).

## What the merchant can do here

### Side-panel structure (verified — sections)

The panel is built from a single form (`#ManualOrder`) with these layout regions:

| Region | Contents |
|---|---|
| **Fixed top bar** | Title + Cancel button + Save/Next button. |
| **Main column — products block** | Empty-state with *"Add products to this order…"* alert + centred **+ Add product** button. Wrapped in the same `order-table` markup as [[orders-details]] but with zero data. Subtotal + Total show `0.00`. |
| **Main column — note** | Disabled `note_administrator` textarea (placeholder *"Type here…"*) — only enabled once products exist (after step 2 lands on details). |
| **Sidebar — Customer card** | Google Maps thumbnail (default centred on Europe lat/lng) + **Customer** autocomplete + **+ Add customer** link that opens the customer-create panel from [[customers]]. See [[orders-add-customer]]. |
| **Sidebar — Delivery method radio block** | One radio per supported type. See [[orders-add-delivery-methods]]. |
| **Sidebar — Shipping method block** (hidden until delivery method picked) | Conditional sub-panel that swaps based on the radio selection. |
| **Sidebar — Address-create slot** (hidden until delivery method = address) | Renders a *"Add new address"* link once customer is selected; the link opens the customer-address create panel inline. See [[orders-add-address-handling]]. |

### Side-panel mechanics

The panel slides in from the right edge (the platform's standard side-panel UX). The merchant can:

- Click outside / Escape / the X icon to close (no save).
- Click Cancel to close.
- Click Save / Next to commit step 1.

Save uses `ajaxForm` — submits via AJAX, shows toast on success, navigates to the new order's details page in preview mode.

### Legacy vs modern entry points

The platform has two related entry-point templates:

- **`add.tpl`** (the legacy first-step shortcut) — minimal form with **Customer picker** + **Shipping address picker**. After selecting a customer, the city / shipping address list auto-populates from the customer's saved addresses ([[customers-details-shipping-addresses]]).
- **`add_new.tpl`** (the modern unified panel) — full order summary template scaffolded with empty data. The merchant adds products, configures customer + addresses, picks payment + shipping. POSTs to step 1's save endpoint which creates the order in DRAFT state.

The modern panel is essentially a blank version of the order details page in draft mode — same layout, same sections, but starting from zero.

### Smarty / jQuery / Select2 stack

- Customer + address pickers use Select2 with AJAX URLs.
- Form submission uses platform's `ajaxForm` helper.
- The panel itself uses the platform's side-panel framework (`data-dismiss="panel"`).
- No Vue components are involved on this flow.

## Settings & fields

The wizard itself has no settings. Step-1 required fields are documented on [[orders-add-validation-save]]. Step-2 fields are documented on [[orders-details]].

## Business rules

- **The merchant cannot skip step 1.** Products, payment, and shipping cannot be configured on the slide-in panel — they always go through step 2 on [[orders-details]].
- What happens after **Save / Next** (the draft creation and the redirect into `?preview=true`) is on [[orders-add-wizard]] and [[orders-add-draft-state]].

## Related

- [[orders-add]] — hub.
- [[orders-add-wizard]] — the wizard structure this panel is step 1 of.
- [[orders-add-customer]] — the Customer card.
- [[orders-add-delivery-methods]] — the Delivery method radio block.
- [[orders-add-address-handling]] — the Address-create slot.
- [[orders-add-validation-save]] — required fields at step-1 save.
- [[customers-details-shipping-addresses]] — saved-addresses list referenced by the picker.
- [[customers]] — the customer-create panel opened by **+ Add customer**.

## Open questions

None.
