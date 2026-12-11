---
type: storefront-page
route_name: (no dedicated route — served via the return URL or a custom system page)
route_path: /checkout/return/completed/{payment_hash} (default) OR custom page URL when configured
themes_using: [all]
tags: [storefront, checkout, thank-you, post-purchase, conversion, tracking]
created: 2026-06-08
updated: 2026-12-11
source_count: 6
---

# Checkout complete (thank-you page)

## Purpose

The page the customer sees **after a successful order placement** — the "Thank you, your order is confirmed" landing. It is **not a dedicated `/checkout/complete` route**. It has two forms:

1. **Default** — the `/checkout/return/{status}/{payment_hash}` URL renders a thank-you message when `{status}` is `completed` / `requested` / `pending` (see [[checkout-return]] for the full status table).
2. **Merchant-customised** — when a Page Builder page is marked as the `thank_you` system page, the return URL **serves that page in place of the default** (no redirect, same order context).

In-page payment forms end on the same return URL: the answer to a card form's result (Braintree and the other in-page widgets) sends the browser there, and Mokka's popup is given the store's payment return address, which forwards to it. Their purchase events therefore fire like any other order's. An order placed in the [[checkout-v2|new checkout]] gets neither form: it lands on that checkout's own Thank you ([[checkout-v2-order-thank-you]]).

The Meta, Google Analytics, Google Ads and TikTok purchase events fire on this page.

## URL & route

- **Default URL** — `/checkout/return/completed/{payment_hash}` (the `completed` status on the `checkout.return` route).
- **Custom page** — when a Page Builder page has `system_page = 'thank_you'`, the same return URL serves it.
- **Method**: GET only.

No `checkout.complete` route name exists.

## How it loads

**Default template** — the browser lands on `/checkout/return/completed/{payment_hash}` (see [[checkout-return]]); the handler does cart cleanup, the email cascade, and analytics tagging, then renders the `completed`-status branch of the return template.

**Custom thank-you page** — same arrival flow, but the handler resolves the active page where `system_page = 'thank_you'`, renders it with the order passed to it, and returns that HTML directly — the default template is bypassed. A Page Builder page can show the order through its modules; a Regular or FAQ page shows only its own content (nothing of the order is printed), while the store's scripts on it still read the order for the purchase events.

To configure it: **Add page** → **Thank you page** on the Static pages list opens the builder for the slot `thank_you`, or pick **Thank You Page** in a page's **System page** column ([[landing-pages-system-slots]]). Modules can reference the order context (number, total, items, email).

## What the customer sees

**Default template** (`completed` branch):

- Title: `sf.checkout.header.status_completed` (e.g. "Order completed").
- Body: `sf.checkout.succ.status_completed` (e.g. "Thank you for your order. We'll send you a confirmation email shortly.").
- **Digital files link** — for `file`-type products, a link to `site.account.files`; passes `order_product_ids` so only this order's files list.
- **Digital pages link** — for `page`-type products, a link to `site.account.pages` (Membership app access-granted pages).
- **UBB block** — provider-specific receipt header when `payment_provider === 'ubb'`.
- **Order details** — full summary: number, date, line items with images, totals, shipping/billing address, payment + shipping method, "Track shipment" link via the `17track.net` pattern.

**Custom page** — whatever the merchant designed.

## Storefront behaviour

- **Refresh-safe** — refreshing does NOT re-charge or duplicate-email; the order exists, the cart is deleted, and the email cascade fires once via the `email_sent` idempotency flag (see [[checkout-return]]).
- **Back-button** — returns to the gateway success screen or an empty `/checkout`; the order cannot be re-submitted.
- **Cart bubble empty** — the header cart icon shows 0 items (cart deleted on arrival).
- **Customer session** — a guest keeps their `guest` record with the order attached; a registered customer has it on their account.
- **Membership side effect** — for `page`-type products the access expiry (`date_expired`) is set on this render (`days` × quantity), unlocking the "My pages" section.
- **Google purchase events go out once per order** — the first render flags the order and later renders send none ([[apps-google-analytics-purchase-event]]). Meta's Purchase carries an event ID built from the order and its products, the same on every render, so Meta discards a repeat within 48 hours ([[apps-facebook-pixel-events]]).

