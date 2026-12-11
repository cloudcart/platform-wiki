---
type: feature
nav_path: "Storefront → My account → Loyalty program"
route_name: site.account.loyalty
route_path: /account/loyalty
aliases: ["My account loyalty", "Loyalty program page", "Customer loyalty page", "Where does the customer see points", "Points balance", "Customer.loyalty", "CustomerLoyalty", "LoyaltyLevel", "LoyaltyActivity", "Лоялна програма", "Твоите лоялни точки", "Чакащи точки", "Баланс в портфейла", "Твоето ниво", "Нивата и какво получаваш"]
tags: [apps, loyalty, storefront, customer-account, storefront-api, graphql]
plan_gates: ["loyalty_plan"]
created: 2026-12-11
updated: 2026-12-11
source_count: 4
---

# Loyalty Program — what the customer sees

## Purpose

The shopper's side of the [[apps-loyalty|Loyalty Program]]: the **Loyalty program** page in the customer's account, with their points, pending points, wallet balance, level and activity, and the same data in the Storefront API for headless storefronts.

> Part of [[apps-loyalty]]. See the hub for the other aspects (setup, settings, levels, campaigns, dashboard, plans).

## Where to find it

On the storefront: **My account** → **Loyalty program** (`Лоялна програма`), at `/account/loyalty`, route `site.account.loyalty`. The link sits in the account menu right after the wallet and gift cards ([[customer-account]]). The page needs a signed-in customer.

There is no admin screen for it; the merchant changes what it shows through the app's settings ([[apps-loyalty-points]]) and levels ([[apps-loyalty-levels]]).

## What the merchant can do here

Nothing is set on this page itself. What it shows follows the app:

- The earning rate, point value and return period from the **Settings** tab.
- The levels, their colours, multipliers and discounts from the **Levels** tab.
- The **Reason** the merchant typed when adjusting points ([[apps-loyalty-dashboard-customers-log]]).

## Settings & fields

### The page, top to bottom

| Block | English | Bulgarian |
|---|---|---|
| Heading | Loyalty program | Лоялна програма |
| Card | **Points**, "Confirmed points, all time" | **Точки**, "Потвърдени точки общо" |
| Card | **Pending points**, "Worth €… once confirmed" | **Чакащи точки**, "Ще получиш …, след като бъдат потвърдени" |
| Card | **Wallet balance**, link **Open wallet** | **Баланс в портфейла**, **Към портфейла** |
| Level | **Your level** (or **No level yet**), **Your discount:** …% | **Твоето ниво** (**Все още нямаш ниво**), **Твоята отстъпка:** |
| Progress | "Shop for €… more to reach Gold." or "… more points to reach Gold"; on the top level "You are on the highest level." | "Пазарувай за още …, за да стигнеш ниво …" / "Ти си на най-високото ниво." |
| Level period (12-month period only) | "Your level counts your purchases of the last 12 months." (or, when the levels are shown in points, "Your level counts the points of the last 12 months.") | "Нивото се определя от покупките ти за последните 12 месеца." / "Нивото се смята от точките за последните 12 месеца." |
| Level ladder | **Levels and what they give you**: "…% off on every product", "×… points on every order", "After purchases over €…" or "From … points" | **Нивата и какво получаваш** |
| How it works | "You earn 1 points for every €1.00 you spend." "100 points are worth €1.00, credited to your wallet." "Points are confirmed 14 days after your order is delivered and can then be spent at checkout." | "Получаваш … точки за всеки похарчени …" |
| Activity | Columns **Date**, **Description**, **Status**, **Points**, **Value** | **Дата**, **Описание**, **Статус**, **Точки**, **Стойност** |

The level blocks appear only when the store has levels and the Levels add-on is active ([[apps-loyalty-plans]]).

### Activity rows

| Description | Status |
|---|---|
| **Order #<number>** (the order number the customer knows) | **Pending** with "until <date>" or "after the order is delivered"; **Confirmed**; **Cancelled** |
| **Bonus from the store** — <reason> | **Confirmed** |
| **Taken away by the store** — <reason> | **Taken away** |

Bulgarian statuses: **Чакащи**, **Потвърдени**, **Анулирани**, **Отнети**. The list shows 20 rows a page. Points for orders placed before the program (counted for the level only) are not listed. With no activity: *"You have no loyalty points yet. Place an order to start earning."*

### Storefront API

Headless storefronts read the same data from the Storefront GraphQL API through **`Customer.loyalty`** (type `CustomerLoyalty`), which is null while the program is not running. See [[headless-customer-accounts]].

| Field | Meaning |
|---|---|
| `points` | Confirmed points, all time |
| `pendingPoints` / `pendingValue` | Points still in their return period, and what they will be worth |
| `creditedValue` | What the points have put into the wallet, all time |
| `walletBalance` | The wallet balance now, loyalty money plus any other store credit |
| `pointsPerUnit`, `valuePoints`, `value`, `returnDays` | The store's terms |
| `level`, `nextLevel`, `levels` | `LoyaltyLevel`: `name`, `threshold`, `multiplier`, `color`, `discountPercent`, `fromAmount` |
| `progress` | 0–100 towards the next level |
| `pointsToNextLevel`, `amountToNextLevel` | What is missing to the next level |
| `levelPoints`, `levelPeriodMonths` | The points that set the level, and the period (null = all time) |
| `activityTotal`, `activity(first, offset)` | `LoyaltyActivity`: `date`, `orderNumber`, `note`, `status` (`PENDING`, `CONFIRMED`, `CANCELLED`), `points`, `value`, `confirmsAt` |

`activity` returns at most 50 rows per call.

## Business rules

- **Only while the program runs.** When the app is switched off or not installed, the menu link is hidden, `/account/loyalty` returns 404 and `Customer.loyalty` is null.
- **Points become spendable money.** Once confirmed, the money is in the customer's wallet and is used at checkout like any other wallet balance ([[virtual-wallet-checkout]]). The wallet page lists it as a credit of type Points ([[customer-wallet]]).
- **"Shop for €… more"** is worked out at the store's rate and the level multipliers, without campaign bonuses. When the store gives no points for purchases, the points form is shown instead.
- **Points taken away** show with a negative number and value: the value is what left the wallet.

## Related

- [[apps-loyalty]] — hub.
- [[customer-account]] — the account area and its menu.
- [[customer-wallet]] — the customer's wallet page.
- [[headless-customer-accounts]] — account data on a headless storefront.

## Open questions

- None at present.
