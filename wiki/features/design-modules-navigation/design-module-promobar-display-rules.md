---
type: feature
nav_path: "Design → Modules → Others (Други) → Top bar (Горна част) → Promo bar (Промо лента)"
route_name: admin.storefront.widgets
route_path: /admin/storefront/widgets
aliases: ["Promo bar not showing", "Promo bar hidden", "Promo bar schedule", "Promo bar position", "Promo bar cookie", "Промо лентата не се показва", "Промо лента график"]
tags: [design, modules, navigation, header, promo, marketing]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 7
---

> Part of [[design-module-promobar]] (in [[design-modules-navigation]]).

# Storefront Modules — Promo bar: display rules

## Purpose

When the **Promo bar** (**Промо лента**, `htmlLine`) shows on the storefront and when it hides itself even while enabled, how its dates are stored, how a customer's close is remembered, and how the active theme decides its placement. The module's fields are on [[design-module-promobar]].

## Where to find it

Sidebar → **Дизайн → Модули** (`/admin/storefront/widgets`) → tab **Други** (Others) → group **Горна част** (Top bar) → card **Промо лента**.

## What the merchant can do here

- Set the `From` / `To` window, the text and the button on [[design-module-promobar]]; the rules below decide whether the bar then appears.

## Settings & fields

### Theme-specific notes

- **Top vs bottom placement.** The `promobar_position` field only appears in the form when the active header is the `header-two` template. On any other header, position is pinned by the theme — usually top, but it varies.
- **Sticky behaviour.** Some themes stick the bar to the top as the customer scrolls; others let it scroll away. Theme-controlled, not configurable.
- **Single-line vs multi-line.** Long `text` may wrap or overflow depending on the theme's CSS. Keep messages short.

## Business rules

### Auto-hide outside the scheduled window

`period.from` / `period.to` are evaluated against current UTC time at render. If `from` is in the future OR `to` is in the past, the bar is force-hidden — regardless of the master toggle. A "Black Friday week" promo can be pre-configured weeks ahead and will appear / disappear automatically.

### Auto-hide on Lighthouse / pagespeed audits

The bar force-hides itself for Lighthouse / pagespeed test requests. Intentional — the promo bar can slow First Contentful Paint, and the platform protects performance metrics.

### Auto-hide when text is empty

If `text` has no visible text (blank, whitespace or tags only), the bar is force-hidden. An image counts as a tag, so an **image-only bar never shows**: keep at least one character of text beside the image. The platform sets no recommended image size; the picture shows at the size its HTML gives, within the theme's bar styling.

### Datetime conversion to UTC

The merchant enters `period.from` / `period.to` in store-local time using the store's `date_format` + `time_format`. On save the values are converted to UTC; at render they are compared against UTC.

### Cookie name auto-rotated on every save

The shared bar template carries a close control, handled by each theme's script (verify per theme). Closing sets a cookie named after `cookie_name`, which is regenerated on every save, so a customer who closed last week's promo sees the new one.

### Button text auto-hides when empty

Even with `button.enabled = true`, clearing the button text force-hides the button. The merchant can keep the button toggled on globally but suppress it for one promo by leaving the text blank.

## Related

- [[design-module-promobar]] — the Promo bar module and its fields.
- [[design-modules-navigation]] — hub.
- [[design-themes]] — theme controls bar's CSS, stickiness, and default position (top vs bottom).

## Open questions

- ⏸️ **Lighthouse detection method.** Confirm which audit bots are caught (PageSpeed, GTmetrix, etc.).