## JavaScript behaviour

Mostly server-rendered. JS that runs here:

- **Pixels** — Facebook Pixel, Google Analytics 4 `purchase`, the Google Ads `purchase` + `conversion`, TikTok — each from its own app ([[apps-google-analytics]], [[apps-google-dynamic]], [[apps-facebook-pixel]], [[apps-tiktok-pixel]]). There is no Online sales → Tracking screen.
- **Page data** — the order is pushed to `dataLayer` as `cc_page_data`; the Google events are built from it.
- **Yotpo conversion tracking** — when the Yotpo app is installed, its conversion script is injected.
- **AdScout** — when the `app.xml_feed.ad_scout` app is installed, clears storage on success (`window.AdScout.clearStorage(window.AdScout.storageDB, true)`).
- **Page Builder modules** — on a custom page, each module runs its own JS.

No add-to-cart UI. No custom `cc.*` events fire — terminal state.

## Customisations available to the merchant

- **Custom thank-you page** — see How it loads above.
- **Per-status copy** (default template) — all `sf.checkout.header.status_*` and `sf.checkout.succ.status_*` strings are editable in Settings → Translations ([[settings-translations]]).
- **Pixel / tracking** — each ID is set in its own app under Apps (e.g. Apps → Google Analytics → Settings for the GA4 ID).
- **Apps adding UI here** — Yotpo ("Write a review" prompt), Bumper Offer (attribution finalised), Membership (digital-page expiry), AdScout (clears bumpcart attribution).

The default page has no Theme Editor module — its layout is hard-coded. To customise it the merchant overrides the return template, or (more commonly) uses the custom thank-you Page Builder page.

## Theme variations

The default template is rarely overridden per theme; a custom thank-you page is wrapped by the theme's header and footer.

## Known issues / by-design vs bug

- **Pixel firing depends on this page rendering** — the order data the pixels read is chosen by the return address, so a custom thank-you page served in the store's layout (a builder or regular page) still sends the purchase events, Google's and Meta's alike. A **landing** page is returned without the store's scripts, so no purchase event fires from it.
- **Custom page bypasses ALL default-page logic** — the digital-files link, digital-pages link, UBB receipt block, and order-details template are NOT auto-rendered; the merchant adds equivalent modules.
- **Order can be `pending` when this page renders** — gateways with `requested` / `pending` final status show a thank-you message while the order is still `pending`; the merchant ships nothing until the webhook flips it to `paid`. Customers may see "Thank you" then a "Payment failed" email. By design.
- **`google_analitycs_tracking` meta typo** — the meta key is misspelled (missing the second `c`). Don't "fix" without migration.
- **Webhook-vs-return race** — the page may render before the webhook (`pending`) or after (`completed`); the message is identical (see [[checkout-return]]).

## Related

- [[storefront-architecture]] — request lifecycle.
- [[checkout-return]] — the URL that renders this page or the custom one.
- [[apps-google-analytics-purchase-event]] — the GA4 purchase sent here.
- [[checkout]] — where customers come from.
- [[cart-vs-order-lifecycle]] — Cart → Order transition completes here.
- [[order-status-workflow]] — `pending` → `paid` → `completed`.
- [[order-processing-pipeline]] — server-side actions after placement.
- [[notification-delivery]] — the post-order email cascade.
- [[page]] — Page Builder pages, the substrate for custom thank-you pages.
- [[apps-bumpcart]] — bumper-offer finalisation.
- [[storefront-known-issues]] — cross-page bugs.

## Open questions

- The full list of `system_page` slugs recognised beyond `thank_you`. (verify)
