---
type: feature
nav_path: "Settings → Geo Zones → Geo Polygons → Drawing tool & limits"
route_name: geo_polygons_add.settings
route_path: /admin/settings/geo-polygons/add
aliases: ["Polygon drawing tool", "Draw delivery area on map", "One outline per polygon", "Polygon drawing limits", "Polygon undo", "Polygon vertex limit"]
tags: [settings, geo, polygons, shipping, maps]
plan_gates: []
created: 2026-06-10
updated: 2026-11-18
source_count: 6
---
# Geo polygons — drawing tool & limits

> Part of [[geo-polygons-settings-main-new]]. See the hub for related aspects (list/form, zone integration, delete cascade, the API route).

## Purpose

How the map on the Add / Edit polygon form works, control by control, and what it cannot do. The merchant outlines one closed area by clicking its corners on a Google map; the screen has no numeric coordinate entry and no file import.

## Where to find it

On the Add / Edit form at `/admin/settings/geo-polygons/add` (or `/edit/:id`), below the **Polygon name** field. The surrounding form is on [[geo-polygons-settings-list-form]].

The help text above the map reads: *"Use the small buttons located in the upper left corner of the map to outline the polygon. Note you can only have one field on one polygon. You cannot make more than one outline. Change the polygon color from the rectangles on the right side of the map."*

## What the merchant can do here

1. Pan and zoom the map to the area. A new polygon's map opens over central Sofia (or over the computer's own location when the browser shares it in time); an existing polygon's map opens fitted to its outline.
2. Click the **draw button** (polygon icon, top-left of the map). The cursor becomes a crosshair.
3. Click each corner of the area in turn. A line follows the cursor from the last corner.
4. Close the outline in one of three ways: double-click the last corner, press **Enter**, or click the first corner again. At least three corners are needed; with fewer, nothing is closed.
5. Adjust the finished shape, pick a colour, and **Save** the form.

**Esc**, or a second click on the draw button, abandons an outline that is not yet closed.

## Settings & fields

| Control | Where | What it does |
|---------|-------|--------------|
| Draw button (polygon icon) | Top-left | Starts and cancels outlining. It disappears once the map holds a shape, because one record holds one outline; it returns after the shape is deleted. |
| Corner handles | On the selected shape | Drag a corner to move it. Drag the fainter handle in the middle of a side to add a corner there. Right-click a corner to remove it (not below three corners). |
| The shape itself | On the map | Click it to select it (handles appear); drag it to move the whole outline. A click on empty map deselects it. |
| Trash button | Top-right | Deletes the selected shape. |
| × button | Top-right | Clears every shape from the map. |
| Eight colour squares | Right edge | Set the colour of the selected shape and of the next one drawn. Cosmetic: it is saved with the polygon and shown again on edit, and has no effect on matching. |
| Zoom and rotate controls | Google's own | Standard map controls. The map has no satellite / map-type switch, no Street View and no full-screen button. |

Nothing is stored until the form's **Save** is pressed. Leaving the page without saving discards the changes, which is also the only way to take back several edits at once.

## What the merchant cannot do here

- **Search for an address on this map.** There is no search box; the area is reached by panning and zooming. (The [[settings-geo-distances]] form does have an address search, for its centre point.)
- **Undo with a button of the screen.** The screen adds no undo or redo control. A wrong corner is dragged back or removed with a right-click; a wrong shape is deleted and redrawn.
- **Copy or duplicate a polygon.** The list has only the name and the remove action. A similar area is drawn again as a new polygon.
- **Type coordinates or upload a file** (KML, KMZ, GeoJSON, shapefile). The screen only draws. An outline that already exists as coordinates can be loaded through the Admin GraphQL API instead: see [[geo-polygons-settings-api-import]].
- **Draw a second outline or a hole in the same record.** One record is one outline. Several areas are several polygons, combined in one geo zone ([[geo-polygons-settings-zone-integration]]).
- **Draw a circle or a rectangle tool shape.** Only the corner-by-corner outline exists; a radius around a point is a [[settings-geo-distances|geo distance]].

## Business rules

### No limit on the number of corners
Neither the map nor the save check caps how many corners an outline has, and there is no cap on how many polygons a store keeps. The save requires only a name of up to 191 characters and one closed outline. Every polygon used by a zone is tested for each checkout address, so an outline with the corners it needs, rather than hundreds traced along every street bend, keeps that test light.

### One outline per record
A second, separate area cannot be added to the same record: the draw button is hidden while a shape exists. For "Sofia and Plovdiv", the merchant saves two polygons and adds both to one zone, where the rules are OR-combined.

### The map needs a working Google Maps key
The map is Google's, loaded with the store's key from [[settings-cart-google-maps]]. Without a key, or with **Show Google Map** switched off there, the map does not load and a polygon cannot be drawn or reshaped in the admin. Polygons already saved keep working at checkout: see [[settings-geo-zones-google-maps]].

### The drawing tool is CloudCart's own
Google withdrew its own drawing tools from its maps (deprecated in August 2025, unavailable as of May 2026, per Google's documentation at developers.google.com/maps/documentation/javascript/drawinglayer). Since 10 September 2026 the outline is drawn with CloudCart's own tool described above, so that change on Google's side does not affect this screen.

## Related

- [[geo-polygons-settings-main-new]] — hub.
- [[geo-polygons-settings-api-import]] — loading an outline from coordinates (GeoJSON) through the API.
- [[settings-cart-google-maps]] — the Google Maps key and the **Show Google Map** switch.
- [[settings-geo-distances]] — circular areas (a point and a radius).

## Open questions

- Whether Google's map shows its own small undo arrow after a corner is dragged is Google's behaviour and is not in CloudCart's code.
- Bulgarian label not in the code: the help text and control labels of this form come from the admin translations.
