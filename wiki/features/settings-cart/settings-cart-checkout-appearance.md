---
type: feature
nav_path: "Settings → Cart and checkout → Checkout → Edit appearance"
route_name: cart.settings.appearance
route_path: /admin/settings/cart/appearance
aliases: ["Checkout appearance", "Edit appearance", "Checkout look", "Checkout design", "Checkout colours", "Ready designs", "checkout_v2_appearance"]
tags: [settings, cart, checkout, checkout-v2, design]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 2
---

> Part of [[settings-cart]]. Reached from the [[settings-cart-checkout-switch]] box.

# Checkout appearance (new checkout editor)

## Purpose

A full-window editor where the merchant sets how the [[checkout-v2|new checkout]] looks: the page layout, a ready design, a colour palette or single colours, the corners, and the logo's position and width, with a live preview of the Checkout and Thank you pages on desktop and phone. Changes are kept as a draft that only the editor shows; **Publish** makes them what every buyer sees.

**For now the editor is open only to CloudCart staff**, like the switch that leads to it. A merchant signed in normally who opens the address is sent back to the Cart and checkout page.

## Where to find it

Sidebar → Settings → **Cart and checkout** → box **Checkout** → **Edit appearance**. The button shows once the new checkout is in preview or on. Direct address: `/admin/settings/cart/appearance`.

The top bar holds: a back arrow (**Back to Cart and checkout**), the title **Checkout appearance** with a status badge, the page switch **Checkout** / **Thank you**, the device switch **Desktop** / **Phone**, and the buttons **Discard** and **Publish**. The settings sit in a panel on the left, the preview in the middle.

## What the merchant can do here

- Pick a ready design, or set the layout, colours, corners and logo one by one.
- Preview the Checkout and Thank you pages on desktop and phone as changes are made.
- Publish the draft to every buyer, or discard it and go back to the published look.

## Settings & fields

The panel has five folding groups.

### Ready designs

One click sets the layout, all eight colours, the corners and the logo's position; the logo's width stays as it was.

| Design | Layout | Palette | Corners | Logo |
|---|---|---|---|---|
| Minimal | Receipt | Black and white | Square | centre |
| Classic | Classic | Navy | Small | left |
| Soft | Cards | Lavender | Large | centre |
| Warm | Classic | Sand | Medium | left |
| Fresh | Cards | Mint | Large | left |
| Bold | Brand panel | Sunflower | Square | left |
| Boutique | Receipt | Blush | Large | centre |
| Dark | Brand panel | Espresso | Medium | centre |

### Layout

How the page is arranged on a wide screen. Under the choices: the chosen layout's description, then *"On a phone every layout is one column."*

| Layout | Description shown |
|---|---|
| **Classic** (default) | *"The form, and the order summary in its panel beside it."* |
| **Brand panel** | *"The order summary first, in the buttons' colour, with the logo."* |
| **Cards** | *"Each step a card on a tinted page."* |
| **Receipt** | *"One narrow column: the order as a receipt above the form."* |

### Logo

- **Logo position**: *Logo on the left* (default), *Logo in the centre*, *Logo on the right*.
- **Logo width**: a slider from 80 to 300 px in steps of 10, default 160 px.
- The logo itself is the one in [[settings-brand]]: *"The logo is the one set in Settings → Brand."* Without a logo the slider is disabled and the note reads *"The store has no logo, so its name is shown and the width does not apply. Add a logo in Settings → Brand."*

### Colours

A palette row first: **Default** (the checkout's own colours) and 16 palettes: Graphite, Forest, Ocean, Terracotta, Plum, Midnight, Sand, Blush, Lavender, Mint, Navy, Sunflower, Coral, Espresso, Forest night, Black and white. A palette sets all eight colours; each can still be changed by hand afterwards.

Then the eight colours, each a colour picker that takes `#RRGGBB` (otherwise *"Enter a colour as #RRGGBB"*):

| Colour | Default | When left empty |
|---|---|---|
| **Background** | `#ffffff` | default |
| **Field background** | `#ffffff` | follows Background |
| **Chosen option background** | `#ebf2fb` | a light tint of Links and selected options |
| **Text** | `#000000` | default |
| **Links and selected options** | `#005bd1` | default |
| **Buttons** | `#005bd1` | follows Links and selected options |
| **Order summary background** | `#f5f5f5` | default |
| **Order summary text** | `#000000` | default |

An empty field shows, greyed, the colour the checkout will use.

**Contrast warnings** appear under the colour they concern when the preview finds a pair hard to read: *"The text is hard to read on the background."*, *"The text in the fields is hard to read on their background."*, *"The text on the chosen option is hard to read on its background."*, *"The order summary's text is hard to read on its background."*, *"Links and selected options are hard to see on the background."*, *"The words on the buttons are hard to read on their colour."* The warnings are advice; they do not stop publishing.

### Corners

**Square**, **Small**, **Medium** (default), **Large**: how rounded the corners of the checkout's fields, buttons and boxes are.

## Business rules

- **Draft and published.** Every change is kept as the store's draft a moment after the last edit (a colour drag or a slider move counts as one change, kept on release; a change made just before leaving the editor is kept too). The draft shows only in the editor; buyers see the published look. The badge reads *Saving…*, *Draft: not published*, *Published* or *The draft could not be saved*.
- **Publish** keeps the latest change, then makes the draft the look every buyer gets (toast *"Published: buyers see the new appearance"*).
- **Discard** asks *"Discard the changes?"* — *"The checkout goes back to the appearance buyers see now."* — and drops the draft. Both buttons are active only while there is something unpublished.
- **The preview** draws the real checkout page with the store's name, logo, language, currency and checkout settings, filled with a made-up cart and order (two products, an address, a courier, cash on delivery). No real cart, buyer or order is shown.
- **Off is allowed.** With the new checkout off, the editor still opens and shows *"The new checkout is off for this store. What you set here shows when it is turned on in Cart and checkout."*
- **Only valid values are kept**: the listed layouts, corners and logo positions, a whole-number width from 80 to 300, colours as `#rrggbb` (stored in lower case). A value left unset uses the checkout's own default.
- **The look applies only to the new checkout.** The old checkout is not changed by it.
- If the editor cannot load: *"The checkout's appearance could not be loaded. Reload the page to try again."*

## Related

- [[settings-cart]] — hub.
- [[settings-cart-checkout-switch]] — the switch to the new checkout, where **Edit appearance** lives.
- [[checkout-v2]] — the new checkout the look applies to.
- [[checkout-v2-order-thank-you]] — the Thank you page shown in the preview.
- [[settings-brand]] — the store logo the checkout shows.

## Open questions

- The Bulgarian labels of the editor are kept in the admin's translation database, not the code; they are not recorded here yet.
