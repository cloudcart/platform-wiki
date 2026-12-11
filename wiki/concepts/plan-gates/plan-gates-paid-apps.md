---
type: concept
nav_path: "Concept → Plan gates → Paid apps: install, trial and unpaid"
aliases: ["Paid app entitlement", "Paid app not paid", "Installed but unpaid app", "App needs payment", "App subscription expired", "App uninstalled because it needs payment", "is a paid application. Buy it or start its free trial before installing it", "Payment Required app", "402 paid app", "App trial once per store", "Платено приложение", "Неплатено приложение", "Приложението беше дейнсталирано поради неплатени задължения", "Изтекъл абонамент за приложение", "Пробен период на приложение"]
tags: [billing, plans, gating, apps, concepts, trial]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 3
---

> Part of [[plan-gates]]. See the hub for the other aspects (restriction shapes, enforcement points, LTA contracts, trial / catalogs, feature naming).

# Plan gates — paid apps: install, trial and what happens when unpaid

## Definition

A **paid app** (one with a price in the App Store) can be installed and used by a store **only while the store has a paid subscription for it, or a running free trial**. A free app is always allowed. The same rule is checked everywhere the app can be reached: the admin, the admin GraphQL API, the JSON-API v2 (REST), the storefront (classic themes and Nitrogen storefronts) and the periodic clean-up. It replaced separate checks that each path used to make on its own, so a store can no longer end up running a paid app it does not pay for.

What counts as **paid**: any subscription to the app that is not **Expired** or **Cancelled** (in practice **Active**, a running trial included, or **Past due** while the renewal charge is retried), plus a **Cancelled** one whose already-paid period has not ended yet. An Expired subscription, a Cancelled one past its paid period, or none at all does not count.

## Scope

Covers paid apps from the [[apps]] catalog and their trial. Free apps that depend on a plan feature (product options, bundles, Google login and similar) follow the plan instead: their install is refused while the plan leaves the feature out, and they are never uninstalled by the clean-up below. They come back to life as soon as the plan includes the feature again.

Not covered: the store's own plan subscription and the admin lock-out when it is unpaid ([[expired-subscription]]); per-feature limits and packs ([[plan-gates-enforcement-points]], [[plan-features]]).

## Contrasts

- **Unpaid app vs. expired plan**: an unpaid app only switches that app off; the rest of the admin keeps working. An unpaid **plan** subscription locks the whole admin behind [[expired-subscription]].
- **Unpaid vs. switched off**: an app the merchant disabled is still installed and paid; an unpaid app is hidden from the storefront at once and is uninstalled by the clean-up within about 12 hours.
- **Paid app vs. plan-gated free app**: a paid app is decided by its own subscription; a free app gated by the plan is decided by the plan's features.

## Where it applies

### Installing

- The app card shows the price with **Start N days trial** (only when the app has a trial and the store never subscribed to it before) and **Buy** ([[apps]]). After a trial or a purchase the app installs itself.
- An install attempt without a paid or trial subscription is refused on every path with *"{App} is a paid application. Buy it or start its free trial before installing it."* (HTTP 402). Through the admin GraphQL API the trial can be started without the checkout page, and it needs the store's **invoice details** and a **payment method** in Billing, because the trial turns into a paid subscription on its billing date.
- **The free trial is once per store and app.** A store that ever had a subscription to the app (trial or paid, active or not) cannot start its trial again; it buys the app.

### When the subscription lapses

1. **At once**, the app is treated as not installed on the storefront: classic theme pages, Nitrogen storefronts and the storefront scripts the platform generates stop showing it (e.g. the GDPR cookie bar disappears, [[apps-gdpr-settings]]). In the admin the app still reads as installed, so its card can offer to pay and to uninstall it.
2. **Its admin screens and calls** answer HTTP 402: the card shows the price and **Buy** again.
3. **The JSON-API v2** answers **402 Payment Required** on the app's own resources (*"… is a paid app without an active subscription"*), see [[json-api-v2]].
4. **Within about 12 hours** the unpaid-apps clean-up marks the app **not installed** and posts an Important admin alert: *"The application "{name}" was uninstalled because it needs payment"* / *"Приложението "{name}" беше дейнсталирано поради неплатени задължения"*. Nothing else is deleted.

A successful **Renew** of the app's subscription in [[subscriptions]] makes it show up again straight away. If the clean-up has already run, the Renew installs the app again by itself, with its earlier settings; an app that has its own on/off switch comes back switched off. Buying the app again from its card works the same way.

### Page-builder modules of paid apps

The **Lookbook** and **Video Slider** blocks need their app's subscription. Without it such a block cannot be added to a page or theme, a page-builder design that contains one cannot be saved, and the storefront does not render the block while the app is unpaid ([[apps-video-slider-widget]]).

## Related

- [[plan-gates]] — hub.
- [[plan-gates-enforcement-points]] — the plan-feature checks, the same on every path.
- [[apps]] — the App Store: Buy, Start trial, Install, Uninstall.
- [[plan-apps]] — the plan's Apps tab with **Get app** / **Cancel**.
- [[subscriptions]] — renewing or cancelling an app subscription.
- [[json-api-v2]] — the 402 answers of the REST API.
- [[expired-subscription]] — the different, whole-admin lock for an unpaid plan.

## Open Questions

- Which apps are paid, at what price and with how many trial days: an app counts as paid when its App Store catalog entry has a price above zero, and its trial length is the trial days on that entry. Both are catalog data in the production database, not in the code; per app, the App Store card (price, **Start N days trial**) or the billing catalog shows them.
