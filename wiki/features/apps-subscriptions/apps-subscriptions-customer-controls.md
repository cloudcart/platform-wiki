---
type: feature
nav_path: "Apps → Subscriptions → Settings → What the customer may do"
route_name: apps.subscriptions.settings
route_path: /admin/apps/subscriptions/settings
aliases: ["customer subscription management", "customer cancel subscription", "skip a delivery", "pause subscription", "move the next delivery", "change the delivery date", "What customers can do themselves", "my subscriptions page", "customer account subscriptions", "клиентът да спре абонамент", "пропускане на доставка", "пауза на абонамент", "Нова дата", "Премести", "Пропусни следващата доставка", "Прекрати абонамента", "моите абонаменти"]
tags: [apps, subscriptions, storefront, customer-account, permissions]
plan_gates: ["subscriptions"]
created: 2026-08-28
updated: 2026-12-11
source_count: 7
---

> Part of [[apps-subscriptions]]. See the hub for the other aspects (setup, plans, billing cycle, failed payments, managing).

# Subscriptions — what the customer can do

## Purpose

Subscriptions are designed to be run by the customer, from their own account, without contacting the shop. The merchant decides how much of that self-service to allow. This aspect covers the customer's side and the switches that shape it.

## Where to find it

**Merchant:** Apps → Subscriptions → **Settings** (`/admin/apps/subscriptions/settings`) → the **What customers can do themselves** box.

**Customer:** their storefront account → **Subscriptions** (*Абонаменти*) in the account menu, while the app is installed. The page, **My subscriptions** (*Моите абонаменти*, `/account/subscriptions`), is a list of all their subscriptions, finished and cancelled ones included, and a detail page for each with its products, its deliveries and the actions allowed. See [[customer-account]]. A headless storefront offers the same through the Storefront API ([[headless-customer-subscriptions]]).

## What the merchant can do here

Turn each of the customer's abilities on or off, store-wide. There is no per-plan or per-customer variation. All are on by default.

## Settings & fields

| Switch | What it allows the customer to do |
|---|---|
| **Skip a delivery** (`allow_customer_skip`) | Pass over the next delivery. The schedule moves on; nothing is charged for it. Account button: **Skip next delivery** (*Пропусни следващата доставка*). |
| **Move the next delivery to another date** (`allow_customer_reschedule`) | Pick a new date for the next delivery and its charge. Account: a **New date** field with **Move it** (*Премести*). See below. |
| **Pause the subscription** (`allow_customer_pause`) | Stop it indefinitely, then resume when ready. |
| **Cancel the subscription** (`allow_customer_cancel`) | End it for good. Account button: **Cancel subscription** (*Прекрати абонамента*). |
| **Change the delivery address** (`allow_customer_edit_address`) | Saved with the other switches. The account page and the Storefront API currently show no address action for a subscription. |
| **Change the products in the subscription** (`allow_customer_edit_products`) | Change quantities, remove, add or swap products — see [[apps-subscriptions-change-products]]. |
| **Lock product changes this many hours before a delivery** (`edit_cutoff_hours`) | 0 to 720, default 48. Shown while the products switch is on. |

Switching one off removes the action from the customer's account entirely, and the platform refuses it if attempted — *"This action is not available for your subscription."* **Resume** is not tied to a switch: a customer can always restart a paused subscription.

## Business rules

### Skipping and pausing are different things

Both stop the next charge, and merchants use the words interchangeably, but they behave differently:

- **Skip** passes over **one** delivery. The subscription stays `active` and the schedule continues from the following one.
- **Pause** stops the schedule **indefinitely**. The subscription becomes `paused`, nothing is due, and it only restarts when someone resumes it.

Steering a customer who wants a break to **skip** rather than **pause** keeps the subscription running by itself, which is usually what both sides want — a paused subscription that nobody resumes is a lost customer that nobody notices.

### Moving the next delivery shifts the whole schedule

The subscription's page shows a **New date** field (*Нова дата*), filled in with the current next delivery date, and **Move it** (*Премести*), with the note *"Pick any date after today. The deliveries after it follow from the new date."* The next delivery and the charge that pays for it move to that date, and the deliveries after it keep the plan's rhythm counted from the new date, not from the original one.

- The date must be after today and within the next two years.
- It is offered on a running subscription with a delivery scheduled, not on a paused one.
- The customer gets the changed-date e-mail when **Confirm a changed delivery date** is on ([[apps-subscriptions-managing]]).

### Actions are refused when the state does not allow them

Each action applies to a specific state, and the platform names the mismatch rather than failing silently:

| Attempt | Refusal |
|---|---|
| Pausing something not running | *"This subscription is not active."* |
| Resuming something not paused | *"This subscription is not paused."* |
| Skipping a delivery already processed | *"This delivery can no longer be skipped."* |
| Charging a contract in a state that cannot be billed | *"This subscription cannot be charged in its current state."* |
| Moving the delivery to today or earlier | *"Pick a date after today."* |
| Moving it more than two years ahead | *"Pick a date within the next 2 years."* |
| A date that cannot be read | *"That is not a date we can read."* |

A skip has to be requested **before** its cycle is processed; once the charge has been taken the delivery is bought and skipping it is a return, not a skip ([[orders-returns]]).

### A plan's minimum number of payments

The plan editor saves new options with no minimum number of payments ([[apps-subscriptions-plans]]). An older option that carries one reports it only through the Storefront API (`minCycles`); cancelling is decided by the **Cancel the subscription** switch and the subscription's status alone.

### Turning off cancellation does not remove the merchant's obligation

The switch controls the **storefront**, not the contract. A customer who cannot cancel in their account will ask the shop to do it, and the merchant can always cancel from the admin ([[apps-subscriptions-managing]]).

Consider what the store's own terms and its consumer-protection obligations require before switching self-service cancellation off — the merchant remains obliged to honour a cancellation request whichever way it arrives. See [[apps-aftercare]] for the withdrawal rules that apply separately.

### Delivery address

A subscription delivers to the address it was bought with. Orders already raised keep the address they were created with, and are changed — if at all — on the order itself ([[orders-address-edit]]).

### Statuses the customer sees

The account shows each subscription's status as **Active** (*Активен*), **Paused** (*На пауза*), **Payment problem** (*Проблем с плащането*), **Cancelled** (*Прекратен*) or **Finished** (*Приключил*). A subscription that reached its plan's maximum number of payments stays in the list as **Finished**, with no actions.

## Related

- [[apps-subscriptions]] — hub.
- [[apps-subscriptions-managing]] — the same actions from the merchant's side, plus **Charge now**.
- [[apps-subscriptions-change-products]] — changing a subscription's products, and the lock before a delivery.
- [[apps-subscriptions-plans]] — the plan options and their limits.
- [[headless-customer-subscriptions]] — the same actions through the Storefront API.
- [[customer-account]] — the account area holding the subscription pages.
- [[orders-address-edit]] — changing an address on an order already raised.
- [[apps-aftercare]] — the separate withdrawal-from-contract rules.

## Open questions

- Whether **Change the delivery address** will get an action on the account page and in the Storefront API; today the switch is saved but nothing offers the change.
