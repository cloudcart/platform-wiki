---
type: feature
nav_path: "Apps → GDPR → Cookie consent UX"
route_name: apps.gdpr.cookies
route_path: /admin/apps/gdpr/cookies
aliases: ["GDPR cookie bar", "GDPR cookie wall", "Cookie consent UX", "cc-cookie-consent", "Cookie groups taxonomy", "Manage preferences trigger"]
tags: [apps, gdpr, compliance, privacy, cookies, storefront]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 7
---
# GDPR — Cookie consent UX (storefront)

> Part of [[apps-gdpr-overview]]. See the hub for the other aspects (script gating, data requests, consent logging) and the GDPR tab pages.

## Purpose

This aspect documents the **storefront cookie consent experience** the GDPR app renders for visitors: the cookie bar vs cookie wall, the standard cookie groups taxonomy, the consent cookie that stores the visitor's choice, when the consent prompt re-appears, the "manage preferences" trigger, and two important non-features (no geo-gating, no automatic cookie discovery). The admin side of editing groups + cookie definitions lives on [[apps-gdpr-cookies]]; the script-firing consequences of a consent choice live on [[apps-gdpr-overview-script-gating]].

## Where to find it

The merchant configures this from the GDPR app's **Cookies** tab (`/admin/apps/gdpr/cookies`, route `apps.gdpr.cookies`). The result renders on the storefront pages when the GDPR app is active, except the checkout page itself ([[apps-gdpr-cookies-bar-wall]]). The bar vs wall choice is the `show_cookies_bar` / `show_cookies_wall` setting pair.

## What the merchant can do here

- Choose **Cookie bar** OR **Cookie wall** as the consent presentation mode.
- Edit bar / wall text; the theme styles them.
- Define the standard cookie groups and the individual cookie definitions inside each (name, description, technical cookie names) — see [[apps-gdpr-cookies-definitions]].
- Add a `#cookie-settings` menu link so customers can re-open the settings at any time.

### Cookie bar vs cookie wall — mutually exclusive in the modern UI

The modern Vue settings UI presents the cookie consent UX as a single dropdown ("Cookie Consent Mode") with two choices: **Cookie bar** OR **Cookie wall** — selecting one sets the other to 0. Behind the scenes the legacy backend has both `show_cookies_bar` and `show_cookies_wall` settings that COULD both be enabled, but the merchant-facing UI doesn't allow that combination.

- **Cookie wall** (`show_cookies_wall` ON) — the storefront opens the settings dialog on page load, without a close button, until the visitor answers.
- **Cookie bar** (`show_cookies_bar` instead) — the bar is dismissible and non-modal.

## Settings & fields

### Cookie groups taxonomy (verified)

Per the GDPR seed data, the standard groups are:

| Group key | Description |
|---|---|
| `system` | Strictly Necessary — session, cart, login. Always yes, cannot reject. |
| `performance` | Performance / Analytics — counts visits, traffic sources. |
| `functional` | Functional — videos, live chat. |
| `targeting` | Marketing / Advertising — advertising-partner cookies. |
| `consent_mode_for_traffic` | Google Consent Mode v2 integration (separate from `targeting`) — see [[apps-gdpr-overview-script-gating]]. |

The seed data ships translations for these groups in EN, BG, RO, EL, HU. The merchant adjusts the per-group definitions but the standard taxonomy is preserved.

### Consent state cookie name and structure

The consent cookie is named `cc-cookie-consent`. Its value is a list of `group:yes|no` pairs joined with `+` (e.g., `system:yes+performance:yes+targeting:no+consent_mode_for_traffic:no`). Before the visitor answers, each active group counts as the **Default state** the merchant saved for it; as shipped that is **yes** for `system`, `performance`, `functional`, `targeting` and **no** for `consent_mode_for_traffic` ([[apps-gdpr-cookies-consent-state]]).

### An answer lasts 180 days, and any answer dismisses the prompt

Since 06.11.2026 every answer (Accept, Save settings, Reject) dismisses the bar or wall and is kept for 180 days (before: 365 days, and the bar returned until every group was accepted). The prompt shows again when the answer expires, when the visitor clears cookies, or when the store switches on a group the answer does not name. Adding a cookie to a group asks nobody again. See [[apps-gdpr-cookies-consent-state]].

### "Manage preferences" — a `#cookie-settings` link

After an answer the settings dialog stays on every page, closed. Any link whose address ends in `#cookie-settings` opens it, as does an element with the id `cookies-trigger`. Themes place no such link; the merchant adds one, typically as a footer menu item. See [[apps-gdpr-cookies-bar-wall]].

## Business rules

### Cookie bar shows to ALL visitors — no geo-gating

When GDPR is active, the cookie bar/wall renders for every visitor regardless of country. There is NO geographic IP detection in the GDPR module — no EU/non-EU check, no country-based gating. The merchant cannot configure "show only to EU visitors" through the app. If the merchant wants the bar hidden for non-EU visitors, they would need to deactivate the GDPR app entirely (not recommended — would also break Google Consent Mode, policy popups, and audit logging).

### No automatic cookie discovery — definitions are merchant-managed

Cookie definitions are entered manually by the merchant via the per-group "add cookie" modal. The platform does NOT scan the storefront for third-party-set cookies and auto-classify them. The install seeds entries for the platform's own cookies and for Google Analytics, Facebook, Retargeting, Glami and AddThis ([[apps-gdpr-cookies-definitions]]); for any other integration the merchant adds the definitions to the appropriate group.

## Related

- [[apps-gdpr-overview]] — hub.
- [[apps-gdpr-cookies]] — admin Cookies tab where groups + cookie definitions are edited.
- [[apps-gdpr-overview-script-gating]] — how a consent choice gates tracking scripts (referenced inline above).

## Open questions

None.
