---
type: feature
nav_path: "Marketing → Segments → Condition vocabulary"
route_name: segments.core_new.list
route_path: /admin/marketing/segments
aliases: ["Segment conditions", "Segmentation conditions", "Condition vocabulary", "AND composition", "Allowed combinations", "Subscriber type condition", "Тип Клиент Абонат"]
tags: [marketing, segments, conditions, rules]
plan_gates: ["subscribers-rfm"]
created: 2026-06-10
updated: 2026-12-11
source_count: 5
---

> Part of [[marketing-segments]]. See the hub for related aspects (editor, inactive errors, rebuild mechanics).

# Segments — condition vocabulary

## Purpose

This aspect catalogues the **60+ conditions** of the segmentation rule builder, grouped by mental model, plus the rules that govern how they combine. The visual builder lives on [[marketing-segments-editor]].

## Where to find it

Inside [[marketing-segments-editor]] → **Segmentation conditions** section. The condition picker is a typeahead/tree that exposes the groups below.

## What the merchant can do here

- Add up to 4 conditions (tooltip hint: *"You can add up to 4 conditions"*; actual hard cap may differ — (verify)).
- Pick an operator per condition (`any`, `=`, `<>`, `<`, `>`, `<=`, `>=`, plus type-specific ones like `begin with`, `contains`, `end with` for channel identifiers).
- Combine multi-value pickers (categories, products) with "any of" / "none of".
- Exclude "ghost" subscribers or filter by marketing channel (see *Channel-aware filtering* below).

## Settings & fields

### Condition vocabulary (grouped)

The full list (from the conditions catalogue):

| Group | Condition keys (examples) | What it tests |
|-------|---------------------------|---------------|
| **Subscriber** | `subscriber.channel`, `subscriber.channel.verified`, `subscriber.channel.contains`, `subscriber.type`, `subscriber.from`, `subscriber.from_form`, `subscriber.click_rate`, `subscriber.open_rate`, `subscriber.last_active`, `subscriber.browser`, `subscriber.os`, `subscriber.device_type`, `subscriber.rfm`, `subscriber.custom_field`, `subscriber.missing_product` | Channel (Email / SMS / Phone / WebPush / Messenger), email-verified state, channel-identifier match (**Contains**, *Съдържа*, under the channel condition: is / is not / begins with / contains / ends with; on the Email channel the identifier is the email address), subscriber-vs-customer type, source ("Subscribed from" — login, form, import, system, …; **Subscribed by form**, *Абониран от форма*, for named forms), engagement (open/click rates), last-active recency, device/browser, RFM bucket, custom fields, stock-notification subscription. |
| **Customer** | `customer`, `customer.custom_field`, `customer_group`, `customers_customer` | Specific customer/customer-group membership, customer custom-field values. |
| **Country / Region** | `country`, `country.region` | The country (and city) stored on the subscriber record. Under an order condition, **Order country** (*Държава на поръчката*) matches the order's delivery country; under a customer condition, **Customer country** (*Държава на клиента*) matches the customer's saved shipping addresses. |
| **Date** | `date`, `date_interval` | Subscribed-on date or relative interval ("in last 30 days", "before more than 6 months", "never", "sometime", "in next N days"). |
| **Order** | `order`, `order.last`, `order.status`, `order.status_fulfillment`, `without_order` | Has placed an order with specific product/category/vendor/discount/utm/status; is the order their LAST order; has NOT placed an order (with criteria); fulfillment state. An order condition can carry the order's date: **Order make date** (*Дата на поръчката*) or a window such as *in the last 30 days* (**Order before/after days**). |
| **Order amount/price** | `amount`, `price`, `average` | Order total turnover, single-order total, average-order-value. |
| **Cart / Abandoned cart** | `cart`, `cart.abandoned`, `begin_order` | Has active cart matching criteria; cart was abandoned; initiated checkout but didn't finish. |
| **Product / Category / Vendor** | `product`, `product.newest`, `product.sale`, `category`, `vendor` | Specific products / new-flagged / sale-flagged / category / vendor in the order / cart / view / wishlist. |
| **View / Pageview** | `view`, `page` | Viewed product / category / vendor / specific landing page (event-based tracking). |
| **Wishlist** | `wish_list` | Added a product to wishlist (with category/vendor/date filters). |
| **Quantity / Times** | `quantity`, `times` | Product count thresholds and repetition counts ("ordered ≥ 3 times", "viewed ≥ 5 times"). |
| **UTM** | `utm_source`, `utm_medium`, `utm_campaign` | Order arrived via specific marketing-attribution source. |
| **Shipping / Payment** | `shipping`, `payment` | Order used specific shipping provider / payment method. |
| **Discount** | `discount` | Order applied a specific discount. |
| **Tag** | `tag` | Subscriber has a specific tag. |
| **Others — Names** | `others.first_name`, `others.last_name` | Substring match on first / last name. |
| **Subscribed-for missing product** | `subscriber.missing_product` (special) | Subscribed to a back-in-stock notification for a product that is now back in stock (active, not a draft, within its active-to date; a hidden product counts). |
| **App-provided** | `apps.others.product_review.subscriber_segments.*` (10+ conditions), `apps.administration.membership.subscriber_segments.*` (membership state) | Conditions contributed by installed apps; only available when the corresponding app is installed and active (see [[apps-product-review]], membership app). |

