---
type: feature
nav_path: "Products → Product statuses"
route_name: product-statuses-index
route_path: /admin/products/statuses
aliases: ["Quantity operators", "If the quantity is dropdown", "Buy button action types", "Show as request", "Show as subscribe for quantity", "Покажи статуса като запитване", "Покажи статуса като записване за наличен", "Продължи продажбата"]
tags: [products, statuses, stock, customer-facing]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 9
---
# Product statuses — operators & action types

## Purpose

This aspect is the **field catalogue** for the two dropdowns that define a product status: the **8 quantity operators** (the "If the quantity is" dropdown) that decide WHEN the status fires, and the **4 action types** that decide what happens to the customer-facing Buy button.

> Part of [[products-statuses]]. See the hub for the related aspects (list tables, modal, evaluation, side-effects).

## Where to find it

Both dropdowns live inside the Add / Edit modal on the Product statuses screen (Sidebar → Products → **Product statuses**). See [[products-statuses-modal]].

## What the merchant can do here

- Pick a **quantity operator** to make the status fire automatically against the product's stock count (Conditional), or leave it empty for a manual (Non-conditional) status.
- Pick an **action type** to decide whether the Buy button shows, hides, or is replaced.

## Settings & fields

### The 8 quantity operators (the "If the quantity is" dropdown)

The dropdown lists 8 options. Their stored IDs (shown for support reference; the merchant only sees the labels) and dropdown order:

| ID | Label | Triggered when |
|---|---|---|
| 1 | **Equals** | Product quantity exactly matches the value. |
| 2 | **Not equal to** | Product quantity is anything except the value. |
| 3 | **Lower than** | Product quantity is strictly less than the value. |
| 7 | **Lower than or equal** | Product quantity is at or below the value. |
| 4 | **Greater than** | Product quantity is strictly above the value. |
| 8 | **Greater than or equal** | Product quantity is at or above the value. |
| 5 | **Not tracked** | The product has stock tracking turned OFF (doesn't compare against a value — used for products the merchant intentionally doesn't count). |
| 6 | **Continue selling** | The product's continue-selling flag is ON (*"Continue selling when out ot stock"* on the product editor, *"Continue selling when sold out"* in the Inventory bulk action) AND its quantity is below its minimum selling quantity (doesn't compare against a value). |

Leave the dropdown EMPTY to make this a **Non-conditional** status (manual assignment only). Operators **Not tracked** (5) and **Continue selling** (6) are non-value operators — the Quantity field is hidden for them (see [[products-statuses-modal]]).

### The 4 action types (the "Actions" dropdown)

| Action | What the customer sees |
|--------|------------------------|
| **Show "Buy" Button** | Normal: the Buy / Add-to-cart button is visible. |
| **Hide "Buy" Button** | Status badge shown, no Buy button. The customer can view the product but not order it. |
| **Show as request** | The Buy button is replaced with a "Request" button (custom text from the Button text field). Triggers a request form — typical for bespoke / quote-on-demand items. |
| **Show as subscribe for quantity** | The Buy button is replaced with a "Notify me" subscription button. The customer enters their email and gets notified when stock returns. Backed by the back-in-stock subscription system at [[products-missing-product]]. |

For the **Show as request** and **Show as subscribe for quantity** actions, a **Button text** field appears in the modal to set the substitute button's label.

## Business rules

### "Continue selling" pairs with the oversell flag

The **Continue selling** operator is the way merchants who allow oversell (per the [[products-inventory]] "Continue selling when sold out" flag) display a special status when a product goes below its minimum selling quantity. For such a variant a **Continue selling** status wins over every quantity rule (since 11.11.2026). Without one, the variant shows the first in-stock rule that matches or the store's default in-stock status; quantity rules that would hide the Buy button (out of stock, Request, Notify me) never apply to it. So customers see no sign that the item is sold out unless the merchant creates a **Continue selling** status, typically with **Show "Buy" Button** and a text like *"Ships in 7 days"*. See [[products-statuses-evaluation]].

### "Show as subscribe" connects to back-in-stock email

When a status uses **Show as subscribe for quantity**, the storefront button collects customer emails. When stock returns, nothing is sent by itself: the subscribers are reached by a campaign on a back-in-stock segment, and drop off the waiting list once a campaign has messaged them. Subscriptions and the campaign route are on [[products-missing-product]].

### "Show as request" needs no app

The **Show as request** button opens the store's built-in product-request form (`/contacts/<product URL>`) in a popup; no app is installed for it. The form, its prefilled subject and message, and where it is delivered are on [[product-status-actions-buy-button]].

## Related

- [[products-statuses]] — hub.
- [[products-statuses-modal]] — where these two dropdowns appear.
- [[products-statuses-evaluation]] — how a chosen operator is matched against variant stock at storefront time.
- [[products-inventory]] — the "Continue selling when sold out" flag.
- [[products-missing-product]] — back-in-stock subscribers (the "Show as subscribe" target).
- [[product-status-actions-buy-button]] — the data-model view of the action types.

## Open questions

None.
