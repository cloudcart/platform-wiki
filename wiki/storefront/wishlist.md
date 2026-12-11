---
type: storefront-page
route_name: site.account.wishlist
route_path: /account/wishlist
themes_using: [all]
tags: [storefront, wishlist, favorites, customer-account]
created: 2026-06-08
updated: 2026-12-11
source_count: 3
---

# Wishlist (storefront)

## Purpose

The customer's saved-for-later product list. Each saved item shows the same product card as in a category listing, plus a heart icon that becomes "active" on the source listing page. Visible from the main account area and reachable via the heart icons in the header / product cards.

## URL & route

- **Page route:** `GET /account/wishlist` — route name `site.account.wishlist`, inside the customer account section (signed-in customers only).
- **Add / remove (toggle) action:** `GET /wishlist/action/{id}` — route name `add-to-wishlist`. Toggles product `{id}` in the active wishlist (add if absent, remove if present).
- **Header dropdown:** `GET /wishlist/menu` — route name `wishlist.menu`. Returns the compact panel HTML for the header heart-icon dropdown.
- **Compact account view (AJAX):** `GET /account/wishlist/compact` — route name `site.account.wishlist.compact`, AJAX requests only.

## How it loads

1. The page is served by the customer-account controller inside the account layout; the toggle and header-dropdown endpoints belong to a separate wishlist controller.
2. `templates/wishlist.tpl` is a one-line shim that includes `wishlist/list.tpl`.
3. `wishlist/list.tpl`:
   - Sets SEO via `$module->setSeo("wishlist")`.
   - Renders the breadcrumb, the section title `sf.global.act.wishlists`, and the product grid using the theme templates with image size `600x600` and responsive `image_srcset`.
   - Adds pagination via the theme templates.
4. Only signed-in customers have a wishlist: a visitor who clicks the heart is sent to the login page instead. The wishlist is saved on the customer record, so it survives across devices.

## What the customer sees

- Breadcrumb: **Home › Wishlists**.
- Section title (`<h1>` "Wishlists").
- Grid of product cards. Each card uses the same template as category listings, which means:
  - Image (`600x600` thumb), name, price (sale & old price when applicable), labels (new / sale / featured).
  - The "favourite" heart on each card is rendered in active state (`_product-add-to-favorite active`) because the product is already in the list.
  - "Add to cart" button when the product is purchasable.
- Pagination bar.
- Empty state: the `js-empty-on-ajax` flag means after the last item is removed the container collapses to an empty message (the empty-state copy is in the products list template — verify).

## Storefront behaviour

- **Toggling from a product card** — the heart icon `_product-add-to-favorite` has `data-id="{$product->id}"` and `data-module="product-wishlist"`. The storefront's `product-wishlist` data-module posts to `add-to-wishlist` and flips the `active` class plus the label text (`sf.global.add.to.favorites` ↔ `sf.global.remove.from.favorites`).
- **Header dropdown** — the heart icon in the site header fetches `wishlist.menu` and displays a compact list.
- **Visitors** — a visitor who is not signed in cannot save a product; the heart sends them to the login page.
- **Which saved products are shown** — the wishlist page and the `wishlist.menu` panel show a saved product while it is **Published**, not a draft, **not Hidden**, and inside its publishing window (on stores with Store Locations, also available in the visitor's chosen location). Out-of-stock products stay on the list (see [[product-visibility]]). A product that is unpublished, saved as a draft, Hidden, or outside its publishing window is not shown, but it stays saved and shows again once it is visible again. A deleted product leaves the list. Saved products are listed newest first.
- **Compact panel** (`site.account.wishlist.compact`) — shows the latest saved products (10 unless the theme's widget sets another limit) by the category-listing rules: Hidden products are left out, and out-of-stock products are left out when the store does not show out-of-stock products in listings (applied by the search index, see [[design-module-product-filters-out-of-stock]]).
- **Removal from the wishlist page** — clicking the active heart on a product card calls `add-to-wishlist/{id}` again; the controller toggles → product disappears from the grid (AJAX, no full reload, via `js-empty-on-ajax`).

## JavaScript behaviour

- `js-wishlist` — wrapper on the wishlist page's products container; flags the page as a wishlist context.
- `js-empty-on-ajax` — instructs the storefront framework to collapse the container to an empty-state when the last child is removed.
- `js-products-container` — generic products grid wrapper that the storefront JS targets for AJAX updates.
- `_product-add-to-favorite` with `data-module="product-wishlist"` — heart-icon toggle on every product card (in listings, on the product page, and on the wishlist itself).
- `js-wishlist-compact` with `data-module="wishlist-compact"` and `data-ajax-box="{route('site.account.wishlist.compact')}"` — the header dropdown panel.

## Customisations available to the merchant

- **Theme editor / product list module settings** — `listing_show_wishlist` flag in `$list_widget_settings` controls whether the heart icon appears on category / search / wishlist listings.
- **Heart icon styling** — pure CSS per theme.
- **Header dropdown** — included or omitted per theme (look for `wishlist/compact` partial in the header).
- The merchant cannot delete a customer's wishlist from admin (verify); they can only remove products globally.

## Theme variations

- Themes that bundle a compact header dropdown render the theme templates; minimal themes skip it.
- The wishlist page itself reuses the same product list partial as category pages, so visual differences come from each theme's product-card styling.
- A few themes show wishlist counts in a badge over the heart icon (verify which themes).

## Known issues / by-design vs bug

- There is no wishlist for visitors who are not signed in; the heart asks them to log in first.
- `add-to-wishlist/{id}` is a TOGGLE, not an idempotent "add" — clients that call it twice end up with the product removed again.
- The [[headless-storefront-api]] has no toggle: `customerWishlistAdd` saves a product (a second call keeps it and returns the item already saved) and `customerWishlistRemove` removes it; both need the signed-in customer's access token.
- Removing the last item triggers `js-empty-on-ajax` to show the empty state without a full reload; if a theme's empty-state copy is missing the container looks visually empty.

## Related

- [[storefront-architecture]]
- [[storefront-known-issues]]
- [[compare]]
- [[product-visibility]] — the flags that decide where a product appears.

## Open questions

- Confirm whether `listing_show_wishlist` is a per-module setting (Theme Editor) or a global storefront flag.
- Confirm the empty-state copy and selector used by `js-empty-on-ajax`.
