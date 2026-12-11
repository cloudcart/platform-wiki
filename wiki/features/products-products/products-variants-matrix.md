---
type: feature
nav_path: "Products → Products → Variants matrix"
route_name: ""
route_path: "/admin/products/edit/:id (modal)"
aliases: ["Variants matrix", "Manage variants", "Edit Variant options", "Product type settings", "Simple Product", "Product with variants", "Add unit price", "Variant manage modal", "Per-variant grid", "Variant detail panel", "Edit Variant side-panel", "Inventory card", "Not for parcel lockers", "Variant bulk actions", "Манаджирай варианти"]
tags: [catalog, products, variants, inventory, matrix, modal]
plan_gates: ["multi_variants"]
created: 2026-06-10
updated: 2026-12-11
source_count: 4
---

> Part of [[products-products]]. See the hub for the other aspects (list view, editor, bulk actions, known issues).

# Products — Variants matrix

## Purpose

The Variants matrix is the per-SKU editing surface inside the [[products-editor|product editor]] — a wide side window titled **Edit Variant options** where the merchant sets price, discount, SKU, barcode, min-order quantity, quantity and weight for **every** variant of a multi-variant product, the only place these are editable per-variant in bulk from one screen. The **Edit Variant** side panel is documented here too; the **Product type settings** and **Inventory** cards are on [[products-variants-matrix-editor-cards]].

## Where to find it

- From the [[products-editor]] → **Product type settings** → **Manage variants** button (only after the merchant has picked variant parameters + values). Clicking a value in the **Product variants** summary opens the window filtered to that value.
- The Inventory card appears inline in the same card.

## Aspect pages

- [[products-variants-matrix-editor-cards]] — the **Product type settings** card (Simple Product / Product with variants, Pricing, Add unit price) and the **Inventory** card with its advanced settings, plus variant vs product quantity.

## What the merchant can do here

### Edit Variant options — header

- Free-text **Search** field — filters the matrix by value / SKU / barcode / price.
- **Filter tag chips** — every unique value appears as a clickable chip; clicking adds it as a filter; chips combine.
- **Modify columns** — show, hide and drag columns. **Variant**, **Price** and **Discount** are locked (greyed checkbox); **SKU**, **Barcode**, **Min. Order qty**, **Quantity** and **Weight** can be hidden. The choice is kept in this browser only and applies to every product, not per store or per admin. The newer editor at `/admin/ccdomain/products/edit/<id>` locks only Variant and Price.

### Per-row editable columns

- **Variant** (the header shows the parameter names, e.g. *Color / Size*) — variant value (read-only) + thumbnail (click opens the variant image modal); clicking the name opens the **Edit Variant** side panel.
- **Price** — currency input.
- **Discount** — amount or percent; the editor turns it into a sale price, saved as the variant's price on the store's default Fixed discount ([[variants-pricing]]). Left empty or 0, the variant has no such price and sells at **Price** unless another discount applies. A discount above the price shows *"Sale price must be greater than or equal to 0"* and clears the discount; the save refuses a sale price not below the price ([[products-variants-matrix-editor-cards]]).
- **SKU** / **Barcode** — text.
- **Min. Order qty** — numeric.
- **Quantity** — numeric. Column header carries a **Track-inventory** toggle; when OFF the column is disabled.
- **Weight** — numeric (min 0.01), in **kg** or **lbs** by the store's unit system. Column header carries a **Requires-shipping** toggle; when OFF the column is disabled.

### Bulk actions (apply to all selected variants)

The **Tools** button holds them. Each opens a popup with one input whose value is written to every selected row: **Modify price**, **Modify SKU**, **Modify barcode**, **Modify min quantity**, **Modify weight** (only when Requires shipping is ON), **Modify quantity** (only when Track inventory is ON). Values that differ per variant, such as barcodes, are typed row by row in the matrix. **Modify images** assigns one image set to several variants at once. **Delete** removes the selected rows straight away, with *"Selected variants have been removed"* — deleting all resets the matrix to a single default row. On a phone the same actions unfold as a list under **Tools**. All of this stays in the form until the product is saved.

### Edit Variant side panel

Clicking a variant's name opens the **Edit Variant** side panel:

- Thumbnail + display name (click thumbnail to open the variant image picker).
- **Checkout link** action — copies the variant's checkout-link URL to clipboard (with tooltip *"You need to save you changes first to generate the chechout link"* if the variant has no ID yet).
- **Pricing**: **Price**, **On Sale** with **Discount** (amount or percent) + **Sale price**, and **Add unit price** with the Grocery store app.
- **Inventory**: **SKU**, **Barcode**, **Track inventory** → **Total quantity**, **Requires shipping** → **Weight**, **Minimum order qty**.

## Settings & fields

### Data-model caps

- At most **3 variant parameters** per product (e.g. Color + Size + Material) — a hard cap. See [[products-known-issues]].
- At most **500 variants** total; a larger save fails with *"max allowed exceeded"*. The 3 parameters combine freely within the cap — 50 sizes × 10 colors = 500 is fine, 50 × 11 = 550 is rejected.
- A variant's `quantity` is capped at **50,000,000**.

### Validation summary

- Duplicate `(v1, v2, v3)` combinations are rejected — every variant must be unique across the three parameter slots.
- **"0" is a valid option value** (e.g. size 0, or a parameter named "0"). Only an empty or blank value is ignored. Until 16.11.2026 a product whose only option value was "0" failed to save, because the "0" was treated as empty and the product ended up with no parameter.
- `sku`, `barcode`: max 191 chars each.
- Price: currency amount, up to 10 decimal places. Empty price → base product price applies.
- `quantity`: min 0, max 50 000 000.
- `weight`: min 0.01, max 10 000 000 (enforced only when Requires shipping is ON).

## Business rules

### A deleted combination and the Variant name / values block

A row deleted from the matrix stays deleted when the product is saved. Saving the **Variant name** / **Variant values** block again (pen icon on **Product variants** → **Save**) rebuilds the full set of combinations of the chosen values: existing rows keep their data, and every missing combination, a deleted one included, comes back as a new row with price 0. The combination can then be deleted again before the product is saved.

### Renames and the listing toggle

Renaming a variant value or parameter on [[products-variants-options]] updates every product using it (past orders keep the name recorded at purchase; **Merge values** also rewrites them). The listing toggles are throttled to 24 hours ([[products-variants-listing-toggle]]).

### `multi_variants` plan gate

`multi_variants` is the plan feature for multi-variant products; on the Admin GraphQL API, creating a variant needs it. See [[inventory-variant-model]] for downstream consequences.

## Related

- [[products-products]] — hub.
- [[products-variants-matrix-editor-cards]] — Product type settings and Inventory cards.
- [[products-editor]] — where the **Product type settings** card + Inventory card live.
- [[products-variants-options]] — parameter / option screen (rename / merge / values).
- [[inventory-tracking]] — cross-cutting inventory model; the Inventory card is one surface.
- [[inventory-variant-model]] — variant-as-unit-of-stock rule + the three master switches.
- [[variant]] / [[variants-model]] — entity + structural model.

## Open questions

None.
