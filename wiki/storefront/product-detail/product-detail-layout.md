---
type: storefront-page
route_name: product.view
route_path: /product/{slug}/{cart_key?}
themes_using: [all]
tags: [storefront, product, layout, gallery, sidebar, tabs, modules]
created: 2026-06-10
updated: 2026-12-11
source_count: 7
---

> Part of [[product-detail]]. See the hub for the other aspects (routing & load, the buying flow, JavaScript hooks & customisation).

# Product detail — on-page layout

## Purpose

The product page region by region — gallery, sidebar, tabs, lower modules — and how themes rearrange them. Loading: [[product-detail-loading]]; buying: [[product-detail-buying]].

## URL & route

`product.view` — `/product/{slug}/{cart_key?}`; routing on [[product-detail-loading]].

## How it loads

The page renders the active theme's product template; the load sequence is on [[product-detail-loading]].

## What the customer sees

The default `flair` layout splits the page into a main column and a sidebar:

- **Breadcrumb** — Home → Category → Product.
- **Image gallery** (`_product-details-pictures-container`):
  - **Bundle products**: bundle image (if `meta.show-image` is set) + the bundle builder, each product with its own pickers, instead of the product's pickers ([[product-detail-variant-picker]]).
  - **Regular products**: thumbnail strip carousel + primary image with hover-zoom (`jqueryZoom`). 1280x1280 source.
  - **Full-screen viewer.** Where the gallery is the picture slider (every Motivation theme; on other themes, a product with a video or 360° view), and **Show all product images in the gallery** is on (default, [[design-module-product-details-info]]), clicking a picture opens it full screen, with arrows through the gallery and no download button. The quick-view pop-up does not offer it.
  - **Video / 360 gallery items** mixed into the gallery when present, in the gallery order; the video is the product's YouTube video ([[products-editor-video]]).
  - **Ribbons on the primary image** — New, Sale, Featured, the discount and custom labels, and the Smart UCF **0% лихва** ribbon when it applies ([[smart-ucf-storefront]]).
