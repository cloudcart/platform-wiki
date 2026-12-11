---
type: feature
nav_path: "Apps → Product Reviews → Review requests by campaign"
route_name: apps.product_review.overview
route_path: /admin/apps/product_review
aliases: ["Leave a review link", "Review request campaign", "products_leave_feedback_url", "Order products feedback url", "Without product review", "Leave feedback segment", "Send link but not leave feedback for product", "Empty review button in campaign", "Линк за писане на отзиви на закупени продукти", "Без оставен отзив"]
tags: [apps, others, reviews, campaigns, segments, variables]
plan_gates: []
created: 2026-11-09
updated: 2026-12-11
source_count: 1
---

> Part of [[apps-product-review]]. See the hub for the other aspects (settings, moderation, submission, Q&A, internals).

# Product Reviews — review requests by campaign

## Purpose

How a merchant asks buyers for reviews through a [[marketing-campaigns|campaign]]: the segment conditions the Product Reviews app adds, the campaign variable `{$products_leave_feedback_url}` (listed as "Order products feedback url"), what the link opens, and how the review window (`max_days`) applies to it.

## Where to find it

- **Segment conditions:** Marketing → Segments, condition group **Product Reviews** (*Продуктови отзиви*) — shown only while the Product Reviews app is installed and active ([[segments-conditions]]). **Without product review** is in that group and is added as a sub-condition of an **Order** condition; the other three attach to the subscriber.
- **Variable:** the campaign message editor's variables list ([[message-template-merge-tags]]).

## What the merchant can do here

A campaign is the **only** way the platform asks for reviews: it sends no automatic post-purchase review email. The `rate_orders_products` template in the customer email list is never sent ([[omnichannel-mails-labels]]).

- Build a segment of buyers who have not reviewed their order.
- Put `{$products_leave_feedback_url}` behind a button or link in the campaign message.
- Show the bought products with `{$triggered_products:N}`.

## Settings & fields

### The review conditions

| Condition (English / Bulgarian label) | Matches | Offers the review link |
|---|---|---|
| Order → **Without product review** (*Без оставен отзив*) | Orders that are paid, completed or fulfilled and still have a product without a review from this subscriber, and for which no notification was sent yet. No operator or value. | Yes, plus `{$triggered_products:1}` |
| Subscriber → **Leave feedback** (*Оставил отзив за продукт*; with sub-conditions on rating, date, count, category, vendor) | Subscribers who left reviews | Yes, plus `{$triggered_products:1}` |
| Subscriber → **Is not leave feedback before/after period of time** (*Не е оставил отзив преди повече/в последно време*) | No review in, or before, the chosen period | Yes, plus `{$triggered_products:1}` |
| Subscriber → **Send link but not leave feedback for product** (*Изпратен линк, но не е оставил оценка за продукт*) | Was sent the review link in, or before, the period and has not reviewed since: every send of `{$products_leave_feedback_url}` records the subscriber, and any review the subscriber writes clears the record | No |

The variable is listed as **Order products feedback url** (*Линк за писане на отзиви на закупени продукти*).

## Business rules

### The variable exists only with a review condition

`{$products_leave_feedback_url}` is offered in the variables list, and filled in at send time, **only when the campaign's segment contains one of the three review conditions above**. With any other segment (for example "has orders, last order shipped") it is not offered, and if it is in the message anyway, the send removes it like every unresolved variable: a button pointing to it gets an **empty link**. There is no variable holding a single product's URL; `{$triggered_products:N}` renders the first N matched products as blocks with name, image, price and a link to each product page.

### On a test email the link opens a preview

**Send example email** ([[message-template-demo-send]]) fills `{$products_leave_feedback_url}` too, under the same segment rule, but with a preview link that belongs to no subscriber. It opens the review page with the products of the store's 100 most recent order lines, so the merchant sees the page's look; reviews cannot really be submitted there, and no "link sent" record is written.

### What the link opens

A storefront page listing the subscriber's bought products that have no review yet, from orders that are paid, completed or fulfilled, each with a review form; no sign-in is needed. When the products the segment's **Without product review** condition matched for the subscriber all come from one order, the page is limited to that order. This is decided when the message is sent, from that send's matched products, and is fixed in the link. When they come from several orders, or the segment uses only the subscriber review conditions, the page lists every bought, unreviewed product of the subscriber's eligible orders. A product drops off the list once reviewed; the link keeps working for the rest. Writing a review also clears the subscriber's "link sent" record.

### The review window applies, counted from the order date

A review sent from this page is refused once the order's creation date plus **Maximum period for leaving a review** (`max_days`, 1–365, default 7 — [[apps-product-review-settings]]) has passed, whichever "who may review" setting the store uses. The page still lists the product; the refusal comes on submit, with the message *"You have not purchased the product. Only users who have purchased the product can add reviews."* So a campaign sent later than `max_days` after the order brings refusals, and the window should be at least the campaign's delay.

### Sending the request automatically after an order

The platform's way to send a request some days after a purchase is an **Automated** campaign ([[campaign-entity-types-regular-automated]]) triggered when a subscriber gets into a segment with **Without product review**, with a delay step before the message. How the pieces combine:

- An order enters the condition when it becomes paid, completed or fulfilled; the delay counts from then, while `max_days` counts from the order's creation date.
- An order line drops out of the condition once a message has been sent for it, so a line is asked about once.
- A subscriber who reviews everything during the delay leaves the segment and is removed from the flow before the message ([[campaigns-list-types-and-actions]]).
- With **Repeat the campaign for customers that got into it more than once** off, a subscriber goes through the flow once; with it on, a later order that brings them back into the segment starts the flow again.

## Related

- [[apps-product-review]] — hub.
- [[apps-product-review-settings]] — `max_days`.
- [[marketing-reviews-submission-rules]] — the other submission rules, including the product-page path.
- [[message-template-merge-tags]] — the campaign variables list.
- [[segments-conditions]] — segment condition catalogue.
- [[marketing-campaigns]] — campaigns.
- [[campaign-entity-types-regular-automated]] — Automated campaigns and re-entry.

## Open questions

(none)
