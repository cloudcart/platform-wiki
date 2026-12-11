---
type: feature
nav_path: "Apps → Google Tag Manager → Settings"
route_name: apps.google_tags.settings
route_path: /admin/apps/google_tags/settings
aliases: ["Google Tag Manager Settings", "GTM settings", "GTM container config"]
tags: [apps, google, tag-manager, settings]
plan_gates: []
created: 2026-05-21
updated: 2026-12-11
source_count: 5
---
# Google Tag Manager → Settings

## Purpose

The **Settings** tab is where the merchant enters the **GTM container ID** for injection on storefront pages. See [[apps-google-tags]] for the full feature set.

## Where to find it

Sidebar → Apps → Google Tag Manager → **Settings tab**. Route: `/admin/apps/google_tags/settings`.

## What the merchant can do here

### Configuration

The Vue Settings UI exposes a SINGLE field:

| Field | Notes |
|---|---|
| **GTM Container ID** (`code`) | Text input labelled *"Insert the code provided by Google Tag Manager"* (BG: *GTM Code*), placeholder `GTM-XXXXXXX` from tagmanager.google.com. Validated against `/GTM-[0-9A-Z]{5,}/i`. |

There is **NO** Server-side GTM URL field, ecommerce-event toggle, customer-identifier toggle, or order-metadata toggle here — the data layer emission is governed by [[apps-datalayer]] separately.

### What the merchant CANNOT do here
- Configure individual tags / triggers / variables — that's done in GTM's web UI.
- Add multiple containers to one store — single container per store.
- Toggle ecommerce-event firing or customer-identifier pushing — those don't exist as fields here.

## Settings & fields

Per [[apps-google-tags]] Manager:
- the configured check — verifies container ID is set.

## Business rules

### Container snippet injection

When the container ID is configured + the app is active:
- The shared apps JS file, referenced from `<head>`, loads the container (`gtm.js`) asynchronously once the Performance cookie group counts as accepted ([[apps-google-tags]]).
- The GTM `<noscript>` fallback sits at the start of `<body>`.

### Data layer pushes

Each storefront page pushes one `cc_page_data` object (page type and context; the order on the thank-you page). No GA4-style `{event, ecommerce}` objects are pushed: the merchant's GTM tags read `cc_page_data`. See [[apps-google-tags]].

### Cookie consent integration

With [[apps-gdpr-overview]] active, the container loads once the Performance cookie group counts as accepted (until the visitor answers it counts as its saved Default state, on as shipped — [[apps-gdpr-cookies-groups]]). Consent for the tags inside is set in GTM.

### Permission
Standard apps permission scope.

## Related

- [[apps-google-tags]] — hub.
- [[apps-datalayer]] — companion data layer enrichment.
- [[apps-google-analytics]] / [[apps-google-dynamic]] — sister apps (managed via GTM in best-practice setup).
- [[apps-gdpr-cookies]] — cookie consent gating.

## How it works (verified against backend)

### Single saveable setting: `code`

The platform code's `$only` allowlist is exactly `['code']`. So this page lets the merchant configure just ONE field — the GTM container ID. No multi-container support, no server-side GTM URL setting, no data-layer toggles.

### Validation: GTM ID format required

The container ID is validated against `/GTM-[0-9A-Z]{5,}/i` (case-insensitive). Invalid format → *"The Google Tag ID is invalid"*. Empty while the app is active → *"Please add your Google Tag ID"*.

### Single container per store

The `code` is a single string field — the platform stores ONE GTM container ID per store. Multi-store merchants configure separate containers per store; multi-container-per-single-store is not supported through this integration.

### Built-in data-layer variables come from the Datalayer app

The variables available in the data layer are NOT configured on this Settings page: every storefront page emits them, whatever the state of [[apps-datalayer]]. The two main payloads are `cc_page_data` (page-specific context: product, category, cart, line items, totals, the order on checkout-return) and `cc_customer_data` (the logged-in or guest-cart customer). No GA4-format `purchase` event is pushed for GTM; GA4's purchase is sent by [[apps-google-analytics]] itself ([[apps-google-analytics-purchase-event]]).

### GTM Preview Mode works out of the box

There is no special toggle for GTM Preview Mode here. Because CloudCart loads the standard `gtm.js` with the container ID unchanged, GTM's Preview Mode (`?gtm_debug=...`) functions normally on a CloudCart storefront — the merchant enables Preview from inside tagmanager.google.com and navigates to their storefront URL.

### Settings save → JS rebuild

Saving a new GTM container ID triggers a rebuild of the shared `cc_applications_config.js` on S3 (because the Google Tags manager implements `AppJsRegenerate`). Its address carries a version stamp written into the page HTML, so signed-in visitors get the new file on the next page load and guests once their cached page copy expires (up to 20 minutes, [[storefront-arch-caching-invalidation]]).

### No server-side container address

There is no field for a server-side GTM address: the only saveable setting is the container ID. The container is always loaded in the shopper's browser from `www.googletagmanager.com`, and the store sends no events to a server-side container itself; the data layer exists only in the browser ([[apps-datalayer]]). Where the container's own tags send their data is set inside the GTM container.

### No "Push ecommerce events" / "Include customer identifiers" toggles

Those toggles don't exist as saveable fields, and the data layer pushes have no switch anywhere: they are part of every storefront page.

### Single inline-edit box, single field

The Vue Settings renders ONE `SettingsBox` with `editMethod: 'inline'` containing a single text input labeled *"Insert the code provided by Google Tag Manager"* with placeholder `GTM-XXXXXXX`. There is no slide-over panel, no Connect button, no OAuth — it's a plain inline-edit text field. Validation runs on save against the regex described above.

## Open questions

(None currently outstanding for this page.)
