---
type: concept
nav_path: "Concept → Storefront themes catalog → Inheritance + fallback"
aliases: ["Themes catalog inheritance", "Theme inheritance", "Theme filesystem fallback", "Base theme vs child variant", "Child variant fallback", "Flair fallback", "Default view path"]
tags: [storefront, themes, catalog, reference]
created: 2026-06-10
updated: 2026-12-11
source_count: 2
---

> Part of [[storefront-themes-catalog]]. See the hub for the other aspects (data source, pricing tiers, base themes, special-client variants, install flow).

# Themes catalog — inheritance + fallback

## Definition

A storefront theme is rendered by resolving each template file under `themes/<mapping>/templates/`. On a storefront request the template lookup covers, in order: the active theme's own `templates/` folder, its `includes/` folder, the shared `_global` layer (cross-sell, shared snippets) and the shared widget templates. There is **no fallback to a parent theme or to `flair`**: the `flair` default path in the platform's view configuration is replaced by this list on every storefront request.

A theme named `<parent>-<suffix>` (e.g., another custom theme, another custom theme, `knowledge-freedom`) is therefore a theme of its own that started as a copy of the parent: it ships its own near-complete template tree (e.g., `flair` 32 template files, a child theme 29; `summer` 41, another custom theme 42; `knowledge` 41, `knowledge-freedom` 55) and its own asset build. The name records where the copy came from; the storefront never reads the parent's templates for it. There is no declared `parent` key in a theme's the theme templates.

## Scope

Covered:

- The base theme / child variant distinction.
- The storefront template lookup (active theme, shared `_global` layer, shared widgets).
- Base themes and the themes copied from them (`<parent>-<suffix>`).

Not covered here:

- The DB-level visibility flags — see [[themes-catalog-data-source]].
- Theme-level CSS / variable / module overlays (Theme Editor, Custom CSS/JS) — see [[theme-customization-layers]] + [[theme-customization-cascade]].
- The renderer's full request-routing path — see [[storefront-architecture]] + [[storefront-arch-theme-inheritance]].

## Contrasts

- **Base theme vs child variant** — a **base** ships a full `templates/` tree:
  - `home/`, `products/`, `cart/`, `page/`, `blog/`, `notifications/`, `vendors/`, `wishlist/`, `compare/`, `contacts/`, `layout/`, `error.tpl`.

  Canonical bases: `flair`, `summer`, `knowledge`, `knowledge-freedom` (Motivation), `echappe`, `motion`, `properties`, `gameofdrones`, `jeans`, `themex`, a theme that ships it.

  A theme named `<parent>-<suffix>` lives in its own folder and ships its own template tree; a template it does not ship is not taken from the parent or from `flair`.

- **What every base ships** — `home/`, `products/listing.tpl`, `products/product.tpl`, `cart/`, `notifications/`, `page/`, `blog/`, `layout/`, `error.tpl`. **Custom showcase / promobar / customer area / footers / headers** are shipped only by a few feature-rich themes (e.g., `knowledge-freedom`).

- **Naming-implied parent** — the prefix in another custom theme says the theme was copied from `summer`. It does not drive the lookup: a later change to `summer` does not reach another custom theme.

## Where it applies

- **Every storefront page is rendered by the active theme's templates**, plus the shared `_global` layer and shared widget templates. The catalog therefore underpins every page in the [[storefront-architecture]] / storefront page index. Storefront pages reference the catalog via `themes_using` frontmatter.
- **Assets** (CSS, JS, images) are built per theme: every theme folder carries its own build, so a theme's look does not change when the theme it was copied from changes.

## Related

- [[storefront-themes-catalog]] — hub.
- [[storefront-architecture]] — request routing and the `FrontTheme` model.
- [[storefront-arch-theme-inheritance]] — the storefront-architecture aspect that covers theme inheritance from the request-routing side.
- [[themes-catalog-data-source]] — DB rows; some folders on disk have no DB row (legacy).
- [[themes-catalog-base-themes]] — the canonical base themes.
- [[theme-customization-layers]] — the customisation layers that sit on top of the inherited template.

## Open Questions

None.
