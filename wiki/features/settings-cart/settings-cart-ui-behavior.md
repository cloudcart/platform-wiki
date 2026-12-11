---
type: feature
nav_path: "Settings → Cart and checkout → Cart UI behaviour"
route_name: cart.settings
route_path: /admin/settings/cart
aliases: ["Cart bubble", "Cart bubble counter", "Cart icon visibility", "Cart sort order", "Cart animations", "Buy now action", "action_after_add_to_cart", "Side panel cart", "compact_cart_panel", "Merge cart on login", "merge_cart", "bubble_display_quantity", "cart_order_by"]
tags: [settings, cart, checkout, storefront, ui]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 3
---

> Part of [[settings-cart]]. See the hub for the other aspects (accounts, abandoned reminder, payment/shipping defaults, limits, checkout fields, Google Maps, marketing consent).

# Cart and checkout — Cart UI behaviour

## Purpose

The box on the Cart and checkout page that controls **storefront-side cart-UI behaviour** — what the cart icon looks like in the header, what number the bubble counter shows, how items are sorted inside the cart, what happens when the customer clicks "Buy now" or "Add to cart", whether the cart page renders as a slide-out side-panel or a full page, and whether anonymous carts merge into the customer's existing cart at login.

None of these settings affect what the customer can buy — they only shape the **storefront UI experience** around the cart.

## Where to find it

Sidebar → Settings → **Cart and checkout** → box **Cart appearance and animations** (`miscellaneous`). Header label rendered: *"Miscellaneous"*.

## What the merchant can do here

- Show or hide the cart icon in the storefront header.
- Choose whether the bubble counter shows **unique variants** count or **total quantity**.
- Choose how products are sorted in the cart: by **category** or by **addition order**.
- Enable / disable cart-button animations when the customer hits "Add to cart".
- Pick what happens after "Buy now" / "Add to cart" — jump to checkout, jump to cart page, show a confirmation popup, or do nothing.
- Render the cart page as a slide-out side panel instead of a full page.
- Merge an anonymous cart into the customer's existing cart at login.

## Settings & fields

### Box: Cart appearance and animations (`miscellaneous`)

| Field / Control | What it does | Notes |
|-----------------|--------------|-------|
| **Show cart icon at the site header** (`show_cart`) | Toggle visibility of the cart icon in the storefront's top navigation. | |
| **How to display the cart bubble** (BG: *Показване на балончето на количката*) (`bubble_display_quantity`) | `variants` = **Number of unique products in the cart** (*Брой уникални продукти в количката*) / `quantity` = **Total amount of products in the cart** (*Общо количество на продуктите в количката*). | Default `variants`. |
| **Sort products in cart by** (`cart_order_by`) | `category` / `id` (addition order). | |
| **Enable cart button animations** (`checkout_animation`) | Whether "Add to cart" triggers a small animation on the storefront. | |
| **Action after customer click on 'Buy now' button** (BG: *Действие след натискане на "Купи сега"*) (`action_after_add_to_cart`) | **Forward to the checkout page** (*Изпрати към плащане*) / **Forward to the cart page** (*Изпрати в количката*) / **Show confirmation popup** (*Покажи попъп*) / **Do nothing** (*Остани на същата страница*). | |
| **Show 'Cart page' as a side panel** (`compact_cart_panel`) | Renders the cart page as a slide-out side panel instead of a full page. | Help block: *"Works only with Forward to the cart page function."* |
| **Merging carts** (`merge_cart`; BG *Обединяване на количките*) | At login, if the customer had an old anonymous cart, its products are merged into the now-logged-in cart. | Help block: *"At the entrance, if the customer had an old cart with products, add them to the new cart"*. |

## Business rules

### What the side-panel switch changes

`compact_cart_panel = ON` (the default for new stores) does two things. Clicking the header cart icon opens the cart as a side panel instead of the cart page, whatever the post-add action. After an add to cart, the panel opens only when the action is **Forward to the cart page** (`go_to_cart`); with the other actions the add behaves as listed below. The help block *"Works only with Forward to the cart page function"* refers to that post-add part.

### Bubble counter modes give different numbers for multi-variant carts

`bubble_display_quantity = variants` shows the **count of unique cart lines** (e.g., a cart with "Red T-shirt × 3 + Blue T-shirt × 2" shows `2`). `bubble_display_quantity = quantity` shows the **total unit count** (the same cart shows `5`).

### `cart_order_by = category` groups by product taxonomy

Picking `category` groups cart lines by the product's primary category. This is useful for grocery / multi-section stores where the customer wants to see "Dairy" items together. `id` falls back to addition order — items appear in the cart in the order the customer added them.

### Merge-cart-on-login is one-way

When the customer logs in with a cart built as a guest and also has a cart saved from an earlier visit, the saved cart's lines are **added to the current cart** and the saved cart is deleted, so the customer ends up with the union. This is one-way: nothing un-merges it.

With the setting off (`merge_cart = no`), the cart built as a guest stays the active cart and is attached to the account; the lines of the earlier saved cart are not added to it.

### "Buy now" actions affect single-product pages, not multi-product checkout

`action_after_add_to_cart` describes what happens immediately after a customer clicks an Add-to-cart / Buy-now button on a product detail page or a listing card ([[products-list-card-buttons]]) — it does NOT govern what happens when the customer hits the final checkout button. The four options:

- `checkout_redirect` — skip the cart entirely, go straight to checkout.
- `go_to_cart` — open the side panel when `compact_cart_panel` is on, otherwise navigate to the cart page.
- `show_popup` — display a confirmation modal listing what was just added; the customer can choose to continue shopping or proceed.
- `stay_on_page` (**Do nothing**) — no navigation; a short *added to cart* notice shows for half a second and the bubble counter updates.

The first three are the common choices; `stay_on_page` is used by stores where the customer often adds many items before reviewing.

### Cart icon hidden hides the bubble too

`show_cart = no` removes the cart icon from the storefront header entirely. Customers can still reach the cart via direct URL, but it's effectively a checkout-funnel-only flow. Bubble counter settings (`bubble_display_quantity`) become moot when the icon itself isn't rendered.

### Animations are theme-cooperative

`checkout_animation = ON` triggers the storefront's add-to-cart animation, but the actual animation is implemented in the active theme. Themes that don't implement an animation handler will silently ignore the setting. Most stock CloudCart themes support it.

## Related

- [[settings-cart]] — hub.
- [[cart]] — the cart entity rendered by these UI rules.
- [[checkout-flow]] — end-to-end checkout sequence; the `action_after_add_to_cart` rules feed into this.
- [[settings-cart-accounts-registration]] — sibling aspect; affects whether anonymous carts exist at all (guests-only / both modes).
- [[customer]] — the customer entity whose login triggers merge-cart logic.
- [[storefront-architecture]] — storefront rendering pipeline that reads these UI settings at page load.

## Open questions

_None._
