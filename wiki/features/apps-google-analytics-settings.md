---
type: feature
nav_path: "Apps → Google Analytics → Settings"
route_name: apps.google_analytics.settings
route_path: /admin/apps/google_analytics/settings
aliases: ["Google Analytics Settings", "GA settings", "GA4 config"]
tags: [apps, google, analytics, settings]
plan_gates: []
created: 2026-05-21
updated: 2026-12-11
source_count: 7
---
# Google Analytics → Settings

## Purpose

The **Settings** tab is where the merchant enters the **GA Measurement ID** (GA4) or **Tracking ID** (legacy UA), and optionally the Measurement Protocol API secret and the debug switch. The version follows from the ID's prefix; there is no version choice. See [[apps-google-analytics]] for the full feature set.

## Where to find it

Sidebar → Apps → Google Analytics → **Settings tab**. Route: `/admin/apps/google_analytics/settings`.

## What the merchant can do here

### Configuration

The Settings UI has three fields:

| Field | Notes |
|---|---|
| **Google Analytics code** (BG: *Код за Google Analytics*) (`code`) | Text input, placeholder `G-XXXXXXXXXX`. Accepts GA4 (`G-...`) or legacy UA (`UA-XXXXXX-Y`); the version is auto-detected by prefix. |
| **Measurement Protocol API secret** (`api_secret`) | Optional, at most 100 characters. Help: *"Optional. Lets your mobile app report visits and purchases to this GA4 property from the server. Create it in GA4 under Admin → Data streams → your stream → Measurement Protocol API secrets."* |
| **DEBUG mode** (BG: *DEBUG режим*) (`debug`) | Switch (1 / 0). Enables GA's DebugView during testing. |

The fields are rendered as a single `SettingsBox` with `editMethod: 'slide'` — Edit opens a right-side drawer.

### Privacy / consent integration

- **Respect cookie consent** — when [[apps-gdpr-overview]] is active and customer rejects analytics cookies, GA does NOT fire. Consent Mode v2 is governed entirely by the GDPR app, NOT a toggle on this page.

### What the merchant CANNOT do here
- Configure cross-domain tracking, Enhanced Ecommerce toggle, Anonymize IP, or custom dimensions on this page — those don't exist here (use Google's own GA admin or [[apps-google-tags]] for tag-level tuning).
- Use without a Google Analytics account at analytics.google.com.
- Pre-fill historical data — GA only captures events going forward.

## Settings & fields

The three fields are listed in the table above; the app counts as configured once **Google Analytics code** is filled.

## Business rules

### GA4 default

Google retired Universal Analytics in July 2023. New properties default to GA4. The `isGVersion` flag preserves legacy UA compatibility for stores not yet migrated.

### Ecommerce events

With a `G-` code, the storefront sends the GA4 ecommerce events listed on [[apps-google-analytics]]; there is no switch for them. The purchase is described on [[apps-google-analytics-purchase-event]].

### Cookie consent gating

When [[apps-gdpr-overview]] is active, GA script loading + event firing should respect the customer's cookie consent state (Analytics cookies category).

### Permission
Standard apps permission scope.

## Related

- [[apps-google-analytics]] — hub.
- [[apps-google-tags]] — Tag Manager alternative.
- [[apps-google-dynamic]] — dynamic remarketing.
- [[apps-gdpr-cookies]] — cookie consent gating.
- [[apps-datalayer]] — data layer for advanced tracking.

## How it works (verified against backend)

### Validation

The `code` field is required only when the app is active (`required_if:active,1`). Installing without immediately setting a code is allowed; activating without a code triggers: *"Google analytics tracking ID is required"*.

There is no format check beyond that. Whatever text is saved is used as the ID in the storefront tag: a full pasted gtag snippet, a Tag Manager container ID (`GTM-…`) or a Google Ads ID (`AW-…`) is saved without an error, does not start with `G-`, and so runs in the legacy UA mode, which sends nothing to a GA4 property. The field takes the bare Measurement ID only (`G-` followed by the ID, as shown in GA4 under the web data stream); the tag script itself is written by the storefront.

### No Google sign-in

The app reads only the three fields above. It does not connect a Google account and asks for no access to the merchant's Analytics property: the Measurement ID is all the storefront needs to send events. Reports are read in Google Analytics itself.

### GA4 vs UA: auto-detect by prefix

The Manager's `isGVersion` method checks if the code starts with `G-` — if so, GA4 mode; otherwise UA mode. The merchant doesn't have to pick a version explicitly; just paste the right ID format.

### Consent Mode v2 ships via the GDPR app, not from this settings page

The Settings page does NOT have a toggle for Consent Mode v2. Consent Mode is activated when [[apps-gdpr-overview]] is installed AND the "Google Consent Mode" cookie group is set to active — at that point the storefront emits `gtag('consent', 'default', ...)` on page load (all signals denied) and a `gtag('consent', 'update', ...)` after every answer the visitor saves (granted on accept, denied on refusal or withdrawal). The group's **Advanced mode** switch decides whether GA waits for consent or loads at once, cookieless ([[apps-gdpr-cookies-consent-mode]]). From this Google Analytics Settings page, the merchant configures only the GA tracking ID; consent governance is in [[apps-gdpr-cookies]].

### Server-side measurement goes through the Storefront API

The classic storefront reports to GA from the browser, via `gtag.js`. Clients of the Storefront API, a mobile app or a Nitrogen storefront, can also report from the server through GA's Measurement Protocol. That needs: the app installed and active, a `G-` code, the **Measurement Protocol API secret**, a visitor id, and the buyer's consent. GA4 does not deduplicate, so a client that already sent an event from the browser marks it, and the server does not send it. See [[headless-analytics-consent]].

### Custom dimensions per product / per-customer-group are not configurable here

The fields on this page are the tracking ID, the API secret and the debug flag. Pushing custom dimensions tied to specific products, customer groups, or order attributes requires using [[apps-google-tags]] (GTM) where the merchant defines tag variables that read from CloudCart's data layer (see [[apps-datalayer]]).

### Settings save triggers a global JS regenerate

The Google Analytics manager class implements an `AppJsRegenerate` contract. Saving the GA settings (changing the code or toggling debug) causes the shared `cc_applications_config.js` file in CDN/S3 to be regenerated with the new `code`. Until that regenerate completes and the storefront browser fetches the new file, the OLD code keeps firing. Its address carries a version stamp written into the page HTML, so signed-in visitors get the new file on the next page load and guests within up to 20 minutes ([[storefront-arch-caching-invalidation]]).

### No GA dashboard or "View Analytics" inside CloudCart

Confirmed: no field, button, or panel on this page that pulls GA reports into CloudCart. The setting page collects the tracking ID, the API secret and the debug toggle. To view reports the merchant logs into analytics.google.com.

### Single box rendered with `editMethod: 'slide'`

The Vue uses ONE `SettingsBox` with `editMethod: 'slide'` — clicking Edit opens a slide-over drawer with the fields. The page's `Index.vue` also intercepts initial config load (`handleInitialConfig`) to default `debug = 0` and `is_active = 0` when missing — so newly-installed apps start with debug off and inactive.

## Open questions

(None currently outstanding for this page.)
