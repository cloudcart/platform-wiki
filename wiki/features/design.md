---
type: feature
nav_path: "Design"
route_name: design
route_path: /admin/design
aliases: ["Design", "Дизайн", "Storefront pillar", "Магазин", "Мой магазин", "Направи ми дизайн", "Нов дизайн", "Собствен дизайн", "Редизайн", "Промяна на дизайна", "How do you want to design your store?", "Design choice page", "Ready-made templates", "Go to Nitrogen", "See the templates", "Готови шаблони", "Готов шаблон", "Nitrogen или шаблон", "Избор на дизайн"]
tags: [design, storefront, hub]
plan_gates: []
created: 2026-05-23
updated: 2026-11-17
source_count: 4
---
# Design

## Purpose

> **Making a design? Go to Nitrogen.** When a merchant wants a design of their own, a redesign, or something a theme's settings cannot do, the answer is a Nitrogen storefront, not editing a theme's templates. See [[nitrogen-vs-themes]]. Nitrogen starts from [[headless-starter]], opens at **Design → Nitrogen** ([[nitrogen]]), and an agent building it must use the `cloudcart-nitrogen` skill. The other screens below adjust the standard theme the store already runs.

Top-level sidebar pillar that groups every **storefront design** surface in one place. Clicking it opens a page that asks how the store should be designed: with **Nitrogen** or with **ready-made templates**. Its sub-menu starts with **Nitrogen**. After it, the merchant picks the store's **theme** (free or paid), edits the **navigation menus**, edits the theme's **modules** on the homepage, category and product pages, opens the **Theme Editor** to tweak colours / fonts / CSS, opens the **Page Builder** to compose drag-and-drop landing pages, and reaches the **Static Pages** CMS. The actual editing happens inside each sub-screen; this pillar is the navigation hub for everything that controls how the storefront LOOKS and how visitors NAVIGATE through it.

The sidebar icon is the pen-paintbrush (`fa-light fa-pen-paintbrush`).

## Aspect pages

- [[design-menu-access-rules]] — what clicking **Design** opens per permission, the permission keys behind the pillar and each child, the theme's control over modules, the unpaid-theme redirect, and label / route internals.

## Where to find it

Top-level sidebar pillar **Дизайн** (BG) / **Design** (EN). Position depends on enabled apps but it typically sits below Marketing and above Apps / Settings.

What clicking the pillar opens depends on the staff member's permissions; the store owner gets the choice page. The permission table is on [[design-menu-access-rules]].

The sub-menu is open on the choice page, on Nitrogen's pages, where **Nitrogen** is lit, and on the theme screens. Clicking a child opens that child's screen directly.

## What the merchant can do here

### Choose between Nitrogen and ready-made templates

The page at `/admin/design` is titled *"How do you want to design your store?"*. It only leads on: it saves nothing and changes nothing on the store. It has two cards, the Nitrogen one wider:

| Card | What it says | Button |
|---|---|---|
| **Nitrogen**, with a purple border and the **Recommended** badge | *"Describe the store you want to your AI agent, and it builds it with a design entirely your own. Products, orders and payments stay in CloudCart."* Then four ticked lines: *Build with your AI agent*, *A design entirely your own*, *Everything stays in CloudCart*, *Live in one command*. | **Go to Nitrogen** opens [[nitrogen-storefronts]] |
| **Ready-made templates** | *"A finished design you use as it comes, with no option to edit or customize it."* | **See the templates** opens [[design-themes]] |

The menu's links for a theme's colours and fonts, Custom CSS/JS, modules and page-builder pages stay as they were ([[theme-customization-layers]]).

### The sub-menu

These sub-screens appear in this order, grouped by the three sub-headers in the sub-menu (**Редакция на дизайн** / Design edit, **Страници** / Pages, **Настройки** / Settings):

**Top of the menu (no header):**

- **Nitrogen** — tagged **new**. The store's own storefronts. Route: `nitrogen.storefronts` → `/admin/nitrogen`. See [[nitrogen]].
- **Избери дизайн** / **Choose Design** — pick / preview / install one of CloudCart's storefront themes (free or paid). Route: `design.templates` → `/admin/design/templates`. See [[design-themes]].
- **Навигация** / **Navigation** — manage the storefront menus. Route: `design.navigation` → `/admin/design/navigation`. See [[design-navigation]].
- **Лого** / **Logo** — opens Brand settings at `/admin/settings/brand`. See [[settings-brand]].

