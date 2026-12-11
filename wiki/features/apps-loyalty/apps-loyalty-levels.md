---
type: feature
nav_path: "Apps → Loyalty Program → Levels"
route_name: apps.loyalty.levels
route_path: /admin/apps/loyalty/levels
aliases: ["Loyalty levels", "Loyalty tiers", "Bronze Silver Gold", "VIP levels", "Points multiplier", "Level discount", "Level period", "Levels from past orders", "Нива на лоялност", "Лоялна програма — нива", "Нива", "Твоето ниво"]
tags: [apps, loyalty, levels, customer-groups, discounts, add-on]
plan_gates: ["loyalty_levels"]
created: 2026-12-11
updated: 2026-12-11
source_count: 4
---

# Loyalty Program — levels

## Purpose

**Levels** are an add-on to the [[apps-loyalty|Loyalty Program]]: tiers such as Bronze, Silver and Gold that a customer reaches by the points collected. A higher level earns more points on every order, and a level linked to a customer group can give a store-wide discount. Customers see their level and the way to the next one in their account.

> Part of [[apps-loyalty]]. See the hub for the other aspects (setup, settings, campaigns, dashboard, plans, the customer's page).

## Where to find it

Sidebar → **Apps** → **Loyalty Program** → **Levels** tab (`/admin/apps/loyalty/levels`). The first levels can also be created in step 2 of the [[apps-loyalty-setup]]. Which points count, and whether past orders count, are in the **Levels** box of the **Settings** tab.

## What the merchant can do here

- **Add level**, **Edit** and delete levels.
- Link a level to a customer group and give it a discount.
- Choose whether the level counts the last 12 months or all time.
- Let orders placed before the program count for the level.

The intro text: *"A customer reaches a level by the points credited to them in total (and the points for orders before the program, when they were imported), and earns more points on every order at a higher level. A level linked to a customer group moves its customers into the group, with the group's discount. Customers see their level and how far the next one is in their account."*

## Settings & fields

### The level table

Columns: **Level**, **From (points credited)**, **Points multiplier**, **Discount**, **Customer group**, **Customers** (customers on the level now), and the **Edit** action.

### The level form (New level / Edit level)

| Field | Rule | Help text |
|---|---|---|
| **Name** | Required, up to 64 characters | e.g. Gold |
| **From (points credited)** | 0–100,000,000 | "Points the customer has had credited in total. 0 = every customer." |
| **Points multiplier** | 1–10 | "1.25 = 25% more points on every order." |
| **Customer group** | **None**, **+ New group "Loyalty: <name>"**, or one of the store's groups (not Guests) | "The level's customers move into this group, so its prices and discounts apply to them. Customers you placed in another group yourself stay there." |
| **Discount on every product** | 0–90% | "Applies to the whole cart, like any customer-group discount. 0 = no discount." With no group chosen: "A discount needs a group: the app makes one for the level." |
| **Badge colour** | A hex colour | Used for the level's badge. |

### The Levels box on the Settings tab

*"Which points a customer's level is set by."*

| Field | Setting key | Values |
|---|---|---|
| **The level counts the points of** | `level_period` | `year` **The last 12 months** (default), `all` **All time** |
| **Orders placed before the program count for the level** | `import_history` | On / off |
| **Count orders since** | `history_since` | A date, today or earlier; empty = **All past orders** |

*"With the last 12 months, a customer has to keep their level up: points older than a year stop counting and the level can drop. With all time, a level once reached is kept. Orders placed before the program can count for the level too; they never turn into wallet money."*

## Business rules

- **A customer is on the highest level whose threshold they have reached.** The level points are the confirmed points of the level period: points from orders, points the merchant awarded or took away, and imported past orders. Pending points do not count.
- **With the 12-month period** the levels are recalculated every day, so a customer can drop a level as old points age out.
- **The multiplier applies to new orders.** The level a customer had when the order was placed is used for that order; reaching a higher level does not change points already pending.
- **Past orders count for the level only.** Each completed (or paid and shipped) past order of a registered customer gives points at the store's current rate, without multiplier or campaigns, dated when the order was placed. They never become wallet money. Changing the choice or the date imports them again in the background.
- **Customer groups.** A customer is moved into the level's group only when they are in the store's default group or in another level's group. A customer the merchant placed in a group of their own (wholesale, staff…) stays there. A customer who falls below every grouped level goes back to the default group.
- **The level discount** is a store-wide percent discount for the level's group, created by the app and named like `Loyalty: Gold −10%`. It appears among the store's discounts ([[marketing-discounts]]) and works like any customer-group discount.
- **A group the app made** (`Loyalty: <level>`) is renamed with the level and deleted when no level uses it any more. A group of the merchant's own is never deleted; only the customers the app moved in go back.
- **Deleting a level** asks *"Delete this level? Its customers move to the level below."* Its app-made group and discount are removed.
- **Changing a threshold** moves customers between levels and groups straight away.
- **Without the add-on** (trial over and not bought) a buy card *"Loyalty levels"* sits at the top: *"Your levels are kept, but they no longer raise the points of new orders and customers do not see them."* The level discounts are switched off, nobody is moved into a level group, the customers on a level are moved out of its group back to the store's default group (at the latest by the daily sync), and **Add level** is disabled. Buying the add-on turns everything back on ([[apps-loyalty-plans]]).

## Related

- [[apps-loyalty]] — hub.
- [[customers-custom-groups]] — the customer groups a level uses.
- [[customer-group]] — the customer-group entity.
- [[marketing-discounts]] — where the level discount is listed.
- [[apps-loyalty-customer-account]] — the level as the customer sees it.

## Open questions

- None at present.
