---
type: feature
nav_path: "Apps → Loyalty Program → Plan"
route_name: apps.loyalty.subscription
route_path: /admin/apps/loyalty/plan
aliases: ["Loyalty plan", "Loyalty pricing", "Loyalty price", "Loyalty Basic", "Loyalty Growth", "Loyalty free trial", "Loyalty add-ons", "Individual plan", "Лоялна програма — план", "Лоялна програма — Basic", "Лоялна програма — Growth", "Нива на лоялност — месечно", "Кампании за лоялност — месечно"]
tags: [apps, loyalty, billing, plans, trial, add-on]
plan_gates: ["loyalty_plan", "loyalty_levels", "loyalty_campaigns"]
created: 2026-12-11
updated: 2026-12-11
source_count: 4
---

# Loyalty Program — plans, add-ons and the free trial

## Purpose

What the [[apps-loyalty|Loyalty Program]] costs and what happens when the store has no plan. Installing the app is free. Earning points needs a **base plan** chosen by the store's number of orders a month; **Levels** and **Campaigns** are separate add-ons. Every store gets a **14-day free trial with every feature**, starting on its first install of the app.

> Part of [[apps-loyalty]]. See the hub for the other aspects (setup, settings, levels, campaigns, dashboard, the customer's page).

## Where to find it

Sidebar → **Apps** → **Loyalty Program** → **Plan** tab (`/admin/apps/loyalty/plan`). The tab is open before the setup is finished too. During the trial, while no base plan is bought, a banner on every other tab, *"Free trial with every feature: {days} days left."*, links here with **See plans**.

## What the merchant can do here

- See the **Current plan** (**Free trial**, **None**, **Basic** or **Growth**), the store's **Orders per month** (*"Average of the last {months} months"*) and the **Plan for your store** (**Basic**, **Growth** or **Individual**, with *"Basic: up to 500 orders a month. Growth: up to 2,000. Above that: an individual plan."*).
- **Buy** Basic or Growth, monthly or yearly (yearly is preselected).
- **Buy** the **Loyalty levels** and **Loyalty campaigns** add-ons; a bought add-on shows **Active**.
- Contact CloudCart for an individual plan (**Contact us**).

## Settings & fields

### Base plans

| Plan | For stores with | Monthly | Yearly |
|---|---|---|---|
| **Basic** | up to 500 orders a month | €19 | €190 |
| **Growth** | up to 2,000 orders a month | €49 | €490 |
| **Individual** | more than 2,000 orders a month | agreed with CloudCart | agreed with CloudCart |

*"Yearly payment of the plan: 190 € and 490 €, that is 10 monthly payments instead of 12. Above 2,000 orders a month the price is agreed individually."*

### Add-ons

| Add-on | What it gives | Price |
|---|---|---|
| **Loyalty levels** | "Customer levels by the points collected, each with its own discount." ([[apps-loyalty-levels]]) | €15 a month |
| **Loyalty campaigns** | "Double points on selected products, a bonus above a set amount and double points for a period." ([[apps-loyalty-campaigns]]) | €15 a month |

The add-ons cost the same with either base plan, are bought separately and are monthly only. During the trial each add-on card adds *"Included in the trial for {days} more days; buy it to keep it afterwards."*

## Business rules

### Which plan fits the store

- **Orders per month** is the average over the last 12 months, counting every order except those in a negative status (cancelled, refunded and the like). An average rather than the busiest month, so a seasonal peak does not push a store into the dearer plan. A store with less than a year of orders is averaged over the months since its first order. The figure is refreshed once a day.
- **Basic** can be bought only while the average is 500 or less. Otherwise the card is replaced by *"Basic is for stores with up to 500 orders a month. Your store averages {average}, so the program runs on Growth."* A refused purchase says *"Your store averages … orders a month over the last 12 months, more than the 500 the Basic plan covers. Choose the Growth plan."*
- **Above 2,000** an **Individual plan** card replaces the purchase: *"Your store averages {average} orders a month, more than the 2,000 that Growth covers. For stores this size the price is agreed individually — contact us and we will set the program up for you."* **Contact us** opens the booking of a meeting with the store's account manager. The checkout refuses a Basic or Growth purchase for such a store with *"Your store averages … orders a month over the last 12 months, more than the 2000 the Growth plan covers. Stores this size get an individual plan — contact CloudCart."*
- **Buying Growth replaces Basic**; the store is not billed for both.
- **A monthly check** (on the 2nd of the month) sends an admin notification to a store on Basic whose average has passed 500: *"Loyalty Program: your store averages … orders a month over the last 12 months — more than the Basic plan covers. Switch to Growth from the app's Subscription tab."* Nothing is switched or charged automatically. See [[admin-notification]].

### The free trial

- **14 days, from the first install**, covering the base plan and both add-ons.
- **Once per store.** Uninstalling and installing again does not restart it.
- The add-ons can be bought during the trial, so they carry on without a gap when it ends.

### Without a plan

- **After the trial with no base plan**, a warning stands on every tab: *"The free trial has ended. Customers no longer earn new points until you choose a plan. Points already earned are still credited to their wallets."*, with **Choose a plan**. The Plan tab shows *"Customers do not earn new points."*
- New orders earn no points; points already pending keep counting down and are credited as usual.
- **Without the Levels add-on** the levels are kept but give no multiplier, the level discounts are switched off and customers do not see levels. **Without the Campaigns add-on** the campaigns are kept but add no points. Buying the add-on turns them back on.
- An add-on that is not active refuses changes with *"This add-on is not active. Buy it from the Subscription tab."*

## Related

- [[apps-loyalty]] — hub.
- [[plan-vs-feature-pack]] — how app plans and add-ons are bought as plan feature packs.
- [[admin-notification]] — where the outgrown-plan notice appears.

## Open questions

- None at present.
