---
type: feature
nav_path: "Design → Modules → Content → Carousel"
route_name: admin.storefront.widget
route_path: /admin/storefront/widgets
aliases: ["Carousel module", "Slider module", "Homepage slider", "Hero slider", "extra.carousel", "carousel", "homepageCarousel", "Слайдер", "Модул слайдер", "Карусел"]
tags: [design, modules, content, carousel, slider, homepage]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 3
---

# Carousel / Slider module (`extra.carousel`)

> Part of [[design-modules-content]]. See the category page for the other content modules.

## Purpose

The **Carousel** module renders the homepage hero slider — a 1–15 slide animated carousel of images or videos with captions, HTML overlays, links, and per-slide schedules. It is the marketing centrepiece above the fold on most stores.

Each slide can be a desktop image, a mobile-optimised image, or an embedded video; can carry an HTML overlay positioned via horizontal / vertical alignment; can link to any of the 8 standard link kinds; and can be auto-shown / auto-hidden by a From–To date range.

## Where to find it

Sidebar → **Design** → **Modules** → **Others** tab (*Други*) → **Slider** (*Слайдър*) group on the left sidebar.

The main instance is `carousel` (display name **Slider**). Some themes ship additional instances (e.g., `homepageCarousel` for a secondary slider mid-page).

## What the merchant can do here

- Set how many slides display (1–15).
- Toggle full-width vs constrained layout; toggle caption / arrows / pagination dots.
- Pick **Slide** vs **Fade** transition.
- Toggle autoplay + interval (1–20 s); toggle cycle (loop) + pause-on-hover.
- Per slide: desktop and phone image or a video, caption, text overlay, link and button text, order and an Active from / Active to window — fields, labels and rules on [[design-module-carousel-slides]].
- Save / Reset / Cancel.

What the merchant CANNOT do here:

- Exceed 15 slides. For more, use multiple carousel instances or [[marketing-landing-pages]].
- Set a per-slide animation effect or autoplay interval — both are module-wide.
- Set the position, size or colour of the arrows and dots: the module only switches them on or off; their look is the theme's.

## Settings & fields

### Module-level settings

| Field | Type | Restriction | Default | What it controls |
|-------|------|-------------|---------|------------------|
| `enabled` | toggle | — | on | Master on / off. |
| `amount` (*Брой*) | dropdown 1–15 | `in:1,2,3,...,15` | 2 | Number of slides. |
| `full_width` (*От край до край*) | **yes** / **no** | `in:yes,no` | yes | Stretch to viewport edges. |
| `caption` (*Надпис*) | **yes** / **no** | `in:yes,no` | yes | Show per-slide captions; when on, every slide needs one. |
| `controls` (*Бутони за контролиране*) | **yes** / **no** | `in:yes,no` | yes | Show prev / next arrows. |
| `indicators` (*Индикатори*) | **yes** / **no** | `in:yes,no` | yes | Show pagination dots. |
| `animate` | **Slide** / **Fade** | `in:yes,no` | Slide (`no`) | Transition style. |
| `autoplay` (*Автоматично стартиране*) | **yes** / **no** | `in:yes,no` | yes | Auto-advance on a timer. |
| `interval` (*Интервал*) | number (ms) | `int:1000,20000` | 5000 | Time between auto-advances (1–20 s). |
| `cycle` | **yes** / **no** | `in:yes,no` | yes | Loop back to first slide after last. |
| `pause` | **yes** / **no** | `in:yes,no` | yes (hover) | Pause autoplay on hover. |
| `slides_per_view` | dropdown 1–8 | `int:1,20` | 1 | Slides visible at once. a theme that ships it only (`verify`). |
| `is_homepage_slider` | **yes** / **no** | `in:yes,no` | no | Homepage-placement flag. a theme that ships it only (`verify`). |
| `slides[]` | repeater | — | empty | Per-slide config. |

### Per-slide fields

Caption, image type and source, phone image, link, button text, whole-slide link, new tab, sorting, text overlay and its position, Active from / Active to: see [[design-module-carousel-slides]].

### Save / Reset / Cancel

| Button | Action | Confirmation | Success message |
|--------|--------|--------------|------------------|
| **Save widget** | Persists settings; regenerates storefront cache | None | *"Widget successfully edited"* |
| **Reset widget** | Reverts to theme-shipped defaults (typically 2 placeholder slides) | *"Are you sure you want to reset this widget?"* | *"Widget successfully reset"* |
| **Cancel** | Closes the panel without saving | None | — |

## Business rules

### Hard 1–15 slide cap

`amount` is capped at 15 — larger numbers are rejected on save. For more visual content, use multiple carousel instances or Dynamic pages.

### Autoplay interval is 1–20 seconds

`interval` is bounded at 1000–20000 ms (1–20 s). Values outside this range are rejected on save.

### Default content placeholder

A freshly-spawned carousel auto-fills each slide with a placeholder image plus the helper overlay ("Click here to add your first slide"). On first save, the placeholder is replaced.

### Slides, phone images, video and schedule

The slide-level rules (phone image below 1025 px, no recommended pixel size, YouTube / Vimeo / Wistia only, muted autoplay, slide order, the Active from / Active to window and the page cache) are on [[design-module-carousel-slides]].

### Transition is module-wide

`animate=yes` is fade; `animate=no` (default) is slide. The merchant cannot pick different effects per slide.

### Cache invalidation on save / reset

Both **Save** and **Reset** regenerate the per-site cache key; pages rendered afterwards use the new configuration, while guests may get a cached page for up to 20 minutes ([[storefront-arch-caching-invalidation]]).

### Theme-controlled rendering

Every theme ships at least one `carousel` instance (typically `carousel` on the homepage). Some rendering is theme-specific: the overlay position is turned into the theme's styles, and older themes only honour vertical (`top / middle / bottom`) positioning. Full-width mode also varies — most themes stretch edge-to-edge, some keep a small margin under a fixed-width header. The `slides_per_view` and `is_homepage_slider` controls appear only on the a theme that ships it theme.

## Related

- [[design-modules-content]] — hub.
- [[design-module-carousel-slides]] — each slide's fields, labels and rules.
- [[design-modules]] — parent module catalogue.
- [[design-themes]] — theme picker; theme decides which carousel instances exist.
- [[design-module-banner]] — same 8 link-kind picker semantics; use for static banner grids instead of sliding hero.
- [[design-module-text-carousel]] — text-only rotating carousel (testimonials).
- [[design-module-video-slider]] — full-screen video showcase carousel (plan-gated).
- [[marketing-landing-pages]] — Dynamic pages let the merchant drop a carousel into any slot via the page builder.

## Open questions

- 📡 **a theme that ships it extra controls.** Whether `slides_per_view` and `is_homepage_slider` are restricted to the a theme that ships it theme — (verify).
