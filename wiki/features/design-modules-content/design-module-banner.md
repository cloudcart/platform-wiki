---
type: feature
nav_path: "Design → Modules → Content → Banner"
route_name: admin.storefront.widget
route_path: /admin/storefront/widgets
aliases: ["Изображения", "Images block", "Banner module", "Banner grid module", "Image banner module", "extra.banner", "Модул банер", "Банери", "homeSingleBanner", "bannersHomePage", "bannersTextPage", "pagesBanner", "productShowcaseBanners", "newProductsBanners", "bannerInSidebar"]
tags: [design, modules, content, banner, image, slider]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 3
---

# Banner module (`extra.banner`)

> Part of [[design-modules-content]].

## Purpose

The **Banner** module renders a grid (or slider) of 1–24 linked or unlinked images: homepage rows, sidebar promos, banners on static pages. The same module backs many theme slots, each edited independently, and is the page builder's **Изображения** (Images) block on Dynamic pages, with the same editor.

## Where to find it

Sidebar → **Design** → **Modules** → **Others** tab (*Други*) → **Images** group (*Изображения*). Each banner instance has its own card; click it to open the side panel.

| Instance | Theme slot | Display name |
|----------|------------|--------------|
| `homeSingleBanner` | Single big homepage banner | **Homepage banner** |
| `banners` (20 themes), `banners1` / `banners2` (23), `bannersHomePage` (2) | Homepage banner rows | **Banners** / **Banners 1** / **Banners 2** (BG *Банери*, *Банери 1*, *Банери 2*); `bannersHomePage`: **Banners - Home Page** (BG *Банери - Индекс*) |
| `bannersTextPage` | Banner on text pages | **Banners - Text page** |
| `pagesBanner` | Banner on static pages | **Banner in static pages** |
| `newProductsBanners` | Row near the "New products" section | **Banners in new products** |
| `bannerInSidebar` | Sidebar banner on category-listing pages | **Banners in the sidebar** |
| `productShowcaseBanners` | Row inside a product showcase | **Banners** |

Instances vary by theme; mostly `bannerInSidebar` is hidden on mobile.

## What the merchant can do here

- Set the number of slots (**Брой**, 1–24) and how many show per row (**Брой изображения на ред**, 1–12).
- Toggle **Покажи като слайдер** and **Покажи изображенията, който са без линк, в галерия**.
- Per slot (**Изображение 1**, **2**, …): **Избери изображение** (**От мястото за съхранение** / **Външно**), **Линк**, **Заглавие** (caption) and **Отвори в нов прозорец**.

What the merchant CANNOT do here:

- Add a new banner instance — the theme decides which slots exist. For new placements, use [[marketing-landing-pages]] Dynamic pages.
- Exceed 24 slots, or delete, hide or reorder a single slot — see **Slots: count, order and removal**.
- Give a slot a separate phone image or From / To dates: each slot shows one image on every screen size, all the time. The [[design-module-carousel]] (Slider) has both per slide.

## Settings & fields

### Module-level settings

| Field | Type | Restriction | Default | What it controls |
|-------|------|-------------|---------|------------------|
| `enabled` | toggle | `bool` | on | Master on / off; off renders nothing. |
| `amount` | dropdown 1–24 | `int:1,24` | 1 | Number of banner slots. |
| `per_row` | dropdown 1–12 | `int:1,12` | 1 | Banners per row on the grid. |
| `title` | text | `char:0,100` | empty | Accepted on save; the current editor has no field for it. |
| `enable_slider` | toggle | `bool` | off | Render the grid as a horizontal slider with arrows. |
| `enable_gallery` | toggle | `bool` | off | Clicking an image without a link opens a lightbox. |
| `banners[]` | repeater | — | empty | Per-slot config (one row per slot up to `amount`). |

### Per-banner fields

| Field | Type | Description |
|-------|------|-------------|
| `type` | **image** / **script** | The current editor saves every slot as `image`. |
| `img_type` | select — **internal** / **external** | Image source (`type=image` only). **internal** opens the file manager; **external** takes a CDN URL. |
| `src` | text / file picker | Image URL; auto-filled from the file manager. |
| `link_type` | select — see "Link types" | What clicking the banner opens. |
| `link_value` | autocomplete or select | Target item (varies by `link_type`). |
| `caption` | text — max 200 chars | **Заглавие**: caption text and alt text. |
| `target` | select — **_self** / **_blank** | Open in same tab (`_self`) or new tab (`_blank`). |

### Link types

The **Линк** dropdown (`link_type`) offers 8 link kinds plus *Без линк* (no link). Bulgarian labels: *Продукт*, *Категория*, *Производител*, *Блог*, *Статия на блог*, *Страница*, *Секция от магазина*, *Външен*.

Values: empty (not clickable), `product` and `article` (autocomplete search), `category`, `vendor`, `blog`, `page`, `section` (select lists), `external` (a typed URL).

### Save / Reset / Cancel

**Save widget** saves and shows *"Widget successfully edited"*. **Reset widget** asks *"Are you sure you want to reset this widget?"*, restores the theme defaults with one default banner and shows *"Widget successfully reset"*. **Cancel** closes the panel without saving.

## Business rules

### One module type — many independent instances

Each instance has its own config.

### Caption and image address on the storefront

The caption (**Заглавие**) is printed as text with the image and is also the image's alt and title text; whether the text sits over the picture, below it or appears on hover is set by the theme's styles. A slot stores the address of the picked file. Every upload on [[settings-files]] gets its own address, so a newly uploaded image picked into a slot shows as soon as the page is re-rendered (guests within up to 20 minutes).

### Caps and slider mode

At most 24 slots and 12 per row, enforced on save. With the slider on, the grid becomes a carousel with arrows showing `per_row` slides at a time.

### Gallery mode applies to unlinked images only

With the gallery switch on, clicking an image **without a link** opens a lightbox cycling through the block's unlinked images. Images with a link still open their link.

### Slots: count, order and removal

There is no per-slot delete, hide or reorder control. **Брой** shows the first N slots, and lowering it drops the highest-numbered slots when you save. To remove a middle image, move the later images up one slot (re-pick image, link and caption) and lower the count. Every slot up to the count needs an image: saving with an empty one is refused with *"Източник на външното изображение е задължителен."*. The switch beside the block's name turns the whole block on or off. On a Dynamic page the block fills its column (width and spacing come from the row settings), is removed with its round remove button (tooltip *Remove widget*), and goes live after **Publish changes** ([[landing-pages-builder-rows]]).

### Default placeholder until first save

A new instance shows a placeholder image with "Click here to add your first banner" until its first save.

### Cache invalidation on save / reset

Pages rendered after **Save** or **Reset** show the change; guests may get a cached page for up to 20 minutes ([[storefront-arch-caching-invalidation]]).

## Related

- [[design-modules-content]] — hub.
- [[design-modules]] — parent module catalogue.
- [[design-themes]] — theme picker; controls which banner instances exist.
- [[marketing-landing-pages]] — Dynamic pages drop banners in arbitrary slots via the page builder.

## Open questions

- None.
