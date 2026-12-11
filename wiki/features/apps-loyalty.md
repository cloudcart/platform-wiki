---
type: feature
nav_path: "Apps → Loyalty Program"
route_name: apps.loyalty.overview
route_path: /admin/apps/loyalty
aliases: ["Loyalty Program", "Loyalty program app", "Loyalty points", "Reward points", "Points programme", "Earn points on orders", "Points to wallet", "Cashback points", "Лоялна програма", "Лоялни точки", "Програма за лоялност", "Точки за покупки", "Бонус точки"]
tags: [apps, marketing, loyalty, points, wallet, customers, hub]
plan_gates: ["loyalty_plan", "loyalty_levels", "loyalty_campaigns"]
created: 2026-12-11
updated: 2026-12-11
source_count: 6
---

# Loyalty Program

## Purpose

The **Loyalty Program** app (`Лоялна програма`, app key `loyalty`) rewards returning customers with points. A registered customer earns points on every order. The points stay **pending** until the order's return period is over, then turn into **money in the customer's [[virtual-wallet|Virtual Wallet]]**, which the customer spends at checkout. There are no codes to copy: the money is already in the customer's wallet.

The app's own description: *"Reward returning customers with points that turn into money in their wallet."*

Two optional add-ons extend it:

- **Levels**: tiers such as Bronze, Silver and Gold. A higher level earns more points per order and can give a store-wide discount through a customer group.
- **Campaigns**: extra points for a limited time, either a multiplier on every order or on chosen products, or a bonus for larger orders.

The app is free to install. Earning points needs a monthly or yearly plan after a 14-day free trial; the add-ons are bought separately. See [[apps-loyalty-plans]].

This is a navigation hub. Each aspect has its own page.

## Where to find it

Sidebar → **Apps** → **Loyalty Program** (`/admin/apps/loyalty`). The app is in the Marketing category of the apps catalogue ([[apps]]).

A newly installed app opens on its **setup** (`/admin/apps/loyalty/setup`) until the setup is finished. After that the app has eight tabs:

| Tab | Path | Route name | Aspect |
|---|---|---|---|
| Overview | `/admin/apps/loyalty` | `apps.loyalty.overview` | The app's description and install card |
| Settings | `/admin/apps/loyalty/settings` | `apps.loyalty.settings` | [[apps-loyalty-points]] |
| Dashboard | `/admin/apps/loyalty/dashboard` | `apps.loyalty.dashboard` | [[apps-loyalty-dashboard-customers-log]] |
| Customers | `/admin/apps/loyalty/customers` | `apps.loyalty.customers` | [[apps-loyalty-dashboard-customers-log]] |
| Levels | `/admin/apps/loyalty/levels` | `apps.loyalty.levels` | [[apps-loyalty-levels]] |
| Campaigns | `/admin/apps/loyalty/campaigns` | `apps.loyalty.campaigns` | [[apps-loyalty-campaigns]] |
| Plan | `/admin/apps/loyalty/plan` | `apps.loyalty.subscription` | [[apps-loyalty-plans]] |
| Log | `/admin/apps/loyalty/log` | `apps.loyalty.log` | [[apps-loyalty-dashboard-customers-log]] |

Before the setup is finished only **Overview**, **Settings** (which leads back to the setup) and **Plan** are shown.

## Sub-pages (in this cluster)

- [[apps-loyalty-setup]] — the four-step setup (Points, Levels, History, Activate) that switches the program on.
- [[apps-loyalty-points]] — the Settings tab: points per euro, point value, minimum order, when points are confirmed, payout threshold, wallet-money expiry, and how one order's points are worked out.
- [[apps-loyalty-levels]] — the Levels add-on: thresholds, points multiplier, discount through a customer group, the level period and past orders.
- [[apps-loyalty-campaigns]] — the Campaigns add-on: the three campaign types, dates, status and how campaigns combine.
- [[apps-loyalty-dashboard-customers-log]] — the Dashboard figures, the Customers table with history and manual adjustment, the Log, and the CSV exports.
- [[apps-loyalty-plans]] — the Plan tab: Basic and Growth by monthly orders, the add-ons, the 14-day trial and what happens without a plan.
- [[apps-loyalty-customer-account]] — what the shopper sees at **My account → Loyalty program** (`/account/loyalty`) and the `Customer.loyalty` field of the Storefront API.

## What the merchant can do here

- Set up and start the program: the earning rate, the value of the points and the return period ([[apps-loyalty-setup]]).
- Change the terms later; a change applies to new orders only ([[apps-loyalty-points]]).
- Create levels with more points and a discount for the best customers ([[apps-loyalty-levels]]).
- Run time-limited campaigns with extra points ([[apps-loyalty-campaigns]]).
- Follow the program on the Dashboard, look up a customer's points and award or take away points by hand ([[apps-loyalty-dashboard-customers-log]]).
- Buy a plan and the add-ons ([[apps-loyalty-plans]]).
- Switch the program off and on again with the app's on/off switch in the header.

## Settings & fields

Every field is on its aspect page: the earning and confirmation terms on [[apps-loyalty-points]], the level fields on [[apps-loyalty-levels]], the campaign form on [[apps-loyalty-campaigns]].

The lifecycle of one order's points:

| Step | What happens | Status on the Log tab |
|---|---|---|
| Order placed by a registered customer | Points are calculated and recorded | Pending |
| Order completed (or paid, if so chosen) | The return-period clock starts | Pending, "until <date>" |
| Return period over | The points are confirmed and their money is credited to the wallet | Credited |
| Order cancelled or refunded | Pending points are cancelled; money already credited is taken back as far as it is unspent | Cancelled |
| Merchant takes points away | Points and their unspent money are removed at once | Taken away |

## Business rules

- **Registered customers only.** Guests have no wallet, so their orders earn nothing (`Guest customers have no wallet, so they cannot receive points.`).
- **The setup switches the program on.** The on/off switch is hidden until the setup is finished, and switching on before that is refused with *"Finish the loyalty program setup first: it switches the app on."*
- **Orders placed before the program started earn no wallet money.** They can count towards a customer's level only ([[apps-loyalty-levels]]).
- **The wallet credit is approved at once.** Loyalty money lands in the wallet as a credit of type **Points** (`Точки`), with the text *"Loyalty points for order #… (… points)"*. It appears on the wallet's Transactions tab ([[virtual-wallet-transactions]]).
- **Switching the app off** stops new orders from earning points, pauses the crediting of pending points, turns the level discounts off and hides the customer's loyalty page. Switching it back on resumes all of them.
- **Uninstalling keeps everything.** The points, levels, campaigns and settings are kept, so a reinstall continues where the store left off, and the free trial does not start again.

## Related

- [[virtual-wallet]] — where loyalty money is held and spent.
- [[customer-wallet]] — the shopper's wallet page.
- [[customers-custom-groups]] — the customer groups that carry level discounts.
- [[marketing-discounts]] — where level discounts appear as store discounts.
- [[apps-aftercare]] — its withdrawal window becomes the default return period.
- [[order-status]] — the statuses that start the clock or cancel points.
- [[apps]] — the apps catalogue.

## Open questions

- None at present.
