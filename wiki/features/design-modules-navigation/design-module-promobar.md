---
type: feature
nav_path: "Design → Modules → Others (Други) → Top bar (Горна част) → Promo bar (Промо лента)"
route_name: admin.storefront.widgets
route_path: /admin/storefront/widgets
aliases: ["Promo bar module", "Promobar module", "htmlLine", "extra.htmlLine", "HTML line module", "Top bar module", "Промо лента", "Модул промо лента"]
tags: [design, modules, navigation, header, promo, marketing]
plan_gates: []
created: 2026-06-10
updated: 2026-11-17
source_count: 7
---

# Storefront Modules — Promo bar (`htmlLine`)

> Part of [[design-modules-navigation]]. See the category page for the other navigation modules.

## Purpose

The **Promo bar** module — **"Промо лента"** in the Bulgarian admin, internal name `htmlLine` — renders a thin horizontal strip, usually at the very TOP of the storefront above the header (it is the storefront's **top bar / промо лента**), with a short marketing message and an optional call-to-action button. Common uses: "Free shipping over X", "Black Friday — 30% off", "Use code SALE10 at checkout". This **is** the store's promo / announcement bar — the one a merchant means by "топ лента" / "top bar".

The bar can be SCHEDULED via `From` / `To` dates, so the merchant can pre-configure promo announcements weeks in advance. Outside the date window, the bar is auto-hidden regardless of the master enable toggle.

## Where to find it

| Surface | Location |
|---------|----------|
| Storefront slot | Top of the page (above header) by default; bottom on themes using `header-two` template (configurable) |
| Admin edit card | Sidebar → **Дизайн → Модули** (`/admin/storefront/widgets`) → tab **Други** (Others) → group **Горна част** (Top bar) → card **Промо лента** |

The module key is `extra.htmlLine`; the instance name is `htmlLine`. There is one instance per store.

Every built-in theme that has the bar puts it in the **Горна част** group of the **Други** tab, beside the other top-of-page modules (see [[design-modules-cross-tabs-groups]]).

## Aspect pages

- [[design-module-promobar-display-rules]] — when the bar hides itself (schedule window, empty text, empty button text, audits), UTC date handling, the close cookie, and theme-specific placement.

## What the merchant can do here

- **Master enable / disable** the bar.
- **Schedule a display window** via `From` / `To` datetime fields (optional; both blank = always-on once enabled).
- **Write the message** in the rich-text editor: formatting, links, and an image button that inserts a picture from the store's files ([[settings-files]], up to 1024 MB per file); its code view also takes HTML such as an image tag.
- **Optionally show a CTA button** next to the message:
  - Pick left / right side.
  - Set the button text (e.g., "Shop now").
  - Set the button URL.
  - Toggle open-in-new-tab.
- **Pick top / bottom placement** — only when the active header is the `header-two` template (more on this in *Theme-specific notes* on [[design-module-promobar-display-rules]]).

What the merchant CANNOT do:

- Run multiple promo bars at once — single instance per store.
- Target pages or customer segments — the bar shows on every page to everyone. For one page, use a [[marketing-landing-pages]] Dynamic page instead.
- A cart-driven **"spend X more for free shipping"** meter in the bar — its line is **static text**. The live hint exists only in the checkout summary ([[checkout-page-steps]]) and Bump Cart ([[apps-bumpcart]]).

### This is the only announcement / free-shipping bar — no App Store app provides one

The top-of-storefront announcement strip (including a *"Free shipping over X"* line) is this native module, besides the static text blocks ([[design-modules-content-text]]) and banners ([[design-modules-content-banners]]). **No App Store app** renders an announcement or free-shipping bar; the marketing apps place offers inside product and cart pages ([[apps-up-cross-sell]]). So a *"where is my announcement bar configured"* ticket resolves to this module, never to an app.

## Settings & fields

### Top-level fields

| Setting key | Type | Default | Allowed values | Limits | Validation | Notes |
|---|---|---|---|---|---|---|
| `enabled` | bool (switch) | `false` | `yes` / off | — | — | Master on/off |
| `period.from` | datetime | "" | store date+time format (e.g., `dd-mm-yyyy HH:MM:SS`); stored as UTC | — | optional | Start showing the bar from this date/time; outside window → auto-hide |
| `period.to` | datetime | "" | store date+time format; stored as UTC | — | optional | Stop showing the bar after this date/time |
| `text` | rich text (TinyMCE) | "" | HTML | — | **required** if displayed | Promo message body; empty / whitespace / tags-only → bar auto-hides |
| `promobar_position` | enum (select) | `bottom` | `top` / `bottom` | `in:top,bottom` | optional | Honoured only on the `header-two` header template; ignored otherwise |
| `cookie_name` | string (hidden) | empty | md5 hash | — | auto-generated on save | Keeps the dismissible-bar cookie unique per save; NOT in the form |

### Button group (only validated when `button.enabled` is true)

| Setting key | Type | Default | Allowed values | Validation | Notes |
|---|---|---|---|---|---|
| `button.enabled` | bool (switch) | `true` | `yes` / off | — | When off, all other `button.*` fields are unused |
| `button.float` | enum (select) | `right` | `left` / `right` | optional | Which side of the bar the button sits on |
| `button.text` | string | `View more` | free text | **required** when button enabled | CTA label |
| `button.link` | URL | "" | valid URL | **required + url validation** when button enabled | Where the button takes the customer |
| `button.target` | string (checkbox) | `_blank` | `_blank` / empty (`_self`) | optional | Open-in-new-tab |

When `button.enabled` is off, the platform skips validation for `button.text` and `button.link`.

## Business rules

### When the bar shows

The bar force-hides outside its `From` / `To` window, when its text is empty (an image-only bar never shows), and for Lighthouse / pagespeed audits; dates are stored in UTC and the close cookie resets on every save. Full rules and theme-specific placement: [[design-module-promobar-display-rules]].

### Cache invalidation

Save / Reset regenerate the storefront cache key. Guests see it within 20 minutes ([[storefront-arch-caching-invalidation]]).

### No plan-gating

`extra.htmlLine` is not in the `paid_widgets` allowlist — available on every plan.

### Translation behaviour

With `multylang` installed, `text` and `button.text` accept per-language entries via the language switcher inside the TinyMCE editor. Without it, only one language is stored.

## Related

- [[design-modules-navigation]] — hub.
- [[design-module-promobar-display-rules]] — auto-hide rules, UTC dates, close cookie, theme placement.
- [[design-modules]] — parent module catalogue.
- [[marketing-landing-pages]] — Dynamic pages for per-page promo strips.
- [[marketing-discounts]] — Discount campaigns the promo bar typically advertises.
- [[design-themes]] — theme controls bar's CSS, stickiness, and default position (top vs bottom).

## Open questions

- 📡 **Per-language text.** With `multylang` installed, per-language entries are stored. Confirm the `multylang` app is installed for the store.
