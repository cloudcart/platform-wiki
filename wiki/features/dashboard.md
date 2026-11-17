---
type: feature
nav_path: "Dashboard"
route_name: dashboard
route_path: /admin/
aliases: ["Dashboard", "Home", "Начален екран", "Табло"]
tags: [dashboard, home, onboarding]
plan_gates: []
created: 2026-05-21
updated: 2026-11-17
source_count: 9
---

# Dashboard

## Purpose

The **Dashboard** is the merchant's home screen — the page that loads when they sign in or click the CloudCart logo. It is a stack of independent panels: the **onboarding checklist** (Setup your store — 9 steps), **quick stats** for the day, **headline charts** pulled from [[analytics]], the **Smart daily actions** recommendation widget ([[dashboard-smart-actions]]), and **promotional banners** (current offer, release notes, account-manager card, support card, CloudCart Capital financing, Backup).

The layout adapts to onboarding state:

- **Sandbox / onboarding incomplete** — top half is dominated by the onboarding checklist accordion; bottom half shows Support + Account Manager cards. Charts hidden.
- **Onboarding complete (Live store)** — top half shrinks to a greeting + offer; bottom half shows the full analytics charts + Statistics box + Backup banner.

Once the merchant completes ALL 9 steps, the **Switch to Full Dashboard** button appears; clicking it persists onboarding completion and the layout flips permanently.

## Where to find it

- The default route after login. URL `/admin/` (route `dashboard`).
- The CloudCart logo in the topbar always routes here.

## What the merchant can do here

### See greeting + offer (always)

- **Greeting** — *"Hello, {firstName}!"*.
- **Offer** card — the latest open offer, from the account manager or a partner, with **View offer**. See [[offers]].

### Connect the store to an AI agent (always)

A card with a **New** badge, *Connect your store to an AI agent*, with the button **Copy the setup instruction**. The merchant pastes the copied sentence into their AI agent, which then connects itself to the store. See [[ai-agent-connect]].

### Walk the onboarding checklist and go live (Sandbox / pre-Live stores)

The **Setup your store** card lists 9 steps (products, payment, shipping, orders, GDPR, domain, SSL, plan, go live) under a progress bar. Once all are complete, **Switch to Full Dashboard** flips the layout for good; the `go_live` step, or the Go-live module in the page corner, opens the irreversible **Switching to Live Environment** confirmation.

Aspect pages:

- [[dashboard-onboarding-checklist]] — each step's label, skip rule and destination, **Switch to Full Dashboard**, the Go Live modal, the corner Go-live trigger and the Plan step.

### View quick stats (Statistics panel — full dashboard only)

Four clickable counter tiles:

| Tile | Counter source | Click destination |
|---|---|---|
| **New orders** | Orders with `status IN (pending, paid) AND statusfulfillment = not_fulfilled` | filtered orders list |
| **Abandoned orders** | Active abandoned-cart count | `/admin/abandoned` |
| **Out of stock products** | Products with `quantity = 0 AND tracking = 1` | filtered products list |
| **Total customers** | All customers count | `/admin/customers/` |

A **Pending wallet transactions** tile joins them when credits await approval, and opens the filtered list on [[virtual-wallet-transactions]]. It is hidden at 0.

If the merchant's plan disallows the Statistics panel feature, a yellow upgrade-plan banner is shown instead.

### View headline charts (full dashboard only)

Three live chart panels rendered from the [[analytics-pipeline]]:

- **Total Sales** — line chart.
- **Cart conversion funnel** — funnel chart.
- **Percentage of orders** — bar chart, distribution across statuses.

All three cover the last 30 days; other ranges are on [[analytics]].

### See Backup banner

The **Backup banner** advertises the [[backup]] feature when the store is on a plan that supports it but hasn't enabled it yet. Dismissible per session. Its title, description and feature list are light text on the purple banner, readable in the light and dark admin themes ([[admin-appearance]]).

### Account-manager + Support cards

- **Account Manager** card — shows the assigned CSM with a **Book a meeting** button (only when the active plan has `csm_meetings: enabled`); a secondary card lists upcoming meetings.
- **Support** card — always shown post-onboarding. Quick links to help center + ticket. A **Support meeting** card appears only when the plan has `support_meetings: enabled`.
- **CloudCart Capital** card — financing offer banner.
- **Release notes** card (*UpdateMaster AI* in the code's English) — CloudCart's own changelog: the newest entry with its date; **View more releases** loads older ones five at a time. CloudCart writes the entries and stores them centrally; they are not in the wiki.

## Settings & fields

The dashboard itself has no configurable settings — visibility of panels is driven by:

- The store's onboarding state (each step's completion flag).
- The active plan's feature flags (`support_meetings`, `csm_meetings`).
- The sidebar navigation — the dashboard route must be visible; if not, only the greeting is rendered.

## Business rules

### Visibility gate via sidebar navigation + permission

The full dashboard body renders **only when** the dashboard route is visible in the sidebar navigation AND the merchant's role has the **Dashboard** (`dashboard`) permission grant from [[settings-staff]]. Owners always pass; a moderator without it sees only the greeting title. Each dashboard sub-module also calls into another pillar (orders, customers, products, marketing, reports) and re-checks that pillar's own permission — so a moderator with `dashboard` but not `orders` may see an empty Orders tile while another module renders normally.

### Stats counters only render when non-zero

The Statistics panel hides when all four counters (new orders, abandoned, out-of-stock, customers) are zero; otherwise only the non-zero tiles show.

### Other screens no longer change shape after the Dashboard (fixed 16.11.2026)

Until 16.11.2026, after the Dashboard or Analytics had been opened, cards on screens visited afterwards in the same session could be restyled until a full page reload: centred, stretched to a tall minimum height, and on customer details the tags selector squeezed to a few pixels (also on Settings screens, Product Reviews and store locations). The charts' styling now applies to the charts only. A merchant who still sees it on an old open tab only needs to reload the page.

## Related

- [[dashboard-smart-actions]] — the Smart daily actions recommendation widget on this page: the 11 recommendation types, what each Execute opens and pre-fills (unsaved), the 1-or-3-a-day cap, the 90-day action history.
- [[dashboard-onboarding-checklist]] — the Setup your store checklist and Go Live.
- [[dashboard-insights]] — the Insights (Executive Insights) overview at /admin/insights.
- [[analytics]] — full charts dashboard (the three boxes here are subset).
- [[analytics-pipeline]] — how chart data is computed end-to-end.
- [[account]] — the broader merchant onboarding flow (see also account/store wizard).
- [[mobile-admin-app]] — the CloudCart Admin phone app, advertised on this page.
- [[products-products]] — destination of the Add Products CTA.
- [[settings-shipping]] — Shipping methods step.
- [[settings-payment-providers]] — Payment methods step.
- [[settings-domains]] — Domain + SSL steps.
- [[apps-gdpr-overview]] — GDPR step.
- [[backup]] — banner CTA.
- [[services]] — CSM / support meetings.

## Open questions

(none — verified against the dashboard, onboarding-progress, and statistics modules.)
