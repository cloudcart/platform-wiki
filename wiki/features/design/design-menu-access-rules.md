---
type: feature
nav_path: "Design"
route_name: design
route_path: /admin/design
aliases: ["Design menu permissions", "Who sees the Design menu", "Design pillar visibility", "Unpaid theme redirect", "Права за менюто Дизайн", "Неплатена тема"]
tags: [design, storefront, permissions, plan-gates]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 4
---

> Part of [[design]].

# Design — menu access rules and internals

## Purpose

Which staff members see the **Design** pillar and each of its children, what clicking **Design** opens for each permission set, how the active theme limits modules and page-builder blocks, why an unpaid theme redirects the rest of the admin, and how the menu's labels and routes are wired.

## Where to find it

Top-level sidebar pillar **Дизайн** (BG) / **Design** (EN). Permissions are set under [[settings-staff]].

What clicking the pillar opens depends on the staff member's permissions. The store owner gets the choice page.

| Permissions | Clicking **Design** opens |
|---|---|
| **Nitrogen Storefronts**, and `store` or `store.templates` | The choice page, `/admin/design` |
| **Nitrogen Storefronts**, without `store` or `store.templates` | Nitrogen, `/admin/nitrogen` |
| No **Nitrogen Storefronts** | **Choose Design**, `/admin/design/templates` |

## What the merchant can do here

- Grant or narrow a staff member's design access with the permission keys below ([[settings-staff]]).

## Settings & fields

Not applicable — the pillar and the choice page have no form fields ([[design]]).

## Business rules

### Visibility — driven by AdminPermissions

The Design pillar is shown to a staff member if their role grants any of these permission keys: `nitrogen`, `store`, `store.templates`, `store.pages`, `store.navigation`, `store.widgets`, `store.builder`, `store.blog_articles`, `store.blog_categories`, `store.blog_comments`, `store.static_pages`, `marketing.static_pages`. A staff member with none of these never sees the pillar in their sidebar.

### Per-sub-screen visibility cascades down

Each child has its own permission gate — e.g. **Nitrogen** requires `nitrogen` (the **Nitrogen Storefronts** permission); **Choose Design** requires `store` or `store.templates`; **Navigation** requires `store` or `store.navigation`; **Modules** requires `store` or `store.widgets`; **Theme Editor** and **Page Builder** require `store` or `store.builder`; **Custom CSS/JS** has no gate of its own and shows to everyone who sees the Design menu ([[design-custom-assets-storage]]). So a "design only" role can be narrowed to "Themes only" or "Navigation only" via the deeper keys.

The **Homepage**, **Thank you page** and **Error 404 page** menu items also need a theme with the page builder. The same three builders are offered on every store as cards of the **Choose page type** window when adding a page ([[landing-pages-types]]); the theme flag only decides whether the menu links show.

### Theme decides what modules and page-builder blocks are available

Many modules and page-builder block types are theme-shipped — the active theme determines which modules the merchant can drop on the homepage / category / product pages, and which block types the page builder offers. Changing the theme can hide modules configured under the previous theme. See [[design-themes]] for what is preserved across a theme switch.

### Unpaid theme blocks the rest of the admin

If the merchant is on a **paid theme that hasn't been paid for yet** (`unpaid_template` flag on the site), every admin route — except the choice page, Themes, Checkout, Billing and Login — redirects to the checkout for that theme. Nitrogen's pages redirect too. The merchant must complete payment or switch to a free theme before the rest of the admin panel becomes usable. See [[design-themes-unpaid-middleware]] for the full flow.

## How it works (verified against backend, 2026-11-05)

- The label comes from translation key `sidebar.storefront` (**"Дизайн"** in Bulgarian, **"Design"** in English). The choice page and the themes, navigation and Custom CSS/JS screens are all pages of the modern admin, at `/admin/design` and under it; **Modules** stays at `/admin/storefront/widgets`. Each sub-item has its own narrower permission gate (e.g., `store.builder` for Colors & typography; `store.widgets` for Модули / Widgets).
- The **Theme Editor** (Colors and Fonts) and **Page Builder** open separate full-screen builder apps at `/admin/builder` and `/admin/marketing/pages/builder` respectively (NOT embedded admin views). The Page Builder is the same surface as the builder-type Landing Pages editor in [[marketing-landing-pages]].
- The Page Builder URL is gated by the `storefront_builder` plan feature ([[design-modules-page-builder]]); which plans carry it is set in the billing catalog (verify).
- BG↔EN label asymmetry: the Bulgarian `sidebar.widgets` translation reads "Модули"; the English value is still "Widgets". The merchant sees different sub-item labels depending on UI locale. See [[admin-sidebar-navigation]] for the full BG / EN label table.

## Related

- [[design]] — the Design menu and choice page.
- [[settings-staff]] — staff roles and permission keys.
- [[design-themes]] — what is preserved across a theme switch.
- [[design-themes-unpaid-middleware]] — the unpaid-theme redirect in full.
- [[design-modules-page-builder]] — the `storefront_builder` plan feature.
- [[admin-sidebar-navigation]] — full BG / EN label table.

## Open questions

None.
