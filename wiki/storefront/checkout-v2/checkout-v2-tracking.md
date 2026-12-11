---
type: storefront-page
nav_path: "Storefront → New checkout → Pixels, consent and analytics"
route_name: "— (new checkout, no platform route name)"
route_path: /checkout/v2/c/{id}
themes_using: []
aliases: ["New checkout tracking", "Checkout v2 pixels", "Checkout v2 cookie consent", "New checkout Google Analytics", "New checkout Meta pixel", "New checkout purchase event", "Пиксели в новия чекаут", "Бисквитки в новия чекаут", "begin_checkout", "purchase", "add_shipping_info", "add_payment_info", "cc_page_data"]
tags: [storefront, checkout, checkout-v2, analytics, pixels, gdpr, consent, conversion-tracking]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 3
---

# New checkout — Pixels, cookie consent and analytics

## Purpose

How the [[checkout-v2|new checkout]] reports the start of the checkout and the purchase: the store's cookie banner shown in the checkout, the merchant's pixels loaded after the buyer's consent, the events the platform sends from its server, the store's `dataLayer`, and the affiliate and Trusted Shop tags on the Thank you page.

> Part of [[checkout-v2]]. See the hub for the other parts of the new checkout.

## URL & route

Two pages report: the checkout page `/checkout/v2/c/{id}` (the start of the checkout, the delivery and payment chosen) and the Thank you page `/checkout/v2/c/{id}/thank-you` (the purchase). See [[checkout-v2-order-thank-you]].

## How it loads

The new checkout reads the merchant's set-up from the store, so nothing is configured for it separately:

- the GDPR app's cookie banner, its groups and Google Consent Mode ([[apps-gdpr-cookies]]);
- the pixels the merchant runs, each with the consent group it waits for;
- for the Thank you page, the order's affiliate and Trusted Shop tags.

No pixel is loaded before the buyer's consent lets its group in. Without the GDPR app there is no banner and nothing holds the pixels back.

## What the customer sees

### The cookie banner

The store's own banner, in the store's words and buttons, as the GDPR app sets it: a **bar** along the bottom of the page or a **wall** over it until the buyer chooses, with the preferences by group ([[apps-gdpr-cookies-bar-wall]]). While the bar is open the page grows by its height, so the order button stays reachable.

**The choice is shared with the store.** It is kept in the store's own consent cookie, so a choice made on the storefront counts in the checkout and one made in the checkout counts on the storefront. When the buyer refuses a group, the cookies the merchant lists under it (for example `_fbp`, `_ga`) are removed, as the store's own banner removes them. A choice made in the new checkout is kept for 365 days. See [[apps-gdpr-cookies-consent-state]].

## Storefront behaviour

### The merchant's pixels

| Pixel | Start of the checkout | Purchase |
|---|---|---|
| Google Analytics | `begin_checkout` | `purchase` |
| Google Ads ([[apps-google-dynamic-settings]]) | — | the conversion under the **Conversion label**, `purchase` with **Remarketing event snippet** on, and the buyer's details for enhanced conversions |
| Google Tag Manager ([[apps-google-tags]]) | loads the container | loads the container |
| Meta | `InitiateCheckout` | `Purchase` |
| TikTok | `InitiateCheckout` | `CompletePayment` |
| Glami ([[apps-xml-feed-glami]]), Skroutz ([[apps-xml-feed-skroutz]]) | — | the order |
| Retargeting ([[apps-xml-feed-retargeting]]) | the products in the checkout | the order |
| theMarketer ([[apps-the-marketer]]) | the checkout's start | the order |

Each pixel loads only after its consent group is accepted ([[headless-analytics-consent]] lists which group each vendor follows). A pixel let in later, when the buyer accepts the banner, still receives the event.

- **Once only.** The start is reported once per checkout. The purchase is reported on the Thank you page's **first showing only**: a reload, or the page opened in another tab, reports nothing.
- **Google steps.** Choosing a courier sends `add_shipping_info`, and choosing a payment method sends `add_payment_info`, to the store's Google Analytics, once each per choice.
- **Google Consent Mode v2.** Google is told the buyer's consent before any Google tag runs, and told again when the choice changes. In **Advanced** mode Google Analytics and Google Ads load at once with consent denied until the buyer accepts ([[apps-gdpr-cookies-consent-mode]]).

### Events from the platform's server

Besides the browser pixels, the checkout has the platform report the **start of the checkout** and the **purchase** from its server, under the buyer's consent:

- **Meta** (Conversions API, [[apps-facebook-pixel-capi]]) and **TikTok** (Events API, [[apps-tiktok-pixel-events-api]]) receive both. The browser event and the server event carry the same event id, so each platform counts the conversion once.
- **Google Analytics** is counted from the browser tag only; the server does not send it a second time.
- **CloudCart Analytics** records the start as an initiated checkout.

The purchase report includes the order's lines and total for a guest's order too.

### `dataLayer`

The checkout pushes the store's page data to `dataLayer` as `cc_page_data`, in the same fields the store's own pages use ([[apps-datalayer]]): the checkout with `subType: cart` when it opens, and the order with `subType: checkout` on the Thank you page's first showing. Pushing loads nothing: a Tag Manager container runs only once its group is accepted.

### Affiliate and Trusted Shop tags

On the Thank you page's first showing, the order's conversion tags load as on the old checkout's result page: **Profitshare** ([[apps-xml-feed-profitshare]]) once its consent group is accepted, and the **Trusted Shop** tags of Pazaruvaj, Compari and Árukereső ([[apps-xml-feed-pazaruvaj]], [[apps-xml-feed-compari]], [[apps-xml-feed-arukereso]]), which ask for no consent group.

## JavaScript behaviour

The pixels are loaded by the checkout itself from each vendor's own library, from the merchant's pixel settings; the merchant adds no code for the new checkout.

## Customisations available to the merchant

- The banner and groups: [[apps-gdpr-cookies]].
- Pixels and server-side reporting: [[apps-google-analytics-settings]], [[apps-facebook-pixel-settings]], [[apps-tiktok-pixel-settings]].
- Profitshare and Trusted Shop: their XML feed apps.

## Theme variations

None. The new checkout does not use the store's theme.

## Known issues / by-design vs bug

- No purchase on a reload of Thank you is by design, so a conversion is never counted twice.
- No pixel before consent is by design; in Google Consent Mode's Advanced mode Google's tags run with consent denied.

## Related

- [[checkout-v2]] — hub.
- [[checkout-return-emails-tracking]] — the old checkout's purchase tracking.
- [[headless-analytics-consent]] — the same reporting for headless storefronts.
- [[apps-gdpr-cookies-consent-state]] — the consent cookie.
- [[apps-gdpr-cookies-consent-mode]] — Google Consent Mode.

## Open questions

_None._
