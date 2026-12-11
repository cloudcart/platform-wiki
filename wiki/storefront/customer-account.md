---
type: storefront-page
route_name: site.account
route_path: /account
themes_using: [all]
tags: [storefront, customer, account, dashboard]
created: 2026-06-08
updated: 2026-12-11
source_count: 4
---

# Customer account dashboard

## Purpose

The signed-in customer's home page. Renders the sidebar menu that links to every account sub-screen (orders, addresses, payments, files, wallet, gift cards, wishlist, GDPR), and embeds the "My details" form for editing first/last name, email, social-account connections and any custom registration fields. All account-area screens share the same wrapper template — this page is also where the layout is defined.

## URL & route

- Route name: `site.account`
- Path: `/account`
- Methods: `GET` renders the dashboard; `POST` on the same path → `update` saves the details form (wrapped in `XSS` middleware).
- The sub-screens listed below share the `/account` prefix.
- Every account screen requires a signed-in customer, except the by-link order and invoice views.

## How it loads

1. The sidebar is built from one list shared by the standard and the Liquid storefront engines; apps add or remove their own item, so an item appears or disappears with its app at once.
2. The details screen loads the customer, their linked social accounts and the registration form fields with the stored values.
3. Every account sub-screen (orders, returns, payments, files, wallet, GDPR…) uses the same wrapper: breadcrumb, sidebar, and the screen in the main column. When an admin views the account as the customer, the sidebar is hidden and the main column spans the full width.

## What the customer sees

Sidebar menu (`cc-account-sidebar` → `cc-account-navigation`). Items in render order, with the Bulgarian label where the storefront translation file has one:

