---
type: feature
nav_path: "Design → Modules → Navigation → Logo"
route_name: admin.storefront.widgets
route_path: /admin/storefront/widgets
aliases: ["Logo module", "logo", "extra.logo", "Store logo module", "Модул лого", "Лого на магазина"]
tags: [design, modules, navigation, header, logo, branding]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 4
---

# Storefront Modules — Logo (`logo`)

> Part of [[design-modules-navigation]]. See the category page for the other navigation modules.

## Purpose

The **Logo** module renders the store's logo image in the header — usually top-left or top-center — wrapped in a link to the homepage (`/`). The image itself is uploaded on Brand settings ([[settings-brand]], `/admin/settings/brand`) and shown on every storefront page; e-mails, invoices and the checkout have logo slots of their own (see Business rules). No theme ships a web app manifest, so the logo is not used as an app icon ([[storefront-arch-root-files-and-pwa]]).

This module is a SYSTEM module — it's injected by the module helper even when the active theme doesn't declare it in its `theme.json`. The merchant always has a logo slot.

## Where to find it

| Surface | Location |
|---------|----------|
| Storefront slot | Header — placement (top-left / top-center / top-right) controlled by the active theme |
| Image upload | Sidebar → **Settings** → **Brand settings** (see [[settings-brand]]) |
| Admin edit card | None — the module has no card on the Modules screen |

The underlying module mapping is `extra.logo`; the instance name is `logo`. The module is in the platform's hard-coded `system_widgets` list, alongside `userControls`, `filters`, `page`, `vendors`, etc.

## What the merchant can do here

Because this module has no Modules-screen card, the merchant configures it indirectly:

- **Upload / replace the logo image** on [[settings-brand]] (the merchant's only direct touchpoint).
- **Set the store name** (`site_name`) in [[settings-general]] — used as the logo's `alt` and `title` text.
- **Pick a header template** in **Header settings** (`headerConfiguration`) that hides or repositions the logo, when a theme supports multiple logo placements.

What the merchant CANNOT do:

- Upload a different logo per page, per theme, or per language — the header shows one Store logo per store. The logo record has no language field; a Multilang language site is a store of its own and sets its own logo ([[settings-brand-limitations]]).
- Configure logo dimensions / aspect ratio — theme controls responsive sizing.
- Have a separate FOOTER logo — themes that show a footer logo reuse the same image; merchants who want a different footer mark contact CloudCart support.
- Upload separate dark / light variants for theme-mode switching — not a self-service feature.

## Settings & fields

The `extra.logo` module itself has NO merchant-editable settings (no restrictions array, no defaults array). The module reads its data at render time from:

| Read from | Value | Notes |
|-----------|-------|-------|
| `logo` helper | URL of the uploaded logo image | Falls back to the platform default image if no logo uploaded |
| `setting('site_name')` | Store name | Used as the logo's `alt` and `title` text |

The module exposes a `getHelperData` method that returns a URL used by the admin UI to offer a "configure logo" shortcut when the module is being inspected.

### Theme-specific notes

- **Default-image detection.** The module exposes `isDefaultContent` → `hasLogoByType`. Themes can use this to render a "placeholder logo" treatment when the merchant has not uploaded one, or to nudge the merchant to upload via an empty-state banner.
- **Multiple logo variants per theme.** Some themes (e.g., Themex) ship multiple header template variants, each placing the logo differently. To change placement, the merchant picks a different **Header template** in **Header settings**.
- **Logo + site name combos.** A few themes render the site name as text ALONGSIDE the logo image (e.g., logo icon + word-mark). These themes read `site_name` separately and require the merchant to fill both [[settings-general]] fields.

## Business rules

### The header logo is one of several logo slots

This module shows the **Store logo** slot of Brand settings ([[settings-brand-slots]]). Other surfaces read their own slots:

- **Customer e-mails and printed order documents** — the **Logo for Email** slot; with that slot empty, the e-mails carry no logo.
- **Invoice PDFs** — the **Logo for Invoice** slot ([[settings-invoicing]]).
- **Checkout page** — the **Store checkout logo** slot, else the Store logo, else the store name as text.

The storefront outputs no `Organization` structured data, so the logo is not published that way ([[seo-structured-data]]).

### Logo is INJECTED as a system module

`logo` is in the hard-coded `system_widgets` list. Even themes that DON'T declare it in their `theme.json` get a working logo slot — the module helper injects it. The merchant never has to worry about a theme "forgetting" the logo.

### No save / reset surface

Because there's no Modules-screen card, there's no Save / Reset / Cancel pipeline for this module. The "save" surface is the logo card on [[settings-brand]]; saving there regenerates the storefront cache.

### `alt` attribute behaviour

The `alt` attribute on the rendered `<img>` tag is the store name (`site_name`), the same as its `title`. There is no separate alt-text field; with an empty store name the `alt` is empty.

A Multilang language site is a store of its own, so its logo `alt` is that site's store name.

### Cache invalidation on logo upload

Uploading a new logo via [[settings-brand]] regenerates the storefront cache key. Pages rendered afterwards show the new logo; guests may get a cached page for up to 20 minutes ([[storefront-arch-caching-invalidation]]).

### No plan-gating

`extra.logo` is not in the `paid_widgets` allowlist — available on every plan.

### Logo URL is served from the merchant's media storage

The `logo` helper resolves to the image URL in the merchant's media storage (S3-backed in production). The image is served with a cache-busting query string when re-uploaded — old cached references self-invalidate on the next page load.

## Related

- [[design-modules-navigation]] — hub.
- [[settings-brand]] — upload the logo image.
- [[settings-general]] — the store name (the logo's `alt` text).
- [[design-modules]] — parent module catalogue.
- [[design-themes]] — theme controls logo placement / sizing.

## Open questions

- ⏸️ **Dark / light logo variants.** Themes with dark-mode support typically need a second logo — currently a support-only workflow. Verify which themes (if any) auto-detect dark mode.
- ✅ Resolved: no theme links a web app manifest or app icon — see [[storefront-arch-root-files-and-pwa]].
