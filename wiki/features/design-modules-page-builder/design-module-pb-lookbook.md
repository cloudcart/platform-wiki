---
type: feature
nav_path: "Design → Static pages → Dynamic page → Page-builder modules → Lookbook"
route_name: admin.pages.builder
route_path: /admin/marketing/pages/builder/{page_id?}
aliases: ["Lookbook block", "Lookbook widget", "Shoppable image", "Image with product markers", "Hotspot image", "Фонови снимки", "Надпис над заглавието", "Позиция на маркера върху снимката", "Добави продукт"]
tags: [design, modules, page-builder, lookbook, image, marketing, paid-app]
plan_gates: [storefront_builder, lookbook_widget]
created: 2026-12-11
updated: 2026-12-11
source_count: 2
---

# Lookbook block (`lookbook`)

> Part of [[design-modules-page-builder]]. See the category page for the other page-builder blocks.

## Purpose

The **Lookbook** block shows one large background picture with up to four pulsing markers placed on it. Hovering a marker opens a small product card: picture, title, price and a button to the product. Over the picture the block can show a small line above the heading, a heading, a subtitle and a call-to-action button. It is a shoppable image, not a gallery or a zoom viewer.

## Where to find it

1. Install the **Lookbook** app: Sidebar → **Apps** → **Lookbook** (`/admin/apps/lookbook_widget`). It is a paid app; the block needs a paid or trial subscription to it.
2. Open a **Dynamic** page in the page builder ([[marketing-landing-pages]]) → add a block → **Lookbook**. Until the app is active the block shows a padlock in the palette, and clicking it opens the app page.

## What the merchant can do here

- Upload a desktop picture and, optionally, a separate phone picture.
- Write the text over the picture and set its size, colour, alignment and height.
- Add a call-to-action button and choose whether it shows on phones.
- Darken or tint the picture with a coloured overlay.
- Add up to four products and drag each marker to its spot on the picture, separately for desktop and phone.

## Settings & fields

Labels: Bulgarian admin.

| Label | What it does | Rules |
|---|---|---|
| **Активирай уиджет** | Block on / off | |
| **Фонови снимки** → **Десктоп снимка** | Background picture | Required. Recommended 1600×700 px or wider |
| **Фонови снимки** → **Мобилна снимка** | Picture for screens under 768 px | Optional |
| **Наслагване върху снимката** → **Цвят на наслагването**, **Прозрачност (%)** | Coloured layer over the picture | Off by default; opacity above 0 turns it on |
| **Текст и бутон** → **Надпис над заглавието**, **Заглавие (H2)**, **Подзаглавие** | Text over the picture | Up to 500 characters each; each with **Цвят** and **Размер** (0 = the default responsive size) for desktop and phone |
| **Подравняване на текста** — **Ляво** / **Център** / **Дясно** | Text alignment | Default **Център** |
| **Позиция на текста — десктоп** / **— мобилно** | Distance of the text from the top edge, in % | Defaults 22 and 10 |
| **Текст на бутона**, **URL на бутона** | Call-to-action button | The address must be a valid URL |
| **Покажи бутона на мобилно** | Show the button on screens under 768 px | Off by default |
| **Продукти** → **Добави продукт** | Product markers | Up to 4 |
| per product: **Продукт** (search), **Заглавие**, **Цена**, **URL на снимката**, **URL на продукта** | The card shown on hover | Picking a product fills the title, picture and address; **Цена** is typed text and is not filled from the product |
| per product: **Позиция на маркера върху снимката** | Marker position | Set by dragging the marker in the **Предварителен преглед** (preview), for desktop and phone separately |

## Business rules

### Paid app

The block belongs to the paid Lookbook app. While the store has no paid or trial subscription to it, the block cannot be added or its settings opened, a page design that contains it cannot be saved, and the storefront does not draw it ([[plan-gates-paid-apps]]). The page builder itself needs the `storefront_builder` plan feature ([[landing-pages-builder-rules]]).

### Product cards

A product card shows only what was saved in the block: a later change of the product's name or picture does not update the card, and the price is the text the merchant typed. A product row without a picture is dropped on save. The card's button opens the product's address.

### Markers on phones

Each marker has its own phone position; when none is set it uses the desktop position. A marker placed at 65 % of the picture's width or further right opens its card to the left.

## Related

- [[design-modules-page-builder]] — hub.
- [[marketing-landing-pages]] — Dynamic pages and the page builder.
- [[landing-pages-builder-rules]] — builder access and the gated blocks.
- [[plan-gates-paid-apps]] — paid-app blocks.
- [[design-module-video-slider]] — the other paid-app block.

## Open questions

- None.
