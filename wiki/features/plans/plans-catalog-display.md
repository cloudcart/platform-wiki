---
type: feature
nav_path: "Profile → Choose plan → (catalog display)"
route_name: plans
route_path: /admin/plans
aliases: ["Plans catalog display", "Plan cards layout", "Plan comparison matrix", "Period switcher", "Plan card", "POPULAR ribbon", "PROMO badge", "Unicorn card", "Per-month price", "Choose plan button", "Current plan button"]
tags: [plans, pricing, catalog, ui]
plan_gates: []
created: 2026-06-10
updated: 2026-11-18
source_count: 2
---

> Part of [[plans]]. See the hub for the other aspects (country / partner filtering, LTA override, free-plan expiry, downgrade behavior, plan-feature cache).

# Plans — catalog display

## Purpose

This page documents **how the Plans catalog screen is laid out and rendered** — the price cards, the billing-cycle tab bar, the headline per-month figure, the **POPULAR** ribbon, the *Unicorn / Custom* card, and what the card buttons do. The feature-comparison matrix under the cards has its own page, [[plans-comparison-matrix]]; catalog filtering and the other rules live in sibling aspects.

## Where to find it

`/admin/plans` (and the `/admin/plan` redirect). Reached from the profile dropdown → **Choose plan**, the [[expired-subscription]] redirect, the sandbox banner, and most upsell prompts.

## What the merchant can do here

- See every available plan as a horizontal row of **price cards**.
- Switch the headline billing cycle via the tab bar above the cards.
- Compare the plans feature by feature in the matrix below the cards ([[plans-comparison-matrix]]).
- Open the plan side panel (or, on DE, the checkout panel) with a card button: **Choose `{plan name}`**, or **Current plan** on the store's own plan.
- Open a Book-a-meeting flow via the **Unicorn / Custom** card.

## Settings & fields

This is a display-only surface. Below is what's on the screen:

### Period switcher (tab bar)

A horizontal switcher above the cards with one tab per billing cycle published in the catalog — typically **Monthly** (1 month), **Annually** (12 months), **Biennially** (24 months). Switching tabs re-prices every plan card **live without a server round-trip** — the catalog payload returned all variants upfront, the card just picks `plan.details[months]`.

The screen opens on the **second tab** (*Annually* when Monthly, Annually and Biennially are published), whatever cycle the store's current subscription is on. One exception: when the store qualifies for an automatic promotion (for example a lower price for the first billing cycles), the screen opens on the cycle that carries it. The active tab is also the cycle that a card button carries into the next step — see *What the card button does* below.

### Plan card (per-plan)

Each plan card shows:

| Element | Notes |
|---------|-------|
| **POPULAR ribbon** | Rendered on the card at index 1 (the middle / mid-tier card) only — `cc-tag-status--enabled` style |
| **Plan icon** | Per-plan-slug SVG (different artwork per tier) |
| **Plan name** | Translatable label (*Start Up*, *Pro*, *Business*, *Enterprise*, etc.) |
| **Headline per-month price** | Computed as `floor(price_input / months)` — so a 199.00 EUR yearly plan shows *16 EUR / month* (199 ÷ 12 = 16.58, **floored** to 16, not rounded). Intentional, to keep the headline short. |
| **Total under the headline** | The total for the cycle and its period: *per year* on the Annually tab, *per 2 years* on the Biennially tab. On the Monthly tab it is twelve times the monthly price, *per year*. Prices are without VAT; VAT is added at checkout. The saving of a longer cycle is not on the card: it is shown as *(Save …)* next to each cycle in the plan side panel |
| **PROMO badge** | Only when the store qualifies for an automatic promotion on that plan and cycle. The card then shows the promotional per-month price, the regular one struck through, and the terms under it, e.g. *"… per month for the first 3 months, then … per month"* |
| **Card button** | **Choose `{plan name}`** (primary colour) on every other plan; **Current plan** (grey, still clickable) on the plan the store is on, whatever its billing cycle |

Every price on this screen is in **EUR**, for every merchant: see [[plan-entity-billing-cycles]].

### Unicorn / Custom-plan card (non-DE only)

After the normal plans, one extra card is appended labelled **Unicorn** with the value **Custom**, the Unicorn SVG, and a CTA that opens the **Book a meeting** flow (`handleMeetOpen`) instead of checkout. This card is **HIDDEN for Germany-based merchants** — DE has a different partner-sales contact path.

### Comparison matrix (below the cards)

Under the cards the screen lists every plan feature per plan, in collapsible groups, with a second price strip and a **Choose** button per plan. How its values read (✓ / ✗ / ∞ / sizes / percentages) and which rows are left out is on [[plans-comparison-matrix]].

## Business rules

- **Card index 1 always gets the POPULAR ribbon.** The ribbon is positional, not tied to a "this plan is the bestseller" flag — whichever plan sorts second in price-ascending order gets it.
- **DE merchants do not see the Unicorn card.** The card is gated on `isGermanyBased`.
- **What the card button does.** **Choose `{plan name}`** and **Current plan** do the same thing: they open that plan's side panel (the title is the plan's name) with the billing cycles as selectable cards and **Proceed to checkout**. The cycle of the active tab is pre-selected. **Proceed to checkout** opens the Checkout panel, where **Pay now** completes the purchase ([[plans-purchase-checkout-panel]]). A Germany-invoiced store skips the side panel: the button opens the Checkout panel directly, for the cycle of the active tab.
- **Current plan is a working button, not a label.** Through it the merchant buys the plan they are already on. Another cycle is a cycle change, with the unused days credited. The same cycle again is an early renewal: it is charged in full and a new cycle is added after the current renewal date. Both are on [[subscription-plan-change-credit]].
- **After a successful payment** from the plan side panel, the panel closes about 3 seconds later and the Dashboard opens.
- **The Choose button of the comparison strip does not follow the active tab.** It carries the cycle of the last card button clicked on this visit, or *Monthly* when none was clicked (the longest cycle when the plan is not sold on that one). The cycle can be changed in the side panel that opens.

## Related

- [[plans]] — hub.
- [[plan-details]] — the same plan screen as a page of its own.
- [[plans-purchase-billing-cycle]] — which cycle is pre-selected on each route.
- [[plans-purchase]] — the full checkout flow that follows the side-panel.
- [[plans-country-partner-filter]] — controls *which* plans show up in the catalog before this display layer renders them.
- [[plans-contract-lta-override]] — when active, the cards + matrix are replaced by the contract preview.

## Open questions

(All resolved.)
