---
type: feature
nav_path: "Dashboard → Smart daily actions"
route_name: admin.api.dashboard.smart-actions
route_path: /admin (Dashboard widget; also at the top of /admin/insights)
aliases: ["Smart actions recommendation types", "Restock recommendation", "Pause campaign recommendation", "Create bundle recommendation", "Win back customers recommendation", "Review price recommendation", "Зареди склада", "Паузирай кампания", "Създай пакет", "Последвай изоставени колички", "Активирай отново отстъпка", "Добави свързани продукти", "Настрой кръстосаната продажба", "Ре-ангажирай сегмент", "Прегледай цената"]
tags: [dashboard, recommendations, marketing, plan-gated, deep-links]
plan_gates: ["smart_daily_actions"]
created: 2026-11-17
updated: 2026-11-17
source_count: 3
---

> Part of [[dashboard-smart-actions]]. The 11 recommendation types of the Smart daily actions widget, in the order they are checked: what triggers each one and which screen **Execute** opens.

# Smart daily actions — the 11 recommendation types

## Purpose

Lets support explain why a given recommendation appeared (or did not), and where **Execute** takes the merchant for each type.

## Where to find it

The widget headed **"Today, do these 3 things"** / **"Today, do this 1 thing"** on the admin **Dashboard**, and at the top of **Dashboard → Insights** ([[dashboard-insights]]).

## What the merchant can do here

**Execute** or **Dismiss** each card; what Execute opens per type is in the table below. The rest of the widget's actions are on [[dashboard-smart-actions]].

## Settings & fields

None — the types, their triggers and their windows are platform-defined.

## Business rules

## The 11 recommendation types (in priority order)

The checks run **in this order** and stop as soon as the day's remaining slots are filled, so a store on the free tier (1 slot) always sees the highest-priority recommendation that currently applies. A card appears only when its trigger holds and it was not dismissed earlier the same day. Titles are shown in the admin's language (Bulgarian titles in brackets).

| Type | Triggers when | What Execute opens |
|---|---|---|
| **Restock** (*Зареди склада за "…"*) | A product with stock tracking on and "continue selling when out of stock" off sold in paid / completed orders in the last 30 days, and its stock is now zero or below its minimum order quantity. The highest-revenue one is chosen. Effect: *"+€X potential revenue"*. | [[products-inventory]], searched for that product. |
| **Pause campaign** (*Паузирай кампания "…"*) | An active campaign sent to at least 50 recipients with an order conversion below 0.5%. | The campaign's edit screen ([[marketing-campaigns-edit]]), scrolled to its main settings. |
| **Create bundle** (*Създай пакет за "…"*) | One of the 5 best sellers of the last 30 days (not itself a bundle or in a bundle) has a **companion**: a product from a **different category** bought in the same order at least 3 times in the last 90 days. Without such a companion there is no card. | A new bundle ([[bundles-list-creation]]) with both products already added, at the products section. |
| **Follow up abandoned carts** (*Последвай N изоставени колички*) | At least 5 abandoned carts in the last 7 days that a campaign can reach (a registered customer's or an e-mail subscriber's cart) and that did not become an order. Anonymous visitors' carts are not counted. | A new campaign ([[marketing-campaigns-create]]) at the trigger step, with the **abandoned-cart segment** selected (see the Business rules on [[dashboard-smart-actions]]). |
| **Re-activate discount** (*Активирай отново отстъпка "…"*) | A discount that has been used but is **inactive** (the most-used one); otherwise an active discount that has been used but whose **end date has passed**. | The discount's edit screen ([[marketing-discounts]]): for an inactive one, at the general settings with the status switched to active; for an expired one, at the date range with a new end date **30 days from today**. Both unsaved. |
| **Win back customers** (*Върни N изгубени клиента*) | At least 10 registered customers whose last paid / completed order is more than 90 days old. | A new campaign at the trigger step. |
| **Low-rated product** (*Подобри "…" — оценка R/5*) | Only when the **Product reviews** app is installed: an active product with at least 3 approved reviews averaging below 3 stars (the lowest-rated first). | That product's reviews in the Product reviews app ([[apps-product-review-moderation]]), lowest rating first. |
| **Add related products** (*Добави свързани продукти към "…"*) | The best seller of the last 30 days that is active and has **no related products**. | The product's edit screen at **Related products**, with the product customers most often buy with it (from another category) already added as a two-way related product, unsaved. If no such companion exists the section opens empty. |
| **Enable cross-sell** (*Настрой кръстосаната продажба*) | At least 20 paid / completed orders in the last 30 days, and 70% or more of them contain a single product. | The Cross-sell app ([[apps-up-cross-sell]]): its rules list when installed, its install page otherwise. |
| **Re-engage segment** (*Ре-ангажирай сегмент "…"*) | An active segment with no campaign created for it in the last 60 days. | A new campaign at the trigger step with that segment selected. |
| **Review price** (*Прегледай цената на "…"*) | An active product with more than 100 views and no paid / completed order in the last 30 days (the most-viewed one). | The product's edit screen at the price section; for a product with a single variant the price is already **lowered by 10%**, unsaved. |

## Related

- [[dashboard-smart-actions]] — the widget, plan gating, daily cap and history.
- [[products-inventory]] — the restock target.
- [[marketing-campaigns-create]] / [[marketing-campaigns-edit]] — targets of the campaign recommendations.
- [[bundles-list-creation]] — the new bundle form.
- [[marketing-discounts]] — the discount re-activated by its recommendation.
- [[apps-product-review-moderation]] — the review list for low-rated products.
- [[apps-up-cross-sell]] — the enable-cross-sell target.

## Open questions

None.
