---
type: feature
nav_path: "Design → Modules → Navigation → Main navigation"
route_name: admin.storefront.widgets
route_path: /admin/storefront/widgets
aliases: ["Main navigation module", "navigationMain", "navigation.main", "Header menu module", "Main menu module", "Главна навигация", "Главно меню"]
tags: [design, modules, navigation, header, menu]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 3
---

# Storefront Modules — Main navigation (`navigationMain`)

> Part of [[design-modules-navigation]]. See the category page for the other navigation modules.

## Purpose

The **Main navigation** module renders the storefront's primary header menu — the link tree the customer uses to reach categories, brands, blog, pages, and other sections. It is the most important navigation surface on the storefront.

The module itself only RENDERS the tree; the actual link content (categories, articles, custom URLs, mega-menu panels, snippets, etc.) is edited in [[design-navigation]] under the **Main menu** tab. The module does NOT have a card on the Modules screen — switching menu layouts (mega-menu vs dropdown vs sidemenu) is done via the **Header settings** module (`headerConfiguration`) on the Modules screen, not here.

## Where to find it

| Surface | Location |
|---------|----------|
| Storefront slot | Header — exact position depends on the active theme's header template |
| Menu content editor | Sidebar → **Design** → **Navigation** → **Main menu** tab (see [[design-navigation]]) |
| Layout / type picker | Sidebar → **Design** → **Modules** → **Layout** tab → **Header settings** card (`headerConfiguration`) |
| Modules screen card | None — the module itself has no editable form |

The underlying module mapping is `navigation.main`; the instance name is `navigationMain`.

## What the merchant can do here

Because this module has no Modules-screen card, the merchant configures it indirectly:

- **Edit the menu items** in [[design-navigation]] — add / remove / reorder up to four levels of links (12 link types: Web link, product, category, vendor, article category, article, static page, store section, Smart Collection, Group menu, newsletter subscription, snippet code — see [[design-navigation-item-types]]).
- **Pick the menu layout** in **Header settings** (`headerConfiguration`), on the themes that have that card — dropdown, vertical menu, mega-menu, mega-menu two or mega-menu click ([[design-module-header-settings]]).
- **Pick the mobile menu layout** in **Header settings** — `sidemenu` (off-canvas drawer) or `dropdown`.

The merchant cannot:

- Edit individual link captions, URLs, or icons from the Modules screen — that all lives in [[design-navigation]].
- Disable the entire main menu — every theme renders the header navigation slot. To "hide" it, the merchant deletes all links from the `main` tree (the slot then renders empty).
- Move the main menu to the footer — slot placement is fixed by the active theme's header template.

## Settings & fields

The `navigation.main` module itself has NO merchant-editable settings. The settings table for this module is therefore empty.

For completeness, the related settings the merchant adjusts in OTHER screens to control how this module renders:

| Setting | Where to edit | Effect |
|---------|---------------|--------|
| Menu items (the link tree) | [[design-navigation]] → **Main menu** tab | Source of every link the module renders |
| Menu layout type | **Modules** → **Header settings** → `menu_type` field | `dropdown` / `vertical_menu` / `megamenu` / `megamenu_two` / `megamenu_click` |
| Mobile menu type | **Modules** → **Header settings** → `menu_mobile_type` field | `sidemenu` or `dropdown` |
| Header template | **Modules** → **Header settings** → `header` field | Picks which theme header file to use; changes where the menu slot lives |
| Full width / transparent / toggle on scroll / menu position | **Modules** → **Header settings** | Affect surrounding chrome, not the menu items themselves |

### Theme-specific notes

The **Header settings** card, and with it the menu-type choice, exists on the Jobs, Knowledge Freedom and Motivation theme families. There the menu types are `dropdown`, `vertical_menu`, `megamenu`, `megamenu_two` (forces the side menu on mobile) and `megamenu_click` (submenus open on click), each with an image preview. On the other classic themes the menu's look is fixed by the theme's header.

## Business rules

### The menu CONTENT lives in the navigation editor, not the module

`navigationMain` consumes the `main` group from the navigation editor in [[design-navigation]]. The module's only job is to render whatever links currently exist in that group. There is no caching at the module level — the navigation editor invalidates the navigation cache directly when the merchant saves.

### Layout is theme-driven

On the themes with **Header settings**, whether the menu appears as a dropdown, vertical menu or mega-menu is set there, not in the navigation editor or this module; on the other themes the header decides. The same `main` tree can look entirely different between themes.

### The module is universal but the layouts are theme-specific

Every theme ships a `navigationMain` instance and a header that renders it — the merchant always has a main-menu slot. But whether a menu layout can be picked depends on the theme; switching themes can add or remove the **Header settings** card.

### Empty `main` tree → empty header

If the merchant deletes all links from the `main` tree, the header renders with no menu items. The theme still renders the wrapper (logo, search, cart icons) but the menu slot is empty.

### No plan-gating

`navigation.main` is not in the `paid_widgets` allowlist — available on every plan.

## Related

- [[design-modules-navigation]] — hub.
- [[design-navigation]] — edit the `main` tree content (the source of links).
- [[design-module-navigation-footer]] — sibling; renders the `footer` tree.
- [[design-module-navigation-links]] — flat secondary link list (distinct from the menu trees).
- [[design-themes]] — switching themes changes which header / menu layouts are available.
- [[design-modules]] — parent module catalogue.

## Open questions

- ⏸️ **Default theme variant per-merchant.** Different themes ship different default menu layouts; verify with the theme designer if a specific store needs a non-default header layout out-of-the-box.
