---
type: feature
nav_path: "Apps → Local Pickup (Stores) → Stores → Products (per-store stock)"
route_name: apps.stores.products
route_path: /admin/apps/stores/products/{id}
aliases: ["Check warehouse availability", "Per-store stock", "Local Pickup quantities", "Store products", "Products in store", "Quantity in this store", "Per-store inventory"]
tags: [apps, stores, local-pickup, inventory, stock, quantity, pricing]
plan_gates: ["stores"]
created: 2026-06-10
updated: 2026-12-11
source_count: 4
---
# Local Pickup — per-store stock

## Purpose

> Part of [[apps-stores]]. See the hub for the other aspects (managing locations, shipping + payment methods).

Documents how Local Pickup tracks **stock per physical store**: each store has its own product list with quantities, the switch that hides stores without stock at checkout, the absence of per-store pricing, other sources of store quantities, and the JSON-API per-store stock surface. The switch that sums store quantities into the product quantity is on [[apps-stores-settings]].

## Where to find it

Sidebar → Apps → **Local Pickup** → **Stores** tab → click a store's **Products** count. Address: `/admin/apps/stores/products/{id}` (route `apps.stores.products`); the page is titled *"Products in {store}"*, with a back arrow to the stores list.

## What the merchant can do here

- See the store's products, with **Product** and **Quantity** columns, sortable, searchable and filterable.
- **Add product** to the store.
- **Edit** a product's quantity in the store.
- **Remove** a product from the store (*"Remove this product from the store? Its quantity in the store is deleted."*), one at a time or in bulk (*"Product removed from the store"* / *"Products removed from the store"*).

### What the merchant CANNOT do here
- Set a per-store price — pricing is product-level across all stores (see Business rules).

## Settings & fields

### The quantity window

**Add product**, or **Edit** on a row, opens a window (titled **Add product** or **Edit quantity**):

| Field | Notes |
|---|---|
| **Product** | *"Search for a product"*. |
| **Quantity in this store** | For a product with options, a choice: **One quantity for the product** or **A quantity for each variant** (one field per variant, with its name and SKU). A product without options has one quantity. |

Saving: *"Quantity saved successfully"*. Switching a product from one kind to the other replaces its old store quantities. Empty page: *"No products in this store yet"* — *"Add a product and set how many pieces of it this store has."*

## Business rules

### Store quantities and the product quantity

By default a store quantity lives alongside the product's own quantity, which is what the storefront sells from. With **Sum the store quantities into the product quantity** on ([[apps-stores-settings]]), each variant's quantity is kept equal to the sum of its store quantities, and a change in a store recalculates it. See [[inventory-variant-model]] for how the variant quantity drives in-stock logic.

Orders do not change store quantities in this app: a Local Pickup order and a courier order both decrement only the product's own quantity. Store quantities move with orders only when [[apps-store-locations]] is installed, which takes the order's quantity off the store of the visitor's geo zone and returns it on cancellation (see [[api-store-quantity]]).

### Which stores checkout offers: the "Check warehouse availability" switch

Per-store stock decides pickup only when the Local Pickup shipping method has **Check warehouse availability** switched on (Settings → Shipping → the Local Pickup method; [[apps-stores-main-shipping-payment]]). Its note reads *"When enabled, Local Pickup shows only the stores that have all cart products in stock. Stores missing any item are hidden."*

- **On:** checkout lists only the stores that hold every product of the cart. When no store holds them all, Local Pickup is not offered for that cart. The choice is checked again when the customer continues; if the store ran out meanwhile, the message is *"The selected store no longer has all order items in stock. Please choose another store."* (*"Избраният обект вече няма наличност за всички продукти от поръчката. Моля, изберете друг обект."*).
- **Off:** every active store selected on the method (with an address) is offered, whatever its stock.

There is no automatic switch to a different store.

### No multi-store visibility filter on the storefront

The storefront does **not** filter the public product list by the customer's nearest store. The customer sees every product the catalog has; the per-store check happens only when Local Pickup is chosen at checkout. There is no "show me what's in stock at store X" filter on the listing pages.

### No per-store pricing

The Stores app does not store per-location prices. A product has one price + one discount across all stores. To run a different price per location, the merchant uses another approach (separate products, [[apps-multilang]] sister stores, or [[customers-custom-groups]] for customer-group-based pricing).

### Loading per-store stock from files and other systems

The app shows in the admin sidebar as **Local Pickup** (Bulgarian: **Магазини**). Besides the quantity window, per-store quantities can come from:

- [[apps-xml-sync]] and [[apps-xml-import]] — while this app is installed, their mapping offers store name + store quantity rows. A store is matched by its name and created if missing; a quantity under 1 removes that store's row.
- [[apps-google-sheets]] — the **Stores** column adds one row per store (Store ID, Store name, Quantity); Download writes those quantities back to existing stores by Store ID.
- [[apps-microinvest]] — each Microinvest object's quantity becomes a store, created by name; [[apps-universum]] also syncs per-store quantities.
- The API resource below.

The product CSV import has no per-store field. These sources write the per-store rows and the overall quantity separately; turning the Sum switch on adds them up for every variant that has store quantities.

### Programmatic access

Per-store stock is exposed through a SEPARATE JSON-API v2 resource — see [[api-store-quantity]] — keyed on the `(shop_id, product_id, variant_id)` triple. That resource exposes full CRUD for ERP integrations syncing per-warehouse inventory levels. The store resource itself (the physical locations) is **read-only** via the API — see [[api-stores]]. Both endpoints are app-gated. See [[json-api-v2]] for authentication, rate limit, and the side-effects principle.

## Related

- [[apps-stores]] — hub.
- [[inventory-variant-model]] — how the variant quantity drives in-stock logic (the Sum switch writes into it).
- [[apps-stores-settings]] — the Sum switch.
- [[inventory-tracking]] — the platform-wide inventory model.
- [[products-products]] — products linked to stores.
- [[api-store-quantity]] — JSON-API v2 per-store stock resource (full CRUD).
- [[api-stores]] — JSON-API v2 store-location resource (read-only).
- [[apps-multilang]] / [[customers-custom-groups]] — alternatives for per-location / per-group pricing.

## Open questions

- Bulgarian labels of the Vue screens are in the production translation table (verify).
