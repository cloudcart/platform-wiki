---
type: concept
nav_path: "Concept → Admin sidebar navigation"
aliases: ["Admin sidebar", "Sidebar navigation", "Left navigation", "Main menu", "Главно меню", "Странична навигация", "Sidebar structure", "Admin nav"]
tags: [admin, navigation, sidebar, ui, structure]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 5
---

# Admin sidebar navigation (structure + rendering)

## Definition

The CloudCart admin's **left-rail sidebar** is the merchant's primary navigation surface. It carries **9 top-level items** in a fixed display order. At the top sit the logo, the notifications bell and a **View store** icon (an external-link arrow) that opens the storefront in a new browser tab; at the bottom sits the profile menu.

**"Модули" vs "Widgets":** the Storefront Modules screen (`/admin/storefront/widgets`) reads **Модули** in Bulgarian and **Widgets** in English. See [[design-modules]].

## Scope

Covered: the 9 top-level items and their labels, the Дизайн sub-menu, the profile menu and the narrow-screen menu. Per-screen detail is on each feature page.

## Contrasts

- **Translation key vs displayed label** — `sidebar.widgets` displays as "Модули" in BG but "Widgets" in EN (see Definition). Cite the displayed label in body prose; preserve the route / permission key (`store.widgets`, `admin.storefront.widgets`) verbatim.
- **Code label vs live label** — the admin's live labels come from a translation store; where a merchant's screen differs from a label recorded here, the screen is what that merchant sees.

## Where it applies

The **9 top-level items** in display order (labels verified against the BG and EN sidebar lang files and the 2026-06-10 admin screenshots):

| # | BG (merchant-visible) | EN | Translation key | HTML class | Sub-menu (top level) |
|---|---|---|---|---|---|
| 1 | **Първи стъпки** *(setup-progress chip)* | Setup guide | (composed in the dashboard) | n/a | Progress chip → Onboarding flow. See [[dashboard]]. |
| 2 | **Поръчки** | Orders | `sidebar.orders` | `sidebar-orders-link` | Поръчки (Orders) · Поръчани продукти (Ordered products) · Незавършени (Abandoned, `/admin/abandoned`, [[orders-abandoned]]) · Фактури (Invoices); with the matching app or feature also Returns, Virtual Wallet transactions, Memberships, Proforma invoices, Credit notes, H-18 audit files, Withdraw from contract |
| 3 | **Продукти** | Products | `sidebar.products` | `sidebar-products-link` | Продукти · Инвентар · Категории · Производители · Колекции · **РАЗШИРЕНИ** · Разновидности · Характеристики · Статуси на продуктите · Очаквани продукти · Любими продукти · Продуктови етикети |
| 4 | **Клиенти** | Customers | `sidebar.customers` | `sidebar-customers-link` | Клиенти · Клиентски групи · Персонализирани полета |
| 5 | **Анализ** | Analytics | `sidebar.analytics` | `sidebar-reports-link` | Табло за анализи · **АНАЛИЗИ** · Общо продажби · Общо поръчки · Продажби по продукти · Продажби по пакети · Продукти по продадени бройки · Трафик по продукти · … |
| 6 | **Маркетинг** | Marketing | `sidebar.marketing` | `sidebar-marketing-link` | Marketing suite · Кампании ▾ · Отстъпки · Канали ▾ · SEO ▾ · Бутон за покупка · Блог ▾ · **ПРИЛОЖЕНИЯ** (Apps): Cross Sell & UpSell ▾ · Cart Rules · Bumpcart · CloudCart Reviews |
| 7 | **Приложения** | Apps | `sidebar.apps` | `sidebar-apps-link` | Apps catalogue (see [[apps]]) |
| 8 | **Дизайн** | **Design** | `Design` | n/a | Opens a page with the choice between Nitrogen and ready-made templates; sub-menu below, starting with **Nitrogen** |
| 9 | **Настройки** | Settings | `sidebar.settings` | `sidebar-settings-link` | See [[settings]] hub for the full sub-menu |

**Nitrogen is the first link under Дизайн**, at `/admin/nitrogen` ([[nitrogen]]). It has no top-level entry.

### What clicking "Дизайн" opens

