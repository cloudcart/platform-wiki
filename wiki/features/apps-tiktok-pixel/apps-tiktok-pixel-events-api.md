---
type: feature
nav_path: "Apps → TikTok Dynamic Ads"
route_name: apps.tiktok_pixel.overview
route_path: /admin/apps/tiktok_pixel, /admin/apps/tiktok_pixel/settings
aliases: ["TikTok Events API payload", "TikTok CAPI hashing", "TikTok ttclid", "TikTok _ttp cookie", "TikTok CAPI timeout", "TikTok event name mapping", "TikTok CompletePayment", "TikTok сървърни събития"]
tags: [apps, social, tiktok, tracking, pixel, capi, analytics]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 4
---

> Part of [[apps-tiktok-pixel]]. See the hub for setup, consent and the event vocabulary.

# TikTok Dynamic Ads — what the Events API sends

## Purpose

What CloudCart sends to TikTok's server-side **Events API (CAPI)** for each event once it is switched on: hashed customer data, TikTok's click-ID cookies, the payload's fields, the time limit on each call, the CSRF check on the storefront leg, and how storefront event names are mapped to TikTok's standard names.

## Where to find it

Sidebar → Apps → **TikTok Dynamic Ads**; CAPI is switched on in [[apps-tiktok-pixel-settings]] (**Access Token** + **Enable Events API (Server-Side)**).

## What the merchant can do here

- Nothing is set on this aspect: it describes the requests the integration sends once CAPI is on.

## Settings & fields

No fields of its own; the CAPI fields are on [[apps-tiktok-pixel-settings]].

## Business rules

### Server-side events hash all PII before sending

When the storefront fires an event and CAPI is enabled, the customer's email, phone, and external identifier are all hashed with SHA-256 before being included in the payload to TikTok. The email is lowercased and trimmed before hashing; the phone number is stripped of everything except digits and `+`. So TikTok receives only hashes, not raw email or phone numbers — this is the standard practice for Events API attribution.

### TikTok click-ID cookies captured for attribution — `ttclid` and `_ttp`

When TikTok's ad-click landing redirect sets the `ttclid` cookie (TikTok Click ID) or the JS pixel sets the `_ttp` cookie (TikTok browser ID), CloudCart reads those cookies directly from the browser and forwards them with every server-side event. This closes the attribution loop between TikTok-side ad clicks and CloudCart-side conversions. Without these cookies, TikTok can still ingest the event but cannot tie it back to the specific ad-click.

### CAPI requests have a 5-second timeout

Each server-side event POST to TikTok has a hard 5-second timeout (3 seconds connect, 5 seconds total). If TikTok's API does not respond within that window, the event is dropped without affecting the storefront request. Slow CAPI responses do not block checkout or any other storefront page.

### Event payload includes content_id, contents array, currency, value, and search query

For each event, the payload sent to TikTok carries `pixel_code`, the standard event name, an `event_id` (idempotency key), a Carbon-formatted timestamp, the visitor's `ip` + `user_agent`, the current `page.url`, and the user object (hashed email / phone / external_id + ttclid + ttp). Properties include `currency` (defaults to the store currency), `value` (cart / order amount when relevant), `content_type`, a flat `content_id` string (comma-joined when multiple), and a `contents` array per item (`content_id`, `content_type=product`, `content_name`, `quantity`, `price`). The Search event additionally sends `query` from `search_string`.

### CSRF token required on every storefront pixel call

The storefront-to-CloudCart leg (browser → `apps.site.tiktok.pixel`) requires a `_token` (CSRF) in the request body — anonymous requests without a token receive an empty JSON response. So the pixel can only fire from authenticated storefront sessions; embedded iframes or external sites cannot trigger CloudCart's CAPI relay.

### Event name remapping — frontend names normalised to TikTok's standard

The storefront fires events with CloudCart-internal names (e.g. `Purchase`, `FastPurchase`, `InitiateFastCheckout`). The controller maps those to TikTok's standard event vocabulary before sending: `Purchase` and `FastPurchase` both become `CompletePayment`, `InitiateFastCheckout` becomes `InitiateCheckout`, `PageView` becomes `Pageview`. Unknown event names are silently dropped.

## Related

- [[apps-tiktok-pixel]] — hub.
- [[apps-tiktok-pixel-settings]] — Access Token, CAPI toggle, Test Event Code.
- [[apps-gdpr-cookies-groups]] — the consent that gates both paths.

## Open questions
