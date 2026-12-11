---
type: feature
nav_path: "Design → Custom CSS/JS"
route_name: design.custom-assets
route_path: /admin/design/custom-assets
aliases: ["Custom JS page data", "cc_settings", "cpadm", "cc_page_data in custom code", "cc_customer_data", "Custom code signed-in customer", "Custom code consent check", "Hand-pasted GA4 tag", "Custom pixel with consent"]
tags: [design, custom, js, tracking, consent, datalayer]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 2
---
# Custom CSS/JS — what pasted code can read

## Purpose

What a script pasted on the [[design-custom-assets]] screen finds on the storefront page: the settings object, the page data, the signed-in visitor, the visitor's cookie-consent answer and the administrator flag, and the order in which the platform's own scripts load around it.

> Part of [[design-custom-assets]]. See the hub for the editor, the injection point and storage.

## Where to find it

The code is written on **Design → Custom CSS/JS** (`/admin/design/custom-assets`). Everything below happens on the storefront, in the visitor's browser.

## What the merchant can do here

### Order against the platform's scripts

Before the pasted code, the page head already holds the storefront settings (`window.cc_settings`, the GDPR configuration among them), the consent helper the built-in apps ask, the data layer with this page's data, Google's consent default (all denied, only while the Google Consent Mode group is active), jQuery, the CloudCart Analytics setup, the styles and the theme's head assets. After it come the page body and, at its end, the theme's script bundle, the Consent Mode update, the visitor's customer data and the apps file, which loads the built-in tracking apps (Google Analytics, the Google Tags container, Meta, TikTok and others) and the cookie bar **asynchronously**. So pasted code runs before any built-in tracking app has loaded ([[storefront-arch-js-bundles]]).

### The storefront settings: `window.cc_settings`

Present on every page before the pasted code. The values useful to custom code:

| Key | Holds |
|---|---|
| `cpadm` | `true` when the page was opened in a browser signed in to this store's admin, `false` for everyone else. |
| `page` | The page type, the platform's route name with `_` for `.`, e.g. `product_view`, `category_view`, `checkout_return`. |
| `currency` | The store's currency code. |
| `action_after_add_to_cart` | The store's setting for what follows **Buy** ([[settings-cart-ui-behavior]]). |

### Page data: `window.cc_page_data`

Set before the pasted code on every page and pushed to `dataLayer`: the page type and its data, such as the product, the listing, the cart, or the order on the order-success (thank-you) page. Its keys per page type are on [[apps-datalayer]].

A hand-pasted Google tag (gtag) sends what its code sends: a page view by default. Ecommerce events (`view_item`, `add_to_cart`, `begin_checkout`, `purchase`) are sent by the [[apps-google-analytics]] app; a pasted tag sends them only if the merchant's own code builds them from `cc_page_data`. On the thank-you page `cc_page_data.js_events` is set on the first render of the order and `false` on later ones, so a purchase sent only when it is set is not repeated on a reload ([[apps-google-analytics-purchase-event]]).

### Signed-in visitor: `window.cc_customer_data`

The visitor's data arrives in a separate request, after the page has loaded its other scripts: `cc_customer_data.type` is `customer` for a signed-in customer and `guest` otherwise, with the customer's `id`, `group_id`, `group_name`, names, `email` and `country`. Head code reads it once the page has loaded:

```html
<script>
window.addEventListener('load', function {
  var c = window.cc_customer_data || {};
  if (c.type === 'customer') { /* signed-in visitor */ }
});
</script>
```

The page HTML itself is the same for every guest (it may come from the page cache), so a signed-in test belongs in this script, not in the page.

### The visitor's consent answer

The pasted code runs whatever the visitor answered in the cookie bar. The documented way to read the answer is the `cc-cookie-consent` cookie: `group:yes|no` pairs joined by `+`, for example `targeting:yes` ([[apps-gdpr-cookies-consent-state]]). A tracking script that should load only after the **Targeting** group is accepted:

```html
<script>
(function {
  var m = document.cookie.match(/(?:^|; )cc-cookie-consent=([^;]*)/);
  var answer = m ? decodeURIComponent(m[1]) : '';
  if (answer.split('+').indexOf('targeting:yes') !== -1) {
    var s = document.createElement('script');
    s.async = true;
    s.src = 'https://example.com/pixel.js';
    document.head.appendChild(s);
  }
});
</script>
```

The cookie is written when the visitor answers. Code like this runs as the page loads, so a visitor who accepts on the current page gets the script from the next page on. Without the GDPR app there is no cookie and no banner ([[apps-gdpr-overview-script-gating]]).

### Testing code as the administrator

To try code on the live store without shoppers seeing it, the script checks `window.cc_settings.cpadm`: `if (window.cc_settings && window.cc_settings.cpadm) { /* test code */ }`. It is `true` on any storefront page opened in the browser that is signed in to the admin, including the page builder's preview link; signed-in administrators never get a page from the full-page cache, and the preview link is never cached. There is no private copy of the store to test on ([[design-themes]]).

## Settings & fields

None of its own: the code is the single field on [[design-custom-assets-editor]].

## Business rules

- `cc_settings`, `cc_page_data` and the cookie are the stable read paths. The shared storefront objects defined by the script at the end of the page are not a documented interface and may change ([[storefront-arch-js-bundles]]).
- The cart is changed through its documented requests and events ([[storefront-cart-script-interface]]).

## Related

- [[design-custom-assets]] — hub.
- [[design-custom-assets-injection]] — where the code lands in the head and its render order.
- [[apps-datalayer]] — the full page data per page type.
- [[apps-gdpr-cookies-consent-state]] — the consent cookie.
- [[storefront-arch-js-bundles]] — the storefront's scripts and their load order.

## Open questions

None.
