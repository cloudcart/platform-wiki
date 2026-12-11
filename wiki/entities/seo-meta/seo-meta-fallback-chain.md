---
type: entity
nav_path: "Entity → SEO Meta → Fallback chain"
aliases: ["SEO meta fallback", "Meta priority order", "Per-entity vs section meta", "Meta auto-generation", "Blank meta behaviour"]
tags: [entity, seo, marketing, meta-tags, fallback]
created: 2026-06-10
updated: 2026-12-11
source_count: 5
---

> Part of [[seo-meta]]. See the hub for the other aspects (fields, section defaults, per-entity storage, multi-language storage, canonical / no-index).

# SEO Meta — Fallback chain

## Identity

When the storefront renders the `<head>` of any page, it picks the meta title / meta description / OG image from a **4-layer fallback chain**. The merchant rarely sees this chain explicitly — they type a value somewhere, save, and the storefront renders. But understanding the chain is the only way to explain why a blank field still produces a sensible meta tag and why an unexpected meta sometimes appears on the storefront after the merchant deleted a per-entity value.

The chain runs **per field, per page-load**: each field (meta title, meta description, OG image) consults its sources independently. Blanks at any layer fall through to the next. The chain always terminates at the English baseline, so there is **no scenario where a meta field renders empty** — the storefront always has SOMETHING to show.

## Aliases

- **Fallback chain** / **Priority order** / **Meta lookup order**.
- **Per-entity override** — the highest-priority layer (the entity row's column).
- **Section default** — the [[marketing-seo-meta]] per-section translation row.
- **Language file default** — the CloudCart-shipped string for the current locale.
- **English fallback** — the terminal layer.
- **Auto-fill** — the SEO title / description filled from the record's name and description when it is saved blank.

## Key Attributes

The 4 layers, in priority order:

| Layer | Source | Wins when | Storage |
|-------|--------|-----------|---------|
| **1 — Per-entity override** | The entity's own `meta_title` / `meta_description` / `og_image` column (or `canonical_url` on CMS Pages) | Non-blank value present on the [[product]] / [[category]] / [[vendor]] / [[marketing-landing-pages|CMS Page]] / [[blog-article]] row for the current language | Column on the entity row — see [[seo-meta-per-entity]] |
| **2 — Section default** | Translation row from [[marketing-seo-meta]] (`seo.home.title` / `seo.contacts.title` / `seo.products.title` / `seo.vendors.title` / `seo.blog.title` etc.) for the current locale | No per-entity override; the page is one of the 5 sections | `Translation` model row — see [[seo-meta-multilang-storage]] |
| **3 — Language file base default** | CloudCart-shipped default string for the current language (e.g., `lang/<lang>/sf.php` → `seo.<section>.title`) | No per-entity AND no per-section override | Static file shipped with the platform |
| **4 — English fallback** | The English-language baseline string (`lang/en/sf.php`) | All higher layers blank AND the current language has no base default | Static file shipped with the platform |

**What a "blank" per-entity field becomes.** Products, categories, brands, CMS pages, blogs and blog articles fill a blank SEO title and description **when the record is saved**: the SEO title takes the record's name, and the SEO description takes the record's description text (for pages and articles, the content text; for a blog, its name; for a builder page, its title) with the HTML stripped. A field left empty therefore rarely stays empty after a save; the stored text is what Layer 1 then serves.

At render time the storefront applies its own last fallback where the stored value is still empty:

| Page | Meta title | Meta description |
|---|---|---|
| Product | SEO title, else the product name | SEO description, else the short description, else the description, else "name, category, brand" |
| CMS page | SEO title, else the page name | SEO description, else the page content text (regular and landing pages), else the page name |

The `<title>` tag carries that value as it is: the storefront layout does **not** append the store name (`<Product Name>` alone, not `<Product Name> | <Store Name>`). The store name (`site_name`) is used only when a page has no title at all. This layout is shared by every storefront theme.

**Home page.** Section Home (`seo.home.title` / `seo.home.description`) serves the theme's own home page. When a CMS page holds the **Home Page** system slot and the storefront shows it at `/`, the page is rendered as a CMS page: its own SEO title and description (or its name and content, per the table above) are used, and Section Home is not consulted.

## Where it appears

The fallback chain runs **on every storefront page-load** for every meta field. The merchant never sees the layer that won — there is no UI hint about which layer produced the rendered value (no "this came from the section default" badge on the per-entity editor or vice versa).

Specific surfaces where the chain matters:

- **[[marketing-seo-meta]]** — the per-section defaults card. Typing here populates Layer 2. The merchant should not assume "the home page meta is now this text" because a per-entity override on a CMS Page configured as the homepage would still win at Layer 1.
- **Per-entity editors** ([[product]], [[category]], [[vendor]], [[blog-article]], [[marketing-landing-pages]]) — blank fields are NOT an error; they intentionally trigger fallback to Layer 2 → 3 → 4. See [[seo-meta-per-entity]].
- **OG image** — falls back from per-entity `og_image` → (for products / categories / pages) the entity's main image → store-wide default OG from [[marketing-seo-sharing]].
- **Filled-in meta title** — the record's own name (product, category, brand, article, CMS page), with no store name added.

**Blank fields trigger automatic fallback** — leaving a field empty is a valid editorial choice. Clearing a previously-set field (saving an empty string) reverts the storefront to whatever the next layer down resolves to. There is no UNDO confirmation; the next page-load reflects the change after the translation cache flushes — see [[seo-meta-multilang-storage]].

**Multi-language stores layer per-language on top** — Layer 1 reads the entity row in the current storefront language; Layer 2 reads the translation row for the current locale. The chain is identical per language; languages don't cross-feed. See [[seo-meta-multilang-storage]] for the per-locale row format.

## Related

- [[seo-meta]] — hub.
- [[seo-meta-fields]] — the field catalogue this chain resolves.
- [[seo-meta-section-defaults]] — Layer 2 storage / editing UX.
- [[seo-meta-per-entity]] — Layer 1 storage on entity rows.
- [[seo-meta-multilang-storage]] — per-language layering on top of the chain.
- [[marketing-seo-sharing]] — Layer 4 (terminal) for OG image.
- [[marketing-seo-meta]] — Layer 2 manager screen.
- [[settings-translations]] — language-file management.
- [[apps-seo-spinner]] — overrides Layer 1 in bulk for products.

## Open Questions

None.
