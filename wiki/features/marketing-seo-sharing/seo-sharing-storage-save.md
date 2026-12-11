---
type: feature
nav_path: "Marketing → SEO → Sharing → Storage & save mechanics"
route_name: seo-main
route_path: /admin/marketing/seo
aliases: ["Sharing save mechanics", "add-this endpoint", "AddThis save endpoint", "og_image_url storage", "Sharing module storage", "enabled 0 strip quirk", "Sharing validation map", "Споделяне запис", "Споделяне валидация"]
tags: [marketing, seo, sharing, distribution]
plan_gates: []
created: 2026-05-26
updated: 2026-12-11
source_count: 4
---
> Part of [[marketing-seo-sharing]]. See the hub for the other aspects (the default Open Graph image, the sharing toolbar).

# Sharing card — storage & save mechanics

## Purpose

This aspect documents **how the Sharing card persists** — the two separate storage targets, the legacy save endpoint, the validation map, and a quirk that produces support tickets: the `enabled = 0` strip. This is the page to read when a Sharing save behaves unexpectedly, succeeds for some fields but not others, or resets after a theme change.

## Where to find it

Nowhere in the admin today: the **"Share product"** card is no longer on Sidebar → Marketing → **SEO** (`/admin/marketing/seo`), and no other screen holds it ([[seo-sharing-toolbar]]). The default sharing image is set on **Settings → Brand** ([[settings-brand]]). This page records how the card stored its values, which stay as last saved. When it was on screen it used the shared inline **Cancel** / **Save** wrapper; Save toast "Saved Successfully".

## What the merchant can do here

- Nothing on this card today. While it was shown, one **Save** wrote the toolbar config and `og_image_url` in one POST, and **Cancel** dropped unsaved edits.

The split storage, endpoint, and quirks below are behaviours the merchant indirectly triggers, not separate controls.

## Settings & fields

The save writes to **two different stores**:

| Where it is stored | Fields | Survives theme change? |
|--------------------|--------|------------------------|
| **Theme-scoped module settings row** (keyed by module mapping `extra.addThisShare`) | `enabled`, `layout`, `show_counter`, `show_compact`, `show_top_services`, `ui_click`, `ui_hover_direction`, `custom_toolbar` — plus non-UI defaults `services`, `ui_cobrand`, `ui_header_color`, `ui_header_background`, `ui_language` | **No** — theme-scoped, so switching theme can reset the toolbar config. |
| **Global store settings table** | `og_image_url` | **Yes** — global, survives theme changes. |

### Non-UI defaults carried in the module row

The module's `_default_settings` also stores values the Vue UI does **not** expose:

- `services` = `["facebook", "twitter", "google_plusone_share", "pinterest_share"]` (the hard-coded network list).
- `ui_cobrand` = `"MyBrand"`.
- `ui_header_color` = `#fff`, `ui_header_background` = `#bc9f75` — regex-validated as colour strings; settable via a direct POST even though the UI hides them.
- `ui_language` = `en`.

## Business rules

### Two stores, one save call

On save, the module toggles go to the theme-scoped module settings row; `og_image_url` is the only write to the global settings table. The practical consequence: switching theme can reset the toolbar config but the default `og:image` always survives — see [[seo-sharing-og-image]].

### The Sharing card's save endpoint

The merchant-saves POST goes to `/admin/api/core/seo/settings/add-this`, beside the other six SEO cards' `/admin/api/core/seo/settings/*` routes. The Core admin API lists no `add-this` route among them (verify — on 2026-10-21 production has no handler at this address; the legacy `seo/add-this` route was removed with the Smarty SEO pages).

### `enabled = 0` is treated specially on save

When the merchant turns the master "Share product" switch OFF and clicks Save, the Vue page **deletes** `enabled` from the outgoing payload. The server only updates fields present in the payload, so the previous `enabled` value sticks. **Net effect: toggling OFF + Save does NOT persist the OFF state.** A known Vue-side quirk. To suppress the toolbar, merchants rely on the per-theme hard-disable instead — see [[seo-sharing-toolbar]].

### Validation is built from the module's restrictions map

The module's `_restrictions` array is flattened and turned into validation rules. There are no explicit per-field validate calls in the handler; failures are repackaged into field-keyed JSON errors. Rules enforced:

- `enabled` — bool.
- `layout` — `in:small|large|custom`.
- `show_counter` / `show_compact` / `show_top_services` / `ui_click` — `yes|no`.
- `ui_hover_direction` — `in:-1|1`.
- `custom_toolbar` — 1–750 characters.
- `ui_header_color` / `ui_header_background` — regex-validated colour strings (defaults `#fff` / `#bc9f75`).

### Default settings map (full)

`enabled = true`, `layout = "large"`, `show_counter = "yes"`, `show_compact = "yes"`, `show_top_services = "yes"`, `ui_click = "yes"`, `ui_hover_direction = -1` (down), `custom_toolbar = ""`, `services = ["facebook", "twitter", "google_plusone_share", "pinterest_share"]`, `ui_cobrand = "MyBrand"`, `ui_header_color = "#fff"`, `ui_header_background = "#bc9f75"`, `ui_language = "en"`.

### Permission

The endpoint sits behind `hasApiPermission:marketing.seo`.

## Related

- [[marketing-seo-sharing]] — hub.
- [[seo-sharing-og-image]] — `og_image_url`, the only global-settings write (survives theme change).
- [[seo-sharing-toolbar]] — the toggles persisted in the theme-scoped row + the `enabled = 0` consequence.
- [[marketing-seo]] — parent SEO screen.

## Open questions

No outstanding questions.
