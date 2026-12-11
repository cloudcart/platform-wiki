---
type: feature
nav_path: "Settings → Cart and checkout → Checkout"
route_name: cart.settings
route_path: /admin/settings/cart
aliases: ["Checkout", "The new checkout", "New checkout switch", "Old checkout", "Preview - only you see the new checkout", "New checkout for every buyer", "Turn on the new checkout", "checkout_v2"]
tags: [settings, cart, checkout, checkout-v2]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 2
---

> Part of [[settings-cart]]. See the hub for the other boxes of the Cart and checkout page.

# Cart and checkout — Checkout (the new checkout switch)

## Purpose

The **Checkout** box is the switch between the store's old checkout and the [[checkout-v2|new checkout]]: a one-page checkout with express payment, offices and lockers on a map, saved addresses and a look the merchant sets in the [[settings-cart-checkout-appearance|appearance editor]]. The box has three states: the old checkout, a preview that only the person holding the preview address sees, and the new checkout for every buyer.

**For now the box is shown only to CloudCart staff.** It appears when CloudCart staff open the store's admin from CloudCart's side; a merchant signed in to the admin normally sees the Cart and checkout page without it, and the switch is made for the store by CloudCart staff.

## Where to find it

Sidebar → Settings → **Cart and checkout** (`/admin/settings/cart`) → the first box, **Checkout**. Its help panel is titled *"The new checkout"*.

## What the merchant can do here

- Keep the old checkout, preview the new one, or turn it on for every buyer.
- In preview, open the new checkout or copy its address.
- Open the appearance editor (**Edit appearance**) once the new checkout is in preview or on.
- Go back to the old checkout at any time.

## Settings & fields

The box opens with the line *"Your buyers pay faster: everything on one page, in your store's look."* and a radio group labelled **The new checkout**:

| Option | What buyers get |
|---|---|
| **Old checkout** | Every buyer keeps the old checkout. |
| **Preview - only you see the new checkout** | Buyers keep the old checkout. The new one opens only at the preview address. |
| **New checkout for every buyer** | Every buyer who goes to the checkout is taken to the new one, apart from the carts listed under Business rules. |

The choice is saved the moment it is made, through its own request; the page's **Save** button is not needed for it.

### Turning it on for every buyer

Choosing **New checkout for every buyer** first opens a confirmation titled *"Ready for the new checkout?"*:

- *"From now on your buyers pay in the new checkout: faster, on one page, with express payment and offices on a map."*
- *"Good to know:"*
  - *"Cross-sell and Bumper Offer show in the order summary, not in a pop-up."*
  - *"Wallet top-ups and gift card purchases go through the old checkout for now."*
  - *"You can go back to the old checkout at any time."*

Buttons: **Turn on the new checkout** / **Cancel**. **Old checkout** and **Preview** are applied without a confirmation.

### Preview

With **Preview** chosen, the box shows *"How to see the new checkout"*:

- *"Your buyers still see the old checkout. Only someone with this address sees the new one."*
- Steps: *"Open your store and add a product to the cart."* and *"In the same browser, open the address below."*
- The address: the store's checkout on its primary domain with `?checkout_v2=1` added, e.g. `https://example.com/checkout?checkout_v2=1`.
- Buttons **Open the checkout** (new tab) and **Copy the address** (toast *"The address was copied"*).

### Appearance

In preview and on, the box shows *"Match the checkout to your store: colours and layout, with a live preview."* and an **Edit appearance** button, which opens [[settings-cart-checkout-appearance]].

### Messages

| Message | When |
|---|---|
| *"We could not turn on the new checkout. Your store keeps the old one for now - try again in a moment."* | Turning on (or preview) failed: the store stays as it was. A **Try again** button repeats the same choice. |
| *"We could not turn off the new checkout. Try again in a moment."* | Turning off failed. **Try again** repeats it. |
| *"Some of your domains still show the old checkout: {domains}. Turn the new checkout off and on again to move them too."* | The new checkout is on, and the store has a domain that was added after the new checkout was turned on. |

## Business rules

- **Turning on connects the store's domains first.** Before the state changes, the platform connects each of the store's own domains to the new checkout (preview does the same). If one cannot be connected, the store keeps its previous state and the failure message is shown. The store's CloudCart domains need no step of their own. See [[settings-domains]] for the store's domains.
- **A domain added later stays on the old checkout** until the switch is turned off and on again; the box then lists it in the warning above.
- **Turning off takes effect at once.** Buyers who go to the checkout afterwards get the old checkout. A new-checkout tab a buyer already has open still loads.
- **Which carts stay on the old checkout:** wallet top-ups ([[virtual-wallet]]), gift-card purchases ([[apps-gift-card]]) and empty carts. The full list of ways into the new checkout, including the link a headless storefront gives (`cart.checkoutUrl`), is on [[checkout-v2-entry]]. In preview, a headless storefront's checkout link opens the old checkout unless `?checkout_v2=1` is added to it.
- **Offers move into the summary.** Cross-sell and Bumper Offer, shown as a pop-up in the old checkout, appear in the new checkout's order summary: see [[checkout-v2-summary-offers]].
- **The order is the same order.** Orders placed in the new checkout go through the same order e-mails and order events as the old one: see [[checkout-v2-order-thank-you]].
- **Permission.** Besides the staff-only rule above, the box needs the admin's permission for the cart settings.

## Related

- [[settings-cart]] — hub.
- [[checkout-v2]] — the new checkout, as the buyer sees it.
- [[settings-cart-checkout-appearance]] — the look of the new checkout.
- [[checkout-flow]] — the old checkout.
- [[settings-domains]] — the store's domains.
- [[marketing-cross-sell]] — cross-sell offers, shown in the new checkout's summary.

## Open questions

- The Bulgarian labels of the box and its options are kept in the admin's translation database, not the code; they are not recorded here yet.
