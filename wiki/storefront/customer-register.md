---
type: storefront-page
route_name: site.auth.register
route_path: /customer/auth/register
themes_using: [all]
tags: [storefront, customer, auth, register]
created: 2026-06-08
updated: 2026-12-11
source_count: 3
---

# Customer register

## Purpose

Lets a new visitor open a customer account on the store. Used either as the standalone "create account" page (linked from header, login pane, checkout) or as the second step of social sign-in when the OAuth provider returned an email that is not yet in the customer table.

## URL & route

- Route name: `site.auth.register`
- Path: `/customer/auth/register`
- Methods: `GET` renders the form; `POST` → `site.auth.register.post` is rate-limited by a submission throttle and runs through the `gdpr_policy_acceptances` middleware (so GDPR checkbox enforcement happens before the controller).
- Checkout-context twin: `checkout.authorize.register` / `checkout.authorize.register.post` — the form swaps to those when the customer is mid-checkout, see [[checkout]].

## How it loads

1. the request handler builds the page array (`title`, `active`, `load_content => './auth/register.tpl'`, the platform code) and either returns a full `auth.tpl` render or a JSON envelope around `auth-content.tpl` when the platform code is true.
2. The merchant's own fields come from **Customers → Custom fields** ([[customers-custom-fields]]): every field defined there is shown on this form (and on My details), required when marked so. The address requirements come from **Settings → Cart and checkout → Requirements upon registration** ([[settings-cart-accounts-registration]]).
3. When the request originates from the social-login callback (`socialLoginCallback`), the controller passes `hash`, `social_first_name`, `social_last_name`, `social_email` into the same template — the email field is then rendered `readonly` and a hidden `hash` input is added so the form can finish wiring the OAuth account on submit.
4. On `POST`, the request validator validates, then the platform code creates the customer; `registerPost` then chooses the redirect.

## What the customer sees

Top section (fixed fields, all required):

- First name and last name; the password helper warns against reusing them inside the password.
- Email. Read-only when arriving from social login.
- Password, 6–20 characters. Not shown when arriving from social login with the same e-mail.
- Phone (label `sf.global.ph.phone`, field `alternative_phone`) with the international phone picker. Always required: the **Phone** switch of the checkout's additional fields (`checkout_hide_phone`, [[settings-cart]]) does not change it, and no setting hides it.

Then, conditionally:

- Custom registration fields (`$fields`), chunked into two-per-row.
- Shipping-address sub-form — only when **Require shipping address on registration** (`require_registration_shipping_address`) is on.
- Billing-address sub-form — only when **Require billing address on registration** (`require_registration_billing_address`) is on.
- These sub-forms are the checkout's address form, so their own phone field follows `checkout_hide_phone`: required when it is Required; on the shipping sub-form, hidden when it is Hidden.
- GDPR consent block — one "I agree to" checkbox per active policy attached to the registration form, see [[apps-gdpr-acceptance]] / [[apps-gdpr-policy]] / [[apps-gdpr-settings]]. While the GDPR app is off the page shows no consent checkboxes: the checkout's native **Marketing and Terms of service** box ([[settings-cart-marketing-consent]]) is not rendered on the registration page.

Footer: submit button (`cc-button js-loading`, disabled until JS binds), then a "back to login" meta link.

## Storefront behaviour

- the request validator enforces:
  - `first_name` required, max 255
  - `last_name` required, max 255
  - `email` required, valid, `unique_email`, max 191
  - `password` required (except for a social sign-up with the same e-mail as the social account), min 6, max 20
  - `alternative_phone` required
  - Plus GDPR rules from the request validator and the merchant's custom-fields rules from `CustomFields`
  - Plus, when the relevant settings are on, the full shipping/billing the request validator validation prefixed with `shipping.` / `billing.`
