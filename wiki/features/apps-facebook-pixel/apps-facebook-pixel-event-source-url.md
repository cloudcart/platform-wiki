---
type: feature
nav_path: "Apps → XML Feed → Facebook → event_source_url"
route_name: apps.facebook.overview
route_path: /admin/apps/xml_feed/facebook
aliases: ["Facebook event_source_url", "Meta event_source_url warning", "Facebook CAPI events blocked", "Facebook event_source_url bug", "event_source_url fixed"]
tags: [apps, facebook, meta, capi, tracking]
plan_gates: ["facebook.capi"]
created: 2026-06-10
updated: 2026-11-18
source_count: 5
---

> Part of [[apps-facebook-pixel]]. See the hub for the other aspects (event vocabulary, CAPI gating) and the settings tab.

# Facebook Pixel — the page address (`event_source_url`) on server events

## Purpose

Meta requires every website event sent through the Conversions API (CAPI) to carry the address of the page where it happened (`event_source_url`), and in June 2026 warned merchants that events without it would be blocked. This page says what CloudCart sends for each event. In short: since 8 June 2026 every server event carries a full page address, so a Meta warning about it today does not point to a missing address on CloudCart's side.

## Where to find it

No admin screen: the address is added by the storefront and by the server leg of the Pixel ([[apps-facebook-pixel-capi]]). The settings are on [[apps-facebook-pixel-settings]].

## What the merchant can do here

Nothing to set. Meta's own view of the events (Events Manager → the dataset → Test events / Overview) shows what arrived.

## Settings & fields

None. The address each event carries:

| Event | Address sent |
|---|---|
| PageView | The full address of the page |
| ViewContent (product, category) | The full address of the product or category |
| AddToCart, AddToWishlist, Search | The full address of the page where the shopper acted (since 5 June 2026) |
| InitiateCheckout, Purchase | The full address of the store's checkout page |
| Any event sent without an address | The address of the page that sent it, taken from the browser's request (since 8 June 2026) |

## Business rules

### The June 2026 issue is closed

Until early June 2026 the server events for AddToCart, AddToWishlist and Search went to Meta without a page address. Two changes closed it: the storefront sends the page address with those events (5 June 2026), and the server fills in the sending page's address for any event that still arrives without one (8 June 2026). Both are on the released platform.

### Meta's requirement is Meta's rule

Meta's documentation of the server event parameters: *"The event_source_url is required for website events shared using the Conversions API"*, and the address *"should match the verified domain"* (https://developers.facebook.com/documentation/ads-commerce/conversions-api/parameters/server-event, read 18.11.2026). Domain verification is done in Meta Business Suite, not in CloudCart: see [[apps-facebook-pixel]].

### A Meta warning today

A warning about `event_source_url` received after June 2026 is not explained by the platform's events. The things to look at are the merchant's own additions: a second pixel or Conversions API connection set up outside CloudCart (a custom script, Meta's own integration, a partner tool) sending events without the field, or events sent from another domain than the verified one. Meta's Events Manager shows which source sends the events.

## Related

- [[apps-facebook-pixel]] — hub.
- [[apps-facebook-pixel-capi]] — the server-side leg that sends these events.
- [[apps-facebook-pixel-events]] — the event list.
- [[apps-facebook-pixel-settings]] — the settings.

## Open questions

None.
