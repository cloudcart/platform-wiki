---
type: feature
nav_path: "Apps → Loyalty Program → Setup"
route_name: apps.loyalty.setup
route_path: /admin/apps/loyalty/setup
aliases: ["Loyalty setup", "Loyalty setup wizard", "Activate loyalty program", "Start the loyalty program", "Finish setup", "Loyalty forecast", "Настройка на лоялната програма", "Активиране на лоялна програма"]
tags: [apps, loyalty, setup, onboarding, wizard]
plan_gates: ["loyalty_plan", "loyalty_levels"]
created: 2026-12-11
updated: 2026-12-11
source_count: 3
---

# Loyalty Program — setup and activation

## Purpose

The first-run setup of the [[apps-loyalty|Loyalty Program]]. In four steps the merchant sets how customers earn points and what the points are worth, optionally creates levels, decides whether past orders count for the levels, and starts the program. Finishing the setup is what switches the app on.

> Part of [[apps-loyalty]]. See the hub for the other aspects (settings, levels, campaigns, dashboard, plans, the customer's page).

## Where to find it

Sidebar → **Apps** → **Loyalty Program**. An installed app that was never set up opens here by itself (`/admin/apps/loyalty/setup`). Until the setup is finished, the app shows only the **Overview**, **Settings** (which leads back here) and **Plan** tabs; any other tab address sends the merchant back to the setup.

The current step is in the address as `?step=points`, `?step=levels`, `?step=history` or `?step=activate`.

## What the merchant can do here

- Fill in the four steps, moving on with **Next: <step>** and back with **Back: <step>**.
- Leave and come back later: each **Next** saves the step reached and everything entered, and the setup reopens on that step.
- Finish with **Finish setup** on the last step, which saves everything and starts the program.

A step can only be opened once it has been reached with **Next**, including from the address bar.

## Settings & fields

### Step 1 — Points

*"How customers earn points and what they are worth in the wallet."*

| Field | Default | Help text |
|---|---|---|
| **Points for every €1.00 spent** | 1 | "Most stores use 1 to 5." |
| **Minimum order** | 0 | "Orders below it earn no points. 0 = every order." |
| **The return period starts when the order is** | Completed (or paid and shipped) | Options: **Completed (or paid and shipped)**, **Paid**. "Points wait for the return period and drop out by themselves if the order is cancelled or returned." |
| **Return period (days)** | 14, or the [[apps-aftercare]] withdrawal window when that app is installed | "Use the same period as your returns policy. 0 = confirmed at once." |
| **Points** = **Are worth** | 100 = €1.00 | The value of points in wallet money. |
| **Turn into money every (points)** | 0 | "Once the customer has this many confirmed points, they go to the wallet as money. 0 = after every order." |
| **The credited money expires after (days)** | 0 | "0 = it never expires." |

Two cards help choose the values:

- **Example**: three tiles, **Order**, **Points earned** and **In the wallet**, for an order of €100, with the sentence *"An order of €100.00 earns … points, worth … in the wallet after the return period."*
- **Forecast for your store**: tiles **Customers**, **Revenue**, **Points**, **Points value**, worked out from the store's completed orders at the rate on screen. With the default level period this covers the last 12 months.

### Step 2 — Levels

*"Reward your best customers with more points and a lasting discount."*

The **Levels** card has an on/off switch. It starts with three suggested levels:

| Level | From (points) at 1 point per € | Points multiplier | Discount on every product |
|---|---|---|---|
| Bronze | 500 | 1 | 3% |
| Silver | 1,000 | 1 | 5% |
| Gold | 2,500 | 1 | 10% |

The suggested thresholds follow the points rate until the merchant edits a level. Each row has **Name**, **From (points)**, **Points multiplier**, **Discount on every product** and **Customer group** (**None**, **+ New group "Loyalty: <name>"**, or one of the store's groups). A hint under each row turns the threshold into money, for example *"= €500.00 spent → 3% off every product"*. **Add level** adds a row; up to 10 levels. Tiles above show **Customers**, **Revenue from completed orders** and **Completed orders**.

Without the Levels add-on (trial over and not bought) the switch is disabled and the card says *"Levels are an add-on. You can add them later from the Plan tab."* See [[apps-loyalty-levels]] for how levels behave.

### Step 3 — History

*"Give your existing customers a head start."*

- **Levels from past orders** switch (on by default): *"Your loyal customers do not start from zero: their completed orders so far give them points for their level. These points never turn into wallet money, so they cost the store nothing."*
- **Count orders since** date, placeholder **All past orders**: *"Older orders do not count. Leave it empty to count every past order."*
- Tiles **Customers with orders**, **Completed orders**, **Points for the level**, and the number of customers each level would get.
- The note: *"Only registered customers, only completed (or paid and shipped) orders, at the points rate from the first step. Runs once in the background after you start the program."*

### Step 4 — Activate

*"Check the terms and start. You can change them later on the Settings tab; a change applies to new orders only."* Tiles repeat the terms, and **What happens when you start** lists them as sentences, for example *"Registered customers earn 1 points for every €1.00 spent on products."* and *"Points are confirmed 14 days after the order is completed."*

## Business rules

- **Finishing switches the program on.** The settings, the levels (with their customer groups and discounts) and the program's start date are saved together, and the app becomes active. The merchant lands on the Dashboard.
- **Orders from then on earn points.** Orders placed before the start date never earn wallet money; they can only count for the level through the History step.
- **The past-orders import runs in the background** after the start and runs only once. Changing the choice later on the Settings tab imports them again ([[apps-loyalty-points]]).
- **Levels are created only with the Levels add-on**, bought or in the free trial ([[apps-loyalty-plans]]).
- **A field error sends the merchant back** to the step that holds the field.
- **The setup is shown only once.** After it is finished the setup address opens the Dashboard, and later changes are made on the Settings, Levels and Campaigns tabs.
- **No on/off switch before the setup.** The app's header switch appears only after the setup is finished.

## Related

- [[apps-loyalty]] — hub.
- [[apps-aftercare]] — source of the default return period.
- [[customers-custom-groups]] — groups a level can be linked to.

## Open questions

- None at present.
