---
type: storefront-page
route_name: subscribers.missing.product.form / subscribers.subscriptions
route_path: /subscribe-for-missing-product/{url_handle}, /subscribers/subscriptions/{hash}
themes_using: [all]
aliases: ["Известяване за наличност за продукт", "Notify for product quantity", "Абониране", "Покажи статуса като записване за наличен", "Show as subscribe for quantity"]
tags: [storefront, customer, notifications, back-in-stock, subscribers]
created: 2026-06-08
updated: 2026-12-11
source_count: 5
---

# Customer notifications (back-in-stock & subscription manager)

## Purpose

Two cooperating storefront flows:

1. **Back-in-stock subscribe** — on an out-of-stock product (or variant), the "Notify me when available" CTA opens a popup form so the visitor can subscribe to a notification for that exact product / variant.
2. **Subscription manager** — the per-subscriber page a campaign's `{$unsubscribe_url}` opens; notification templates carry no such link. Lets the recipient unsubscribe per channel address.

There is **no "My notifications" tab inside the signed-in account area** — neither the [[customer-account]] sidebar nor the account screens list one. Both surfaces are reached from the product page (subscribe form) or from email links (manager).

## URL & route

Subscribe form (per-product, opens in a popup or its own URL):

- `subscribers.missing.product.form` → `GET /subscribe-for-missing-product/{url_handle}`
- Same path `POST` → store subscription (`XSS` middleware). Optional query string `?variant_id=<id>` narrows the subscription to a specific variant.

Subscription manager (per-subscriber hash):

- `subscribers.subscriptions` → `GET /subscribers/subscriptions/{hash}`
- Same path `POST` → update subscriptions / unsubscribe.

Neither needs a sign-in: a guest can subscribe, and the manager link works for any recipient.

## How it loads

Subscribe form:

1. The product is resolved from `{url_handle}` (active products only); 404 if not found.
2. If `?variant_id=` is present, the variant is fetched (404 if not on that product). For multi-attribute variants, the popup title gains a suffix like `Product name (Size: M; Colour: Red)` so the customer sees exactly what they are subscribing to.
3. The form starts empty: pre-filling from a known subscriber or a signed-in customer is switched off in the code.
4. Requested by the theme's "Notify me" button it opens as a popup (`_popup` container); opened directly, the same URL renders as a full page. There is no inline variant to embed in the product page (see [[products-missing-product]]).

Subscription manager:

1. The link identifies the subscriber; an invalid link gives 404.
2. The subscriber's addresses are listed for the channels that are installed, configured and active.

## What the customer sees

Subscribe popup (`_popup` shell):

- Title: *Известяване за наличност за продукт* / *Notify for product quantity* (`sf.title.subscribe_missing_product`).
- Form id `subscribe-form-for-missing-product`, class `js-form-submit-ajax`.
- First name + last name fields (always shown).
- Email field — only when the email channel is configured on the store.
- Phone field with the `js-phone-intl` international module — only when the phone channel is configured.
- GDPR consent block for the form context *Абонати - форми за абониране* / *Subscribers - subscription forms* (`segment_subscription_popup`, [[apps-gdpr-acceptance]]): the policies attached to that context, as checkboxes. The GDPR app attaches its Marketing policy there as an optional box on install. Only that box records marketing consent: ticked, the address is saved with marketing consent (and a signed-in customer's own marketing flag is set); unticked, without it.
- Without the GDPR app the popup has no consent box and records no marketing consent.
- Invisible Google reCAPTCHA v3 field (`subscribe_us_id`) — score-checked server-side.
- Submit: `_button js-loading` with arrow icon, label *Абониране* / *Subscribe* (`sf.button.subscribe`).

The title and button text are rows of Settings → Translations ([[settings-translations-table]]); the popup has no settings of its own. The product page's substitute button (Покажи статуса като записване за наличен / *Show as subscribe for quantity*, at Product statuses — Статуси на продукти) is set in the admin ([[products-missing-product]]).

Subscription manager: one checkbox per channel address (e.g. `you@example.com`, `+359 88…`; bounced addresses are left out), ticked while subscribed, and a Save button. Unticking marks that address unsubscribed and without marketing consent; ticking it again re-subscribes it and restores its marketing consent. There is no single "unsubscribe from everything" button.

## Storefront behaviour

- A back-in-stock subscription **belongs to a Subscriber**, not a Customer; a signed-in customer's is stored on the Subscriber linked to the account.
- Nothing is sent by itself: when the product/variant is back in stock, only a campaign on a back-in-stock segment sends the message (see [[products-missing-product]]).
- Channels on the form depend entirely on which campaign channels are installed/configured/active — disabling the email channel removes the email field; disabling the phone channel removes the phone field.
- reCAPTCHA v3 is mandatory; there is no toggle around it. (verify whether reCAPTCHA init no-ops when no key is configured)

## JavaScript behaviour

- Subscribe form uses `js-form-submit-ajax`. Inline script:
  - On global event `cc.subscribe.form.sent` → resets the form fields.
  - After each send, the reCAPTCHA is renewed for the next attempt.
  - Wires the international-tel-input on the phone field.
- The manager form saves through AJAX, with a loader on the Save button.

## Customisations available to the merchant

- Choose which channels are available for back-in-stock by enabling/disabling the matching campaign channel (see [[marketing-segments]]).
- Write the notification as the message of the back-in-stock campaign ([[products-missing-product]]).
- Put `{$unsubscribe_url}` into campaign messages; the platform does not add it ([[marketing-channels-cross-magic-vars]]). The link keeps working after the send, since only the subscriber part of its token is read.
- The manager page itself can't be replaced or pointed at another page: no setting changes it, and the platform renders it inside the theme's header and footer.
- Edit the popup GDPR copy via the GDPR app policies for context `segment_subscription_popup`.
- Re-skin the popup via CSS on `_popup`, `_popup-title`, `_popup-body`, `_contact-form`, `_form`, `_field` — the template uses underscore-prefixed legacy classes (not `cc-*`), so styling comes from the global module styling, not the cc-form theme.

## Theme variations

- The subscribe template lives **in the marketing-segments module**, not under `themes/`, so it is identical across every theme; visual differences come only from the CSS each theme ships for `_popup` / `_field` / `_button`. The manager view is bundled the same way.

## Known issues / by-design vs bug

- **By design**: re-submitting the same form updates the existing subscription, so customers occasionally see "subscription updated" instead of "subscription created" and assume something went wrong.
- **Limitation**: reCAPTCHA v3 is not gracefully degraded when no Google API key is configured — the form may fail silently. (verify)
- **Limitation**: the phone channel requires a fully configured campaign channel; without one, only the email field renders.

## Related

- [[storefront-known-issues]]
- [[customer-account]]
- [[customer-orders]]
- [[products-missing-product]]
- [[marketing-segments]]
- [[apps-gdpr-acceptance]]
- [[apps-gdpr-policy]]
- [[products]]
- [[customers]]

## Open questions

- What is the exact template path for the `/subscribers/subscriptions/{hash}` manager view?
- Is there a setting to surface the customer's active "notify me" subscriptions inside the account dashboard, or is that always email-driven?
- When a campaign channel is enabled but not yet configured (missing API key), does the channel field render and error on submit, or is it hidden?
