---
type: feature
nav_path: "Apps → Loyalty Program → Settings"
route_name: apps.loyalty.settings
route_path: /admin/apps/loyalty/settings
aliases: ["Loyalty settings", "Points per euro", "Point value", "Points to money", "Return period for points", "Pending points", "Points confirmation", "Payout threshold", "Points expiry", "Loyalty money expiry", "Minimum order for points", "Earning and value", "Confirmation", "Лоялни точки", "Чакащи точки", "Потвърдени точки", "Стойност на точките", "Срок за връщане"]
tags: [apps, loyalty, points, settings, wallet, orders]
plan_gates: ["loyalty_plan"]
created: 2026-12-11
updated: 2026-12-11
source_count: 4
---

# Loyalty Program — points, confirmation and the Settings tab

## Purpose

How a customer earns points, when the points are confirmed, and how they become money in the customer's wallet. The terms are first chosen in the [[apps-loyalty-setup]] and changed afterwards on the **Settings** tab.

> Part of [[apps-loyalty]]. See the hub for the other aspects (setup, levels, campaigns, dashboard, plans, the customer's page).

## Where to find it

Sidebar → **Apps** → **Loyalty Program** → **Settings** tab (`/admin/apps/loyalty/settings`). The tab shows the settings only after the setup is finished; before that it leads to the setup.

## What the merchant can do here

- Change the earning rate, the value of the points and the minimum order.
- Choose when the return period starts and how long it is.
- Set a payout threshold and an expiry for the credited money.
- Choose which points set a customer's level and whether past orders count (the **Levels** box, see [[apps-loyalty-levels]]).
- Save with the save bar at the bottom, as on other app settings screens.

The same settings can be read and saved through the Admin GraphQL API with the `loyaltySettings` query and the `saveLoyaltySettings` mutation ([[admin-graphql-api]]).

## Settings & fields

### Earning and value

*"A change applies to new orders only."*

| Field | Setting key | Range | Default |
|---|---|---|---|
| **Points for every €1.00 spent** | `points_per_unit` | 0.01–1000 | 1 |
| **Minimum order** | `min_order_amount` | 0 or more, in the store currency | 0 = every order |
| **Points** = **Are worth** | `points_value_points` / `points_value_amount` | 1–1,000,000 points; at least 0.01 | 100 points = €1.00 |
| **Turn into money every (points)** | `convert_points` | 0–1,000,000 | 0 = after every order |

Under the value fields: *"An order of €100.00 earns … points, worth … in the wallet."*

### Confirmation

*"When the points turn into wallet money."*

| Field | Setting key | Values | Default |
|---|---|---|---|
| **The return period starts when the order is** | `confirm_trigger` | `completed` **Completed (or paid and shipped)**, `paid` **Paid** | `completed` |
| **Return period (days)** | `return_days` | 0–365 | 14, or the [[apps-aftercare]] withdrawal window |
| **The credited money expires after (days)** | `wallet_expiry_days` | 0–3650 | 0 = never |

### Levels

`level_period` (**The last 12 months** / **All time**), `import_history` and `history_since`. See [[apps-loyalty-levels]].

### Validation messages

`Field is required`, `Field must be a number`, `Field must be a integer`, `Field must be at least {min}`, `Field may not be greater than {max}`, `Field has an unsupported value`, `Pick a valid date`, `Pick today or an earlier day`.

## Business rules

### What an order earns

- **Registered customers only**, and only on goods orders; a wallet top-up earns nothing.
- **The base is the goods the customer keeps**: product lines after product and cart discounts, VAT included. **Shipping does not earn points.** Wallet top-up and gift-card lines are left out.
- **The part paid from the wallet earns nothing**, so spending loyalty money does not create more points.
- **Points = goods × points per €1 × level multiplier × campaign multiplier**, plus any order bonus from a campaign, **rounded down**. See [[apps-loyalty-levels]] and [[apps-loyalty-campaigns]].
- **Below the minimum order** (goods after discounts) the order earns nothing, campaign bonuses included.
- **The terms are fixed when the order is placed.** The rate, the value, the customer's level and the add-ons the store had then are kept for that order. A later settings change, or the customer reaching a new level, applies to later orders only.
- **Orders placed before the program started** earn no points.

### While the points are pending

- The points are recorded as **Pending** as soon as the order is placed, and the customer sees them on the account page ([[apps-loyalty-customer-account]]).
- An edit to the order or a partial return recalculates its pending points.
- **The return period starts once.** With **Completed (or paid and shipped)** it starts when the order first becomes `completed`; a store that never completes its orders gets a start when a paid order is fulfilled, from the delivery or dispatch date. With **Paid** it starts when the order first becomes `paid` (or `completed`). A later change of the return period does not move an order that is already counting down.
- **A move to a negative status cancels the points.** The negative statuses are `cancelled`, `voided`, `timeouted`, `failed`, `refunded`, `chargebacked` and `disputed`. Deleting the order also cancels them.

### Confirmation and payout

- **An hourly background run** confirms every pending entry whose return period is over and credits its money to the customer's wallet. Each order is checked once more before it is confirmed, so an order cancelled in the meantime is cancelled instead.
- **The money is worth** points × (value ÷ points), rounded down to the cent, at the value in force when the order was placed.
- **The wallet credit** has type **Points**, is approved at once, and reads *"Loyalty points for order #… (… points)"*. With an expiry set, it expires that many days after it is credited ([[virtual-wallet-expiry]]).
- **With a payout threshold**, confirmed points wait until the customer's waiting points reach it, and are then credited together as one wallet credit, *"Loyalty points (… points)"*. Lowering or removing the threshold pays out the points already waiting for it, in the background.
- **A cancellation after crediting** takes back only what is still unspent of that money; money the customer has already spent stays spent. Other wallet money (top-ups, refunds, gift cards) is never touched.
- **While the app is switched off**, pending points are not confirmed; they are confirmed on the first run after it is switched on again.

### Saving changes

- Changing **Orders placed before the program count for the level** or **Count orders since** imports the past orders again in the background and recalculates every level.
- Changing **The level counts the points of** recalculates every customer's level.
- Switching the app off or on turns the level discounts off or on with it.

## Related

- [[apps-loyalty]] — hub.
- [[virtual-wallet]] — where the money is credited.
- [[virtual-wallet-transactions]] — the wallet credits of type Points.
- [[virtual-wallet-checkout]] — how customers spend the money.
- [[order-status]] — the statuses that start the clock or cancel points.
- [[orders-returns-refunds]] — returns that lower or cancel points.

## Open questions

- None at present.
