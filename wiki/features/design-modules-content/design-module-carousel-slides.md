---
type: feature
nav_path: "Design → Modules → Others → Slider → Slide"
route_name: admin.storefront.widget
route_path: /admin/storefront/widgets
aliases: ["Carousel slide", "Slider slide", "Слайд", "Надпис", "За мобилно устройство", "Form mobile", "Mobile slide image", "Сортиране", "Активен от", "Активен до", "Целият слайд да е линк", "Make the whole slide a link", "Carousel video slide", "Slide alt text", "Slide image size"]
tags: [design, modules, carousel, slider, images, video, schedule]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 2
---

# Carousel / Slider — slide fields

## Purpose

The fields of each slide of the homepage Slider (Carousel) module: caption, desktop and phone image or video, link and button, text overlay, order and the Active from / Active to window, with their admin labels.

> Part of [[design-modules-content]], under the [[design-module-carousel]] page, which holds the module-level switches (count, arrows, dots, autoplay, transition).

## Where to find it

Sidebar → **Design** → **Modules** (`/admin/storefront/widgets`) → **Others** tab (*Други*) → **Slider** (*Слайдър*) card → **Slide 1**, **Slide 2**, … (*Слайд*). The panel shows as many slides as **Amount** (*Брой*).

## What the merchant can do here

Per slide, top to bottom (English / Bulgarian labels):

| Field | Label | What it does |
|---|---|---|
| Caption | **Caption** / *Надпис* | Shown as a heading on the slide when the module's caption switch is on; always the image's alt and title text. |
| Image type | **Choose image type** / *Избери вид на изображението* | **Add storage image** (*От мястото за съхранение*, the file manager), **Add external image** (*Външно изображение*, an address), **Add YouTube, Vimeo or Wistia video** (*YouTube, Vimeo или Wistia видео*). |
| Image | **Source** / *Източник* | The image or video address. |
| Phone image | **Form mobile** / *За мобилно устройство* | Its own image type and source, shown on narrow screens. |
| Link | **Link** / *Линк* | No link, a product, category, vendor, blog, article, page, store section or external address. |
| Button text | **Caption** / *Заглавие* (placeholder *Заглавие на линка*) | The text of the slide's link button. |
| Whole slide | **Make the whole slide a link** / *Целият слайд да е линк* | The whole slide opens the link, with no button text needed. |
| New tab | **Open in new window** / *Отваряй в нов прозорец* | Opens the link in a new tab. |
| Order | **Sorting** / *Сортиране* | A whole number; 0 by default. |
| Overlay | **Desktop carousel content** / *Съдържание на слайдера за десктоп* | Rich text over the slide, with horizontal (left / center / right) and vertical (top / middle / bottom) position. |
| Schedule | **Active from** / *Активен от*, **Active to** / *Активен до* | Date and time in the store's date format; empty means no limit. |

## Settings & fields

### Required on save

- Every slide up to **Amount** needs an image.
- With the module's caption switch on, every slide needs a caption: *"Carousel caption is required."* (*"Заглавието е задължително."*).
- A slide with a link needs a link target and button text, unless **Make the whole slide a link** is ticked: *"External web address caption is required."* (*"Заглавие на външния уеб адрес е задължително."*).
- A date that does not match the store's date and time format is refused.

## Business rules

### Phone image

The standard slider shows the phone image on screens up to 1024 px wide and the desktop image above that; a few themes with their own slider use another width (the a theme that ships it theme 990 px or 1024 px, by layout). A slide without a phone image shows its desktop image on phones too. The editor states no recommended pixel size for either image; how an image is fitted or cropped in the slider's frame is set by the theme's styles. Uploading both images in the same proportions keeps the slider's height steady from slide to slide.

### Video slides

A video slide takes a YouTube (`youtube.com/watch?v=…`), Vimeo (`vimeo.com/…`) or Wistia address and shows that service's player. Any other address, such as a video file uploaded on [[settings-files]], shows no video. A video file of the store's own plays in the [[design-module-video-slider]] module. With the module's autoplay on, the platform starts the video muted, as browsers allow autoplay only without sound.

### Order of slides

Slides show in ascending **Sorting**. Slides with the same value keep their slide-number order, so with every slide at the default 0 the order is Slide 1, Slide 2, … . A higher **Amount** adds empty slide forms at the end.

### Active from / Active to

The dates are read in the store's time zone ([[settings-general-locale]]). Outside the window the slide is left out of the page before the slider starts. A page rendered while the slide was in or out stays so in the page cache: signed-in customers and the admin see the change at once, guests within up to 20 minutes of the start or end time ([[storefront-arch-caching-invalidation]]).

## Related

- [[design-modules-content]] — hub.
- [[design-module-carousel]] — the module and its switches.
- [[design-module-banner]] — static image grid, one image per slot.
- [[design-module-video-slider]] — slider for the store's own video files.
- [[seo-structured-data]] — caption as image alt text.
- [[settings-files]] — the file manager behind **Add storage image**.

## Open questions

None.
