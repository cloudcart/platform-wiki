---
type: feature
nav_path: "Apps → Subscriptions → Subscriptions → (a subscription) → Products → Change products"
route_name: apps.subscriptions.details
route_path: /admin/apps/subscriptions/list/:id
aliases: ["Change products", "change subscription products", "swap a product in a subscription", "change subscription quantity", "add a product to a subscription", "remove a product from a subscription", "edit_cutoff_hours", "Lock product changes this many hours before a delivery", "Confirm changed products", "Промени продуктите", "Запази продуктите", "промяна на продуктите в абонамент", "смяна на продукт в абонамент", "количество в абонамент"]
tags: [apps, subscriptions, customer-account, products, storefront, notifications]
plan_gates: ["subscriptions"]
created: 2026-12-11
updated: 2026-12-11
source_count: 2
---

> Part of [[apps-subscriptions]]. See the hub for the other aspects (setup, plans, billing cycle, failed payments, customer controls, managing).

# Subscriptions — changing a subscription's products

## Purpose

A running subscription's products can be changed without starting a new one: quantities raised or lowered, a product removed, added or swapped for another. The customer does it from their account, the merchant from the subscription's page in the admin. The change applies from the **next delivery**, and the next charge follows the new products.

## Where to find it

**Merchant:** Apps → Subscriptions → **Subscriptions** tab (`/admin/apps/subscriptions/list`) → open a subscription (`/admin/apps/subscriptions/list/<id>`) → **Products** card → **Change products**. The button shows only on a subscription whose products can be changed (see *Business rules*).

**Customer:** their storefront account → **Subscriptions** (*Абонаменти*, `/account/subscriptions`) → open a subscription → **Change products** (*Промени продуктите*). On a headless storefront the same change is made through the Storefront API — see [[headless-customer-subscriptions]].

**Settings:** Apps → Subscriptions → **Settings** (`/admin/apps/subscriptions/settings`) → **What customers can do themselves** and **Customer notifications**.

## What the merchant can do here

- Let customers change their own subscription's products, or not, and choose how long before a delivery their list locks.
- Change any subscription's products themselves, for example during a support call.
- Choose whether the customer is e-mailed the new list.

## Settings & fields

| Field | Box | Default | What it does |
|---|---|---|---|
| **Change the products in the subscription** (`allow_customer_edit_products`) | What customers can do themselves | On | Offers **Change products** in the customer's account. Off: the button is gone and a request is refused. |
| **Lock product changes this many hours before a delivery** (`edit_cutoff_hours`) | What customers can do themselves | 48 | 0 to 720. Shown only while the switch above is on. Applies to the customer, not to the merchant. |
| **Confirm changed products** (`notify_customer_lines_changed`) | Customer notifications | On | E-mails the customer the new list after every change, whoever made it. |

### The merchant's panel

**Change products** opens a side panel titled **Change products**, with the note *"Changes apply from the next delivery. The next payment follows the new products, with the plan discount. The customer gets an email with the new list."*

- The current products, each with a **Quantity** box (1 to 99) and **Remove**.
- **Add a product**: a search box (*"Search the products of this plan"*). Each result row is one product option with its price and **Add**. Adding an option that is already in the list adds one more of it rather than a second row. The search shows up to 20 products, matched by name, and only those the plan is offered on with stock for one unit; when nothing matches it says *"Only products the subscription plan is offered on, and in stock, can be added."*
- An empty list cannot be saved. A refusal keeps the edits in place; a success closes the panel with *"The products have been updated."*

### The customer's editor

**Change products** on the subscription's page opens the list with a quantity box and **Remove** (*Премахни*) per product, **Add a product** (*Добави продукт*) with a product search, and **Save products** (*Запази продуктите*) / **Cancel**. Under it: *"Changes apply from the next delivery. The payment follows the new products."* While the list can still be changed, the page says *"You can change the products until {date}."* (*Можете да променяте продуктите до {date}.*).

## Business rules

### Which subscriptions can be changed

Only an **active** or **paused** subscription, and not one on an older prepaid plan, whose deliveries are already paid for ([[apps-subscriptions-billing-cycle]]). A past-due subscription has a renewal order waiting for payment, so its products stay as they are until it is settled ([[apps-subscriptions-failed-payments]]).

### What may be added

- A product **new** to the subscription must be one its plan is offered on: the product, category, collection or brand the plan is attached to, or only the pinned options where the plan names single variants ([[apps-subscriptions-plans]]).
- A product **already** in the subscription can keep changing quantity even if the merchant has since narrowed the plan.
- A new product, or a higher quantity, needs stock, unless the product does not track stock or keeps selling at zero ([[inventory-tracking]]).
- Every product in the list must still be active and published.
- At most 30 products, at most 99 of one product per delivery, at least one product.

### When the customer's list locks

The customer's list locks the set number of hours (`edit_cutoff_hours`) **before the start of the next delivery day**. With the default 48 and a delivery on a Friday, changes are possible until the end of Tuesday. Inside the lock the editor is replaced by the refusal below (*Следващата доставка вече се подготвя. Ще можете да промените продуктите след нея.*) and reopens after that delivery. A paused subscription never locks, because it has no delivery coming. The merchant is not bound by the lock.

### What the change does

- **From the next delivery on.** Orders already raised keep their own products.
- **The next charge follows the new products.** Each renewal is priced from the subscription's products at their current price, with the plan's discount ([[apps-subscriptions-billing-cycle]]).
- **The history records it**, with who made it, shown as *"Now {count} items"* in the admin ([[apps-subscriptions-managing]]).
- **The customer is told.** With **Confirm changed products** on, the customer gets the e-mail *"Your subscription has been updated"* (*Продуктите в абонамента Ви са променени*) listing the new products, for the merchant's changes as much as their own.

### Refusals

| Situation | Message |
|---|---|
| Subscription not active or paused | *"The products can only be changed on an active or paused subscription."* |
| Prepaid plan | *"The products of a prepaid subscription cannot be changed."* |
| Customer inside the lock | *"The next delivery is already being prepared. You can change the products again after it."* |
| New product outside the plan | *"This product is not available with your subscription plan."* |
| Not enough stock | *"There is not enough stock of {product}."* |
| A product hidden or deleted | *"One of the products is no longer available."* |
| Empty list | *"A subscription needs at least one product. To stop it, cancel the subscription instead."* |
| Over 99 of one product | *"You can order up to 99 of one product per delivery."* |
| Over 30 products | *"A subscription can contain up to 30 products."* |
| Customer switch off | *"This action is not available for your subscription."* |

## Related

- [[apps-subscriptions]] — hub.
- [[apps-subscriptions-customer-controls]] — the other things a customer may do with their subscription.
- [[apps-subscriptions-managing]] — the subscription page the panel opens from.
- [[apps-subscriptions-plans]] — what a plan is attached to, which decides what may be added.
- [[apps-subscriptions-billing-cycle]] — how the renewal is priced and when stock is taken.
- [[headless-customer-subscriptions]] — the same change through the Storefront API.
- [[inventory-tracking]] — stock tracking and selling at zero.

## Open questions

_None._
