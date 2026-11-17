---
type: concept
nav_path: "Concept → Variants model → Image mapping → Storefront picker and swatch tiles"
aliases: ["Variant picker images", "Option swatch vs Variant image", "Image swatch override", "Image sample icon replaced", "swatch shows product photo not icon", "Image sample swatch", "Colour sample swatch", "Образец на изображение", "Управление на разновидности images"]
tags: [catalog, variants, images, storefront, concepts]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 3
---

> Part of [[variants-model]], an aspect of [[variants-image-mapping]]. Which image the storefront's variant-picker tile shows, which main photo appears after a click, and why an Image-sample tile can differ between the product page and catalogue surfaces.

# Variants model — picker and swatch images on the storefront

## Definition

The variant-picker tile and the main product photo are resolved separately: the tile identifies the choice, the main photo shows the styled product. For the Image-sample type, the tile's own image depends on whether one product or the whole catalogue is in scope.

## Scope

Covered: what changes after a picker click, and the swatch tile image for the Colour-sample and Image-sample types on the product page and on catalogue surfaces. The 3-layer image model and where each image is uploaded are on [[variants-image-mapping]].

## Contrasts

- **Product detail page vs catalogue surfaces** — on the product page a per-Variant image wins over the uploaded value icon; category filters and listings keep the icon.
- **Colour sample vs Image sample** — a Colour-sample tile always shows the Option's hex colour; an Image-sample tile can be overridden per product.

## Where it applies

### How the storefront variant-picker uses these images

Clicking a picker tile selects the Option; if that completes a full Variant (all required Parameters chosen), the main product image switches to the **Variant-level** primary `image` if present, otherwise stays on the product-level image. The swatch the customer clicks and the main product photo that updates after the click can therefore be different images — the swatch identifies the choice, the main photo shows the styled product.

**Which image the swatch tile itself shows depends on the Parameter type and the context** — and for the **Image sample** (`image`) type this differs between the product page and catalogue-level surfaces:

- **Colour sample (`color`)** — the tile always shows the Option's hex colour (the catalogue dictionary value). It is **never** overridden per product.
- **Image sample (`image`), on the product detail page** — the tile resolves its image in this priority order:
  1. the **per-Variant gallery image** — the product-gallery image linked to that value in **Управление на разновидности** ([[products-products]] → Variants) — used **first** whenever the Variant has its own image;
  2. otherwise the **Option-level swatch icon** — the icon uploaded once for that value, catalogue-wide;
  3. otherwise a no-image placeholder.

  So when a merchant links a product-gallery image to an Image-sample value in Управление на разновидности, that gallery image **replaces the uploaded value icon in the product page's picker tile** — by design, because the per-product Variant image has priority over the catalogue-wide icon.
- **Image sample (`image`), on catalogue-level surfaces** — the **category-page variant filter** and the picker's internal value→image map both use the **Option-level swatch icon only**, never the per-product Variant image. This is why the *same* value can show the linked product photo in the product-page picker yet still show the originally uploaded icon in a category filter.

This product-page-vs-catalogue split is intentional: per-product Variant images win where the customer is looking at one product, while the shared icon stays consistent across the catalogue (filters, listings) where no single product is in scope.

## Related

- [[variants-model]] — hub.
- [[variants-image-mapping]] — the 3-layer image model and fallback chain.
- [[variants-option]] — Option-level swatch / image (catalogue dictionary).
- [[products-products]] — product editor; Управление на разновидности.
- [[products-variants-options]] — catalogue-wide Option swatch management.

## Open Questions

None.
