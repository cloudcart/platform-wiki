---
type: feature
nav_path: "Marketing → Cross Sell & UpSell → Trigger events & targets"
route_name: admin.cross_sell.diagram
route_path: /admin/marketing/cross-sell/diagram/{id?}
aliases: ["Cross-Sell trigger events", "Cross-Sell events", "Cross-Sell targets", "Cross-Sell ALL_EVENTS", "Cross-Sell allowed targets", "add_to_cart event", "return_page event"]
tags: [marketing, cross-sell, events, targets, conditions]
plan_gates: ["cross_sells"]
created: 2026-06-10
updated: 2026-12-11
source_count: 4
---

> Part of [[marketing-cross-sell]]. See the hub for the other aspects (offer form, display modes & discounts, filters & limits, view tracking, engine comparison).

# Cross-Sell — trigger events & targets

## Purpose

Every Cross-Sell offer fires on exactly **one trigger event** and is scoped by **target conditions** — the "when" and "against what" of the offer. They are set in the **Target** box of the **Products and Rules** tab of the [[cross-sell-offer-form]].

## Where to find it

Sidebar → Marketing → **Cross Sell & UpSell** → open or create an offer → **Products and Rules** tab → **Target** box.

## What the merchant can do here

### Pick a trigger event

The **Event** dropdown (`cross_sell[event]`) offers six events (label on the current screen, then the older screen's Bulgarian wording):

- `add_to_cart` **Add product to cart** (*Потребителя добави продукт в количката*);
- `cart` **View cart** (*Потребителя е в секцията Количка*);
- `checkout` **In checkout** (*Потребителя е в секция Финализиране на поръчката*);
- `checkout_select_payment` **Select payment method** (*Потребителя е на стъпка за избор на метод на плащане*);
- `checkout_select_shipping` **Select shipping provider** (*Потребителя е на стъпка за избор на метод на доставка*);
- `return_page` **Thank You Page** (*Страница при успешна поръчка*) — the only event after the order is placed.

### How each event shows on the storefront

When several active offers match, one is picked at random, before its products are checked: if the picked offer's products are all filtered out, the shopper sees nothing and no other offer is tried. **Display type** ([[cross-sell-display-discounts]]) decides what happens:

| Event | When it fires | Popup | Add matched to cart |
|---|---|---|---|
| `add_to_cart` | Add to cart, or a quantity change in the cart | Popup (the cart side panel is suppressed) | Products added; a popup only if **Display popup** = Yes |
| `cart` | Cart page load (not the cart side panel) | Popup | Products added; popup only if Display popup = Yes |
| `checkout` | Checkout page load, at most once an hour per offer and visitor (the only event with a time cap; the others are limited only by Max views and a dismissal) | Popup | Products added; popup only if Display popup = Yes |
| `checkout_select_shipping` / `checkout_select_payment` | The customer picks a shipping / payment method (only the methods named in the conditions, if any) | Popup | Ignored: these events show popups only |
| `return_page` | Thank-you page after a payment that was not cancelled; target conditions are matched against the **order's** products, since the cart is gone | Popup | Products added; popup only if Display popup = Yes |

The setting **Display single popup in checkout** limits the three checkout events' popups to one; it is in **Marketing → Cross Sell & UpSell** (`/admin/marketing/cross-sell`) → **Global settings** → *Other settings*. Nothing shows during a wallet top-up or gift-card checkout. No event is tied to viewing the product page; an `add_to_cart` offer fires when the product is added from it, as from anywhere else.

### The add-to-cart popup and the store's after-add action

The `add_to_cart` popup arrives with the add response, and the store's **Action after customer click on 'Buy now' button** ([[settings-cart-ui-behavior]]) still runs:

- **Forward to the checkout page**, or **Forward to the cart page** without the compact side cart: the shopper leaves the page, so the popup is not seen.
- **Forward to the cart page** with the compact side cart: the side panel stays closed and the popup shows.
- **Show confirmation popup**: both the confirmation and the offer open.
- **Do nothing**: a short "added" notice and the offer.

### Build target conditions

The **Target** box (*Setup when and on what conditions the offer appears*) holds the **Event** and, under **Where**, condition groups (**Group 1**, **Group 2**, … added with **Add new condition group**). Inside a group, conditions are joined by an **and / or** toggle between them; groups are alternatives (any group matching is enough). Each condition is one field, one operator and one value:

| Field | Operators | Matches when |
|---|---|---|
| product | is / is not / is empty | that product is in the cart |
| category | is / is not / contains | a product of that category is in the cart; **is** and **contains** also take its subcategories and products filed there as an additional category |
| vendor | is / is not | a product of that vendor is in the cart |
| collection | is / is not | a product of that smart collection is in the cart |
| cart | is exactly / is greater than / is less than | the cart subtotal compared with the amount |
| payment method | is / is not | the payment method picked (for **Select payment method**) |

Each product, category, vendor or collection condition is checked against the cart on its own: "category X and product A" means the cart holds some product of X and also product A, not one product that is both. For **Add product to cart**, product conditions look only at the product just added; the other conditions look at the whole cart.

The **cart** amount is the subtotal of the cart lines after product discounts and the discount code, before shipping; on the **Thank You Page** it is the order's subtotal. An offer's line discount is also kept only while the rest of the cart still meets its cart condition ([[cross-sell-display-discounts]]).

## Settings & fields

| Field | Key | Values |
|---|---|---|
| Event | `cross_sell[event]` | the six events above |
| Target conditions | `cross_sell[targets]` | condition groups, fields as in the table above |

## Business rules

- **Tags and segments are not targets.** To scope by tag, build a [[products-smart-collections|smart collection]] by tag and pick that collection.
- **No event fires on the product page.** The form offers the six events above. The older diagram's `product_details` event (set for a child of an auto-add parent) is fired by no storefront page, so such an offer never shows; an offer reaches the product page only as an **Add product to cart** offer when the product is added there.
- **"The cart contains X" is the `cart` (or `checkout`) event** with X as the target; `add_to_cart` reacts to the product just added. A matching product counts once, whatever its quantity. There is no quantity threshold; for "buy 2" use [[apps-cart-rules|Cart Rules]].

## Related

- [[marketing-cross-sell]] — hub.
- [[cross-sell-offer-form]] — the form; the **Target** box hosts these fields.
- [[cross-sell-display-discounts]] — display mode and the offer's discount.
- [[products-smart-collections]] — the `selection` target type; the tag-scoping workaround.
- [[products-products]] / [[products-categories]] / [[products-vendors]] — the other target operands.
- [[marketing-up-sell-diagram]] — the diagram page.

## Open questions

No outstanding questions.
