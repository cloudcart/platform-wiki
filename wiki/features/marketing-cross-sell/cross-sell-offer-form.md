---
type: feature
nav_path: "Marketing → Cross Sell & UpSell → Offer form"
route_name: admin.cross_sell.diagram
route_path: /admin/marketing/cross-sell/diagram/{id?}
aliases: ["Cross-Sell offer form", "Cross-Sell create form", "Cross-Sell edit form", "Create new Cross Sell", "Edit Cross Sell", "Cross-Sell visual settings", "Cross-Sell date range"]
tags: [marketing, cross-sell, form, fields, diagram]
plan_gates: ["cross_sells"]
created: 2026-06-10
updated: 2026-12-11
source_count: 4
---

> Part of [[marketing-cross-sell]]. See the hub for the other aspects (trigger events, display modes & discounts, filters & limits, view tracking, engine comparison).

# Cross-Sell — the offer form

## Purpose

This is the **create / edit form** for a single Cross-Sell offer: what the customer sees, how it looks, when it fires and what it offers. It opens as a modal titled **Create new Cross Sell** or **Edit Cross Sell**, with two tabs: **General settings** (documented here) and **Products and Rules** (the trigger, the offered products, the product settings and the discount, documented on the pages linked below).

## Where to find it

- Sidebar → Marketing → **Cross Sell & UpSell** → **Add Cross Sell** on the list ([[marketing-cross-sell-list]]), or a row's edit action.
- The **Edit** button on an offer's diagram page ([[marketing-up-sell-diagram]]) opens the same modal.

## What the merchant can do here

### General settings tab

**Offer settings**
- **Sandbox** switch — saved with the offer, but the storefront does not read it: an active offer with Sandbox on is shown to every visitor like any other. To keep an offer from customers, leave it inactive.

**Texts**
- **System title** (`cross_sell[name]`, max 191) — the internal name, seen only by the merchant.
- **Offer title** (`cross_sell[offer_title]`) — shown to the customer on the popup.
- **Description** (`cross_sell[description]`) — shown on the popup; **Add variable** inserts customer, order or store variables (customer first / last name, order number, order total, shop name).
- **Button text** (`cross_sell[button_name]`) — text on the add button.
- **Cancel button text** (`cross_sell[cancel_button_name]`) — text on the dismiss button; **No, thanks** when empty.

**Design**
- **Background color**, **Text color**, **Button background color**, **Button text color** (`cross_sell[background]`, `cross_sell[text_color]`, `cross_sell[button_background]`, `cross_sell[button_text_color]`).
- **Display effect** (`cross_sell[popup_effect]`) — **Confetti**, **Fireworks** or **School pride**, with a **Test** button.
- A **Preview** of the popup sits beside these fields.

**Date range**
- **Start date** and **End date** (`cross_sell[active_from]`, `cross_sell[active_to]`); **No expiration** clears and disables the end date.
- **Display timer** (`cross_sell[meta][timer]`) — a countdown on the popup.

### Products and Rules tab (covered elsewhere)

- **Target** — event and target conditions → [[cross-sell-trigger-events]].
- **Conditions for display** — display type, number of offers, offered products → [[cross-sell-display-discounts]].
- **Product settings** — hide filters, max views → [[cross-sell-filters-limits]].
- **Discount** → [[cross-sell-display-discounts]].

### What the merchant cannot do here

- **One language** — the offer title and description have a single text; every storefront language shows the same text.
- **No bulk edit** beyond status / duplicate / delete on the list ([[marketing-cross-sell-list]]).

## Settings & fields

| Field | Key | Notes |
|---|---|---|
| System title | `cross_sell[name]` | max 191, merchant-only |
| Offer title | `cross_sell[offer_title]` | required, max 255, customer-facing |
| Description | `cross_sell[description]` | text with variables |
| Display effect | `cross_sell[popup_effect]` | confetti / fireworks / school_pride |
| Background / text / button colours | `cross_sell[background]` etc. | colour pickers |
| Button text / cancel button text | `cross_sell[button_name]` / `cross_sell[cancel_button_name]` | popup button labels |
| Start / End date | `cross_sell[active_from]` / `cross_sell[active_to]` | store date-format |
| No expiration | — | disables End date |
| Display timer | `cross_sell[meta][timer]` | popup countdown |

The save rules per field are on [[cross-sell-list-validation]].

## Business rules

- **Sandbox does not hide an offer.** The switch is stored only; there is no test mode that limits an offer to the merchant.
- **The customer-facing popup is controlled from this form** — there is no separate template editor. Texts, colours, the display effect and the optional timer are the levers.
- **No expiration and an end date exclude each other.**

## Related

- [[marketing-cross-sell]] — hub.
- [[cross-sell-trigger-events]] — the Target box.
- [[cross-sell-display-discounts]] — Conditions for display and Discount.
- [[cross-sell-filters-limits]] — Product settings.
- [[marketing-cross-sell-list]] — the list view this form is reached from.
- [[marketing-up-sell-diagram]] — the diagram page whose Edit button opens this modal.

## Open questions

No outstanding questions.
