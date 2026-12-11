---
type: feature
nav_path: "Marketing → Segments → Editor → Operators & values"
route_name: segments.core_new.list
route_path: /admin/marketing/segments
aliases: ["Segment editor operators", "Segment editor value controls", "Segment condition operator vocabulary", "Segment condition value kinds", "Value control vocabulary"]
tags: [marketing, segments, editor, operators, value-controls]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 3
---

> Part of [[marketing-segments-editor]]. See the hub for the other aspects (modal layout, condition builder, create popup, validation, save pipeline, plan gates).

# Segment editor — operators & values

## Purpose

Every condition row has an **operator** (the comparison verb, set by the condition's `value_kind`) and a **value** (whose control depends on the condition). This page catalogues both. Row mechanics are on [[segments-editor-condition-builder]].

## Where to find it

Inside any condition row in the Segment editor modal, between the condition picker (left) and the action icons (right). Hidden entirely when the condition's schema has `allow_value = false`.

## What the merchant can do here

- **Pick the operator** — see the operator table below.
- **Enter or pick the value** — see the value-control table below.
- **Fill cascading pickers** — City after Country, Device type → Manufacturer → Model, custom Field → Option.

## Settings & fields

### Operator vocabulary by condition value kind

| Value kind / condition | Operator options | UI labels (English) |
|------------------------|------------------|---------------------|
| **Default** (most multi-select / single-pick conditions) | `=`, `<>` | Is / Is not |
| **Numeric** — `Amount`, `Price`, `Average`, currency conditions, numeric `valueKind` | `=`, `<>`, `<`, `>` | Exactly / Not equal to / Less than / More than |
| **Click rate**, **Open rate** | `=`, `<>`, `<`, `>` | Exactly / Not equal to / Less than / More than |
| **Date interval** (`date_interval`, `last_active`, `membership_expiration`) | `before_more_than`, `in_last` | More than / In the last |
| **Exact date** (`date`) | `=`, `<>`, `<`, `>` | Is / Is not / Before / After |
| **Customer** condition | `=`, `<>` | Is / Is not |
| **Product / Category / Vendor / Order product** (needs the rich product filter) | `any`, `=`, `<>` | Any / Is / Is not |
| **Page** (`landing page`) | `=`, `<>` | Is / Is not |
| **Text input** — First name, Last name, channel-identifier `contains` | `=`, `<>`, `begin`, `not_begin`, `contains`, `not_contains`, `end`, `not_end` | Is / Is not / Begins with / Does not begin with / Contains / Does not contain / Ends with / Does not end with |
| **Membership** | `any`, `=`, `<>` | Any / Is / Is not |
| **Feedback rating** (apps.product_review) | `>` only | More than |

The operator-select control offers no clear button — the operator is always one of the allowed values for the chosen condition.

### Value-control vocabulary

| Condition type | Value control |
|----------------|---------------|
| **Channel** (`subscriber.channel`) | Multi-select tags: Email / Phone / WebPush. (Messenger is currently commented out.) |
| **Channel verified** (`subscriber.channel.verified`) | Single-select with one option "Verified" (no clear — value is always `1`). |
| **Verified email / channel identifier substring** | Text input. |
| **Subscribed by form** (`subscriber.from_form`, *Абониран от форма*) | Multi-select of the store's subscribe forms, shown by name; the segment keeps each form's id, so the condition text follows a later rename. |
| **Date** (`date`) | Single date picker (emits `YYYY-MM-DD`). |
| **Date interval** | Number input (0+) + interval-type select (Minutes / Hours / Days). When operator is `before_more_than` the labels read "Minutes ago / Hours ago / Days ago"; on `in_last` it is just "Minutes / Hours / Days". |
| **Membership expiration** | Number + (Hours / Days) only. Same "ago" suffix logic as date interval. |
| **Abandoned cart** (`cart.abandoned`) | Single-select with one option "Abandoned" (no clear). |
| **Order status fulfillment** | Single-select with one option "Fulfilled" (no clear). |
| **Order last** / **Last comment** | Single-select with one option "Last" (no clear). |
| **Country** (`country`) | Multi-select country picker (`CcCountries`). |
| **City** (`country.region`) | Multi-select cities — **depends on the parent Country condition**: until at least one country is picked, the city picker is disabled and the search API is country-filtered. |
| **Customer** | Multi-select autocomplete — shows `<full_name> (<email>)`. |
| **Products / Categories / Vendors** | The rich `CcProductsFilter` component with filter-type (Product / Category / Vendor), an in-filter operator (in / not_in mapped to `=` / `<>`), and a multi-select of records. Hidden when operator is `any`. |
| **Page** (`page` / `membership`) | Multi-select of pages (private pages for membership). Hidden when operator is `any` for membership. |
| **Browser**, **OS** | Multi-select of recorded browsers / operating systems. Hidden when operator is `any`. |
| **Device type** | Three cascading dropdowns: **Type** → **Manufacturer** → **Model**. Manufacturer is disabled until a Type is picked; Model is disabled until a Manufacturer is picked. |
| **Subscriber custom field** | Two dropdowns: **Field** → **Option**. Option is disabled until a field is picked. See [[marketing-subscribers-custom-fields]]. |
| **Tag** (`tag`) | Tag picker — customer tags, or product tags under a product condition. |
| **UTM source / medium / campaign** | Tag picker of the values recorded on orders. |
| **Order status** | Tag picker of order statuses. |
| **Payment** | Tag picker of payment providers that are installed and active. |
| **Shipping** | Tag picker of shipping providers. |
| **Discount** | Tag picker of discounts. |
| **Customer group** | Tag picker of customer groups. |
| **Vendor** (standalone) | Tag picker of vendors. |
| **Times** (under `view.product` etc.) | Number input + a **Grouped by record** switch (controls whether to count product views aggregated by product or by event row; serialised as `meta.group_by = 'record_id'`). |
| **Amount / Price / Average** (currency) | Currency input. Under an order condition, **Order amount** (`Сума на поръчките`) is the **sum** of the totals of all the subscriber's orders that match the other order conditions; **Order price total** (`Сума на поръчката`) is **one** order's total; **Order average** is their average. |
| **Click rate / Open rate** | Percentage input (0–100). |
| **Default** (text values) | Plain text input. |

## Business rules

- **Operator depends on `value_kind`, not on the condition's identity.** Two conditions with the same `value_kind` get the same operator set. The `value_kind` is declared on the meta endpoint's schema (see [[segments-editor-validation]]).
- **`any` operator hides the rich filter** for Products / Categories / Vendors / Membership.
- **`channel.verified` always emits `value = 1`** and **Date values emit `YYYY-MM-DD`** (time stripped) — the save-payload builder forces both (see [[segments-editor-save-pipeline]]).

## Related

- [[marketing-segments-editor]] — hub.
- [[segments-editor-condition-builder]] — the row anatomy that hosts these modules.
- [[segments-editor-validation]] — how meta + scoped schema feed the operator + value vocabulary; field-mapped errors.
- [[segments-editor-save-pipeline]] — value normalisation on save (date stripping, `channel.verified` forced `value = 1`, date-interval validity check).
- [[marketing-subscribers-custom-fields]] — backs the Subscriber-custom-field value control.

## Open questions

No outstanding questions.
