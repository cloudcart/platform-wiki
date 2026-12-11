---
type: feature
nav_path: "Apps → Google Login"
route_name: apps.google_connect.settings
route_path: /admin/apps/google_connect
aliases: ["Google Login", "Google Connect", "Sign in with Google", "Login with Google", "Customer Google login", "Social login Google", "google_connect", "Вход с Google", "Влез с Google", "Регистрирай се с Google", "Google Login приложение"]
tags: [apps, google, authentication, customer, social-login]
plan_gates: ["google_login"]
created: 2026-05-22
updated: 2026-12-11
source_count: 5
---
# Google Login (app key `google_connect`)

## Purpose

**Google Login** lets the store's customers sign in and register with their Google account, instead of typing an e-mail and password. Its install text: *"With this application you will enable your customers to login with their social account. This will speedup the process of finalizing the orders even more"* (bg: *"С това приложение вашите потребители и клиенти ще могат много по-бързо и лесно да се регистрират и финализират поръчките си."*).

The app's key is `google_connect`, and older pages called it "Google Connect". It is not the connection that the merchant's own Google apps use: [[apps-google-sheets]], [[apps-google-shopping]] and the other Google integrations each connect their own Google account from their own Settings tab, whether or not this app is installed.

## Where to find it

Sidebar → Apps → **Google Login** (`/admin/apps/google_connect`). The page installs and uninstalls the app; it has no settings.

## What the merchant can do here

- Install the app, which turns on sign-in with Google for the store's customers.
- Uninstall it, which removes the Google button. Customer accounts made through Google stay, with their orders and data.

### What the merchant CANNOT do here

- Use their own Google sign-in client or brand on Google's consent screen. The sign-in runs through CloudCart's Google client.

## Settings & fields

None. The page shows the app's name, description and the install or uninstall button.

## Business rules

### Where customers see it

- **Classic storefront** — the sign-in page ([[customer-login]]) shows a Google button while the app is installed, without theme edits: **Login with Google** (bg: **Влез с Google**), and **Register with Google** (bg: **Регистрирай се с Google**) where the theme offers registration. It opens `/auth/login/oauth/google` (route `site.auth.login.social`), which goes through CloudCart's sign-in service to Google and back to the store.
- **Nitrogen storefront** — `Shop.googleSignIn` gives the storefront the client id for Google's own sign-in prompt, and `customerSignInWithGoogle` signs the customer in. The prompt shows only on a storefront domain that CloudCart's Google client lists. See [[headless-sign-in-methods]].
- **The account page** — a signed-in customer can connect or disconnect Google there ([[customer-account]]).

### Which customer a Google account signs in

1. The customer that this Google account is already connected to in this store.
2. Otherwise, the customer with the same e-mail. A guest's record with that e-mail (left by a guest order) becomes a registered account, and the Google account is connected to it.
3. Otherwise, nobody is signed in yet: the store's registration form opens with the name and e-mail from Google, and the customer completes it. On a Nitrogen storefront the storefront shows its own registration ([[headless-sign-in-methods]]).

After a sign-in on the classic storefront, a customer with products in the cart goes on to the checkout.

### A store that keeps no accounts

A store set to take guests only (**Customer profiles** on [[settings-cart-accounts-registration]]) offers no Google sign-in on a Nitrogen storefront, as it keeps no customer accounts.

### Plan

The app is gated by the plan feature `google_login`; which plans include it is on cloudcart.com/pricing.

### Permission

Installing and uninstalling need the **Apps** permission ([[settings-staff]]).

## Related

- [[apps]] — App Store.
- [[customer-login]] — the classic sign-in page and its Google button.
- [[customer-register]] — registration, also after sign-in with Google.
- [[customer-account]] — connecting and disconnecting Google on the account page.
- [[headless-sign-in-methods]] — sign-in with Google on a Nitrogen storefront.
- [[settings-cart-accounts-registration]] — guests, registered customers or both.
- [[apps-google-sheets]] — connects its own Google account (not through this app).
- [[apps-google-shopping]] — connects its own Google account (not through this app).

## Open questions

- How a merchant gets a Nitrogen storefront's domain added to CloudCart's Google client, so the prompt shows there.
