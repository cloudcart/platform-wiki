---
type: feature
nav_path: "Design → Colors and Fonts (Motivation theme)"
route_name: admin.css.builder
route_path: /admin/builder
aliases: ["Motivation theme colours", "Motivation theme variables", "knowledge-freedom", "Motivation Theme Editor", "Второстепенни", "Основни бутони", "Промо лента", "Падащи менюта - бутони", "Ориентация на снимката"]
tags: [design, theme, customization, colors, fonts, motivation]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 1
---

# Theme Editor — Motivation theme variables

> Part of [[design-theme-editor]]. See the hub for the other aspects (variables & types, colours, typography, images, save & reset, CSS compile).

## Purpose

The Theme Editor shows only the variables the active theme declares ([[design-theme-editor-variables]]). This page lists what the **Motivation** theme (theme key `knowledge-freedom`) declares and which storefront elements each group paints, so a colour or font question on a Motivation store can be answered with the exact group and label. The Bulgarian labels below are the ones the theme itself ships.

## Where to find it

Sidebar → **Design** → **Colors and Fonts** (`/admin/builder`) on a store whose active theme is Motivation. Colours are on the Colours sub-tab, fonts on Typography, the image ratio on Images ([[design-theme-editor-preview-deeplinks]]).

## What the merchant can do here

- Recolour each area through the 16 colour groups below, and the hover state of most buttons.
- Set four font groups: Main, Titles, Buttons, Listing product.
- Set the product-image ratio (default 3: 4 portrait, `133.33%`).

## Settings & fields

### Colour groups (in the order shown)

| Group (EN / BG) | What it paints |
|---|---|
| Main / Основни | Page background, body text, titles, borders, **Highlight / Акцент** (links on hover, active states), icons |
| Header / Хедър | Header bar, header icons and the cart bubble; **Navigation / Навигация** (main menu text and hover); **Dropdowns / Падащи менюта** (dropdowns, the side cart panel) and **Dropdowns - buttons / Падащи менюта - бутони** (buttons inside the side cart and wishlist panels) |
| Footer / Футър | Footer, social icons, bottom bar |
| Topbar / Заглавна лента | Top bar above the header |
| Slider / Слайдър | Slider text, arrows, dots, slide button |
| Products listing / Списък с продукти | Card borders, product title, **Price / Цена**, **Old price / Стара цена**, card action icons |
| Product details / Детайли на продукта | Image background and border, price, wishlist / compare / share icons |
| Forms / Форми | Fields, checkboxes, radio buttons, the price range slider |
| Buttons / Бутони | **Primary / Основен**, **Secondary / Второстепенен**, **Thertiary / Третостепенен** button sets (background, border, text, each with a hover value) |
| Secondary / Второстепенни | Boxed areas: sidebar boxes, the cart summary, the product page's options block; includes **Primary buttons / Основни бутони** and **Secondary buttons / Второстепенни бутони** for buttons inside those areas |
| Promo Bar / Промо лента | Promo bar background, text, close icon and its button |
| Breadcrumb, Pagination, Tooltips | Those elements |
| Labels / Етикети | Ribbon colours: NEW, SALE, Discount, Free delivery, Custom, Featured, Leasing |
| Popups / Popup-и | Pop-up windows and their buttons |

### Which variable paints which button

| Storefront element | Group → set |
|---|---|
| Buy / Add to cart on the product page, its sticky bar, the cart summary's checkout button, buttons in sidebar boxes | Secondary → **Primary buttons / Основни бутони** |
| Product option buttons (radio, image and colour options) | Secondary → Borders and lines (unselected), Highlight (selected); table-style options take Buttons → Primary background when selected |
| Buttons on product cards and elsewhere on the page | Buttons → **Primary / Основен** |
| Buttons in the side cart and wishlist panels | Header → **Dropdowns - buttons** |
| Buttons inside pop-ups / slider / promo bar | Popups / Slider / Promo Bar → their button set |

The yellow `#ffcd26` seen across Motivation is the shipped default of these variables, not a fixed colour in the stylesheet: changing the variable changes the element. Disabled buttons are a fixed grey.

### Typography

| Group | Variables | Styles |
|---|---|---|
| Main / Основни | family, size (default 14px), weight, style | All body text, including product descriptions, which inherit it (headings inside a description follow Titles) |
| Titles / Заглавия | family, weight, style, Heading 1–6 sizes | Headings |
| Buttons / Бутони | family, size (18px), weight, style | Every button |
| Listing product / Продукт в листинга | family, size, weight, style | Product titles on cards |

## Business rules

### Sizes derived from Main

Several elements have no variable of their own and follow **Main → Font Size**: the promo bar text (2 px larger), the dropdown menu entries (1 px smaller), entries of link-list modules (2 px smaller), listing prices (4–8 px larger) and the countdown digits. Motivation declares no menu font-size or promo-bar font-size variable.

### Images

The **Image Orientation / Ориентация на снимката** variable (with its Width and Height) sets the ratio of product thumbnails on listings, the product page's main image, cart and side-cart lines, the wishlist and compare boxes and order details. The picture is scaled to fit inside that frame and centred, not cropped: a photo of another ratio keeps all of its content, with empty space around it ([[design-theme-editor-images]]).

### Outside the Theme Editor's reach

- No Motivation variable sets the number of products per row.
- The shared checkout stylesheet carries no Theme Editor variables; its buttons keep their own fixed styling.
- Inline styles inside a product description's own HTML override the Main font settings for that text.

## Related

- [[design-theme-editor]] — hub.
- [[design-theme-editor-colors]] — how the Colours sub-tab works.
- [[design-theme-editor-typography]] — how the Typography sub-tab works.
- [[design-module-buttons-settings]] — button shape and size module.
- [[design-themes]] — choosing the active theme.

## Open questions

None.
