---
type: feature
nav_path: "Orders → List → Filters"
route_name: admin.orders
route_path: /admin/orders/list
aliases: ["Orders list filters", "Order filter bar", "Order list filter operators", "Order filter URL", "Recovered source filter", "Made through filter", "Made trough", "Направена чрез", "Orders search box", "Saved filters", "Филтри на списъка с поръчки", "Запазени филтри"]
tags: [orders, list, filters, operators, search, saved-filters, url-encoding, smarty]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 6
---

> Part of [[orders]]. See the hub for the other aspects (columns, bulk actions, status taxonomy, default visibility, export, locking).

# Orders list — filters

## Purpose

The filter bar on `/admin/orders`: a **free-text search box**, 22+ structured filter types with operators, and **saved filter presets**. Filters stack; the state is shareable as a URL and remembered in the session.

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
- **Total** (*Общо*) — Exactly / No equal to / Less than / More than. Currency input.
- **Order status** (*Статус на поръчка*) — Is / Is not (*Е* / *Не е*) + one status. The options carry the store's own names: a renamed status shows under its new name, custom statuses included ([[settings-statuses]], [[orders-list-status-taxonomy]]).
- **Payment status** (*Статус на плащане*) — Is / Is not + one of the payment statuses.
- **Fulfillment** (*Статус на доставка*) — pick a fulfillment status directly.

**Providers:**
- **Payment method** (*Начин на плащане*) — Is / Is not + configured payment providers.
- **Shipping method** (*Доставчик*) — Is / Is not + configured shipping integrations.

**Customer:**
- **Customer** (*Клиент*) — one customer, picked by autocomplete; no operator: `filters[customer]=<customer id>`. The *(N)* link in the Order column opens it ([[orders-list-columns]]).
- **Customer group** (*Клиентска група*) — autocomplete.

**Discounts:**
- **Discount** — Any / No / specific discount type (Flat / Percent / Fixed / Shipping / etc.).
- **Discount code** (*Код за отстъпка*) — every code already used on at least one order, listed as *code (discount name)*; a Code PRO code appears under its own code once an order has used it. A code never used on an order is not offered.

**Date:**
- **Date added** (*Дата на добавяне*) — Exactly / Before / After / Between (*Точно* / *Преди* / *След* / *Между*). Days follow the store's timezone: Exactly covers the whole day; Before ends at the start of the date and After starts after its end (the date itself excluded from both); Between runs from the start of the first date to the end of the second, both days included, and with no end date runs on from the first.
- **Expected delivery** (conditional) — From / To range with date+time. Visible only when **Shipping Hours** app is installed.

**Geography:**
- **Region** — Autocomplete from city names.

**Marketing attribution:**
- **Recovered source** — Filter by recovered abandoned-cart source (e.g., email).
- **Made through** — Orders placed in a store's own mobile app.
- **Referer** — Autocomplete from past referer strings.
- **UTM source** / **UTM medium** / **UTM campaign** — Autocomplete from historical UTM values.

**Flags:**
- **Fast order** (*Бърза поръчка*) — Yes / No.
- **Archived** (*Архивирана*) — Yes / No.
- **Draft orders** (*Чернови поръчки*) — show only drafts.
- **Created by admin** (*Създадена от админ*) — manually entered orders (`isAdmin = yes`).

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
| Between | 4 | date added (with separate `value[from]` + `value[to]`) |

Yes / No flags: Fast order uses 1/0, Archived yes/no, Draft and Created-by-admin yes only.

### Filter URL conventions

Filters with an operator serialize as `filters[<key>][operator]=<code>&filters[<key>][value]=<value>`; Customer is the plain `filters[customer]=<id>`. Date-range filters use the bracket form `filters[dateAdded][value][from]` + `filters[dateAdded][value][to]`. A shared URL reproduces the view; `?filter_reset` clears the remembered filters.

## Settings & fields

Option lists come from [[settings-statuses]], [[settings-payment-providers]], [[shipping]], the customer groups and the codes used on orders.

Saved presets are stored per admin account; page size and page number are remembered separately from the filters themselves.

## Business rules

### Filter quirks and pitfalls

Filters are **remembered** across the session (the top "wrong numbers" cause; `?filter_reset` clears them), **Status = Pending** silently adds not-fulfilled, **Payment status** and **Order total** cancel each other out, **Recovered source** offers only email, and applying **any** filter reveals cancelled / voided / archived orders. Detail on [[orders-list-filter-quirks]].

### Conditional filters — Shipping Hours app

The **Expected delivery** filter appears only when the **Shipping Hours** app is installed. (The same app conditionally adds the **Shipping date** column — see [[orders-list-columns]].)

### Conditional filter — Suppliers app

The **Supplier** filter appears only when the **Suppliers** app is installed.

### Conditional filter — Discount code

The **Discount code** filter appears only once at least one order carries a code ([[marketing-discounts]]).

### One value per filter, AND across filters

Each filter takes one value (one status, one payment status). Filters of different types combine with AND (Order status Is Paid AND Date added Exactly today). **Order status Is not Cancelled** lists every order whose status is not `cancelled`; because any filter lifts the default exclusion, archived and voided orders show in that result too — adding **Archived = No** keeps archived ones out ([[orders-list-default-visibility]]).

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
