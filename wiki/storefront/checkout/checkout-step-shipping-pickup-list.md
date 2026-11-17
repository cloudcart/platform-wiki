---
type: storefront-page
nav_path: "Storefront → Checkout → Shipping → To office / locker → Pickup-point list"
route_name: checkout.shipping.address
route_path: /checkout/shipping-address
themes_using: [all]
aliases: ["Pickup point list", "Office list at checkout", "Locker list at checkout", "Carrier filter chips", "Search office by carrier", "The selected parcel locker was not found", "The selected office was not found", "The selected parcel locker is invalid", "Избраният автомат не е намерен", "Избраният офис не е намерен", "Избраният автомат е невалиден", "Доставка до офис на куриер", "Доставка до автомат на куриер"]
tags: [storefront, checkout, shipping, office, locker, pickup-points]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 5
---

> Part of [[checkout]]; aspect of [[checkout-step-shipping-pickup]].

# Checkout — the office / locker list: carriers, search, fit filter and "not found" messages

## Purpose

What the customer finds inside the "Choose office" / "Choose locker" box of [[checkout-step-shipping-pickup]]: one list holding the points of every active carrier, what each row shows, the per-carrier filter chips, how search works, which carriers and points make it into the list (incl. the fit filter), and the messages shown when the chosen point cannot be used.

## URL & route

Same step as [[checkout-step-shipping-pickup]] (see frontmatter); the list itself is fetched from the office / locker endpoints named under *Search* below.

## How it loads

Inside the pickup-point picker box of [[checkout-step-shipping-pickup]], with or without the Google Map; the points are filtered before the list returns.

## What the customer sees

### One list for every carrier — what each row shows

The office tab (**Доставка до офис на куриер** / *Pickup from an office of the shipping provider*) and the locker tab (**Доставка до автомат на куриер**) each hold the points of **every** active carrier in one list. There is no tab per carrier and no setting that splits the office or locker channel by carrier.

- **Each row** shows the point's name and address, plus the **carrier's logo** (and the distance when the map is on). The carrier's name is not written as text; the chosen value shows the name and address only.
- **Filter chips per carrier** (logo + the carrier's short name, `js-{officeType}s-filter-by-provider`) sit between the `<select>` and the map, only when the map is on and the points come from two or more carriers. No setting moves them, and no theme overrides this template.
- **Search.** The list loads from `/checkout/offices/0` (offices) or `/checkout/offices/1` (lockers). Typing filters by name, address or the carrier's short name, so typing *econt* narrows the list to Econt's points; from two characters the search also asks the carriers for matches beyond the loaded points.
- **Which carriers.** Only carriers with that channel (office or locker) switched on. When cash on delivery is the only payment method, only carriers that support it; a category's shipping restriction drops the carriers it does not allow; points outside a carrier's **Ships to** zone are dropped ([[shipping-provider-checkout-filters]]).

The chosen option's `id` (e.g. `"econt-1234"`) is submitted as `checkout[shipping][address][office][id]`.

### Fit filter

Pickup points the cart does not fit are **filtered out** before the list returns: too heavy, an item too big, or for a locker a cart that does not pack into one compartment. The customer simply does not see them. A **Not for parcel lockers** product hides the locker tab. Rules: [[shipping-provider-mech-locker-fit]].

## Storefront behaviour

- **When the chosen point cannot be used.** On submitting the address, the platform checks the picked office or locker against the courier's current list. Since 16.11.2026 the customer gets a clear message under the field instead of a generic "invalid" one:

  | Case | Message (EN / BG) |
  |---|---|
  | The courier's list no longer has the point (for example the list was refreshed while the customer was on the page) | *"The selected parcel locker was not found. Please choose another locker or try again."* / *"Избраният автомат не е намерен. Моля, изберете друг автомат или опитайте отново."*; for an office: *"The selected office was not found. Please choose another office or try again."* / *"Избраният офис не е намерен. Моля, изберете друг офис или опитайте отново."* |
  | The value sent is not a point from the list at all (a broken pick, e.g. from a customised theme script) | *"The selected parcel locker is invalid. Please choose a locker from the list."* / *"Избраният автомат е невалиден. Моля, изберете автомат от списъка."*; for an office: *"The selected office is invalid. Please choose an office from the list."* / *"Избраният офис е невалиден. Моля, изберете офис от списъка."* |

  The messages also exist in Greek and Romanian. In both cases the customer picks another point and submits again. Each such failure is now recorded in the store's server-side log with the value that was sent, so support can trace a repeated *"not found"*.

## JavaScript behaviour

Universal checkout JS hooks: [[checkout-page-javascript]].

## Customisations available to the merchant

No setting splits the office or locker list by carrier or moves the filter chips, and no theme overrides this template (see above). The map settings that decide whether chips and distances appear: [[checkout-step-shipping-pickup]].

## Theme variations

Shared by every theme; no theme overrides this template.

## Known issues / by-design vs bug

- Until 16.11.2026 a failed BoxNow locker-list refresh for one country could empty that country's lockers until the next good refresh, so customers there got *"locker not found"*. Fixed: a refresh now replaces only the countries it actually received ([[apps-boxnow]]).

## Related

- [[checkout-step-shipping-pickup]] — the to-office / to-locker step (customer fields, map vs. no-map).
- [[checkout]] — checkout hub.
- [[shipping-provider-checkout-filters]] — which carriers and points are offered.
- [[shipping-provider-mech-locker-fit]] — the fit rules.
- [[shipping-provider-mech-pickup-points-stale]] — stale and cached pickup points.
- [[apps-boxnow]] — the BoxNow locker list and its refresh.

## Open questions

None. The list, rows, chips and search were re-checked against the code on 2026-11-09; the not-found messages on 2026-11-17.