- the platform code creates the customer, fires registration events, and sets `is_activated` according to the customer-activation flow (the membership / private-store flow can leave the customer pending until an admin approves them).
- Post-registration redirect order:
  1. If a private-store redirect page is configured and the customer is not yet activated → membership redirect page.
  2. If the cart already has items → `/checkout`.
  3. If the form carried `checkout_express`, hand off to the express checkout authorise response (so the new customer keeps moving through checkout without re-clicking).
  4. Otherwise → `/account` (same redirect helper as login).
- Newly-registered customers are auto-logged-in by the platform code unless `is_activated` is false. (verify the exact flag flow against the platform code)
- The new customer gets the store's default customer group — see [[customers]].

## JavaScript behaviour

- Form classes: `cc-form cc-form-register js-form-submit-ajax-new`, `data-submit-loader="true"`. Same AJAX submission machinery as login.
- Phone input: `js-phone-intl` triggers the international-telephone-input module with country flag, dial-code, and inline format validation. `data-error-label="sf.address.err.invalid_phone_number"` is shown when the entered number fails the lib's validation.
- When the registration sub-form is rendered inside an AJAX panel (drawer/checkout), the "back to login" link uses `data-dismiss="panel"` instead of a full navigation so the panel just closes back to the login pane.
- Address sub-forms get Google Places autocomplete when a Maps key is configured.
- The `gdpr_form='register'` block emits its own JS for "accept all" / per-policy toggles; that JS is shared with the contact form and the newsletter module.

## Customisations available to the merchant

- Toggle **Require shipping / billing address on registration** in [[settings-cart-accounts-registration]] to demand full address(es) at signup time.
- Toggle `checkout_hide_billing_address` to hide the billing block downstream (also affects the dashboard sidebar — billing link is removed).
- Add / remove / mark-required custom fields at **Customers → Custom fields** ([[customers-custom-fields]]).
- Configure the GDPR policies and which apply to the `register` form context — see [[apps-gdpr-policy]].
- Localise every label through the `sf.global.ph.*`, `sf.widget.user.register.*`, `sf.address.*` translation keys (rows of [[settings-translations-table]]).

## Theme variations

- All themes inherit the theme templates and the address `_form.tpl`. No per-theme override of the register template ships out-of-the-box. (verify by grep)
- Visual differences between themes come from CSS on `cc-form-*` / `cc-button-*` classes, not from template changes.

## Known issues / by-design vs bug

- **By design**: a social sign-up needs no password. When the customer arrives from a social login with the same e-mail, the form hides the password field and the server does not ask for one; the customer can set a password later from the account settings.
- **By design (headless)**: a headless storefront registers customers through `customerCreate` (or `customerCreateWithGoogle`), this same registration without a password. The customer signs in by e-mailed code, e-mailed link or Google, never a password. See [[headless-customer-accounts]], [[headless-sign-in-methods]].
- **By design**: there is no double-opt-in email confirmation step blocking the registration itself — the platform code typically returns an authenticated customer immediately. A confirmation email may still be sent (see `site.auth.confirm.email` / `site.account.confirm.email`), but it does not gate access. The exception is the membership / private-store flow, which can hold the customer at the redirect page until activated.
- **Limitation**: the registration phone's format is checked in the browser only; the server checks only that it is filled.

## Related

- [[storefront-architecture]]
- [[storefront-known-issues]]
- [[customer-login]]
- [[customer-account]]
- [[customer-addresses]]
- [[checkout]]
- [[settings-cart-accounts-registration]]
- [[customers-custom-fields]]
- [[customers]]
- [[apps-google-connect]]
- [[apps-gdpr-acceptance]]
- [[apps-gdpr-policy]]
- [[apps-gdpr-settings]]
- [[apps-private-store]]

## Open questions

- Does the platform code actually issue an email-confirmation message by default, or only when a setting is on?
- Are there validation rules on the per-channel marketing-consent checkboxes that vary by GDPR-app configuration?
- Is the `unique_email` validator scoped per-site or per-merchant?
