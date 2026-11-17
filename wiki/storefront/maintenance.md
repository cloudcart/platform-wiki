---
type: storefront-page
route_name: (handled by the store resolver middleware)
route_path: (any storefront URL when site.maintenance is true)
themes_using: [all]
tags: [storefront, maintenance, downtime, admin]
created: 2026-06-08
updated: 2026-11-17
source_count: 3
---

# Maintenance mode (storefront)

## Purpose

A store can be closed to visitors in two different ways, and they show different things:

| | The merchant's maintenance mode | The platform's maintenance |
|---|---|---|
| **Who turns it on** | The merchant: Settings → Store settings → **Maintenance status** ([[settings-general-maintenance]]) | The platform, while it works on the whole store (for example a full backup restore, [[settings-backups-full-restore]], or the BGN→EUR conversion, [[apps-bgn2eur]]) |
| **What visitors see** | The page the merchant chose, rendered as on the storefront; without one, the theme's short maintenance notice | The standalone "site under maintenance" splash described below |
| **Browser tab title** | The chosen page's SEO title, else its name; without a page, the store's name (since 13.11.2026; before, "SITE") | The store's name |
| **Who still sees the live store** | Allowed IP addresses, anyone signed in to the store's admin in the same browser, and customers signed in to their account (since 23.06.2026, a side effect of the page cache, not a maintenance rule) | Nobody |
| **Newsletter sign-up forms** | Keep working | Closed with the rest |

Both answer with a normal page plus the signals `x-maintenance: true` and `Retry-After: 3600` (come back in an hour). The admin panel stays reachable in both, so the merchant can keep working. The rest of this page describes the platform's splash; the merchant's mode is detailed on [[settings-general-maintenance]].

## URL & route

- **Route:** none — maintenance is enforced by middleware on every storefront request.
- **Triggered by:** the platform code. When the site model's `maintenance` flag is true, the middleware throws the platform code.
- **Response:** the exception handler renders `exceptions.404` with the message `sf.widget.global.nfy.site_in_maintenance` and HTTP `200`, plus two distinguishing headers:
  - `Retry-After: 3600`
  - `x-maintenance: true`

## How it loads

1. Every storefront request hits the platform code.
2. If `$site->maintenance` is true, `SiteMaintenance` is thrown and caught by the platform code.
3. The handler renders the view `exceptions.404` with `message = __('sf.widget.global.nfy.site_in_maintenance')`. The same view is reused for the standalone "site not available" splash.
4. The view is a complete `<html>` document — NO header/footer/menu. It includes:
   - `<title>` of the store (`config('site_name')`).
   - Google fonts (when `google_fonts_info` is set).
   - The shared `helper_content.css` stylesheet.
   - A centred message block (`.back-soon` / `.back-image` / `.back-content`) rendering `{$message nofilter}`.
5. The per-theme maintenance notice is not part of this splash: see Theme variations.
6. Admin / login URLs do NOT go through the platform code in the same way (they live under separate route prefixes), so the merchant can still reach the back office.

## What the customer sees

- A standalone branded splash (no header, no footer, no menu).
- Site name in the `<title>` and visually as the heading.
- A single short message: "The site is currently under maintenance" (or the merchant's translation of `sf.widget.global.nfy.site_in_maintenance`).
- No countdown timer and no contact details: the splash holds only the store's name and the message, and no theme's maintenance notice adds either (all 57 themes checked, 2026-11-17).
- HTTP status is `200` (NOT `503`), which is intentional but worth noting — crawlers will treat this as a normal page during downtime. The `x-maintenance: true` and `Retry-After: 3600` headers are the machine-readable signals.

## Storefront behaviour

- **Catch-all** — every storefront URL (home, category, product, checkout, blog, etc.) renders the maintenance splash for as long as the flag is on.
- **Admin reachable** — the merchant can still log into the back office and turn maintenance back off.
- **Headers** — `x-maintenance: true` is a useful health-check / CDN signal; `Retry-After: 3600` tells well-behaved bots to come back in an hour.
- **No modules** — because the response is a standalone HTML document, none of the storefront modules (cart, search, navigation) execute during maintenance — keeps the splash cheap and reliable even when an underlying module is the reason the merchant flipped the switch.

## JavaScript behaviour

- None — the splash ships zero JavaScript.
- Per-theme `notifications/maintenance.tpl` files have no JS either; they are message-only.

## Customisations available to the merchant

- **Toggle maintenance on/off** — Settings → Store settings → **Maintenance status** → **Enable maintenance mode**, with the page to show and the allowed IP addresses ([[settings-general-maintenance]]). That is the merchant's mode; the platform's splash below is not switched from the admin.
- **Customise the splash copy** — by overriding the translation key `sf.widget.global.nfy.site_in_maintenance` for the active locale.
- **Branding** — `config('site_name')` drives the title; the rest of the splash is hard-coded to the shared `helper_content.css`. Deeper branding requires overriding the theme templates in a custom theme (rare).
- **Whitelisting IPs / preview** — in the merchant's mode, **Allow IP addresses** lets listed addresses through, and the merchant signed in to the admin in the same browser sees the live store; a private window shows what visitors see ([[settings-general-maintenance]]). The platform's splash has no bypass.

## Theme variations

- The maintenance splash is theme-INVARIANT — it always comes from the theme templates.
- Each of the 57 themes also ships the same one-line maintenance notice ("The site is currently under maintenance", in Bulgarian *Сайтът е временно ограничен*). Only the merchant's own maintenance mode uses it: it is what visitors see when no page is chosen in **Select a landing page**, or the chosen page is no longer active ([[settings-general-maintenance]]). Nothing else on the storefront includes it.

## Known issues / by-design vs bug

- The response status is `200`, not `503` — this is intentional (see the inline comment in `Exceptions/Handler.php` discussing `429`) but means SEO crawlers will index the splash as a normal page if maintenance is left on for long periods. Compensating signals are `x-maintenance: true` and `Retry-After: 3600`.
- The splash is a standalone HTML page — global storefront analytics (e.g., Google Analytics) bound to the regular layout will NOT fire during maintenance.
- Forgetting to disable maintenance after a deploy leaves the store down — the merchant should always re-check the flag.
- The per-theme maintenance notice belongs to the merchant's own mode (no page chosen); the platform's splash is always the global one.

## Related

- [[settings-general]]
- [[settings-general-maintenance]] — the merchant's own maintenance switch, page and allowed IPs.
- [[storefront-error-404]]
- [[storefront-architecture]]
- [[storefront-known-issues]]

## Open questions

- ✅ Resolved: the merchant's switch is Settings → Store settings → Maintenance status ([[settings-general-maintenance]]).
- ✅ Resolved: the merchant's mode lets allowed IP addresses, the signed-in admin and signed-in customers through; the platform's splash lets nobody through.
- ✅ Resolved (2026-11-17): the per-theme maintenance notice is used only by the merchant's mode when no page is chosen; nothing else includes it.
- ✅ Resolved (2026-11-17): no theme adds a countdown timer or contact details.
