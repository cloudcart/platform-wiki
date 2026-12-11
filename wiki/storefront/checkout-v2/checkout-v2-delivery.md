---
type: storefront-page
route_name: checkout-v2
route_path: /checkout/v2/c/:id
themes_using: [none]
aliases: ["New checkout delivery", "Offices on a map", "Lockers on a map", "Free shipping bar in the new checkout", "Доставка", "Как да получите поръчката", "До ваш адрес", "До офис", "До автомат", "Вземи от наш обект", "Метод на доставка", "Виж на картата", "Отворено 24/7", "Запазени адреси"]
tags: [storefront, checkout, checkout-v2, shipping, offices, lockers, pickup, map]
created: 2026-12-11
updated: 2026-12-11
source_count: 3
---

# New checkout: delivery

## Purpose

The **Delivery** section of the [[checkout-v2|new checkout]]: how the buyer gets the order (to an address, to a courier office, to a locker, or from the merchant's store), the address form, offices and lockers on a map, the couriers' prices, time slots, the free-shipping bar and the buyer's note.

> Part of [[checkout-v2]]. See the hub for the other aspects (entry, contact, payment, summary, Thank you, tracking).

## URL & route

A section of the checkout page `/checkout/v2/c/<id>`; it has no address of its own.

## How it loads

The ways of delivery are those the store's active couriers support, as in the old checkout ([[checkout-step-shipping]]); store pickup is offered when the merchant has at least one active store ([[apps-stores]]). The way shown first is the store's **default shipping type** ([[settings-cart-payment-shipping-defaults]]). A cart with only digital products, on a store that does not ask an address for them, has no delivery section.

## What the customer sees

- **Delivery** (*Доставка*) as the heading.
- The **free-shipping bar**, when the store has a free-shipping discount over an amount ([[marketing-discounts-shipping]]) and the cart has not reached it: *"Add 12,00 € more for free shipping"* with a progress bar. It goes once the cart qualifies.
- The ways of delivery, as one row of choices with icons: **To your address** (*До ваш адрес*), **To an office** (*До офис*), **To a locker** (*До автомат*), **Pick up from our store** (*Вземи от наш обект*). With one way, no choice is shown.
- Under the chosen way, its panel (below), then **Add a note to your order**, which opens a field for a note to the store. The note reaches the order.

### To an address

The address form, laid out as the buyer's country writes an address: the country, names, the street and number, more address details, the post code, the town, the region where the country has regions, and the phone (*"In case the courier needs to reach you about the delivery"*). Fields are hidden, optional or required as set in [[settings-cart-checkout-fields]]. With a Google Maps key ([[settings-cart-google-maps]]), the address field suggests addresses as the buyer types; without one, the buyer types the address. There is no map on the address form.

A signed-in customer with saved addresses sees them instead of an empty form: one box with **Ship to** (the address, which opens the list of saved addresses, the default marked, **Use a different address**, **Edit**) and **Shipping** (the courier and its price).

Under the form, **Shipping method** (*Метод на доставка*) lists the couriers' services for the address.

### To an office or a locker

Only the names and the phone are asked (*"Who collects the parcel"*). Then a card for each courier that delivers that way, and in it:

- a search for a town, an office or an address, and **Use my location**;
- the nearest points: the name, the address with its post code, **Open 24/7** for a point that is always open, and the distance;
- **See on the map** (*Виж на картата*), when the office map or the locker map is on in [[settings-cart-google-maps]]. The map window shows every point of the store's couriers in the area, grouped when zoomed out, with a chip per courier to filter. It is the checkout's own map and needs no Google key.

An office search lists offices only, and a locker search lockers only. A signed-in customer sees the offices, lockers and stores used before as **Saved offices** / **Saved lockers** / **Saved stores**. A point that is no longer active, or that the courier no longer serves, says so and asks for another.

### From the merchant's store

The number of pickup locations, then a card for each: the name, the address, **Opening hours**, the distance once the buyer shares the location, and what pickup costs (or **Free**). The nearest come first; past a few, the rest are behind a button, with a search when there are many.

## Storefront behaviour

- **Couriers are priced in parallel.** When the address can be priced, every courier is asked at once and each service appears as its price comes in. Placeholder rows hold the places until the first price; a courier that offers nothing to the destination is not listed. With nothing priced, the section says *"There is no shipping to this address. Check the address."*
- **Each service** shows the courier's logo and name, the service, the expected delivery day when the courier gives one, and the price (or **Free**). A service without cash on delivery is marked *"No cash on delivery"*.
- **The default courier first.** The merchant's default courier is listed first and chosen first when it serves the cart; otherwise the first priced service in the store's order is chosen. When **Automatically select the shipping option if it is only one** is off, a single service at an address waits for the buyer to choose it.
- **Re-quoted when the total moves.** A discount code, an offer, a Bumper Offer product or a stock change re-prices the chosen courier, keeping its service. A switch to or from cash on delivery re-prices it too, so the COD fee follows the payment.
- **A name or phone typed after the address** keeps the prices and the chosen delivery.
- **Time slots.** When the chosen courier has delivery hours from the Shipping Hours app ([[apps-shipping-hours]]), the buyer must pick a **Delivery time** before ordering.
- **Each way remembers its last choice** for the visit: switching from office to address and back brings back the office chosen.
- **A subscription cart** is delivered to an address only.
- The payment methods appear once a delivery is chosen and the e-mail is given; see [[checkout-v2-payment]].

## JavaScript behaviour

None of the store's scripts run here; see [[checkout-v2]].

## Customisations available to the merchant

- Default shipping type and courier, auto-select a single option: [[settings-cart-payment-shipping-defaults]].
- Address fields: [[settings-cart-checkout-fields]].
- Google key (address suggestions), office and locker maps: [[settings-cart-google-maps]].
- Couriers, their services and prices: [[shipping-provider-mechanism]].
- Content blocks in the delivery place, shown by way of delivery or country: [[checkout-v2-summary-offers]].

## Theme variations

None.

## Known issues / by-design vs bug

- A courier with nothing to offer for a destination is asked again on every change; the buyer does not wait for it, as the services already priced are shown first.

## Related

- [[checkout-v2]]: hub.
- [[checkout-step-shipping]], [[checkout-step-shipping-pickup]], [[checkout-step-shipping-method]], [[checkout-step-time-slots]]: the same steps in the old checkout.
- [[shipping-calculation]]: how shipping prices are computed.
- [[shipping-provider-mech-pickup-points]]: courier offices and lockers.

## Open questions

- None.
