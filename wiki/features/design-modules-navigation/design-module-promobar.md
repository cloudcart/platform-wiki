---
type: feature
nav_path: "Design → Modules → Others (Други) → Top bar (Горна част) → Promo bar (Промо лента)"
route_name: admin.storefront.widgets
route_path: /admin/storefront/widgets
aliases: ["Promo bar module", "Promobar module", "htmlLine", "extra.htmlLine", "HTML line module", "Top bar module", "Промо лента", "Модул промо лента", "Активен от", "Активен до", "Бутон в промо лентата", "Позиция спрямо навигацията"]
tags: [design, modules, navigation, header, promo, marketing]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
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
| Storefront slot | Top of the page, above the header. On the `header-two` header template the bar sits under the navigation (see [[design-module-promobar-display-rules]]) |
| Admin edit card | Sidebar → **Дизайн → Модули** (`/admin/storefront/widgets`) → tab **Други** (Others) → group **Горна част** (Top bar) → card **Промо лента** |

The module key is `extra.htmlLine`; the instance name is `htmlLine`. There is one instance per store.

Every built-in theme that has the bar puts it in the **Горна част** group of the **Други** tab, beside the other top-of-page modules (see [[design-modules-cross-tabs-groups]]). Which themes ship the card: [[design-module-promobar-display-rules]].

## Aspect pages

- [[design-module-promobar-display-rules]] — when the bar hides itself (schedule window, empty text, audits), UTC dates, the close control and cookie, placement per header, phones, the checkout page, and which themes ship the bar.

## What the merchant can do here

- **Master enable / disable** the bar.
- **Schedule a display window** via `From` / `To` datetime fields (optional; both blank = always-on once enabled).
- **Write the message** in the rich-text editor: formatting, links, and an image button that inserts a picture from the store's files ([[settings-files]], up to 1024 MB per file); its code view also takes HTML such as an image tag.
- **Optionally show a CTA button** next to the message:
  - Pick left / right side.
  - Set the button text (e.g., "Shop now").
  - Set the button URL.
  - Toggle open-in-new-tab.
- **Pick top / bottom placement** — only when the active header is the `header-two` template (see [[design-module-promobar-display-rules]]).

What the merchant CANNOT do:

- Run multiple promo bars at once — single instance per store.
- Target pages or customer segments — the bar shows on every page to everyone. For one page, use a [[marketing-landing-pages]] Dynamic page instead.
- A cart-driven **"spend X more for free shipping"** meter in the bar — its line is **static text**. The live hint exists only in the checkout summary ([[checkout-page-steps]]) and Bump Cart ([[apps-bumpcart]]).

### The only announcement bar

The top-of-storefront announcement strip, including a *"Free shipping over X"* line, is this native module. No App Store app renders an announcement or free-shipping bar; static text blocks ([[design-modules-content-text]]) and banners ([[design-modules-content-banners]]) are the other places for such a message.

## Settings & fields

Labels: Bulgarian admin / English admin.

### Top-level fields

| Label | Key | Default | Rules |
|---|---|---|---|
| on/off switch in the card header | `enabled` | off | Master on/off |
| **Активен от** / *Active from* | `period.from` | empty | Optional; store date and time format, stored as UTC. Before it the bar is hidden |
| **Активен до** / *Active to* | `period.to` | empty | Optional; after it the bar is hidden |
| **Текст** / *Text* | `text` | empty | Rich-text editor. Required on save; no length limit. Blank, whitespace or tags only → the bar hides |
| **Позиция спрямо навигацията** / *Position relative to navigation* — **Отдолу** / **Отгоре** | `promobar_position` | **Отдолу** (bottom) | Shown only when the active header is `header-two` |

A hidden `cookie_name` is regenerated on every save (see the close control on [[design-module-promobar-display-rules]]).

### Button box — **Бутон в промо лентата** / *Button in the promo bar*

| Label | Key | Default | Rules |
|---|---|---|---|
| switch | `button.enabled` | on | When off, the other button fields are not checked |
| **Изберете позиция за бутона в промо лентата** — Left / Right | `button.float` | Right | Side of the bar |
| **Запишете текст за бутона в промо лентата** | `button.text` | `View more` | Required while the switch is on |
| **Поставете линка, към който ще води бутона в промо лентата** | `button.link` | empty | Required while the switch is on; must be a full address (`https://…`) |
| **Отвори нов прозорец** / *Open in new window* | `button.target` | ticked | Opens the link in a new tab |

With the button switch on, the form does not save while the button text or link is empty. To show a promo without a button, turn the switch off.

### Button pointing at a discount link

The button link can be a discount link of the store, written as a full address: `https://<store-domain>/cart/discount:<CODE>`. A click stores the code in the shopper's cart, shows *"Приложен код за отстъпка"* (*Discount code applied*) and opens the checkout; with an empty cart the shopper lands on the home page with the same message. The link skips the entry checks of a typed code ([[discounts-codes-redemption]]).

## Business rules

### When the bar shows

The bar force-hides outside its `From` / `To` window, when its text is empty (an image-only bar never shows), and for Lighthouse / pagespeed audits; dates are stored in UTC and the close cookie resets on every save. Full rules and theme-specific placement: [[design-module-promobar-display-rules]].

### Cache invalidation

Save / Reset regenerate the storefront cache key. Guests see it within 20 minutes ([[storefront-arch-caching-invalidation]]).

### No plan-gating

`extra.htmlLine` is not in the `paid_widgets` allowlist — available on every plan.

### Languages

The bar stores one text per store. With the Multilang app each language is its own sister store: when a sister is created, the design (theme and module settings) can be copied from the main store, and after that each sister's promo bar is edited in that sister's own admin ([[multi-language-sister-site-model]]).

## Related

- [[design-modules-navigation]] — hub.
- [[design-module-promobar-display-rules]] — auto-hide rules, UTC dates, close cookie, theme placement.
- [[design-modules]] — parent module catalogue.
- [[marketing-landing-pages]] — Dynamic pages for per-page promo strips.
- [[marketing-discounts]] — Discount campaigns the promo bar typically advertises.
- [[design-themes]] — theme controls bar's CSS, stickiness, and default position (top vs bottom).

## Open questions

- None.
