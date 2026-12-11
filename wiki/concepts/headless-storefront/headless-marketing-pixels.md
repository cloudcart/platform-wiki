---
type: concept
nav_path: "Concept → Headless storefronts → Browser pixels and Google Consent Mode"
aliases: ["Nitrogen pixels", "MarketingPixels", "getMarketingPixels", "GoogleConsentMode", "Nitrogen Google Ads conversion", "Nitrogen Meta purchase", "Nitrogen Consent Mode v2", "analyticsSettings.pixels", "conversionLabel", "Пиксели на Nitrogen витрина"]
tags: [nitrogen, headless, analytics, pixels, consent, google-ads, meta, concepts]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 3
---

> Part of [[headless-storefront]].

# Headless — browser pixels and Google Consent Mode

## Definition

The Nitrogen SDK loads the merchant's ad and analytics pixels in the visitor's browser and tells Google's tags what the visitor allowed. The pixels and their settings come from the store's apps through `analyticsSettings.pixels`; the CloudCart starter ([[headless-starter]]) turns both on in its root. Server-side reporting, which runs alongside, is on [[headless-analytics-consent]].

## Scope

Covered:

- Which pixels load in the browser and which events they get.
- The purchase in the browser: Google Ads and Meta.
- Google Consent Mode v2 on the storefront.

Not covered:

- Server-side reporting, event ids and the banner — see [[headless-analytics-consent]].
- Setting up each app in the admin — see [[apps-google-dynamic]], [[apps-facebook-pixel-settings]] and [[apps-gdpr-cookies-consent-mode]].

## Contrasts

- **Browser pixel vs server-side report** — the browser pixel is loaded by the storefront and can be blocked by the visitor's browser. The server-side report goes from the platform, and only where the vendor's server connection is set up.
- **Fast order vs web checkout** — a purchase made on the storefront with the fast order fires in the browser. A purchase in the platform's checkout is reported by the checkout's own pages.

## Where it applies

### The pixels

`analyticsSettings.pixels` lists each pixel the merchant runs: `provider`, `id`, `consentGroup`, `serverSide`, `conversionLabel`, `businessVertical`, `remarketing`, `productGroup` and `debug`. The SDK's `getMarketingPixels` reads it in the root loader, and the analytics provider loads them. The providers are Google Analytics 4, Google Ads, Google Tag Manager, Meta, TikTok, Glami, Skroutz, Retargeting and theMarketer.

Each pixel starts only once the visitor's consent covers its `consentGroup` ([[headless-analytics-consent]]). Events of the page that happened before are sent when it starts. With the GDPR app's Google Consent Mode set to Advanced, Google Analytics and Google Ads load at once, with Google's consent `denied` until the visitor accepts.

### The events

The pixels get page views, the home, content, product, category, brand, tag and search pages, the cart, adding to and removing from the cart and the wishlist, and the fast order's start and completion.

The purchase fires in the browser for the fast order only, since the storefront's own pages see no other order complete.

### Google Ads

For a Google Ads pixel the purchase is sent as `purchase` with the order's value, currency and number, and, when the pixel has a `conversionLabel`, also as `conversion` to `{Ads ID}/{label}`. The label is the **Conversion label** of the Google Dynamic Remarketing app ([[apps-google-dynamic]]). The buyer's e-mail goes only hashed, for enhanced conversions.

### Meta

The Meta pixel sends the `Purchase` event from the browser. Sending it from the server as well (`serverSide`) needs the Conversions API: the store's plan feature `facebook.capi`, the Conversions API switched on and a token ([[apps-facebook-pixel-capi]]). With the Conversions API off nothing goes to Meta from the server, and the browser pixel alone reports the purchase.

### Google Consent Mode v2

`<GoogleConsentMode>` from the React package sends `gtag('consent', 'default', …)` before any Google tag loads and `gtag('consent', 'update', …)` each time the visitor chooses in the banner. It renders nothing on a store without the GDPR app, and Google's tags then run as without Consent Mode.

- With the GDPR app's Google Consent Mode group on, every Google consent type follows that group.
- Without it, Analytics follows `performance` and Ads follows `targeting`.

The starter renders it in its page head. A storefront built without the starter places it in `<head>` before any Google tag.

## Related

- [[headless-storefront]] — hub.
- [[headless-analytics-consent]] — server-side events and consent.
- [[headless-checkout-submit]] — the fast order.
- [[apps-google-dynamic]] — the Google Ads conversion label.
- [[apps-facebook-pixel-capi]] — Meta's Conversions API.
- [[apps-gdpr-cookies-consent-mode]] — Consent Mode on the platform's storefront.

## Open Questions

_None._