## Business rules

### AND-only composition

The help text on the create/edit form reads exactly: **"All conditions have a logical 'AND'"**. Every condition row must match; for OR, the merchant creates separate segments.

### The subscriber type condition (`subscriber.type`)

**"Тип"** (Type) has two values: **"Клиент"** (Customer) = the subscriber is linked to a Customer record; **"Абонат"** (Subscriber) = linked to none (form, import or web push sign-ups that never ordered or registered). Every order links its subscriber to the buyer's Customer record, and guest buyers have one (Guests group), so **guest buyers are "Клиент"**. Because conditions are ANDed, **"Абонат"** plus any Customer-group condition (customer, customer group, customer custom field) matches nobody. To target guests, use **customer group = Guests** (verify it is listed). The labels come from the platform's segment strings (verify on screen).

### Allowed-combination restrictions

`subscriber.missing_product` and a few app-provided conditions combine only with a short list of others: *"The condition ':condition' can only be combined with the following conditions: ':conditions'"*. Most conditions combine freely.

The allowed-combinations check ALSO runs at evaluation time, not just save — see [[segments-inactive-errors]].

### Conditions that provide triggered products

The per-subscriber products a campaign can show (`{$triggered_products:N}`) come from these top-level conditions: **order** (`order`), **cart** (`cart`, including abandoned cart and started checkout), **product** (`product`), **wishlist** (`wish_list`) and **back in stock** (`subscriber.missing_product`). A segment with one of them offers the campaign's *"Dynamic generated tags from segment condition"*; `{$dynamic_discount_code}` is added only when the plan has the `discount-code-pro` feature ([[email-template-variables]]). A segment built only on subscriber, customer, date or form conditions provides none.

### Channel-aware filtering

Subscribers without a configured channel (the "ghost" condition) can be excluded explicitly via the `no_channels` filter label *"No channels (ghost)"*. Conversely, conditions like `subscribed_for` and `subscribed_only_for` filter by which channel(s) the subscriber accepts marketing on (Email, SMS, Phone, WebPush, Messenger — see [[marketing-subscribers]] channels).

### Verified-email gate

The `subscribers_channels_verified` filter labelled *"Verified his email"* only returns true for subscribers whose Email channel `verified = 1`. Unverified subscribers don't receive most campaigns by default — the Subscribers detail view warns: *"No message will be sent to this email because it has not been verified."*

### App-provided and plan-gated conditions

App conditions appear only while their app is installed and active; after an uninstall the segment self-disables on the next rebuild ([[segments-inactive-errors]]). The `subscriber.rfm` condition appears only with the `subscribers-rfm` plan feature ([[segments-api-and-plan-gates]]).

## Related

- [[marketing-segments]] — hub.
- [[marketing-segments-editor]] — the visual builder that exposes this vocabulary.
- [[segments-inactive-errors]] — what happens when a referenced condition's dependency disappears.
- [[segments-api-and-plan-gates]] — the `subscribers-rfm` boolean gate that hides the RFM condition.
- [[marketing-subscribers]] — channel definitions (Email / SMS / Phone / WebPush / Messenger).
- [[apps-product-review]] — contributes the `apps.others.product_review.subscriber_segments.*` family.
- [[customer-group]] — `customer_group` condition references this.

## Open questions

- 📡 **Hard cap on conditions per segment.** The tooltip hint says "up to 4 conditions" but the actual enforcement may differ (verify).