**Под "Редакция на дизайн" / under "Design edit":**

- **Цветове и шрифтове** / **Colors and Fonts** — opens the full-screen Theme Editor at `/admin/builder` (colours, fonts, SCSS variables of the active theme). See [[design-theme-editor]].
- **Добавяне на CSS/JS** / **Custom CSS/JS** — inject custom CSS or JavaScript into the storefront (advanced). Route: `design.custom-assets` → `/admin/design/custom-assets`. See [[design-custom-assets]].

**Под "Страници" / under "Pages":**

- **Начална** / **Homepage** — opens the homepage in the Page Builder. See [[marketing-landing-pages]].
- **Целеви страници** / **Static pages** — list + add custom landing pages, at `/admin/design/pages`. See [[marketing-landing-pages]].
- **Успешна поръчка** / **Thank you page** — edit the post-checkout thank-you page in the Page Builder. See [[marketing-landing-pages]].
- **Грешка 404** / **Error 404 page** — edit the storefront 404 page in the Page Builder. See [[marketing-landing-pages]].
- **Често Задавани Въпроси** / **FAQ** — add an FAQ page. See [[marketing-landing-pages]].
- **Външна страница** / **External page** — add a generic landing page. See [[marketing-landing-pages]].

**Под "Настройки" / under "Settings":**

- **Модули** *(BG) / **Widgets** *(EN)* — edit or switch off the active theme's modules; the theme fixes which exist and where (to add or re-order blocks, use a Dynamic page). Route: `/admin/storefront/widgets`. See [[design-modules]].

## What the merchant cannot do here

Every operation happens inside a child screen. The merchant cannot:

- Build a theme from scratch — only pick from CloudCart's catalogue (the Theme Editor tweaks the active theme; it does not create a new one). A design of the store's own is made with Nitrogen ([[nitrogen-vs-themes]]).
- Create module types, or add, remove or re-order the theme's modules.
- Edit the theme's underlying Smarty templates; a different design is made with Nitrogen.

## Settings & fields

Not applicable — neither the pillar nor the choice page has form fields.

## Business rules

Who sees the pillar and each child (permission keys), the theme deciding which modules and page-builder blocks exist, and the unpaid-theme redirect that blocks the rest of the admin are on [[design-menu-access-rules]].

## Related

### Making a design
- [[nitrogen-vs-themes]] — Nitrogen compared with a standard theme, and why a design of the store's own goes to Nitrogen.
- [[nitrogen]] — the first link of this menu: every Nitrogen screen.
- [[headless-starter]] — the starter a Nitrogen storefront is made from, and the agent's `cloudcart-nitrogen` rule.
- [[metafields-metaobjects]] — the store's own fields and content types; shown on Nitrogen storefronts, not on standard themes.

### Children of this pillar
- [[design-menu-access-rules]] — permissions, plan gate and redirects for this menu.
- [[design-themes]] — theme picker (free + paid catalogue, install, change, purchase flow).
- [[settings-brand]] — where **Logo** leads.
- [[design-theme-editor]] — Theme Editor (opens at `/admin/builder`).
- [[design-navigation]] — storefront menus.
- [[design-modules]] — the theme's modules (BG "Модули", EN "Widgets").
- [[marketing-landing-pages]] — Static Pages CMS (Homepage, Thank You, 404, FAQ, Landing Pages); also under Marketing.
- [[design-custom-assets]] — custom CSS/JS injection (advanced).
- [[admin-sidebar-navigation]] — full Дизайн sub-menu table with addresses.

### Storefront-side concepts
- [[storefront-architecture]] — how the storefront renders the active theme (Smarty templates, caching, asset bundles).
- [[theme-customization-layers]] — the theme → Theme Editor → Custom CSS/JS customization cascade.
- [[storefront-themes-catalog]] — the free / paid theme catalogue + pricing tiers behind the Themes picker.
- [[widget-vs-page-builder-block]] — Modules (theme widgets) vs Page Builder blocks: what each is and when to use which.
- [[marketing-blog-articles]] — blog articles (chronological CMS content distinct from landing pages).
- [[seo-handling]] — site-wide SEO concept overview.
- [[marketing-seo]] — SEO hub (meta info, 301 redirects, sitemap).

### Plan / billing context
- [[plan-gates]] — plan-tier caps affecting Design (e.g., static-pages count, page-builder usage).

## Open questions

_None — pillar hub verified against the admin's code._
