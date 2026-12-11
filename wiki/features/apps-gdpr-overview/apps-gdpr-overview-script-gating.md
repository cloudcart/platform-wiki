---
type: feature
nav_path: "Apps → GDPR → Script gating"
route_name: apps.gdpr.cookies
route_path: /admin/apps/gdpr/cookies
aliases: ["GDPR script gating", "Google Consent Mode v2", "consent_mode_for_traffic", "GDPR tracking integration", "Consent-gated scripts"]
tags: [apps, gdpr, compliance, privacy, cookies, tracking, analytics]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 5
---
# GDPR — Script gating (consent → tracking scripts)

> Part of [[apps-gdpr-overview]]. See the hub for the other aspects (consent UX, data requests, consent logging) and the GDPR tab pages.

## Purpose

This aspect documents **how a visitor's cookie consent choice controls whether tracking scripts fire** — including the built-in Google Consent Mode v2 integration. The consent UX itself (bar/wall, groups, the `cc-cookie-consent` cookie) is on [[apps-gdpr-overview-consent-ux]]; this page covers the consequence of that choice for analytics / advertising scripts.

## Where to find it

There is no dedicated admin screen for script gating — it is wired automatically when the GDPR app is active and the relevant cookie group is active. The merchant manages the gating indirectly via the **Cookies** tab (`/admin/apps/gdpr/cookies`, route `apps.gdpr.cookies`) by activating/deactivating the cookie groups (`performance`, `targeting`, `consent_mode_for_traffic`).

## What the merchant can do here

- Activate the `consent_mode_for_traffic` cookie group to enable the Google Consent Mode v2 integration.
- Activate/deactivate `performance` and `targeting` groups, which determine whether analytics and advertising scripts are eligible to fire.
- Connect the tracking apps below; their loading then respects the visitor's consent state.

## Settings & fields

### Google Consent Mode v2 — built-in support

The GDPR app interfaces with Google Consent Mode v2 via a dedicated cookie group named `consent_mode_for_traffic`. The groups' **Default state** as shipped (each active group's saved Default state is what counts before the visitor answers — see below):

| Group | Default state as shipped |
|---|---|
| `system` | yes (always on) |
| `performance` | yes |
| `functional` | yes |
| `targeting` | yes |
| `consent_mode_for_traffic` | **no** (defaults to no consent — explicit opt-in required) |

The Google Consent Mode integration activates ONLY when the GDPR app is active AND the `consent_mode_for_traffic` cookie group is active. When both conditions hold, every page first sets all Google consent types to denied, and the group's **Advanced mode** switch decides whether Google's tags wait for consent (Basic) or run cookieless before it (Advanced) — see [[apps-gdpr-cookies-consent-mode]].

## Business rules

### Integration with tracking apps

When GDPR is active and a customer rejects a cookie category:
- Google tags, verified in the storefront code. Until the visitor answers, each group counts as its saved Default state (below):
  - [[apps-google-analytics]] waits for `performance`, [[apps-google-dynamic]] for `targeting`. When `consent_mode_for_traffic` is active, both follow that group instead. In **Basic** mode they wait for it, so with its Default state off (as shipped) an unanswered banner sends nothing to Google (the GA4 purchase included) until the visitor accepts it. In **Advanced** mode they load at once with consent denied and send cookieless pings until the visitor accepts ([[apps-gdpr-cookies-consent-mode]]). See [[apps-google-analytics-purchase-event]].
  - With Consent Mode active, the consent update follows every answer the visitor saves: accepting the group grants consent, refusing or withdrawing it sends denied.
  - [[apps-google-tags]] loads its container once `performance` counts as accepted, whatever the Consent Mode group.
  - A group accepted later on the same page releases the waiting tags at that moment.
