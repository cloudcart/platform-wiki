---
type: feature
nav_path: "Settings → Geo Zones → Geo Polygons → Loading an outline through the API"
route_name: geo_polygons.settings
route_path: /admin/settings/geo-polygons
aliases: ["Import polygon", "Polygon from GeoJSON", "Polygon from KML", "Google My Maps delivery zones", "Polygon coordinates format", "Export polygon coordinates", "createGeoPolygon", "updateGeoPolygon", "geoPolygons"]
tags: [settings, geo, polygons, api, graphql, import]
plan_gates: []
created: 2026-11-18
updated: 2026-11-18
source_count: 5
---
# Geo polygons — loading an outline from coordinates (Admin GraphQL API)

> Part of [[geo-polygons-settings-main-new]]. See the hub for the drawing tool, the list/form, zone integration and the delete cascade.

## Purpose

The Geo Polygons screen only draws ([[geo-polygons-settings-drawing-limits]]). A delivery area that already exists as coordinates (drawn in Google My Maps, issued by a municipality, kept in a GIS tool) can still be loaded without tracing it by hand: the [[admin-graphql-api]] creates, changes, reads and deletes polygons, and takes the outline as **GeoJSON**. This page says what the API accepts and returns, and how an outside map gets there.

## Where to find it

There is no button for this in the admin. The API is used by the merchant's own connected AI agent ([[ai-agent]]) or by their developer, with access to the **Settings** area or its Geo Zones section. The result appears in Settings → Geo Zones → **Geo Polygons** like any drawn polygon, and can then be reshaped on the map.

## What the merchant can do here

- **Create a polygon** from a name and a GeoJSON outline (`createGeoPolygon`).
- **Replace** an existing polygon's name and outline (`updateGeoPolygon`); both are sent each time.
- **Read polygons back** (`geoPolygons`, filterable by name, 25 per page by default and up to 100; `geoPolygon` for one): the name, the fill colour, the corners in order as latitude / longitude pairs, and the stored outline as a GeoJSON string. This is also the way to **export** an outline, for a copy or for another store.
- **Delete** one or several polygons (`deleteGeoPolygon`), with the same consequence for zones as a delete on the screen ([[geo-polygons-settings-delete-cascade]]).

Polygons have been available through the API since 10 July 2026. Adding a polygon to a geo zone through the API (a rule of the kind *Includes only for polygon*) works since 4 November 2026 ([[settings-geo-zones]]).

## Settings & fields

| Field | Rule |
|-------|------|
| `name` | Required, up to 191 characters. |
| `area` | Required. A text value holding GeoJSON: either a single **Polygon** geometry, or a single **Feature** whose geometry is a Polygon. |
| Coordinates | GeoJSON order: **longitude first, then latitude**, in decimal degrees. The outline is a closed ring as GeoJSON defines it (the first position repeated as the last), which is also what the admin's own map saves. |
| Colour | Optional: a `color` property on the Feature (a hex colour such as `#1E90FF`) becomes the polygon's fill colour on the admin map. |

The checks and messages are the screen's own:

- No outline: *"You have not drawn a polygon"*.
- Text that is not valid JSON: *"Something went wrong with the polygon information. Reload the page and try again"*.
- Valid GeoJSON that is not one Polygon (a point, a line, a MultiPolygon, a FeatureCollection, even one with a single area inside): *"The drawn figure is not a polygon"*.

## Business rules

### One call, one area
A file with several areas is sent as several polygons, one call each. They are combined afterwards in one geo zone, where rules are OR-combined ([[geo-polygons-settings-zone-integration]]).

### What the platform does not convert
The platform reads GeoJSON only. It has no KML, KMZ or shapefile reader, on the screen or in the API, and no upload of a file. Converting another format to GeoJSON is done outside the platform, by the merchant's agent or developer, before the call.

### From Google My Maps
Google My Maps is Google's product; what it exports is Google's rule, not CloudCart's. Its help page (support.google.com/mymaps/answer/3109452) offers **Export to KML/KMZ** from the map's menu and names no GeoJSON export. So the path is: export the map as KML in My Maps, convert each drawn area to a GeoJSON Polygon, and create one CloudCart polygon per area through the API. A merchant with no agent or developer redraws the areas on the Geo Polygons map with My Maps open beside it.

### A loaded polygon is an ordinary polygon
It is matched at checkout exactly like a drawn one, needs a geo zone that uses it to have any effect, and is edited or deleted on the same screen. Loading through the API does not need the Google map to open, so it also works while the store has no Google Maps key; reshaping it on the screen later does need the key ([[settings-geo-zones-google-maps]]).

### Holes
An outline read from GeoJSON may carry inner rings (holes); the first ring is the outer edge and the following ones are cut out of it. The screen's own tool cannot draw a hole.

## Related

- [[geo-polygons-settings-main-new]] — hub.
- [[geo-polygons-settings-drawing-limits]] — the drawing tool and what the screen cannot do.
- [[admin-graphql-api]] — the API, its access and limits.
- [[ai-agent]] — the merchant's own connected agent, which can make these calls.
- [[geo-polygon-model]] — what a polygon record holds.

## Open questions

None.
