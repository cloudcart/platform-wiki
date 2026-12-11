---
type: storefront-page
route_name: checkout-v2
route_path: /checkout/v2/c/:id
themes_using: [none]
aliases: ["New checkout order summary", "Checkout blocks", "checkout_block", "line_field", "Cross-sell in the checkout summary", "Bumper Offer in the checkout", "Вашата поръчка", "Код за отстъпка", "Приложи", "Може да харесате също", "Предложение до целта", "Изтича след", "Спестявате"]
tags: [storefront, checkout, checkout-v2, summary, discounts, cross-sell, bumper-offer, countdown, metaobjects]
created: 2026-12-11
updated: 2026-12-11
source_count: 3
---

# New checkout: order summary, offers and blocks

## Purpose

The **order summary** of the [[checkout-v2|new checkout]]: the lines, discount codes, the totals, the cross-sell offer, the Bumper Offer nudge, the countdown discount, and the merchant's own content blocks and product fields, added without code.

> Part of [[checkout-v2]]. See the hub for the other aspects (entry, contact, delivery, payment, Thank you, tracking).

## URL & route

A part of the checkout page `/checkout/v2/c/<id>`. On a computer it stands to the right of the form; on a phone it is folded behind a bar under the header (**Show the order summary**, with the total).

## How it loads

The summary is the cart as the platform prices it. After every change (address, courier, payment method, code, offer) the cart is read again and the summary redrawn; amounts that are being re-priced show placeholders until they arrive.

## What the customer sees

### The lines

Each line: the picture with the quantity on it, the title, the variant, the chosen options and uploaded files (as links), and the price, struck through over the discounted price when there is one. Under the title, where they apply:

- a **bundle**'s products, which the buyer can fold and unfold;
- the **subscription** plan's name ([[apps-subscriptions]]);
- the **GARAN** durability badge, which opens the full label ([[apps-garan-label]]);
- each discount that took something off the line, with its amount;
- **Only 2 left** / **Sold out** and the platform's own warnings for the line;
- the merchant's product fields (`line_field` blocks, below).

### Discount codes

A **Discount code** (*Код за отстъпка*) field with **Apply** (*Приложи*). Each code on the cart shows as a tag with ✕ to take it off. A refused code turns the field red with the platform's reason. A code the cart does not qualify for yet stays, marked *"The cart doesn't meet this code's conditions yet."* Codes that the store allows together stay together; a code that cannot be combined with those on the cart takes their place, as in the old checkout ([[discount-stacking]]).

### Totals

The rows above the total are the store's own totals rows, in the store's order and with its names: subtotal, discounts (as negative amounts, with their rate), shipping, fees. Until a delivery is chosen the shipping row says **Enter shipping address**; once chosen it says the way and the courier, for example *"To a DPD office"*. Under the **Total**: the VAT included (*"Including 20,00 € VAT"*) and **You save …** when the order has discounts. When the buyer's wallet pays a part, the summary shows **Total price**, the wallet's row and **Total due**.

The cart rules' messages ([[apps-cart-rules]]) stand above the totals.

## Storefront behaviour

### Cross-sell

The cross-sell offer the store would show on the cart page ([[marketing-cross-sell]]) shows **in the summary, under the lines**, never as a pop-up: the offer's title (or **You may also like**, *Може да харесате също*), a card per product with its picture, the offer's price over the regular price, a variant choice, and **Add** (or the offer's own button text). Several products are one card at a time, with arrows (*1 of 3*). An offer set to **Add matched to cart** is not added on its own here: its products are listed together with one **Add all** button. The offer is counted as viewed when shown; a product taken leaves the track and the summary re-prices.

### Bumper Offer

With the Bumper Offer app ([[apps-bumpcart]]), the summary shows the merchant's sentence with what is left to the goal, in bold, then the products that close the gap, at their own price, with **Add**. The block has no heading of its own (screen readers announce it as *Toward your goal*, *Предложение до целта*). A product taken is counted for the app; past the goal the block goes.

### Countdown discount

A countdown discount ([[marketing-discounts-countdown]]) **starts when the checkout opens**, as it starts when the old checkout first shows it. It is shown in the summary only, without the old checkout's pop-up and its animation. Its line in the totals shows the rate and the time left (*"30.00% · Ends in 13:52"*), with the merchant's words for the offer behind an ⓘ. If no discount line names it, a countdown box stands above the totals. When the time runs out, the timer goes.

### The merchant's blocks (`checkout_block`)

The merchant adds content to the checkout through a metaobject ([[metaobjects-definitions]]) of type **`checkout_block`**, with storefront access on. Each active entry is a block (draft entries are not shown; up to 50 are read). The checkout draws them with its own design, so no merchant code or markup reaches the page.

| Field (key) | Meaning |
|---|---|
| `placement` | Where: `header`, `express`, `contact`, `delivery`, `payment`, `before_button`, `summary`, `footer`, `thank_you` |
| `kind` | `banner`, `text`, `badges`, `image`, `benefits`, `link`, or `line_field` |
| `title`, `body` | A bold first line and plain text |
| `tone` | For banners: `info` (default), `success`, `warning` |
| `image` | The picture of an `image` block |
| `items` | The entries of `badges` and `benefits` |
| `link_url`, `link_text` | A `link` block (`http`/`https` only) |
| `position` | Order within a place, lowest first |
| `min_total`, `max_total` | Shown while the cart's subtotal is within them |
| `delivery` | Shown for these ways: `ADDRESS`, `OFFICE`, `LOCKER`, `MARKETPLACE` |
| `countries` | Shown for these delivery countries (ISO codes) |
| `collection` | Shown while the cart holds a product of this collection |

A condition left empty always holds. Blocks follow the form as it changes (a block for `OFFICE` appears when the buyer picks an office). On the Thank you page the conditions are not applied.

**Product fields under the lines:** an entry of kind `line_field` names a product metafield in `metafield` (`namespace.key`, its definition readable by the storefront, see [[metafields-definitions]]) and a label in `title`. The value shows under each line of that product, for example *"Production time: 5 days"*. Text, number, date and true/false values are shown.

## JavaScript behaviour

None of the store's scripts run here; see [[checkout-v2]].

## Customisations available to the merchant

- Blocks and line fields: the `checkout_block` metaobject, entries managed in [[metaobject-entries-admin]].
- The summary's colours: [[settings-cart-checkout-appearance]].

## Theme variations

None: the theme's checkout texts and summary templates are not used.

## Known issues / by-design vs bug

- Cross-sell and Bumper Offer are in the summary instead of a pop-up, by design.

## Related

- [[checkout-v2]]: hub.
- [[checkout-step-sidebar]]: the old checkout's summary column.
- [[checkout-step-discount]]: the old checkout's code field.
- [[metafields-metaobjects]]: metafields and metaobjects.

## Open questions

- None.
