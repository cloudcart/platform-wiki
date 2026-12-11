---
type: feature
nav_path: "Apps"
route_name: apps.all
route_path: /admin/apps/:all?, /admin/apps
aliases: ["App Store layout", "Install app", "Uninstall app", "Start trial app", "Buy app", "Request app", "Required apps"]
tags: [apps, install, uninstall, billing]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 2
---

> Part of [[apps]]. What the Apps screen shows from top to bottom, and how every app card's install / uninstall button works: prerequisites, paid apps and trials, request-only apps, and uninstall.

# Apps — catalog layout and install / uninstall flow

## Purpose

Describes the sections of the Apps listing screen and the install / uninstall flow every app card shares.

## Where to find it

Top-level sidebar entry **Apps** (`/admin/apps`) → any app card.

## What the merchant can do here

- Install a free or already-paid app with one **Install** button.
- Install each required app first when the app declares prerequisites.
- Start a free trial or **Buy** a paid app.
- **Request** an app that cannot be installed directly.
- **Uninstall** an installed app.

## Settings & fields

Not applicable — the cards have no settings of their own; per-app settings live on each app's Settings sub-page.

## Layout of the hub page

The page is rendered by `AppsList.vue` and has three main sections, top-to-bottom:

| Section | What it shows |
|---|---|
| **Breadcrumbs** | `Apps → My apps` (when on the My-apps tab) or just `Apps` (when on `All apps`). |
| **Featured** | Hero swiper with the merchant's curated featured apps. |
| **Searchbar + category filter** | Free-text search input + multi-select category picker. Includes a "Recommended" pseudo-category. |
| **Two tabs** | "My apps" (only installed) vs "All apps for &lt;Country&gt;" (everything filtered to the merchant's country). The "All apps" tab additionally shows the country flag from the store's country code. |
| **App grid** | Cards with logo, name, install/uninstall button, and category. A free app that is not installed shows its badge text (for example a short offer line) or, without one, **Install**; a paid one shows its price. The **Featured** row follows the same rule; an app's intro page still falls back to **Free**. |
| **Empty state** | a not-found error when search/filter yields zero matches; the query is also reported via Sentry for analytics. |

## Install / Uninstall sub-flow (per app card)

Every app card uses the same install / uninstall flow rendered by `Install.vue`:

1. **Required-apps gate** — when the app declares `required_apps`, the platform shows a "You're almost set!" card BEFORE the install button: the merchant must install each prerequisite first. Each row shows the dependency's name + an **Install App** button or "installed" label.
2. **Paid apps** — for `is_paid && !paid` apps the card shows the monthly / annual price + VAT note. Two side-by-side buttons: **Start N days trial** (only when the app has a trial and the store never subscribed to it: a trial is once per store and app) and **Buy**. Both emit a `buy` event that opens the billing flow. A paid app cannot be installed any other way without a paid or trial subscription (*"{App} is a paid application. Buy it or start its free trial before installing it."*); an installed app whose subscription lapses shows **Buy** again and is uninstalled within about 12 hours, see [[plan-gates-paid-apps]].
3. **Free / already-paid apps** — single **Install** button. While the install POST is in flight, the button shows a spinner and is disabled.
4. **Install endpoint** — `POST` to `app.urls.install` (or fallback `/admin/api/<key>/install`). Success path: toast *"This application has been installed"* → set `is_installed = true` → call `goToSettings` → navigate to `apps.<key>.overview` (when the app isn't installed yet) or `apps.<key>.settings`.
5. **Request-app flow** — for apps with `request_app = true` (typically deprecated / unavailable ones), the install button is replaced by **Request**. Submits to `app.urls.request_app_url`. Success toast: *"Request submitted successfully. You will be contacted by a representative soon."* Error toast: *"You have already requested the app."* (or the response's error message).
6. **Uninstall** — for installed paid apps the card shows a red **Uninstall** button. Confirmation is NOT a modal — the click immediately fires `DELETE /admin/api/core/applications/{key}`. Success toast: *"This application has been removed successfully"*. If the response contains a `redirect`, the loader stays on and the router redirects.

After install/uninstall the navigation sidebar is updated via `$updateNavigationInstallUninstallApp` so the menu entry appears or disappears immediately. Sentry events are also fired (`installApp`).

## Business rules

- A paid app installs only with a paid or trial subscription, and the trial is once per store and app (step 2 above; [[plan-gates-paid-apps]]).
- Uninstall has no confirmation modal (step 6 above).
- **Uninstalling a paid app cancels its subscription**, so it does not renew (Let's Encrypt and every other paid app alike). The app stays paid until the end of the period already paid for; installing it again within that period turns the same subscription back on. See [[plan-gates-paid-apps]].

## Through the Admin GraphQL API

The same install flow is open to the [[admin-graphql-api]] (a connected AI agent, the CLI, the merchant's scripts): `installApplication`, `uninstallApplication`, `activateApplication`, `deactivateApplication` and `startApplicationTrial`, each by the app's key, and the `application` / `applications` queries. They need the staff **Apps** permission, or a token with the `settings` scope ([[admin-graphql-api-permissions-scopes]]). The same rules hold as on the card: the plan must include the app, and a paid app installs only with a paid or trial subscription; otherwise the result names the app as paid and installs nothing. An app's own settings are separate operations that only some apps offer.

## Related

- [[apps]] — the Apps hub and the full list of app pages.
- [[plan-gates-paid-apps]] — paid apps, trials and lapsed subscriptions.
- [[settings-staff]] — the **Apps** permission a moderator needs to install or uninstall.

## Open questions

(none)
