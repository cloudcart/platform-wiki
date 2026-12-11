---
type: feature
nav_path: "Concept → Analytics pipeline → Visit counting"
route_name: ""
route_path: ""
aliases: ["What counts as a visit", "Visit definition", "Visit counting rules", "Analytics and cookie consent", "Admin browsing excluded from analytics", "Analytics versus Google Analytics", "Общо посещения"]
tags: [analytics, pipeline, visits, sessions, consent, exclusions]
plan_gates: []
created: 2026-11-18
updated: 2026-12-11
source_count: 6
---

> Part of [[analytics-pipeline]]. See the hub for the other aspects (event capture, event processing, aggregation, dashboard reads, known gaps, backfill commands).

# Analytics — what counts as a visit

## Purpose

The rules that decide whether a storefront page view becomes a **visit** in **Total Visits** ("Общо посещения"), in the denominator of **Conversion Rate** and in the sessions tables: the counting unit, who is never counted, how cookie consent relates to the built-in counter, and how the built-in count differs in method from an outside tool.

## Where to find it

No admin screen. The rules are the same for every store and cannot be configured. Their result is read on [[analytics]]: [[analytics-online-store-sessions]], [[analytics-cart-conversion-rate]], and the sessions-by-source, by-country and by-device boxes.

## What the merchant can do here

Nothing to set. The page explains a number: why it is lower or higher than expected, and why it differs from another tool's.

## Settings & fields

None. The definition in one table:

| Element | Rule |
|---|---|
| Page views that can start a visit | The home page, a content page, a category, a product, a collection, a brand page, a search-results page. |
| Page views that never start a visit | The cart, the checkout, the thank-you page, tag pages, customer-account pages. |
| One visit | One visitor (one browser), in one clock hour, arriving from one source. The source is the referring site, the kind of arrival (from another site, or direct), the device, and the UTM source, medium and campaign of the address. |
| What is counted | Visits, not people. One box differs: Sessions by traffic source grouped by hour counts distinct visitors per device ([[analytics-sessions-by-traffic-source]]). |

## Business rules

### An arrival from outside is what counts

A page view counts only when the visitor **arrives from outside the store**: from another site, or with no referring page at all (a typed address, a bookmark, a link that passes no referring page). A page reached by a click **inside** the store is never counted on its own.

- Arriving and then opening 20 pages is **1** visit.
- Staying two hours and moving only by clicks inside the store is still **1** visit, recorded in the hour of arrival.
- Leaving and arriving again from outside in a **later hour** is a second visit.
- Arriving twice in the same hour from the same source is 1 visit; arriving in the same hour from two different sources (an ad, then a search result), or with different UTM tags, is 2.
- The same person on a phone and on a laptop is 2: the visitor is identified per browser, by a cookie.
- A visitor who lands and leaves at once still counts as 1.
- A visitor who arrives straight on the cart or the checkout (a link in an abandoned-cart message, for example) and then moves only inside the store records **no visit**, although an order they place is counted as an order.

There is no inactivity timeout and no end-of-day reset: the clock hour is the only time boundary.

### Who is never counted

- **Anyone signed in to the store's admin panel in the same browser.** While the browser holds an admin session for the store (the Administrator or a staff member), the storefront sends no page events at all. This covers ordinary browsing of the public storefront, not only previews. The same person in another browser, a private window or on a phone with no admin session is counted like any visitor.
- **Recognised crawlers.** A request recognised as a bot gets no tracker and no visitor cookie, and the event-collection service rejects recognised crawlers as well. The storefront recognises the user agents of the open-source CrawlerDetect list (crawlerdetect.io), plus UptimeRobot, GTmetrix and WebPageTest. A bot that is not recognised and runs scripts is counted.
- **Visitors whose browser blocks the tracker.** The tracker sends events to a separate analytics address; an ad blocker or a company network that blocks it leaves the visit unrecorded. See [[analytics-known-gaps]].
- **A store on the platform's analytics opt-out list**, or any store while analytics is switched off platform-wide: nothing is recorded.

The hourly aggregation also skips visitor identifiers beginning with `admin-`. The event-collection service issues and accepts only 24-character identifiers, so this filter removes no visit collected today; the admin exclusion that works is the signed-in rule above.

### Cookie consent does not gate the built-in counter

On the platform's own (theme) storefront the built-in counter does **not** wait for the cookie banner. Its two cookies (`uuid`, `_ccases`) are listed by the GDPR app as **CloudCart Analytics** under the **Strictly necessary** group, which a visitor cannot decline ([[apps-gdpr-cookies-platform-cookies]]). The tracker loads on every storefront page and sends its events whatever the visitor answered, before any answer, and equally when the GDPR app is off.

A visitor who refuses every optional cookie group is therefore still counted in Total Visits, Conversion Rate and the Conversion Funnel. Google Analytics, Google Tags and the advertising pixels behave differently: they wait for the visitor's answer ([[apps-gdpr-overview-script-gating]]). A Nitrogen storefront reports its events through the Storefront API instead: see [[headless-analytics-consent]].

### Devices

A phone or a tablet is **Mobile**; everything else is **Desktop**. There is no separate tablet figure.

### Why another tool shows a different number (our side)

The dashboard and an outside tool such as Google Analytics share no data ([[apps-google-analytics]]); each counts by its own rules. What the built-in dashboard does on each point:

| Point | Built-in dashboard |
|---|---|
| Unit | A visit as defined above: per visitor, per clock hour, per source. No users figure. |
| Consent | Counted whatever the visitor answered. A consent-gated tool misses visitors who decline or do not answer. |
| The merchant's own browsing | Left out while signed in to the admin in that browser. |
| Bots | Left out when recognised at page load. |
| Freshness | A visit appears after its clock hour closes ([[analytics-aggregation]]). There is no real-time view. |
| Day boundaries | Hourly charts follow the store's time zone; daily and longer figures are cut at midnight UTC ([[analytics-aggregation]]). |
| Orders | Every order of the store whose status is in the Settings filter, whatever its channel: checkout, Fast order, an order created in the admin panel or from a draft order, a subscription renewal. An outside tool counts the purchase event its own script sends from the thank-you page. |

The outside tool's own definitions belong to that tool and are on its app page.

## Related

- [[analytics-pipeline]] — hub.
- [[analytics-event-capture]] — the tracker and the visitor cookie.
- [[analytics-aggregation]] — when a visit appears, and the per-day rollup.
- [[analytics-online-store-sessions]] — the Total Visits box.
- [[analytics-cart-conversion-rate]] — the rate that divides orders by these visits.
- [[apps-gdpr-cookies-platform-cookies]] — the platform's own cookies and their group.

## Open questions

None.
