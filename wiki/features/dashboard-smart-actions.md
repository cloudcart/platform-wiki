---
type: feature
nav_path: "Dashboard → Smart daily actions"
route_name: admin.api.dashboard.smart-actions
route_path: /admin (Dashboard widget; also at the top of /admin/insights)
aliases: ["Smart daily actions", "Smart actions", "Smart Daily Actions App", "Dashboard recommendations", "Daily action recommendations", "Today, do these 3 things", "Today, do this 1 thing", "Зареди склада", "Последвай изоставени колички", "Активирай отново отстъпка", "smart_daily_actions", "do this next", "what to do today", "Execute again", "Action history"]
tags: [dashboard, recommendations, marketing, plan-gated, deep-links]
plan_gates: ["smart_daily_actions"]
created: 2026-06-18
updated: 2026-11-17
source_count: 3
---

# Smart daily actions (dashboard recommendations)

## Purpose

A Dashboard widget that surfaces **data-driven "do this next" recommendations** computed from the store's own recent activity: restock a sold-out bestseller, pause an underperforming campaign, create a bundle, recover abandoned carts, win back lapsed customers, and so on. Each card states *what* to do, *why* (the exact figure that triggered it), and the *expected effect*, with **Execute** (opens the right admin screen at the exact section to change, with the suggestion already filled in) or **Dismiss**.

## Where to find it

- The widget headed **"Today, do these 3 things"** (subscribed) or **"Today, do this 1 thing"** (not subscribed) on the admin **Dashboard**.
- The same widget also sits at the top of **Dashboard → Insights** ([[dashboard-insights]]); it is the same list with the same daily cap, not a second set of actions.

## What the merchant can do here

- **See today's recommendations** and the **"N actions remaining today"** badge.
- **Execute** a recommendation: the admin opens the screen to act on, scrolls to the exact section, briefly pulses its outline, and (for some types) fills in the suggested change as an **unsaved change**. Nothing is saved until the merchant clicks **Save** on that screen.
- **Dismiss** a recommendation: it is hidden for the rest of the day.
- **Action history** (subscribed only, **History** button): the latest 20 executed and dismissed actions, filterable by **Executed** / **Dismissed**, each executed one with an **Execute again** button that reopens the same screen with the same suggestion. When the day's actions are all handled the widget shows *"You're all caught up!"* with a **Review completed actions** shortcut.
- **Subscribe** (not subscribed): the banner *"Unlock 3 daily actions + full history"* with a **Subscribe** button (*"Powered by Smart Daily Actions App"*).

## Plan gating

Gated by the **Smart daily actions** plan-feature, enforced as a **hard daily cap on actions**:

- **Subscribed** → up to **3 actions per day**, plus the **Action history**.
- **Not subscribed** → **1 action per day** (a teaser that shows the feature's value); no history.

The cap counts **both executed and dismissed** actions taken today: the widget shows only *daily cap minus actions already taken today*, and once the day's quota is spent it shows nothing more until the next day (*"All N actions for today are handled. New recommendations will arrive tomorrow morning."*). Dismissing a card spends one of the day's slots just like executing it.

## The 11 recommendation types

The checks run in priority order (Restock, Pause campaign, Create bundle, Follow up abandoned carts, Re-activate discount, Win back customers, Low-rated product, Add related products, Enable cross-sell, Re-engage segment, Review price) and stop as soon as the day's remaining slots are filled.

Aspect pages:

- [[dashboard-smart-actions-types]] — each type's trigger, its Bulgarian title and the screen **Execute** opens, with what it pre-fills.

## Settings & fields

There are **no merchant-configurable settings** for this widget. Recommendations are generated automatically from store data; the only "knob" is whether the store's plan includes Smart daily actions (1 vs 3 cards, plus history). The merchant cannot author recommendations, change thresholds, or choose which types appear.

Each history entry shows the action's title, its expected effect, whether it was **Executed** or **Dismissed**, and when (grouped under **Today** and earlier days).

## Business rules

- **Execute never saves anything by itself.** It only opens the screen, scrolls to the section and pre-fills the suggestion (a status, a new end date, a related product, a 10% lower price, two products in a new bundle, a selected segment). The change appears as unsaved; the merchant reviews it and clicks **Save**, or leaves without saving.
- **One exception: the abandoned-cart segment.** Executing *Follow up abandoned carts* looks for an existing segment of subscribers with an abandoned cart and reuses it; if none exists it **creates one** in [[marketing-segments]] so the new campaign opens with it selected. If that fails, the campaign still opens and the merchant picks a segment.
- **Recomputed with a short cache.** Recommendations are cached per store for **15 minutes**. Executing or dismissing a card shows the next one at once, but a problem the merchant fixed elsewhere (e.g. restocked the product from the product page) can keep its card for up to 15 minutes.
- **Acting is recorded and counts toward the daily cap.** Both Execute and Dismiss record an entry; the history keeps what Execute opened, so **Execute again** reopens the same screen with the same suggestion (older entries are upgraded to open the current product page and section).
- **History is kept 90 days.** Entries older than 90 days are deleted (when the store records its next action); the history view shows only the latest 20 anyway. When a store's data is reset (a CloudCart-side operation that wipes the store's orders, products and campaigns), its action history is cleared with them.
- **Low-rated product needs the Product reviews app.** Without the app installed this recommendation never appears.
- **Teaser on the free tier.** Without the plan-feature the widget still shows **one** recommendation per day, the highest-priority one that applies.
- **Data-driven, not configurable.** The 11 types and their windows (7 / 30 / 60 / 90 days) are platform-defined.

## Related

- [[dashboard]] — the admin dashboard that hosts the widget.
- [[dashboard-smart-actions-types]] — the 11 recommendation types.
- [[dashboard-insights]] — the Insights page; shows the same widget at the top and uses the same plan-feature.
- [[plan-gates]] / [[plan-features]] — the Smart daily actions plan-feature.
- [[marketing-campaigns-create]] / [[marketing-campaigns-edit]] — targets of the campaign recommendations.
- [[marketing-segments]] — where the abandoned-cart segment is reused or created.
- [[marketing-discounts]] — the discount re-activated by its recommendation.
- [[bundles-list-creation]] — the new bundle form the create-bundle recommendation opens.
- [[products-products]] — the product editor (related products, price).
- [[products-inventory]] — the restock target.
- [[apps-product-review-moderation]] — the review list the low-rated-product recommendation opens.
- [[apps-up-cross-sell]] — the enable-cross-sell target.

## Open questions

- The Bulgarian labels of **Execute**, **Dismiss** and **Execute again**: the admin translates them from its production translation table; they are not in the code, in any translation seed, or in a development copy of that table. **History** is the admin's shared word, which that copy translates as **История** (production not checked).
