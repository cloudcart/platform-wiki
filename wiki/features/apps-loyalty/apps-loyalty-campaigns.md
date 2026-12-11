---
type: feature
nav_path: "Apps → Loyalty Program → Campaigns"
route_name: apps.loyalty.campaigns
route_path: /admin/apps/loyalty/campaigns
aliases: ["Loyalty campaigns", "Double points", "Double points weekend", "Points multiplier campaign", "Extra points on products", "Bonus points for larger orders", "Order bonus points", "Кампании за лоялност", "Лоялна програма — кампании", "Двойни точки", "Бонус точки"]
tags: [apps, loyalty, campaigns, promotions, add-on]
plan_gates: ["loyalty_campaigns"]
created: 2026-12-11
updated: 2026-12-11
source_count: 3
---

# Loyalty Program — campaigns

## Purpose

**Campaigns** are an add-on to the [[apps-loyalty|Loyalty Program]]: extra points for a limited time. The intro text: *"Extra points for a limited time: more points on every order or on selected products, or a bonus for larger orders. A campaign applies to the orders placed while it runs."*

> Part of [[apps-loyalty]]. See the hub for the other aspects (setup, settings, levels, dashboard, plans, the customer's page).

## Where to find it

Sidebar → **Apps** → **Loyalty Program** → **Campaigns** tab (`/admin/apps/loyalty/campaigns`).

## What the merchant can do here

- **Add campaign**: a chooser opens with two cards. **Ready-made campaigns** (*"Proven campaigns with the settings filled in."*) currently shows *"Ready-made campaigns are coming soon"*. **Your own campaign** (*"Choose the type and set it up yourself."*) offers the three types below.
- **Edit** a campaign, pause it with its **Active** switch, or delete it.
- See every campaign with its points, dates and status.

## Settings & fields

### The three campaign types

| Type (form label) | Chooser text | What it gives |
|---|---|---|
| **More points on every order** | "For example double points for a weekend or a holiday." | A **Points multiplier** on every order placed while it runs |
| **More points on selected products** | "Extra points for chosen products or categories." | A **Points multiplier** on the chosen **Products** and **Categories** only |
| **Bonus points for larger orders** | "A fixed bonus for orders above an amount." | A fixed number of **Bonus points** for orders **For orders from** an amount |

### The campaign form (New campaign / Edit campaign)

| Field | Rule | Help text |
|---|---|---|
| **Name** | Required, up to 128 characters | e.g. Double points weekend |
| **Type** | One of the three types | |
| **Points multiplier** | 1.01–10 (multiplier types) | "2 = double points. When several campaigns cover a product, the highest multiplier applies." |
| **Products** / **Categories** | At least one of the two (product type) | Error: `Choose at least one product or category` |
| **Bonus points** | 1–1,000,000 (bonus type) | |
| **For orders from** | 0 or more (bonus type) | "The value of the products after discounts." |
| **Where it applies** | **Web store and mobile app** (default), **Web store only**, **Mobile app only** | Where the campaign's points are earned |
| **Starts** / **Ends** | Both required, date and time | Error: `The end must be after the start` |
| **Active** | On / off | "A campaign applies to the orders placed while it runs." |

### The campaign table

Columns: **Campaign**, **Points** (for example *"×2 on every order"*, *"×3 · Shoes, Bags"* or *"+500 points from €100.00"*), **Where it applies** (**Everywhere**, **Web store**, **Mobile app**), **Period**, **Status**, and the **Edit** action.

| Status | Meaning |
|---|---|
| **Running** | Active, and now is between Starts and Ends |
| **Scheduled** | Active, starts later |
| **Ended** | Active, Ends has passed |
| **Paused** | The **Active** switch is off |

## Business rules

- **The order's date decides.** A campaign counts for an order placed while it is running (active, between Starts and Ends). A campaign added later does not change orders already placed.
- **Multipliers do not add up.** For each product line the highest multiplier among the running every-order and product campaigns that cover it applies. A level multiplier is applied on top ([[apps-loyalty-levels]]).
- **Product campaigns** cover a line when its product is one of the chosen products, or when the product's category is one of the chosen categories.
- **Order bonuses add up.** Every running bonus campaign whose amount the order's goods reach adds its bonus points. Bonus points are not multiplied.
- **The store's minimum order still applies.** An order below it earns nothing, bonuses included ([[apps-loyalty-points]]).
- **Which campaigns gave points** shows in the Log's source column and in the **Campaigns** column of the Log export, and the Log can be filtered by campaign ([[apps-loyalty-dashboard-customers-log]]).
- **Deleting** asks *"Delete this campaign? Points already earned with it stay."*
- **Without the add-on** (trial over and not bought) a buy card *"Loyalty campaigns"* sits at the top: *"Your campaigns are kept, but they no longer add points to new orders."* Buying it turns them back on ([[apps-loyalty-plans]]).

## Related

- [[apps-loyalty]] — hub.
- [[marketing-discounts]] — price discounts, a different tool from extra points.

## Open questions

- None at present.
