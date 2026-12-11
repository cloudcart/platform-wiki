---
type: feature
nav_path: "Marketing → Cross Sell & UpSell → Display modes & discounts"
route_name: admin.cross_sell.diagram
route_path: /admin/marketing/cross-sell/diagram/{id?}
aliases: ["Cross-Sell display type", "Cross-Sell popup vs add to cart", "Cross-Sell discount type", "Cross-Sell free product", "Cross-Sell free gift", "Cross-Sell free shipping offer", "Conditions for display", "Number of offers", "Add discount to the cross sell offer"]
tags: [marketing, cross-sell, display, discounts, actions]
plan_gates: ["cross_sells"]
created: 2026-06-10
updated: 2026-12-11
source_count: 4
---

> Part of [[marketing-cross-sell]]. See the hub for the other aspects (offer form, trigger events, filters & limits, view tracking, engine comparison).

# Cross-Sell — display modes & discounts

## Purpose

Once an offer's trigger fires, two things decide what the customer experiences: **how** the offered products are surfaced (popup or automatic add) and **what discount** rides along with them. Both are set on the **Products and Rules** tab of the [[cross-sell-offer-form]]: the **Conditions for display** box and the **Discount** box.

## Where to find it

Sidebar → Marketing → **Cross Sell & UpSell** → open or create an offer → **Products and Rules** tab.

## What the merchant can do here

### Conditions for display

- **Display type** (`cross_sell[display_type]`) — **Display popup** or **Add matched to cart**.
- **Number of offers** (`cross_sell[products_limit]`) — how many offered products are taken: 1, 2, 3, 4, 5, 6, 8 or 10 ([[cross-sell-filters-limits]]).
- **Display popup with added products** (`cross_sell[meta][display_popup]`) — Yes / No. It matters only with **Add matched to cart**: Yes shows a closable popup of the products just added; No adds them silently, unless the offer has a follow-up ("yes") offer, whose popup then opens. Per event: [[cross-sell-trigger-events]].
- **will offer** (`cross_sell[actions]`) — the offered products, in offer groups (**Offer 1**, **Offer 2**, … joined by **Also offer**).

### Discount

- **Add discount to the cross sell offer** switch (`cross_sell[type]`: off `simple`, on `extended`) — shows the fields below.
- **Discount type** (`cross_sell[discount_type]`) — **Percent**, **Fixed amount**, **Shipping** or **Free product**.
- **Discount value** (`cross_sell[discount_percent]`) — shown only for **Fixed amount** (an amount in the store currency, taken off the product's price) and **Percent** (a plain percentage: 15 means 15 %).

## Settings & fields

| Field | Key | Values |
|---|---|---|
| Display type | `cross_sell[display_type]` | popup / add_to_cart |
| Number of offers | `cross_sell[products_limit]` | the form offers 1–6, 8, 10 |
| Display popup with added products | `cross_sell[meta][display_popup]` | Yes / No |
| Offered products | `cross_sell[actions]` | offer groups of product / category / vendor / collection conditions |
| Discount switch | `cross_sell[type]` | `simple` / `extended` |
| Discount type | `cross_sell[discount_type]` | `percent` / `fixed` / `shipping` / `free_product` |
| Discount value | `cross_sell[discount_percent]` | amount or percentage; not used by Shipping and Free product |

## Business rules

### Which products are offered

Inside an offer group, conditions are joined by the **and / or** toggle between them; groups are alternatives, so a product matching any group is offered. Each condition takes one value: product is / is not / is empty, category is / is not / contains (with subcategories), vendor is / is not, collection is / is not. "Category X and product A" in one group therefore offers only products that are both. Bundles, gift cards and wallet top-ups are never offered; which products pass the hide filters is on [[cross-sell-filters-limits]].

### Display modes compared

| Display type | What the shopper gets |
|---|---|
| **Display popup** | A popup of the offered products, each with **its own** add-to-cart button (its text is the offer's **Button text** when set); a product with variants first shows an option button that opens its variant choice. No single button takes the whole set. After one product is added, the popup stays open: that product's button is replaced by the add message and the others can still be added. On the checkout page, an offer with no follow-up offer closes 2 seconds after an add. **No, thanks** (the cancel text) closes it and counts as a dismissal; an add counts as acceptance. |
| **Add matched to cart** | Every product taken for the event (up to **Number of offers**) is added at once, without asking: one unit of its default variant (the variant's minimum quantity when stock is tracked). There is no accept or decline step. |

In the [[checkout-v2|new checkout]] neither type opens a popup: the offer shows in the order summary, and an **Add matched to cart** offer waits for the buyer's **Add all** ([[checkout-v2-summary-offers]]).

### The discount belongs to the cart line

The discount belongs to the **cart line added through the offer**, not to the popup. It is worked out again on every cart read and shows as a line discount named after the offer's title. **Free product** makes the line free (100 % off). **Shipping** adds no line discount: while a line added through the offer is in the cart, the order's delivery is free, shown as a shipping discount named after the offer.

- Closing the popup without choosing adds nothing; the same product added another way gets no discount.
- The line keeps its discount while the cart still holds the product that triggered the offer, and while the rest of the cart still meets the offer's **cart** amount condition, if it has one. When either stops holding, the discount drops and the line stays in the cart at its own price. Offers on the Thank You Page and auto-add offers at checkout skip the trigger-product check.
- A **Free product** line is different: each time a line is removed from the cart, every free gift's offer is checked again against the cart as it now is, and a gift whose offer no longer matches is **removed from the cart**. A lower quantity or a lower total without a removal does not run this check.
- The discount does not re-check the offer's status or dates; it ends only if the offer is deleted.

### Free lines keep their quantity

A cart line whose total is 0 or less, such as a free gift or a product priced 0.00, cannot have its quantity changed, on the classic storefront and through the Storefront API alike. Together with the auto-add rule that never adds a product already in the cart ([[cross-sell-filters-limits]]), one event gives one unit of each gift.

## Related

- [[marketing-cross-sell]] — hub.
- [[cross-sell-offer-form]] — the form; the Products and Rules tab hosts these fields.
- [[cross-sell-filters-limits]] — the hide filters and the number of offers.
- [[cross-sell-trigger-events]] — events and target conditions, including the cart amount.
- [[marketing-discounts]] — the catalog discount machinery the offer attaches to.
- [[marketing-up-sell-diagram]] — the diagram page.

## Open questions

None.
