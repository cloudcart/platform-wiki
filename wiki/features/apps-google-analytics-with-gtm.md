---
type: feature
nav_path: "Apps → Google Analytics → With Google Tag Manager"
route_name: ""
route_path: ""
aliases: ["Google Analytics and GTM together", "GA4 double counting", "Duplicate page views GA4", "GA4 page_view", "GTM and native GA same measurement ID", "Consent Mode parameters", "Google Tag Manager enable disable", "Двойно отчитане в Google Analytics"]
tags: [apps, google, analytics, gtm, consent-mode, tracking]
plan_gates: []
created: 2026-11-18
updated: 2026-12-11
source_count: 4
---

> Part of [[apps-google-analytics]]. The Tag Manager app is [[apps-google-tags]].

# Google Analytics — page views, Tag Manager and consent

## Purpose

What the native Google Analytics app sends on each page, what happens when a store also runs a Google Analytics tag through Google Tag Manager, how consent reaches Google's tags, and how each app is switched off.

## Where to find it

Apps → **Google Analytics** and Apps → **Google Tag Manager**. Each app screen has the same **Enable** / **Disable** (BG: *Активиране* / *Деактивиране*) control at the top.

## What the merchant can do here

- Run the native app alone, the Tag Manager container alone, or both with **different** measurement IDs.
- Switch either app off with **Disable** without uninstalling it.

## What the merchant cannot do here

- Turn off the native app's page view while keeping its ecommerce events: the app has no such setting.

## Settings & fields

None beyond each app's own settings ([[apps-google-analytics-settings]], [[apps-google-tags-settings]]).

## Business rules

### The native app sends a page view on every page

On a classic storefront the app configures the GA4 tag on each page load with Google's standard `config` call and no page-view override. Google's rule: *"the snippet includes a `config` command that sends a pageview by default"*, and Enhanced Measurement sends further page views on browser history changes (https://developers.google.com/analytics/devguides/collection/ga4/views, read 18.11.2026). The app adds its own ecommerce events on top ([[apps-google-analytics]]).

### Both on the same measurement ID count twice

A GA4 tag fired from the merchant's Tag Manager container is a second, independent tag. With the same measurement ID as the native app, each page load sends two page views, and any ecommerce event the container also sends (e.g. `purchase`) arrives twice. The native app does not detect a container. The clean set-ups: the native app for GA4 and the container for other tags; or the container for GA4 with the native Google Analytics app disabled.

### Consent Mode reaches all Google tags on the page

When the cookie bar runs Google Consent Mode ([[apps-gdpr-cookies-consent-mode]]), the page head first sets all seven consent types to **denied**: `ad_storage`, `ad_user_data`, `ad_personalization`, `analytics_storage`, `functionality_storage`, `personalization_storage`, `security_storage`. When the visitor accepts the consent group, or the group already counts as accepted at page load (an earlier acceptance, or its **Default state** saved on), all seven are set to **granted** at once; there is no per-type choice. A later refusal or withdrawal on the same page sets all seven back to **denied**. In the group's Advanced mode the native Google tags load before any answer, cookieless. These are page-wide Google consent commands, made before the native tags load, so a Tag Manager container on the same page sees the same state.

## Related

- [[apps-google-analytics]] — the app and its events.
- [[apps-google-tags]] — the Tag Manager app.
- [[apps-gdpr-cookies-consent-mode]] — when Consent Mode is on.
- [[apps-google-analytics-purchase-event]] — the purchase event.

## Open questions

None.
