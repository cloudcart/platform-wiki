---
type: feature
nav_path: "Dashboard"
route_name: dashboard
route_path: /admin/
aliases: ["Onboarding checklist", "Setup your store", "Switch to Full Dashboard", "Go live", "Switching to Live Environment", "Skip this step"]
tags: [dashboard, home, onboarding, go-live]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 9
---

> Part of [[dashboard]]. The **Setup your store** checklist on the Dashboard of a Sandbox / pre-Live store: its 9 steps, **Switch to Full Dashboard**, and the Go Live confirmation.

# Dashboard — onboarding checklist and go live

## Purpose

Walks a new store through the 9 setup steps, then switches the Dashboard to its full layout and moves the store from Sandbox to Live.

## Where to find it

The Dashboard (`/admin/`, the default route after login) of a store whose onboarding is incomplete: the **Setup your store** card at the top, and the Go-live module in the page corner.

## What the merchant can do here

### Walk the onboarding checklist (Sandbox / pre-Live stores)

A CloudCart Pay 0% fee banner can show under the payment step: see [[cloudcart-pay-pricing]].

The **Setup your store** card surfaces a 9-step checklist. Each step is an accordion row with an icon, a title (e.g., *"Add products to your store"*), a status indicator (orange dot if pending, green badge-check if complete), a description, a "Conditions for completing the tasks" bullet list, and a **primary CTA button** that routes to the screen where the step is completed. Skippable steps also show a **Skip this step** link that force-marks the step done; the SSL step shows a warning info-box when no domain is set yet (the merchant needs a domain first).

The 9 steps, here by key. On screen, open steps come first, in the order plan, orders, domain, ssl, gdpr, products, payment, shipping, go_live.

| Step key | Label | Skippable | CTA destination |
|---|---|---|---|
| `products` | Products add | NO | products-list#add-product |
| `payment` | Payment methods | NO | admin.payments#add-payment |
| `shipping` | Shipping methods | NO | admin.shippingProviders#add-shipping |
| `orders` | Orders checklist (3 test orders) | NO | opens storefront in new tab; falls back to /admin/orders |
| `gdpr` | GDPR install + pages | YES | apps.gdpr.settings |
| `domain` | Custom domain | YES | domains.settings#add-domain |
| `ssl` | Install SSL | YES | domains.settings#add-ssl (or #add-domain if no domain yet) |
| `plan` | Plan selection | NO | opens Plan-picker modal |
| `go_live` | Go live | NO | opens `Switching to Live Environment` confirm modal |

A progress bar at the top shows *"{processed} of {total} steps completed"* with a green progress fill.

### Switch to Full Dashboard (after all 9 complete)

When all steps are complete, the **Switch to Full Dashboard** button appears centered above the steps. Clicking it flips the layout to the full-data dashboard (statistics box + charts) and persists the choice. This is **irreversible per-store** — the onboarding checklist is gone for good once dismissed.

### Confirm Go Live (modal)

The `go_live` step opens the **Switching to Live Environment** confirmation modal:

- Body text: *"Please confirm that you want to move to the live environment. Note that this action is irreversible."*
- **Confirm** flips the store from Sandbox to Live and deletes the test orders and customers ([[site-entity-lifecycle]]).
- On failure, the modal shows an inline error box *"Something went wrong, please try again later"*.
- If the merchant doesn't have an active plan AND the plan step is not done → opens the Plan picker first instead.

### Go-live trigger (corner overlay)

A persistent floating module in the page corner that triggers the Go-live flow when the merchant is ready — same flow as the `go_live` checklist step.

## Settings & fields

No settings of its own: each step's completion flag drives the checklist and the Dashboard layout ([[dashboard]]).

## Business rules

### Plan modal opens from inside the checklist

The Plan step's CTA opens the usual **Plan-picker modal**; a successful checkout marks the step complete.

## Related

- [[dashboard]] — the Dashboard hub and its other panels.
- [[site-entity-lifecycle]] — Sandbox → Live and the test data it deletes.
- [[cloudcart-pay-pricing]] — the CloudCart Pay 0% fee banner.
- [[products-products]] — destination of the Add Products CTA.
- [[settings-shipping]] — Shipping methods step.
- [[settings-payment-providers]] — Payment methods step.
- [[settings-domains]] — Domain + SSL steps.
- [[apps-gdpr-overview]] — GDPR step.

## Open questions

None.
