---
type: feature
nav_path: "Orders → List → Filters"
route_name: admin.orders
route_path: /admin/orders/list
aliases: ["Orders list filters", "Order filter bar", "Order list filter operators", "Order filter URL", "Recovered source filter", "Made through filter", "Made trough", "Направена чрез", "Orders search box", "Saved filters", "Филтри на списъка с поръчки", "Запазени филтри"]
tags: [orders, list, filters, operators, search, saved-filters, url-encoding, smarty]
plan_gates: []
created: 2026-06-10
updated: 2026-11-17
source_count: 6
---

> Part of [[orders]]. See the hub for the other aspects (columns, bulk actions, status taxonomy, default visibility, export, locking).

# Orders list — filters

## Purpose

The filter bar on `/admin/orders` combines a **free-text search box**, 22+ structured filter types, and **saved filter presets**. The merchant picks a filter from the dropdown, refines with operators (Is / Is not / Exactly / etc.), and stacks multiple filters together. The state is shareable as a URL **and** remembered in the session.

## Where to find it

Filter bar above the list table on `/admin/orders`. The merchant adds filters via the `+` (add filter) control; each filter shows its current value as a chip, removable individually. The search box and the **Saved filters** menu sit in the same bar.

## Aspect pages

- [[orders-list-search]] — the free-text search box (what each input matches) and saved filter presets.
- [[orders-list-filter-quirks]] — remembered filters, the Pending / not-fulfilled quirk, Payment status vs Order total, the one-option vocabularies, the reveal-all effect of any filter.

## What the merchant can do here

### Search box and saved filters

The free-text **search box** (what each kind of input matches) and the per-admin **Saved filters** presets are on [[orders-list-search]].

### The 22+ filter types, by category

**Money & status:**
- **Order total** — Exactly / Not equal to / Less than / More than. Currency input.
- **Status** — Is / Is not + one of the platform's order statuses (see [[settings-statuses]] + [[orders-list-status-taxonomy]]).
- **Payment status** — Is / Is not + one of the payment statuses.
- **Status fulfillment** — Pick a fulfillment status directly.

**Providers:**
- **Payment provider** — Is / Is not + autocomplete from configured payment providers.
- **Shipping provider** — Is / Is not + autocomplete from configured shipping integrations.

**Customer:**
- **Customer** — one customer, picked by autocomplete; no operator: `filters[customer]=<customer id>`. The *(N)* link in the Order column opens it ([[orders-list-columns]]).
- **Customer group** — Autocomplete from customer groups.

**Discounts:**
- **Discount** — Any / No / specific discount type (Flat / Percent / Fixed / Shipping / etc.).
- **Discount code** — Visible only when discount codes exist; pick a specific code from the dropdown.

**Date:**
- **Date added** — Exactly / Before / After / From-To range. Date pickers.
- **Expected delivery** (conditional) — From / To range with date+time. Visible only when **Shipping Hours** app is installed.

**Geography:**
- **Region** — Autocomplete from city names.

**Marketing attribution:**
- **Recovered source** — Filter by recovered abandoned-cart source (e.g., email).
- **Made through** — Orders placed in a store's own mobile app.
- **Referer** — Autocomplete from past referer strings.
- **UTM source** / **UTM medium** / **UTM campaign** — Autocomplete from historical UTM values.

**Flags:**
- **Fast order** — Yes / No.
- **Archived** — Yes / No.
- **Draft** — show only orders flagged as drafts.
- **Created by admin** — show only manually-entered orders (filter `isAdmin = yes`).

**Apps-conditional:**
- **Supplier** — Visible only when the **Suppliers** app is installed.
- **Products** — Is / Is not + autocomplete from products (limit the list to orders containing specific products).

### Filter operator encoding (verified)

The filter operators in the URL query string are numeric codes, NOT free text:

| Operator | Numeric code | Used by filters |
|---|---|---|
| Is | 1 | status, payment status, payment provider, shipping provider, products |
| Is not | 2 | same as above |
| Less than | 3 | order total |
| More than | 4 | order total |
| Exactly | 1 | order total, date added |
| Not equal to | 2 | order total |
| Before | 2 | date added |
| After | 3 | date added |
| From-To range | 4 | date added (with separate `value[from]` + `value[to]`) |

Yes / No flags: Fast order uses 1/0, Archived yes/no, Draft and Created-by-admin yes only.

### Filter URL conventions

Filters with an operator serialize as `filters[<key>][operator]=<code>&filters[<key>][value]=<value>`; Customer is the plain `filters[customer]=<id>`. Date-range filters use the bracket form `filters[dateAdded][value][from]` + `filters[dateAdded][value][to]`. A shared URL reproduces the view; `?filter_reset` clears the remembered filters.

## Settings & fields

The filter UI reads its option lists from elsewhere:

- Status taxonomy: [[settings-statuses]] (including merchant-defined custom statuses).
- Payment providers: [[settings-payment-providers]].
- Shipping providers: [[shipping]].
- Customer groups: customers area.
- Discount codes: [[marketing-discounts]].

Saved presets are stored per admin account; page size and page number are remembered separately from the filters themselves.

## Business rules

### Filter quirks and pitfalls

Filters are **remembered** across the session (the top "wrong numbers" cause; `?filter_reset` clears them), **Status = Pending** silently adds not-fulfilled, **Payment status** and **Order total** cancel each other out, **Recovered source** offers only email and **Made through** only Mobile app, and applying **any** filter reveals cancelled / voided / archived orders. Detail on [[orders-list-filter-quirks]].

### Conditional filters — Shipping Hours app

The **Expected delivery** filter appears only when the **Shipping Hours** app is installed. (The same app conditionally adds the **Shipping date** column — see [[orders-list-columns]].)

### Conditional filter — Suppliers app

The **Supplier** filter appears only when the **Suppliers** app is installed.

### Conditional filter — Discount code

The **Discount code** filter appears only when at least one discount code exists in the store (see [[marketing-discounts]]). On stores with no codes, the filter type is hidden from the dropdown.

### Filter stack is OR within type, AND across types

Selecting multiple values inside one filter is an OR (e.g., Status = Paid OR Completed). Stacking filters of different types is AND (Status = Paid AND Date added = Today). The filter chip UI doesn't make the OR explicit — the merchant sees multiple values in one chip.

## Related

- [[orders]] — hub.
- [[orders-list-columns]] — column layout (filter bar sits above this).
- [[orders-list-status-taxonomy]] — Status filter target values.
- [[orders-list-default-visibility]] — why filter presence changes default visibility.
- [[settings-statuses]] — status taxonomy.
- [[settings-payment-providers]] — payment-provider autocomplete source.
- [[shipping]] — shipping-provider autocomplete source.
- [[marketing-discounts]] — discount-code autocomplete source.
- [[orders-history]] — where ALL recovered-source values render (vs the filter-UI single option).
- [[orders-list-export]] — inherits the remembered filter state.
- [[fulfillment-and-warehouse]] — the fulfillment status silently added by the Pending filter.

## Open questions

None.
