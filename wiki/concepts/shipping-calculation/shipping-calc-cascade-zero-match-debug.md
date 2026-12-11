---
type: concept
nav_path: "Concept → Shipping calculation → Checkout cascade → Zero-match debug"
aliases: ["Zero matching shipping methods", "No shipping methods available", "There are no shipping methods available", "Why don't I see shipping at checkout", "Auto-select shipping if only one", "Shipping cascade debug procedure", "Защо не виждам метод за доставка", "Не можем да открием подходящ метод за доставка"]
tags: [shipping, checkout, debugging, cascade, concepts]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 5
---

> Part of [[shipping-calculation]]; aspect of [[shipping-calc-cascade]] (the 8 steps this procedure walks).

# Shipping — zero-matching-methods debug and auto-select

## Definition

Every gate of the checkout cascade ([[shipping-calc-cascade]]) fails silently, so when all methods are dropped the customer simply sees no shipping method and cannot complete checkout. This page holds the merchant's walk through the cascade to find the gate that dropped them, the customer-side and locker-specific causes, and the auto-select-if-only-one recap.

## Scope

Covered:

- The zero-matching-methods debug procedure, step by step.
- The customer-side cause (a stale restored pickup point) and the locker-specific cause (the cart does not fit).
- The auto-select-if-only-one rule on [[settings-cart]].

Not covered here: what each cascade step does — see [[shipping-calc-cascade]].

## Contrasts

- **Merchant configuration vs. customer side** — the numbered checks below are all merchant configuration; the stale restored pickup point is on the customer's side and shows the *same* red error.
- **Zero survivors vs. one survivor** — zero survivors block checkout; exactly one survivor may be pre-selected and the picker collapsed (auto-select recap below).

## Where it applies

### Zero-matching-methods debug procedure

When the customer sees *"There are no shipping methods available"* (BG: *"Не можем да открием подходящ метод за доставка за посочения от вас адрес…"*), the merchant walks the cascade ([[shipping-calc-cascade]]):

1. **Step 1** — Are any methods `active = yes` on [[settings-shipping]]? If not, activate one.
2. **Step 2** — Does any active method's geo scope include the customer's country (or zone, polygon, distance)? If the only methods are `target = geo_zone` and the zone doesn't include the country, the customer sees nothing. Either add `target = restofworld` fallback or extend the zone via [[settings-geo-zones]].
3. **Step 3 (custom)** — Does any active method's rate table cover the cart's subtotal / weight? If the lowest row's `from` is above the cart subtotal, the method is dropped. Add a low-bracket row.
4. **Step 3 (carrier)** — Are the carrier's credentials valid on its app screen (e.g., [[apps-econt]], [[apps-dpdbulgaria-speedy|Speedy]])? Failed authentication drops the method silently.
5. **Step 6** — A missing *payment* method after choosing shipping is that method's payment list.
6. **Step 7, COD-only store** — if the store's ONLY payment method is COD, **any** courier whose *"Enable cash on delivery"* (`cd`) toggle is OFF is dropped entirely — [[apps-boxnow|BoxNow]] is the most visible (locker-only), but Econt / DPD / etc. vanish the same way ([[shipping-provider-mech-cod]]).
7. **Step 7, category shipping restriction** — does a cart product's main category carry a shipping restriction? Only the methods allowed by every restricted product's category stay; categories that allow no common method leave the cart with none ([[products-categories-cart-restrictions]]).

The platform does not surface which gate dropped which method.

**Customer-side cause — a stale restored pickup point.** The steps above are all merchant configuration. One cause is on the customer's side instead: a **returning customer reusing a saved address that carries a previously-chosen office / locker**. The storefront restores that pickup point and pre-selects it; if the carrier has since decommissioned or removed it (or no longer serves it), resolution returns nothing and the *same* red error appears even though the typed address is perfectly valid — so the message's "check your address" hint is a red herring here. Re-opening the picker and choosing a current office / locker clears it. See [[shipping-provider-mech-pickup-points-stale]] for the persistence mechanism.

**Locker-specific cause — the cart does not fit.** A locker or office is dropped when the cart is **heavier than its max weight** or an item is **bigger than its largest parcel**. A locker also needs the whole cart to pack into **one compartment**. Each product's own dimensions drive this, whatever *"Submit product sizes"* (`item_sizes`) says. A cart holding a **Not for parcel lockers** product gets no locker delivery from any courier. A locker also can't take a **multi-package** shipment; the checkout then shows a locker-specific message (`widget.checkout.nfy.no_locker_method_available`), distinct from the office-specific and generic-address messages. See [[shipping-provider-mech-locker-fit]].

### Auto-select rule recap

When only ONE method survives AND *"Automatically select shipping if only one is available"* is ON on [[settings-cart]], the platform pre-selects it and may hide the shipping picker entirely. This is helpful for stores with a single shipping option but confusing when a merchant adds a second method and the picker doesn't reappear immediately — clearing the cart / refreshing the checkout usually fixes the cached view.

## Related

- [[shipping-calc-cascade]] — the Step 1–8 cascade this procedure walks.
- [[shipping-calculation]] — hub.
- [[settings-shipping]] — active toggle (Step 1).
- [[settings-geo-zones]] — extending a zone (Step 2).
- [[settings-cart]] — auto-select-if-only-one.
- [[shipping-provider-mech-cod]] — the per-courier COD toggle in a COD-only store.
- [[shipping-provider-mech-pickup-points-stale]] — persistence of the restored pickup point (hub: [[shipping-provider-mech-pickup-points]]).
- [[shipping-provider-mech-locker-fit]] — locker / office fit rules.
- [[apps-econt]] / [[apps-dpdbulgaria-speedy|Speedy]] / [[apps-boxnow|BoxNow]] — courier app screens named in the checks.

## Open Questions

None.
