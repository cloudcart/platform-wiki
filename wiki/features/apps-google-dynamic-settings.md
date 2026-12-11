---
type: feature
nav_path: "Apps → Google Dynamic → Settings"
route_name: apps.google_dynamic.settings
route_path: /admin/apps/google_dynamic/settings
aliases: ["Google Dynamic Settings", "Google Ads Remarketing config"]
tags: [apps, google, ads, remarketing, settings]
plan_gates: []
created: 2026-05-21
updated: 2026-12-11
source_count: 5
---
# Google Dynamic → Settings

## Purpose

The **Settings** tab is where the merchant enters **Google Ads Conversion ID + Label** for the Dynamic Remarketing tags fired on the storefront. See [[apps-google-dynamic]] for the full feature set.

## Where to find it

Sidebar → Apps → Google Dynamic → **Settings tab**. Route: `/admin/apps/google_dynamic/settings`.

## What the merchant can do here

### Configuration

The Vue Settings panel (single `SettingsBox`, `editMethod: 'panel'` slide-over) exposes:

| Field | Notes |
|---|---|
| **Remarketing event snippet** (`remarketing_event_snippet`) | Switch — adds the `view_item` event on product pages. |
| **Google Ads tracking ID** (`google_dynamic`) | `AW-XXXXXXXXXX` format. The platform auto-prepends `AW-` if pasted as digits only. |
| **Conversion label** (`google_variable`) | Label of the purchase conversion, the part after the slash in Google Ads' `send_to` value. Required while the app is active. |
| **Choose the type of the parameter** (`type`) | Dropdown: `Retail` or `Custom`, sent as `google_business_vertical` with each item. |
| **URL** | Read-only row with the link **Open Google AdWords Feed app**, which opens the Google AdWords feed of XML Feed (`/admin/apps/xml_feed/google_adwords`, [[apps-xml-feed-googleadwords]]). |

The tag sends GA4-style events with product IDs, not `ecomm_pagetype` / `ecomm_prodid` / `ecomm_totalvalue`; the list is on [[apps-google-dynamic]]. The app is switched on with the **Enable / Disable** button at the top of its screen, and activating requires both the ID and the label.

### Privacy / consent integration

When [[apps-gdpr-overview]] is active, the events wait for the Targeting cookie group, or follow the Google Consent Mode group when that group is active (waiting for it in Basic mode, cookieless before consent in Advanced mode).

### What the merchant CANNOT do here
- Create remarketing campaigns — that's in Google Ads.
- View audience size — Google Ads dashboard.
- Use without a Google Ads account.

## Settings & fields

The four fields in the table above, plus the read-only URL row. The app counts as configured once the ID and the label are filled.

## Business rules

### Pairs with Google Tags

The cleaner pattern: install [[apps-google-tags]] (GTM) and configure dynamic remarketing IN GTM's UI. This integration is the legacy direct-injection alternative.

### Cookie consent gating

A visitor who refuses the Targeting group (or does not accept the Google Consent Mode group in Basic mode) sends no events.

### Permission
Standard apps permission scope.

## Related

- [[apps-google-dynamic]] — hub.
- [[apps-google-tags]] — preferred GTM-based path.
- [[apps-google-analytics]] — measurement.
- [[apps-google-shopping]] — feed integration (provides catalog data for remarketing ads).
- [[apps-xml-feed-googleadwords]] — the feed the URL row opens.
- [[apps-gdpr-cookies]] — consent gating.

## How it works (verified against backend)

### Four saveable fields

Per the controller's `$only` allowlist, the settings page saves exactly:
- `google_dynamic` — Google Ads Conversion ID (auto-prefixed with `AW-` if the merchant pasted only digits).
- `google_variable` — the conversion label: the thank-you page sends a `conversion` to `AW-ID/label` with the order total and the order ID as transaction ID.
- `type` — `retail` or `custom`, sent as `google_business_vertical`.
- `remarketing_event_snippet` — a switch for the product-page `view_item` event.

### Direct injection — pick this over GTM only when the merchant doesn't use GTM

This app injects the remarketing tag directly into the storefront. The merchant should choose this path when **NOT** also running [[apps-google-tags]] (Google Tag Manager); if GTM is installed, configure the remarketing tag inside GTM instead and leave this app uninstalled — running both leads to double-firing of events.

### The same order can reach Google Ads more than once

CloudCart addresses each event to one ID: the GA4 purchase goes only to the `G-` ID, this app's purchase and conversion only to the `AW-` ID, and GTM gets no Ads event from CloudCart. Google Ads receives the same order again when the merchant also imports GA4 purchases as a conversion or fires their own Ads conversion tag in GTM. Every copy CloudCart sends carries the order ID as transaction ID; whether Google Ads then counts the order once depends on the merchant's conversion settings in Google Ads (verify).

### Consent Mode v2 is governed by the GDPR app

This page has no consent-mode toggle. When [[apps-gdpr-overview]] is installed and "Google Consent Mode" is active on the cookie groups, the storefront emits `gtag('consent', 'default', ...)` (all denied) on load, a granting `gtag('consent', 'update', ...)` at once when the group already counts as accepted (an earlier acceptance or its Default state on), and an update after each saved answer (granted on accept, denied on refusal or withdrawal) — the remarketing tag respects these signals. Advanced mode: [[apps-gdpr-cookies-consent-mode]].

### Audience criteria are not configurable here

The fields above are the entire allowlist — there is no rule editor that would let the merchant condition the tag (e.g., "only fire if cart_value > 100"). For conditional firing, the merchant uses GTM rules ([[apps-google-tags]]) or defines the audience in Google Ads itself based on the data the standard tag sends.

### Save triggers a regenerate of the shared apps JS file

Because the Google Dynamic manager implements `AppJsRegenerate`, saving the page rebuilds `cc_applications_config.js`. The file's address carries a version stamp in the page HTML, so the new conversion ID reaches signed-in visitors on the next page load and guests within up to 20 minutes ([[storefront-arch-caching-invalidation]]).

### One settings box

Edit opens a right-side drawer with the fields stacked. The URL row links to the Google AdWords feed of XML Feed (see the table above).

### No test mode

The screen has no debug or test switch. The purchase and the conversion go out only from a real order's thank-you page, on its first render, under the consent rules above; a test order sends them like any other order ([[apps-google-analytics-purchase-event]]). Whether and when Google Ads shows the conversion is decided on Google's side.

### `google_dynamic` ID field has long inline help text

The Settings field for the Conversion ID has a `help` payload with a multi-line walkthrough: *"Sign in to Google Ads. Click Shared library. Under Audiences click View. ... select the dynamic remarketing option, then select your business type. ... If you select Retail, follow the instructions to link your Merchant Center and Google Ads accounts. Click Tag details. Select and copy the remarketing tag code. This tag works on both desktop and mobile websites."* — surfaced via the inline help icon next to the field label. Whether these steps still match the Google Ads interface is not confirmed (verify).

## Open questions

- Which Google Ads conversion action the label should come from, and the current Google Ads steps to create it (Google's side, verify).
- How Google Ads deduplicates an order sent both by this app and by an imported GA4 purchase or a GTM tag (verify).
- The Bulgarian labels of the fields (the admin translations are not in the code).
