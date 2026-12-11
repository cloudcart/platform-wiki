---
type: feature
nav_path: "Design → Modules → Products → Brand showcase"
route_name: admin.storefront.widget
route_path: /admin/storefront/widgets/showcaseBrand
aliases: ["Brand showcase module", "Vendor showcase module", "showcaseBrand module", "showcaseBrands1 module", "showcaseBrands2 module", "product.showcase vendor", "Витрина с марки", "Витрина с марки 1", "Витрина с марки 2", "Brands Showcase"]
tags: [design, modules, products, brand, vendor, showcase]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 3
---

# Product module — Brand showcase (`product.showcase` with `type=vendor`)

> Part of [[design-modules-products]]. See the category page for the other product modules.

## Purpose

The **Brand showcase** module (type `product.showcase`, instance names `showcaseBrand`, `showcaseBrands1`, `showcaseBrands2`) renders a row of brand / vendor tiles (logo + name) that link to the vendor's product listing. Used to drive shoppers into curated brand pages from the homepage or any theme slot the brand showcase has been placed in. Some themes ship multiple instances — typically one big "all brands" row plus 1-2 themed sub-rows.

## Where to find it

Sidebar → **Design** → **Modules** (*Модули*) → **Products** tab — cards **Brands Showcase** (*Витрина с марки*), or **Brands Showcase 1** / **Brands Showcase 2** (*Витрина с марки 1 / 2*) on themes with two rows.

Edit-panel URL: `/admin/storefront/widgets/{instance-name}` (e.g., `/admin/storefront/widgets/showcaseBrand`).

Renders as a homepage row (or theme-placed slot). Vendor LOGO comes from the vendor record — see [[products-vendors]].

## What the merchant can do here

- Master enable / disable toggle.
- Header text for the row.
- Toggle whether each tile shows the vendor NAME.
- Toggle whether each tile shows the vendor DESCRIPTION (short).
- Pick the vendors to surface (multi-select autocomplete; drag to reorder).
- Toggle slider mode (carousel) with arrow / pagination indicators.
- Pick arrow position (top / center).
- Pick tiles per row (1-12).

## What the merchant cannot do here

- Cannot pick more than 40 vendors in a single showcase.
- Cannot upload tile-specific images — the vendor's stored LOGO is what renders. Edit the logo on the vendor record in [[products-vendors]].
- Cannot mix vendors and categories — `type=vendor` is fixed for this instance. Use [[design-module-product-showcase-categories]] for categories.
- Cannot exceed 12 tiles per row.

## Settings & fields

The form is the same as on [[design-module-product-showcase-categories]]. Field labels: Bulgarian admin / English admin.

| Label | Key | Default | Rules |
|---|---|---|---|
| on/off switch | `enabled` | on | Master on/off |
| **Заглавие на витрината** / *Title* | `header` | empty | 0-100 characters; row heading |
| **Вид** / *Type* — **Производител** | `type` | vendor | Fixed by the theme for this card |
| **Категории/Марки** / *Items* | `showcase` | empty | Brand picker, drag to reorder, up to 40; each must still exist |
| **Елементи на ред** / *Items per row* | `per_row` | 3 | 1-12 |
| **Показвай име** / *Show name* (box **Опции на елементите**) | `show_name` | on | Brand name on each tile |
| **Показвай описание** / *Show description* | `show_description` | on | Brand short description |
| **Покажи като слайдер** / *Enable carousel* | `enable_slider` | off | Carousel layout |
| **Позволи стрелки** / *Enable arrows* | `enable_arrows` | on | Slider arrows |
| **Позволи индикатор** / *Enable pagination* | `enable_pagination` | off | Slider dots |
| **Позиция на стрелките** — **Горе** / **Център** | `arrows_position` | **Горе** | Slider arrows position |

### Validation strings

| Scenario | Message |
|----------|---------|
| Save success | *"Widget successfully edited"* |
| Reset success | *"Widget successfully reset"* |
| Picked > 40 vendors | *"More than {count} vendors"* (i18n key `module.product.showcase.err.more_than_20_vendors`) |
| Picked an unknown vendor ID | *"One or more vendors no longer exist."* |
| `per_row` out of 1-12 | Field-level integer-range error |
| `header` longer than 100 chars | Field-level char-range error |

## All themes vs theme-specific

| Setting | All themes | Theme-specific notes |
|---------|-----------|----------------------|
| Core fields (`enabled`, `header`, `show_name`, `show_description`, `showcase`, `per_row`, slider settings) | yes | Universal across themes that ship a brand showcase slot |
| Number of brand showcase instances | varies | About 25 built-in themes ship one `showcaseBrand` card and about 21 ship two (`showcaseBrands1` + `showcaseBrands2`); the rest have none |
| Tile styling | theme | Logo dimensions, border, hover effect are all theme-controlled |

## Business rules

### Tile content comes from the vendor record

Each tile renders the vendor's stored LOGO + name + (optional) short description. To change a tile, edit the vendor record in [[products-vendors]] — the module just lays them out.

The shared tile template shows the image's **600×600** version (a theme can ask for another size; Themex also uses 600×600), and marks it as landscape, portrait or square from the image's own proportions; the theme's styles fit it into the tile.

The row shows exactly the vendors picked in the module, **whether or not they have products**. A vendor with no products still links to its page, which opens with an empty product list (it does not give a 404).

### Order preserved from picker

Vendor IDs are stored in the order the merchant picked them in the autocomplete. The storefront keeps that order; drag-reorder controls the row sequence.

### Cap at 40 vendors

The save handler hard-caps the vendor list at 40. Picking more triggers the error message. For very large brand catalogues, use multiple `showcaseBrand` instances (`showcaseBrands1` + `showcaseBrands2`) instead of trying to cram everything in one.

### Empty showcase + enabled = renders placeholder

When `enabled=on` AND `showcase=[]`, the module renders a placeholder (using default content images) so the merchant can see where the row will appear. Disabling the module OR filling `showcase` removes the placeholder.

### Slider mode swaps template

`enable_slider=on` shows the same tiles as a carousel. How many show per screen width, autoplay and arrow steps are the same as for the category showcase ([[design-module-product-showcase-categories]]).

### Cache invalidation on save / reset

Standard — save / reset bump the per-site cache key.

## Related

- [[design-modules-products]] — hub.
- [[products-vendors]] — vendor records that supply tile logos.
- [[design-module-product-showcase-categories]] — same module TYPE with `type=category` for category tiles.
- [[design-module-product-showcase]] — separate module for hand-picked / smart-collection PRODUCT rows.

## Open questions

- 📡 **Vendor description length on tiles.** The "show_description" toggle shows the SHORT description from the vendor record. Verify there is no separate per-tile override.
- 📡 **Vendor logo dimensions.** Themes constrain tile sizes — verify the recommended logo dimensions per theme.
