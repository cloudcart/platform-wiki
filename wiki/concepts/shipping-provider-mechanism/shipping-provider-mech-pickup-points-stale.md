---
type: concept
nav_path: "Concept → Shipping provider mechanism → Pickup points → Cache and stale pickup points"
aliases: ["Stale pickup point", "Stale office", "Closed office picked", "Decommissioned locker", "Restored pickup point", "Saved office on address", "Pickup point cache", "Offices list cache", "Office sync", "Pickup point sync daily", "Closed office removed", "Не можем да открием подходящ метод за доставка", "Затворен офис", "Несъществуващ локер"]
tags: [shipping, couriers, providers, checkout, pickup-points, debugging, concepts]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 6
---

> Part of [[shipping-provider-mechanism]]; aspect of [[shipping-provider-mech-pickup-points]].

# Shipping provider mechanism — pickup-point cache and stale pickup points

## Definition

The offices / lockers shown at checkout come from the platform's copy of each carrier's registry, synced daily, and the office / locker a customer picks is saved on their shipping address and restored on their next order. Both make a pickup point go "stale": a location the carrier closed can still be shown until the next sync, or restored from a saved address and block the shipping step.

## Scope

Covered:

- The daily sync of the offices / lockers list, the search cache, and "stale-office" tickets.
- How the chosen pickup point persists on the saved address, and how a stale restored one blocks checkout with the generic red error.

Not covered here: the picker itself, network coverage and the downstream flow — see [[shipping-provider-mech-pickup-points]].

## Contrasts

- **Sync-window staleness vs. restored-address staleness** — the first shows a just-closed location in the live list until the next sync; the second pre-selects a location the customer picked on an earlier order.
- **Bad typed address vs. stale restored pickup point** — both show the same red error; only the second clears by re-opening the picker and choosing a current office / locker.

## Where it applies

### Daily sync and the search cache

The offices / lockers shown at checkout come from the platform's own copy of each carrier's registry, not from a call to the carrier per checkout. A background task syncs that copy from the carrier **once a day**: the offices and lockers of Speedy, Econt, DPD Bulgaria, BOX NOW, Sameday, FAN Courier, ELS Logistic, Evropat, EuShipment, Cargus, ACS Courier, Rapido, Pigeon Express, [[apps-mpl|MPL]] and NextLevel. The same daily task refreshes the cities of Ultracep, NTC Logistics, Albanian Courier and MikMik, which list no offices. GLS syncs its points every 30 minutes ([[apps-gls]]).

Each run of an office / locker list updates the points the carrier changed (address, hours, coordinates), adds new ones and removes the ones the carrier no longer lists, all in one step, so the list is never shown half-filled. A run that gets an empty answer from the carrier changes nothing and is retried an hour later. ACS Courier's list is replaced whole on each run.

On most couriers a search in the office / locker picker is also cached for up to one day per search term. So a point the carrier closes or opens can take up to the next sync, plus the cache of a search made before it, to leave or reach the picker; nobody on the merchant side has to refresh anything.

### The chosen pickup point persists on the saved address — and a stale one can block checkout

The office / locker a customer picks is stored on their **saved shipping address** (`office_id` plus an `office_type` flag — `0` = office, `1` = locker), not only on the live cart. For a logged-in customer this means the choice **survives across sessions**: when they come back and start a new order, the storefront restores the most recent saved address that carries a pickup point and **pre-selects that same office / locker** in the picker (it loads the latest saved address whose `office_id` is set).

That restore is normally a convenience, but it has a failure mode. If the **restored pickup point is no longer valid** — the carrier decommissioned that locker / closed that office, dropped it from its current registry, or changed coverage so no active courier serves it — the shipping-method resolution for the restored address can come back **empty**, and the customer is blocked on the shipping step with the generic red error:

> *"Не можем да открием подходящ метод за доставка за посочения от вас адрес. Моля, променете адреса си …"*

(lang `widget.cart.nfy.no_shipping_method_available` / `widget.checkout.nfy.no_shipping_method_available`). The message asks the customer to recheck the **address** they typed, so the address itself is the obvious suspect — but in this case the typed address is fine; it is the **restored pickup point** that no longer resolves. Re-opening the office / locker picker and choosing a currently-valid pickup point clears the error and lets checkout continue. This is not locker-specific (an office can go stale the same way) and not carrier-specific — it surfaces on whichever courier the stale pickup belonged to.

## Related

- [[shipping-provider-mech-pickup-points]] — pickup-point hub.
- [[shipping-provider-mechanism]] — hub.
- [[shipping-calc-cascade-zero-match-debug]] — the "no shipping method available" debug walk; the stale restored pickup point is its customer-side cause.
- [[checkout-step-shipping-pickup]] — storefront UI of the office/locker picker.
- [[econt-coverage-and-caches]] — Econt's offices and Econtomats list.
- [[apps-gls]] — GLS points, synced every 30 minutes.

## Open Questions

None.
