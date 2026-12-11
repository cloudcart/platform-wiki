---
type: storefront-page
route_name: site.home
route_path: /
themes_using: [all]
tags: [storefront, home, landing, customisation, modules]
created: 2026-06-08
updated: 2026-12-11
source_count: 4
---

# Storefront — Home page

## Purpose

The home page is the storefront's landing surface — the URL a customer hits when they type the shop's domain with no path. It is the single most merchant-customisable page in CloudCart: almost every visible block (hero carousel, free-text panels, featured-products showcase, featured-categories showcase, featured-brands showcase, banners) is rendered conditionally based on the theme's named module instances, and each instance can be turned on or off, re-ordered, and re-skinned from the admin's [[design-modules]] screen.

Because the home page is shipped by the theme, every theme decides for itself which blocks the home actually carries — `home/home.tpl` in the base `flair` theme is the canonical example; child themes (e.g., `flair-electronicstore`) override it to rearrange or extend the block set.

## URL & route

- **Route name**: `site.home`
- **Route path**: `/`
- **Middleware**: `uuid_generate`, `subscriber_uuid`, `TSStatistic:home` (the AI listing engine's usage counter, not a view statistic). The custom-home check runs in the home controller.

The route also detects the `Paysera Bot` user agent and returns a Paysera-site-verification response instead of the storefront — invisible to humans.

## How it loads

1. If the store has an active page in the **Homepage** slot (via [[marketing-landing-pages]]), that page is served at `/` instead, on any theme, and none of the theme's homepage modules below render. What surrounds it depends on the page's type: a Dynamic (builder) page keeps the theme's header and footer unless its own **Header** / **Footer** switches are turned off (both on by default, [[landing-pages-builder-rows]]); a regular page renders inside the store's normal layout; a landing-type page is served as its own HTML, without header, footer or store scripts. Otherwise the rest of this page applies.
2. Otherwise, the active theme's own home template renders; every theme ships one (there is no shared fallback home), see [[storefront-architecture]].
3. The template first applies the home redirect, if one is set (used to send `/` to a campaign page), then emits the home SEO title and description. Every theme's home template does both, so the home SEO values ([[marketing-seo-meta]]) reach the home on every theme.
4. Each home block is wrapped in an `{if $module-><name>->isEnabled}` guard so disabled module instances render nothing.

## What the customer sees

The base `flair` home (in order) renders:

1. **Carousel / slider** (hero) — the theme templates, driven by the `carousel` module instance.
2. **Text block 1** (`homeText1`) — a free-text panel above the showcases.
3. **Featured products showcase** (`showcaseProducts`) — either a slider (`productShowcaseSlider.tpl`) or a grid (`productShowcase.tpl`) depending on the module's `enable_slider` setting. Image srcset is `300x300` desktop, `600x600` mobile.
4. **Featured categories showcase** (`showcaseCategory`) — category cards in the categories' own order, not the picker's ([[design-module-product-showcase-categories]]).
5. **Text block 2** (`homeText2`).
6. **Featured brands / vendors showcase** (`showcaseBrand`) — grid or slider of vendor logos.
7. **Home banners** (named per theme: `banners`, `banners1`/`banners2` or `bannersHomePage`, [[design-module-banner]]) — a rectangular promo banner row. Module names on the home are each theme's own; no list is common to all themes.

Blocks that the merchant disables in [[design-modules]] simply drop out — the template renders no placeholder.

**Headings.** No theme's home template or home block outputs an `h1` of its own: the carousel caption and the showcase titles are `h2`, a text block's title is `h6`, and the logo is a link. An `h1` on the home comes only from content held in the modules — a carousel slide's text (on some themes the default slides start with an `h1` heading until the merchant changes them), a text block's body, a Video slider overlay heading — or from a custom homepage page with a Title block ([[marketing-landing-pages]]).

## Storefront behaviour

- The hero carousel auto-rotates if the merchant enabled auto-play; the rotation interval is a module setting.
- A showcase set to slider (`enable_slider` on) is a carousel that slides sideways on every screen size. Set to grid, it is a plain product grid that wraps into rows; it does not slide.
- Product tiles inside a showcase carry the same `js-add-to-cart`, `js-add-to-wishlist`, `js-quick-view` hooks as on [[products-list]]; see [[product-detail]] for the click-to-buy flow.
- Carousel and banner clicks navigate via plain `<a href>` — there is no AJAX on the home for navigation.
- The home is fully server-rendered on first paint; the base form calls no AJAX endpoint.

## JavaScript behaviour

Home-specific hooks (from the `flair` base theme template):

- No `.js-*` hooks live in `home.tpl` itself — the home delegates entirely to module templates included from `modules/extra/*.tpl` and `modules/product/*.tpl`.
- Carousel uses whichever slider library the theme bundles (Slick is the most common, but another custom theme and `motion` use Swiper) (verify per theme).
- The product-tile hooks (`js-add-to-cart`, `js-quick-view`, `js-add-to-wishlist`) trigger the standard cart-drawer events documented under [[storefront-cart]].

## Customisations available to the merchant

| Block | Admin screen | Module instance name |
|-------|--------------|----------------------|
| Hero carousel | [[design-modules]] → Slider group | `carousel` |
| Text block 1 (above showcases) | [[design-modules]] → Text fields group | `homeText1` |
| Featured products | [[design-modules]] → Products group | `showcaseProducts` |
| Featured categories | [[design-modules]] → Categories group | `showcaseCategory` |
| Text block 2 (below first showcase) | [[design-modules]] → Text fields group | `homeText2` |
| Featured brands | [[design-modules]] → Vendors group | `showcaseBrand` |
| Home banners | [[design-modules]] → Images group | `banners` |
| SEO title / description | [[marketing-seo-meta]] (page-level home SEO) | n/a |
| Replace whole home with a custom landing page | [[marketing-landing-pages]] (set page as home) | n/a |
| Theme variables (colours, fonts, button styles) | [[design-theme-editor]] | n/a (via theme.css) |
| Inject custom JS / CSS | [[design-custom-assets]] | n/a |

## Theme variations

- Child themes (`flair-electronicstore`, `flair-clothesforyou`, `flair-religiousandceremonial`, `flair-diel`, `flair-camerasandoptics`) inherit the `flair` home structure and customise via theme.css overrides; their module catalogue is identical (verify).
- The `wonderland`, `properties`, and `jobs` themes use radically different home layouts (real-estate listings, job postings) — the module set in [[design-modules]] reflects this.
- See [[storefront-themes-catalog]] for the full catalogue.

## Known issues / by-design vs bug

- **By design**: the order of blocks in `home/home.tpl` is hard-coded in the template — the merchant cannot drag-and-drop reorder them via [[design-modules]]. To reorder, the merchant must either build a custom landing page with [[marketing-landing-pages]] and set it as the home, or hire a developer to fork the theme.
- **By design**: if every module on the home is disabled, the area between header and footer is empty, with no warning.
- See [[storefront-known-issues]] for cross-page bugs.

## Related

- [[storefront-architecture]] — request lifecycle and theme rendering.
- [[storefront-themes-catalog]] — full list of themes shipping a custom home.
- [[design-modules]] — the screen the merchant uses to configure each home block.
- [[design-theme-editor]] — colours / fonts / global look.
- [[design-custom-assets]] — custom JS / CSS injection.
- [[marketing-landing-pages]] — replace the home with a custom page-builder page.
- [[marketing-seo-meta]] — home SEO meta tags.
- [[products-list]] — full catalogue listing.
- [[storefront-category]] — single category landing.
- [[storefront-cart]] — cart drawer surfaced from product-tile add-to-cart.
- [[storefront-known-issues]] — cross-storefront issue register.

## Open questions

- None at present.
