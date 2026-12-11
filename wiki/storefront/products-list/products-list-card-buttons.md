---
type: storefront-page
route_name: site.products
route_path: /products
themes_using: [all]
aliases: ["Buy button on the product card", "Add to cart from the listing", "Quick view", "Бърз преглед", "Показване на бутон \"Купи\"", "Показване на \"Бърз преглед\"", "Виж детайли", "Card Buy button with variants"]
tags: [storefront, listing, product-card, add-to-cart, quick-view]
created: 2026-11-18
updated: 2026-12-11
source_count: 3
---

> Part of [[products-list]]. The switches live in the products module, [[design-module-product-filters]].

# Product listing — the card's Buy button and Quick view

## Purpose

What the **Buy** button and the **Quick view** link on a product card in a category, search or other listing do, for each kind of product, and how they compare with the product page. Described for the shared card used by the standard themes; a theme that ships its own card can differ (see Theme variations).

## URL & route

Every listing page (categories, search, vendors, tags, collections, `/products`). The Buy button posts to the add-to-cart address of the product's variant ([[storefront-cart-script-interface]]); Quick view opens the product's own address in a pop-up window.

## How it loads

The buttons are part of the card markup and become active once the storefront scripts load.

## What the customer sees

The Buy button reads **Add to cart** (BG: *Купи*), **View details** (BG: *Виж детайли*) or **Quick View** (BG: *Виж*), depending on the product:

| Product | Button | What it does |
|---|---|---|
| No variants, has a price, can be sold | **Add to cart** | Adds one to the cart right from the card, then follows the store's **Action after customer click on 'Buy now' button** ([[settings-cart-ui-behavior]]). With the store's new quantity picker, an in-stock product also shows a quantity spinner. |
| No variants, status "on request" or "notify me" | The status's own button | Opens the inquiry or the notify-me form in a pop-up. |
| No variants, no price | **Quick View** | Opens the product in a pop-up. A price of 0.00 is a price: such a product gets Add to cart. |
| Has variants, out of stock | Out-of-stock state | Nothing is added. |
| Has variants, none chosen on the card | **View details** | Opens the product in a pop-up, where the shopper picks the variant. |
| Has variants, one already chosen (e.g. by a filter) | Add to cart | Adds that variant. |

**Quick view** (the magnifier on the card) opens the product's page in a pop-up window: the same variant pickers, status, price and buy button as the product page ([[product-detail]]).

How the pop-up is built: the link (`a._product-quick-view` with `data-ajax-modal`, pop-up class `product-details`) makes the storefront request the product's own address over AJAX. For an AJAX request the product page answers with JSON (`html` with the product's details markup, plus the scripts it depends on), and the storefront's pop-up helper builds the window from it. The same mechanism opens the **View details** and **Quick View** buttons, and the cart's "edit" pop-up ([[product-detail-loading]]).

**Statistics.** The pop-up is not a full page, so it fires no CloudCart Analytics product event and mints no visitor ID ([[analytics-event-capture]]); it is not counted as a product page view.

## Storefront behaviour

- **Statuses are respected.** An out-of-stock product or variant is not added; "on request" and "notify me" products get their form instead of a cart add ([[product-detail-buying]]).
- **Hidden prices hide the button.** When the store shows prices only to logged-in customers, guests see no Buy button on the cards.
- **The checks are the product page's checks.** A card add goes through the same validation as the product page (active product, existing variant, quantity limits).

## JavaScript behaviour

The card add uses the storefront's request helper, so the cart widgets refresh and the `cc.cart.product.addToCart` event fires as on the product page ([[storefront-cart-script-interface]]).

## Customisations available to the merchant

In the products module ([[design-module-product-filters]]):

- **Show "Add to cart" button** (BG: *Показване на бутон "Купи"*) — shows or hides the Buy button on the cards.
- **Show "Quick view" button** (BG: *Показване на "Бърз преглед"*) — shows or hides the Quick view link.

Apart from the Jobs, Summer and Zora themes, which draw their own cards, every theme draws the card's button with the same shared markup: each state is a `._button` inside the card's `._product-add` block. The **Add to cart** button also carries `add-cart-product`, **Quick view** carries `quick-preview`, the grey *Out of stock* label carries `_button-secondary`, and **View details** (a product with variants) is the button with `data-modal-class="product-details"` and no `add-cart-product` class. A rule in [[design-custom-assets]] can target one of them, inside a media query for phones only; the Theme Editor has no colour that applies to one screen size only.

What happens after a card add is the store's **Action after customer click on 'Buy now' button** (BG: *Действие след натискане на "Купи сега"*): **Forward to the checkout page** (*Изпрати към плащане*), **Forward to the cart page** (*Изпрати в количката*), **Show confirmation popup** (*Покажи попъп*), **Do nothing** (*Остани на същата страница*) ([[settings-cart-ui-behavior]]).

## Theme variations

The shared card is used by most standard themes. Some themes ship their own card template (Motivation and Summer among them); they follow the same Product Catalog Settings switches (Buy, price, compare, wishlist, Quick view, short description, characteristics), the same NEW / SALE / FEATURED ribbons, and the same Buy-button rules as above. The product name shows in full unless the block that lists the cards sets a length.

## Known issues / by-design vs bug

- **A product with variants shows "View details", not "Add to cart".** By design: the card cannot know which variant the shopper wants.
- **No Buy button for guests.** By design when prices are shown only to logged-in customers.

## Related

- [[products-list]] — the listing page.
- [[design-module-product-filters]] — the module with both switches.
- [[settings-cart-ui-behavior]] — what happens after an add.
- [[product-detail-buying]] — the product page's buy flow.

## Open questions

None.