- **Subscriptions** (Абонаменти) → `site.account.subscriptions` *(while the [[apps-subscriptions]] app is on, see [[apps-subscriptions-customer-controls]])*
- **My details** (Детайли) → `site.account` (this page)
- **Password** → `site.account.password`
- **Shipping addresses** → `site.account.address.shipping.list`
- **Billing addresses** → `site.account.address.billing.list` *(hidden when `checkout_hide_billing_address` is on)*
- **My orders** (Поръчки) → `site.account.orders`, also active on an order's detail ([[customer-orders]])
- **Returns** (Връщания) → `site.account.returns` (`/account/returns`) — on every store: a read-only, paginated list of the returns recorded on the customer's orders (order, date, full or partial, status pending / returned / cancelled, total), each with a details view of the returned items and refund method
- **Virtual wallet** → `site.account.wallet` *(when the store has a wallet product or the customer has wallet history, see [[customer-wallet]])*
- **Gift cards** → `site.account.gift-cards` *(while the [[apps-gift-card]] app is on, see [[customer-gift-cards]])*
- **Loyalty program** → `site.account.loyalty` *(while the [[apps-loyalty]] app is on, see [[apps-loyalty-customer-account]])*
- **Withdrawals** (Откази) → `site.account.withdrawals` (`/account/withdrawals`) *(while the [[apps-aftercare]] app is on; the customer's withdrawal requests, see [[storefront-withdrawal]])*
- **My payments** (Плащания) → `site.account.payments` — a paginated table of the payments on the customer's orders: Payment # (Плащане #), Amount (Сума), Date (Дата), Order # (Поръчка #) and Status (Статус); with none, "Нямате направени плащания". It lists payments only; saved cards are shown and removed at the checkout's payment step, under their payment method ([[checkout-step-payment]])
- **My files** (Файлове) → `site.account.files` (digital-download line items)
- **Pages** → `site.account.pages` *(only with the [[apps-membership]] app; paging, order and expired rows: [[private-page]])*
- **Favourites** → `site.account.wishlist` *(when the theme has the wishlist module)*
- **GDPR** → `site.account.gdpr` *(while the GDPR app is active)*
- Custom links (custom-integration-provided URLs, opened in a new tab)
- **Logout** → `site.auth.logout`, always last

Main column — "My details" form:

- Social connections row (with [[apps-google-connect]] installed): a linked Google account shows as a card with avatar, name and email and a disconnect link; otherwise a "Connect with Google" button.
- Email field. While a change awaits confirmation, the new address is shown and the current one sits in a tooltip.
- First name / last name, then the custom registration fields two per row, and Save.

## Storefront behaviour

- Saving with a changed email shows a banner asking the customer to check their inbox to confirm the new address.
- Logout link goes through `site.auth.logout` (not a confirm dialog) and tears down the customer session + cart — see [[customer-login]].
- "Confirm email" sub-route (`site.account.confirm.email`) re-sends the verification mail; the inline `confirm-email.tpl` partial in the details form renders the "your email needs confirmation" banner when applicable.

## JavaScript behaviour

- Details form: `cc-form-account-details js-form-submit-ajax`. The inline `<script>` block listens for `cc.ajax.success`:
  - If the JSON response contains `confirm`, that HTML is prepended to the form (`form.prepend(json.confirm)`).
  - Otherwise any existing `.js-email-confirmation` banner is removed.
  - On `submit`, the existing banner is cleared so the response can decide whether to re-render it.
- "Change password" lives on a separate route (`site.account.password`) rendered through `./account/change-password.tpl`. Fields: `password_old` (only when `$hasPassword`, i.e. social-only accounts that never set a local password skip the old-password challenge), `password`, `password_confirmation`. Form class: `cc-form-change-password js-form-submit-ajax`.

## Customisations available to the merchant

- Hide the billing-address menu item by turning on `checkout_hide_billing_address`.
- Add custom fields at **Customers → Custom fields** ([[customers-custom-fields]]) — they appear on both the register page and here on "My details".
- Custom sidebar links come from the customer's link-type custom fields (or a custom integration): the field's storefront name is the label and the link opens in a new tab.
- Install [[apps-google-connect]] to enable the Google "connect/disconnect" module.
- Install [[apps-gdpr-overview]] to expose the GDPR sub-screens (data export / forget-me requests).
- Install [[apps-membership]] to add the "Pages" tab for private content the customer has purchased.
- Localise all sidebar labels via `sf.account.act.*`, `sf.account.header.*`, `sf.global.act.logout`.

## Theme variations

- All themes share the same dashboard wrapper.
- **Redesigned account on Motivation (`knowledge-freedom`).** Opt-in per theme; other themes keep the earlier markup. Shortcut tiles with counts for orders, shipping addresses and favourites; a phone details card with an edit sheet (*Edit my details* / *Редактирай данните*); Empty lists show a calm panel with a way onward (*Browse the shop*, *Go to my orders*). The theme's variables supply the colours, so the store's own colours apply.
- Themes can re-style the sidebar via `cc-account-sidebar`, `cc-account-navigation`, `active` selectors.

## Known issues / by-design vs bug

- **By design**: the sidebar item for billing addresses disappears when `checkout_hide_billing_address` is on; existing billing addresses for that customer are still in the DB and still load on the checkout when needed.
- **By design**: Google is the only account a customer can connect or disconnect here.
- **By design**: the "Pages" tab is hidden unless the membership app is installed, even for merchants who sell digital pages.
- **Limitation**: there is no "delete account" / self-service deactivation button on the dashboard. Customers must file a GDPR forget-me request via [[apps-gdpr-requests]], which is an asynchronous flow.
- **Limitation**: the customer cannot change their currency or language directly from the dashboard — those are driven by the language/currency switchers in the header. (verify if any setting persists language per customer)

## Related

- [[storefront-architecture]]
- [[storefront-known-issues]]
- [[customer-login]]
- [[customer-register]]
- [[customer-addresses]]
- [[customer-orders]]
- [[customer-wallet]]
- [[customer-gift-cards]]
- [[apps-loyalty-customer-account]]
- [[storefront-notifications]]
- [[customers]]
- [[apps-google-connect]]
- [[apps-gdpr-overview]]
- [[apps-gdpr-requests]]
- [[apps-membership]]

## Open questions

- Is the "newsletter subscription" toggle anywhere on this page, or is it only on the GDPR sub-screen?