- **Sidebar** (`_product-sidebar js-product-details-sidebar`):
  - Title (`<h1 class="js-product-title">`) and short description.
  - Price block (`_product-details-price product-details-price-js`): new price, old strikethrough price, "You save" line — only rendered when `show_price` is on and the visitor may see prices ([[product-detail-buying]]). The old price's colour is the Theme Editor colour **Old price** (*Стара цена*) of the **Product details** (*Детайли на продукта*) group, default grey, in flair and its family, echappe and its family, mdl and patriciarado; construction, bond, motion and wonderland have it in their **Product** (*Продукт*) group. Motivation, Knowledge and Summer have an Old price colour for listing cards only ([[design-theme-editor-motivation]]).
  - SKU line (`variant-sku-js`), shown once a variant is chosen, if `show_SKU` is on.
  - Stock-status badge (`js-status-bar`, `data-status` = `in-stock`, `out-of-stock`, `pre-order`, `request`, `subscribe`…), hidden until a variant is chosen on a product with variants.
  - Meta block: rating-line, category link, vendor link, public files for download, info-page link, size-chart link.
  - Countdown timer: for a discounted product, when its discount has **Show timer in product details page** on, counting to the discount's end date ([[discounts-badge-and-countdown]]); for a bundle, when the bundle's own switch of that name is on, counting to its **Active to** date ([[bundles-list-creation]]). Products have no countdown field of their own.
  - "Choose a variant first" notice (`choose-variant-msg-js`) — stands in the Add-to-cart button's place until a variant is identified ([[product-detail-variant-picker]]).
  - **Variant picker** — one picker per variant parameter, its shape set by the parameter's type ([[products-variants-types]]); labels, sold-out values and the bundle builder: [[product-detail-variant-picker]].
  - **Credit block** (when an active credit-type payment provider's minimum amount is reached by the product's price and the theme has a place for it; [[design-modules-utility-system]]): the link **Кредитен калкулатор** / *Leasing Calculator* (key `sf.leasing.btn.calculator`, id `credit-calculator-js`), which opens the providers' price tables in a side panel, then each provider's own button (Smart UCF's: [[smart-ucf-storefront]]). A provider's product-page button switch governs only its own button; no setting hides the generic link alone. It is reworded in [[settings-translations]], or hidden with the style `#credit-calculator-js { display: none; }` in [[design-custom-assets]]; a rule on its holder (`_product-details-leasing-button`) would also hide the providers' buttons, which some themes place in a holder of that class.
  - Wishlist heart + Compare button (when modules enabled).
  - Tags pill row.
- **Description / tabs** (below the fold, full-width):
  - `_product-details-description js-tabs` — multi-tab nav (`js-tabs-link`) over: description, every `product_tabs` row the merchant has defined for the product, tags.
  - Tab content is `js-tab` divs, only the first is visible — JS toggles them.
- **Below the tabs** (configurable modules):
  - `productInBundles` — "Available in these bundles" listing.
  - Product reviews block (`_product-review-container js-ratings-trigger`), while the Product Reviews app is on. Its texts are storefront language keys, rows of Settings → Translations: the heading **Ревюта** (`review.reviews.title`), the count suffix **ревюта** after the number in the rating line (`review.reviews`), the tab **Продуктови отзиви** (`review.tab.title`).
  - Facebook / Disqus comments (if enabled).
  - `product.linked` module — "Linked products" (manually-curated cross-sells), renderable at `variant`, `recommended`, or `section_recommended` positions.
  - `productsRelated` module — auto-related products carousel.
  - `productsCombine` — "Frequently bought together"-style block.
  - `lastViewedProducts` — recently-viewed strip (browser-cookie-driven).
- **schema.org** — a `Product` JSON-LD block that every theme outputs from the shared page head, plus breadcrumb microdata; the theme's own product microdata include is empty — see [[seo-structured-data]].

## Storefront behaviour

- **Tabs are pure JS** — `js-tabs-link` anchor clicks toggle which `js-tab` div is visible; no AJAX.
- **Below-the-fold modules** are independently toggleable carousels; each lazy-renders its own product tiles carrying the storefront's standard tile hooks (see [[products-list]]).

## JavaScript behaviour

Hook classes (`.js-tabs`, `.js-carousel`, the gallery zoom) are catalogued on [[product-detail-javascript]]; the price and SKU elements are rewritten when a variant is chosen ([[product-detail-buying]]).

## Customisations available to the merchant

The layout exposes the most module toggles of any aspect — show/hide for price, SKU, status badge, description tab, compare, wishlist, brand, category, info-page link, short description, category-properties block. Plus per-product authoring of dynamic tabs, the size chart and linked products. Labels and banners come from their own screen by conditions ([[products-banners-labels-targeting]]); the countdown, the related / combine blocks come from other screens too. The full list is on [[product-detail-javascript]].

## Theme variations

- Every storefront theme has its own `products/details.tpl`, `details-main.tpl`, `details-sidebar.tpl`. The structure above is the `flair` (default) variant. Themes can:
  - Move the sidebar above the gallery (mobile-first themes).
  - Replace the tab layout with an accordion.
  - Add a sticky add-to-cart bar: the Knowledge, Motivation and Summer theme families, technoarena and zooland carry a fixed bar with the product's picture, name, price and **Купи** (or **Няма наличност**), shown while the buy button is on.
  - Render reviews above-the-fold or as a dedicated tab. Five themes show no product reviews on the product page: hades, handie, mdl, motion and one.
- The `_global/templates/product/embed/details.tpl` is used **only** for the Buy Button iframe (`/embed/product/{id}`) and is theme-agnostic.

Themes that significantly deviate:
- `flair-camerasandoptics`, `flair-clothesforyou`, `flair-diel`, `flair-electronicstore` — `flair` variants with category-specific layouts.
- `motion` — sticky sidebar with a permanent "Add to cart" footer bar; `one` — single-column mobile-style layout.
- `properties` — real-estate-oriented; same add-to-cart form and variant picker as other themes (no separate enquiry form in its code).

## Known issues / by-design vs bug

- **Product JSON-LD is always output** — from the shared page head, on every theme, whatever the theme's own microdata include does. Its fields are on [[seo-structured-data]].

## Related

- [[product-detail]] — hub.
- [[storefront-architecture]] — theme inheritance and template-override conventions.
- [[product-detail-variant-picker]] — the pickers and the bundle builder.
- [[products-variants-types]] — per-Parameter-type picker DOM rendered in the sidebar.
- [[variants-model]] — how the variant picker is populated.
- [[products-list]] — the product-tile hooks reused by the below-the-fold carousels.
- [[seo-structured-data]] — the JSON-LD and microdata blocks.
- [[smart-ucf-storefront]] — UCF's credit buttons, calculator and 0% ribbon.

## Open questions

None.

