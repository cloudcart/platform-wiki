---
type: concept
nav_path: "Concept → Variants model → Option"
aliases: ["Variant Option", "Parameter Option", "Option value", "Option entity", "Merge options", "Option swatch", "Опция", "Стойност на параметър"]
tags: [catalog, variants, parameters, options, concepts]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 4
---

> Part of [[variants-model]]. See the hub for the other aspects (Parameter, matrix generation, pricing, inventory link, image mapping, known issues).

# Variants model — Option

## Definition

An **Option** is a **value** belonging to exactly one [[variants-parameter|Parameter]]. "Red", "Blue", "Green" are Options of the Colour Parameter. "S", "M", "L", "XL" are Options of the Size Parameter. Options are catalogue-level dictionary entries — store-wide, reusable across every product that attaches the parent Parameter.

Options have **NO SKU, NO stock, NO price**. They carry only the data needed to render the storefront picker (name, image/colour, sort order). The sellable data (SKU, quantity, price, weight) lives on the per-product [[variant|Variant]] rows that reference the Option — see [[variants-matrix-generation]].

Options are managed from the per-Parameter Values sub-page of [[products-variants-options]] (drill into the Values count column on the Parameters list).

## Scope

Covered here:

- Option fields (name, image / colour / 2D coords, sort order, Active / `visible`).
- The **Merge values** action — irreversible consolidation.
- Cascade renames — Option name changes propagate to every Variant's `v1` / `v2` / `v3` denormalised label catalogue-wide.
- The deletion guard, and what Active OFF does and does not stop.

Not covered here:

- The parent Parameter — see [[variants-parameter]].
- How Options combine into per-product Variant rows — see [[variants-matrix-generation]].
- Per-Variant per-Option image binding — see [[variants-image-mapping]].
- Per-Variant pricing — see [[variants-pricing]].

## Contrasts

- **Option vs Variant** — an Option is a catalogue-level value ("Red"); a [[variant|Variant]] is a product-specific combination ("Red T-shirt size M") carrying the SKU + quantity + price. Multiple Variants across multiple products can reference the same Option.
- **Option Active OFF vs deletion** — Active OFF (`visible = no`) keeps the value on every Variant that uses it. Deletion is blocked while any Variant references the Option.
- **Option image vs Variant image** — an Option image (e.g., a colour swatch) is a catalogue-level dictionary image — one swatch used everywhere the Option appears. A Variant can also have its own gallery attached directly to the Variant record — that's a different image set. See [[variants-image-mapping]].

## Where it applies

Options surface on:

- The per-Parameter Values sub-page of [[products-variants-options]] — list view with name, image/colour preview, sort order, Active toggle, Merge / Delete actions.
- The storefront product detail page — Options render inside their Parameter's picker (dropdown entries, radio buttons, swatch tiles, image tiles, 2D-schema overlays, alphanumeric size labels).
- The product editor on [[products-products]] — when generating the Variants matrix, the merchant picks which Options of each attached Parameter to include for this specific product. The matrix expands by the cartesian product of selected Options across the attached Parameters (see [[variants-matrix-generation]]).

### Merchant-controlled fields

| Field | Behaviour |
|-------|-----------|
| **Name** | "Red", "Blue", "S", "M", "L", … Renames propagate to every Variant's denormalised `v1` / `v2` / `v3` text label catalogue-wide. |
| **Image** | Upload (Image sample type only): jpg, jpeg, jpe, gif, png, svg or webp, up to 30 MB. Shown on the storefront as a 150 × 150 px thumbnail. See [[products-variants-values]]. |
| **Colour** | Hex code (Colour sample type only). Shown as a swatch on the storefront. |
| **Width / Height** | Not in the admin value form; the swatch size is not set per value. |
| **Settings** | JSON blob — type-specific extras (image cropping coordinates, 2D-overlay positioning, etc.). |
| **Sort order** | integer. Drag-reorder on the Values sub-page; controls the order on storefront pickers. |
| **Active** (`visible`) | yes / no, switched on the Values list. The product page picker and the listing filters are built from the products' own Variants, so the values of those Variants keep showing and the Variants stay buyable whatever this switch says. |

The Option field set depends on the parent [[variants-parameter|Parameter]]'s display type (Select: name only; Colour sample: name + hex; Image sample: name + image; 2D schema: overlay editor). The **full per-type form + validation table** is on [[products-variants-types]] (also documents the storefront DOM each type renders on [[product-detail]]).

### Cascade rename — Option name propagates to every Variant

When the merchant renames an Option (e.g., "Red" → "Crimson"), the platform updates the denormalised `v1`, `v2`, `v3` text labels on every Variant that uses this Option — across every product in the catalogue. The customer-facing label and the admin Variants matrix both reflect the new name on the next page load. The rename is atomic on save; no re-sync needed.

### Merge values — irreversible consolidation

The **Merge values** action on the per-Parameter Values sub-page consolidates two or more Options into a single survivor. Every Variant previously tagged with the merged Options is reassigned to the survivor. The merged Options cease to exist.

**Merge is irreversible.** Re-creating "Dark red" and "Burgundy" as new Options after a merge does NOT re-tag the Variants — those Variants stay on "Red". The merchant has to manually edit every previously-affected product to redistribute the Variants.

### Deletion guard

An Option cannot be deleted while any Variant references it, on every path: the Values sub-page answers *"Some variant options still has products: {options}"*, the Admin GraphQL and bulk delete refuse it, and JSON-API v2 answers *"Cannot delete a variant option which is in use by a variants resource."* Deleting an Option therefore never removes Variants. To delete it, the merchant first removes the value from every product's variants in the product editor ([[variant-entity-lifecycle]]) or deletes those products.

### What Active OFF does not stop

Variants of an inactive value stay on the product page picker, can be added to the cart and ordered, and open by direct URL. To stop selling one combination, the merchant removes that Variant in the product editor or sets its quantity to 0 with tracking on and continue-selling off ([[variant-entity-lifecycle]]).

### Why Options carry no SKU / stock / price

Options describe what's possible, not what's sold: one Option ("Red") can be referenced by hundreds of Variants, each with its own SKU and stock. Adding "Yellow" once on the Colour Parameter makes it available to every product using Colour, but the merchant still adds the Yellow Variant row on each product to sell it.

### Per-product, never-reused Options — not supported

Options are always catalogue-level. A colour used on one product only is still added to the global Colour Parameter; other products show it only if they get a Variant row with it.

## Related

- [[variants-model]] — hub.
- [[variants-parameter]] — the parent dimension that contains Options.
- [[products-variants-types]] — 6 type catalogue: which Value fields appear in admin AND how each renders on the storefront detail page.
- [[variants-matrix-generation]] — how Options combine into per-product Variant rows.
- [[variants-image-mapping]] — per-Variant gallery vs Option-level swatch.
- [[products-variants-options]] — the catalogue-wide management screen.
- [[product-detail]] — storefront page where the Options render inside the picker.
- [[products-products]] — the product editor that picks which Options to include in a product's matrix.

## Open Questions

None.