- Pixels, verified in the storefront code: [[apps-facebook-pixel]], [[apps-tiktok-pixel]] and the Glami, Retargeting, Profitshare and Skroutz scripts ([[apps-xml-feed-glami]], [[apps-xml-feed-retargeting]], [[apps-xml-feed-profitshare]], [[apps-xml-feed-skroutz]]) wait for `targeting`.
  - They ignore the Google Consent Mode group and send no consent signals of their own: Consent Mode is Google's only.
  - Before an answer `targeting` counts as its Default state: on (as shipped), they load and fire on the first page; off, they wait for the visitor to accept it.
  - After a refusal the vendor's script is not loaded. With the Conversions API (Meta) or Events API (TikTok) on, the browser still sends each event to the store's own address (`/pixel/v2/…`, `/tiktok/pixel/…`), but the store checks the same answer and forwards nothing to Meta or TikTok.
- No platform script waits for `functional`: refusing it only deletes the cookies listed under its entries ([[apps-gdpr-cookies-definitions]]).
- [[apps-facebook-comments]] / [[apps-disqus-comments]] widgets load without checking any group.
- Every check reads the visitor's `cc-cookie-consent` answer ([[apps-gdpr-cookies-consent-state]]), in the browser and on the store's server alike.

### Answers given later on the same page

- **Accepting later.** A Meta, TikTok or Glami event held back because `targeting` did not count as accepted waits on the open page; when the visitor accepts, it is sent at that moment, so a `Purchase` on the thank-you page goes out once the visitor accepts there. Leaving the page first drops it.
- **Refusing or withdrawing later.** From that moment the Meta, TikTok and Glami scripts send no further events, since each of their events checks the current answer; the vendor's script already on the page is not unloaded. Google's tags get a denied consent update (above).
- **For custom code.** Every saved answer fires the browser event `cc:gdpr:consent` on `window`, with the choice per group as its detail.

### Before an answer: each group's Default state

Until the visitor answers, each active group counts as the **Default state** the merchant saved for it on the Cookies tab ([[apps-gdpr-cookies-groups]]), in the browser and on the store's server (Conversions API, TikTok Events API, GA4 server-side reports) alike. To keep a group's apps silent until consent, save its Default state off. A switched-off group keeps the built-in state of the table above. Until 09.11.2026 the table's states applied whatever the merchant saved ([[apps-gdpr-cookies-consent-state]]).

### External cookie-consent tools and pasted code

- **No connection.** There is no setting or hook that feeds an outside consent tool (CookieYes, CookieFirst, CookieScript and the like) into this gating. The built-in apps read only the GDPR app's own answer.
- **With the GDPR app off,** the built-in apps load with no consent check at all, so an outside tool does not stop them. Running an outside tool alongside the GDPR app shows visitors two prompts that do not share answers.
- **Code pasted in [[design-custom-assets]]** is never gated: it runs on every page whatever the visitor answered, unless the code itself checks consent. It sits in the page head after the platform's consent helper and the Consent Mode default, and before the built-in tracking apps, which load asynchronously at the end of the page ([[design-custom-assets-injection]]).
- An outside tool's own effect on the built-in pixels or on Google's tags is that vendor's behaviour, outside CloudCart's code.

### Disabling the GDPR app disables gating

Deactivating the GDPR app removes the consent layer: scripts then fire unconditionally. The bar cannot be hidden for non-EU visitors only ([[apps-gdpr-overview-consent-ux]]).

## Related

- [[apps-gdpr-overview]] — hub.
- [[apps-gdpr-overview-consent-ux]] — the consent groups + `cc-cookie-consent` cookie this gating reads.
- [[apps-google-analytics]] / [[apps-google-tags]] / [[apps-google-dynamic]] — tracking apps gated by consent.
- [[apps-facebook-pixel]] / [[apps-tiktok-pixel]] / [[apps-facebook-comments]] / [[apps-disqus-comments]] — apps gated by consent.
- [[design-custom-assets-injection]] — where pasted code runs.

## Open questions

None.
