---
type: feature
nav_path: "Settings → Geo Zones → Geo Polygons → List / Add / Edit"
route_name: geo_polygons.settings
route_path: /admin/settings/geo-polygons, /admin/settings/geo-polygons/edit/:id
aliases: ["Geo polygons list", "Add polygon", "Edit polygon", "Polygon name field"]
tags: [settings, geo, polygons, shipping, maps]
plan_gates: []
created: 2026-06-10
updated: 2026-11-18
source_count: 5
---
# Geo polygons — list, Add, and Edit

> Part of [[geo-polygons-settings-main-new]]. See the hub for related aspects (drawing tool, zone integration, delete cascade, the API route).

## Purpose

The day-to-day screens of the Geo polygons feature: the **list** of saved polygons, and the **Add / Edit form** where the merchant names a polygon and outlines it on a Google Map. A polygon is a single named, closed shape that other screens reference to scope shipping, taxes, and discounts to customers inside the drawn area.

## Where to find it

Sidebar → Settings → **Geo Zones** → **Geo Polygons**. The list lives at `/admin/settings/geo-polygons`. From the list, **+ New Geo polygon** opens the Add form (`/admin/settings/geo-polygons/add`); clicking a polygon name opens the Edit form (`/admin/settings/geo-polygons/edit/:id`).

The breadcrumb is built dynamically: **Settings → Geo polygons → (Add Polygon | Edit Polygon)** depending on the active route. A tabs strip shows a single "Polygons" tab, plus a conditional "Add Polygon" / "Edit Polygon" tab when on a create/edit route.

| Label | Route name | Route path |
|-------|------------|------------|
| Geo polygons (root) | `geo_polygons.settings.main` | `/admin/settings/geo-polygons` |
| List | `geo_polygons.settings` | `/admin/settings/geo-polygons` |
| Add | `geo_polygons_add.settings` | `/admin/settings/geo-polygons/add` |
| Edit | `geo_polygons_edit.settings` | `/admin/settings/geo-polygons/edit/:id` |

## What the merchant can do here

### List view
- See all polygons by **Polygon name** with per-row Edit (click the name) and Delete (per-row trash icon) actions.
- Search the list by polygon name and page through it. There is no copy / duplicate action and no bulk import.
- Click **+ New Geo polygon** in the page header (or in the "No result" empty state) to open the Add form.

### Add / Edit form
- Type a **Polygon name** (free text, e.g. "Sofia center", "Plovdiv delivery area", "Warehouse #1 service zone").
- Outline the polygon with the Google Map drawing tools (see [[geo-polygons-settings-drawing-limits]] for the full drawing mechanics and limits).
- Customise the polygon colour using the rectangles on the right side of the map.
- **Save**: toast *"Created successfully"* or *"Updated successfully"*, then back to the list. Delete shows toast *"Deleted successfully"*.

The default list sort is `id DESC` (newest first). The list is **not** sortable / filterable beyond the global text search.

## Settings & fields

### List table

| Column | Notes |
|--------|-------|
| **Polygon name** (`name`) | Click navigates to the Edit form. |
| **(actions)** | Per-row Remove (trash icon). Toast on success: *"Deleted successfully"*. |

### Add / Edit form

| Field | What it does | Notes |
|-------|--------------|-------|
| **Polygon name** (`name`) | Display name for the polygon. | Required (*"The Polygon name field is required"*), up to 191 characters. Placeholder: *"Add the name of the Polygon. Example: Paris or France"*. |
| **Drawing area** (`area`) | The outline drawn on the map. | Required: one closed outline. Saved as GeoJSON together with the chosen colour. Editing later loads the existing outline as editable. |

The Add / Edit page is a single box: the name, a separator, then the map. What is saved is the name and the outline (with its colour); nothing else.

## Business rules

### Validation
- Name: required, at most 191 characters.
- Outline: required. Saving with an empty map is refused with *"You have not drawn a polygon"*. A shape that is not a single polygon is refused with *"The drawn figure is not a polygon"*; unreadable shape data with *"Something went wrong with the polygon information. Reload the page and try again"*.
- No limit on the number of corners or on the number of polygons in a store.

### Save / delete are synchronous
Creating, updating, or deleting a polygon is purely synchronous — no background jobs, no admin notifications, no webhooks fired from this page. Saving a polygon flushes the geo-polygon cache so the next geo-zone evaluation at checkout uses the new coordinates (standard Settings cache behaviour).

### Permission
Reading and saving polygons needs access to **Settings** as a whole or to its **Geo Zones** section; the same access covers geo zones and geo distances.

### Delete is destructive to dependent rules
Deleting a polygon silently removes the polygon rule from any geo zone that referenced it — see [[geo-polygons-settings-delete-cascade]] for the verified cascade behaviour and merchant-visible effect.

## Related

- [[geo-polygons-settings-main-new]] — hub.
- [[settings]] — parent settings hub.
- [[settings-geo-zones]] — geo zones reference polygons defined here.
- [[geo-polygons-settings-api-import]] — loading an outline from coordinates through the API.
- [[geo-polygon]] — entity page.

## Open questions

- Bulgarian label not in the code: the labels this screen renders (**New Geo polygon**, **Polygon name**, **Polygons**, **Add Polygon**, **Edit Polygon**, the toasts) come from the admin translations. The platform's language files hold "Географски полигони" for the menu item and "Не сте начертали полигон" for the missing-outline message.