The page `/admin/design`, *"How do you want to design your store?"*, with the choice between **Nitrogen** and **Ready-made templates** ([[design]]). A staff member without the **Nitrogen Storefronts** permission goes to **Избери дизайн** instead, and one with Nitrogen but without the templates permission goes to Nitrogen. The sub-menu is open on that page and on Nitrogen's pages.

### Дизайн sub-menu (order and addresses verified 2026-11-05 against the admin's code)

**"Модули"** sits under the **НАСТРОЙКИ** subsection of Дизайн — it is **not** a top-level Design item. The English labels are the code's; the Bulgarian ones come from translations held outside the code, and a dash marks one not recorded.

| Item (BG) | Item (EN) | Address | Wiki |
|---|---|---|---|
| **Nitrogen** *(tagged new)* | **Nitrogen** | `/admin/nitrogen` | [[nitrogen]] |
| **Избери дизайн** | **Choose Design** | `/admin/design/templates` | [[design-themes]] |
| **Навигация** | **Navigation** | `/admin/design/navigation` | [[design-navigation]] |
| **Банери** *(specific clients only)* | **Banners** | route `design.banners` | (client-specific carve-out) |
| **Лого** | **Logo** | `/admin/settings/brand` | [[settings-brand]] |
| **Редакция на дизайн** | **Design edit** | (section header — not clickable) | — |
| **Цветове и шрифтове** | **Colors and Fonts** | `/admin/builder` | [[design-theme-editor]] |
| — | **Custom CSS/JS** | `/admin/design/custom-assets` | [[design-custom-assets]] |
| **Страници** | **Pages** *(section header)* | (section header) | — |
| — | **Homepage** | `/admin/marketing/pages/builder/system_page/home` | [[marketing-landing-pages]] |
| **Целеви страници** | **Static pages** | `/admin/design/pages` | [[marketing-landing-pages]] |
| **Успешна поръчка** | **Thank you page** | `/admin/marketing/pages/builder/system_page/thank_you` | [[marketing-landing-pages]] |
| — | **Error 404 page** | `/admin/marketing/pages/builder/system_page/error.404` | [[marketing-landing-pages]] |
| **Често Задавани Въпроси** | **FAQ** | `/admin/design/pages/add/faq` | [[marketing-landing-pages]] |
| **Външна страница** | **External page** | `/admin/design/pages/add/landing` | [[marketing-landing-pages]] |
| **Настройки** | **Settings** *(section header)* | (section header) | — |
| **Модули** | **Widgets** ← *not "Modules" in EN* | `/admin/storefront/widgets` | [[design-modules]] |

Nitrogen shows only with the **Nitrogen Storefronts** permission. **Homepage**, **Успешна поръчка** and **Error 404 page** show only on a theme with the page builder. **Модули** shows only with the **My store** or My store → **Widgets** permission.

**Nav_path convention for pages under Дизайн → Модули:** use `"Design → Modules → <Category> → <Module>"`. The **НАСТРОЙКИ** divider is a heading, not a level, so it stays out of the `nav_path`.

### Profile menu (bottom of the sidebar)

The signed-in person's name, picture and Store ID sit at the bottom of the left menu (in a window narrower than 1,200 px, in the top bar). Clicking them opens the profile menu: the current plan; for the Owner only, Choose plan, My subscriptions, **Billing / Cards** (`/admin/details/billing`, [[details-billing]]), Invoices, Offers, My stores and Merchant profile; **Staff management**, which opens Settings → Staff ([[settings-staff]]) for someone with the Staff permission and otherwise the admin's own account settings; PAT Tokens; **Appearance** (**Външен вид**, [[admin-appearance]]) and Logout. There is no Details item in the left menu. See [[account]].

### On a narrow screen

Below 1,200 px the menu sits behind the ☰ button in the top bar and lists the same items. A tap works as on a wide screen: an item with its own page (Products, Customers, Analytics, Marketing, Apps, Design, Settings) opens that page; Orders has no page of its own, so a tap opens its sub-menu.

### Permission gating

Staff see only the items for which they hold a matching permission ([[settings-staff]]).

## Related

- [[settings-staff]] — permissions gate every sidebar item.
- [[dashboard]] — the Setup guide chip.
- [[settings]] — the sub-menu under "Настройки".
- [[design]] — the page "Дизайн" opens.
- [[apps]] — Apps catalogue.

## Open Questions

None.
