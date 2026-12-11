---
type: feature
nav_path: "Marketing → Subscribers → Settings → RFM Analysis"
route_name: subscribers.settings
route_path: /admin/marketing/subscribers/settings
aliases: ["RFM analysis", "RFM buckets", "RFM score", "Recency Frequency Monetary", "How RFM is calculated", "RFM interval", "RFM анализ", "RFM интервал"]
tags: [marketing, subscribers, rfm, segmentation, plan-gate]
plan_gates: ["subscribers-rfm"]
created: 2026-12-11
updated: 2026-12-11
source_count: 3
---

> Part of [[marketing-subscribers]]. See the hub for related aspects (list view, detail modal, settings, lifecycle).

# Subscribers — RFM analysis (how buckets are computed)

## Purpose

RFM (Recency, Frequency, Monetary) places every subscriber who has orders into one of 17 named buckets (Champ, Loyal, Churned, …). This page covers which orders feed the calculation, how the three scores are set, the 17 buckets, the recompute cadence and the plan gate. The one setting, the **RFM interval**, sits in the Subscribers Settings modal ([[subscribers-settings]]).

## Where to find it

- **Marketing → Subscribers → Settings** (gear button) → card **RFM Analysis** → field *"RFM interval (days)"*.
- The results show as the RFM badge on a subscriber ([[subscribers-detail-modal]]), the `subscriber.rfm` segment condition ([[marketing-segments]]) and the RFM heatmap on the Marketing dashboard ([[marketing-dashboard-rfm-discounts]]).

## What the merchant can do here

- Set the lookback window (RFM interval): 30 to 3652 days, default 90.
- Build segments and read the dashboard heatmap by bucket.

## Settings & fields

| Field | Settings key | Default | Range |
|---|---|---|---|
| *"RFM interval (days)"* | `rfm_interval` | 90 | Whole number, min 30, max 3652. |

The field is shown only when the plan includes the `subscribers-rfm` feature; otherwise the card shows *"This feature is not enabled for your plan…"* with an **Upgrade** button to the plans screen.

### The 17 buckets

In the order the platform lists them: Champ, Active Loyal, Active Loyal High-spender, New High-spender, Active Potential, New, Loyal High-spender, Loyal, Potential High-spender, Potential, Occasional High-spender, Occasional, Churned Loyal High-spender, Churned Loyal, Churned High-spender, Churned, and *Without RFM Analysis* (a subscriber with no orders). In segments the condition reads *is with RFM rang ":rfm"* / *is not with RFM rang ":rfm"*.

## Business rules

### Which orders count

- Orders linked to the subscriber, placed within the last **RFM interval** days.
- Every order status counts except the negative ones: `voided`, `timeouted`, `cancelled`, `failed`, `refunded`, `chargebacked`, `disputed`. The **Revenue statuses** setting does not apply to the buckets (it applies to the heatmap's amount per bucket and the subscriber turnover figures).
- An order counts by its date, whatever the date the plan gained RFM: an older order inside the window counts as long as it is linked to the subscriber. An order with no subscriber link counts for nobody.
- The amount is the order total.

### How the three scores are set

Every subscriber with at least one linked order is ranked three times, and each ranking is cut into quarters. The quarter size is one quarter of the number of subscribers who have at least one order outside the negative statuses.

| Score | Ranked by | 5 / 4 / 3 / 2 | 1 |
|---|---|---|---|
| **Recency** | Date of the latest order in the window, newest first | Top, second, third, fourth quarter | No order in the window |
| **Frequency** | Number of orders in the window | Same quarters, only with **2 or more** orders in the window | One order or none |
| **Monetary** | Average order value in the window | Same quarters | No order in the window |

The three digits form a code (for example 5-5-5) and each code belongs to one bucket: 555 is Champ; every code starting with 1 or 2 falls into one of the four Churned buckets; apart from Champ, a Monetary score of 5 marks the High-spender buckets.

### Cadence

A background recompute runs every **12 hours** for every store whose plan includes RFM, and rebuilds all scores at once with the current RFM interval. There is no "recalculate now" button and no recompute per order: a changed interval or a new order shows in the buckets after the next run. When a run fails, the previous scores stay.

### The subscriber cap does not limit RFM

The plan's subscriber cap (the cut-off described on [[subscribers-lifecycle]]) applies to segment and campaign evaluation. The RFM recompute and the dashboard heatmap cover every subscriber with orders, including those above the cap.

### Plan gate

RFM is the boolean plan feature `subscribers-rfm`. Without it the recompute does not run, the settings field is replaced by the upgrade message and the dashboard heatmap is blurred under *"RFM Analysis is not active"*.

## Related

- [[marketing-subscribers]] — hub.
- [[subscribers-settings]] — the Settings modal that holds the RFM interval.
- [[marketing-dashboard-rfm-discounts]] — RFM heatmap on the Marketing dashboard.
- [[marketing-segments]] — the `subscriber.rfm` condition.
- [[subscribers-detail-modal]] — RFM badge on a subscriber.
- [[order-status]] — order statuses.

## Open questions

None.
