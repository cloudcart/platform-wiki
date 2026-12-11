---
type: feature
nav_path: "Marketing → Subscribers → Settings & limits"
route_name: subscribers.settings
route_path: /admin/marketing/subscribers/settings
aliases: ["Subscribers settings", "Subscriber RFM settings", "GDPR marketing setting", "Bestseller interval", "Subscriber limits modal", "Subscribers plan cap"]
tags: [marketing, subscribers, settings, rfm, plan-cap]
plan_gates: ["subscribers", "subscribers-rfm"]
created: 2026-06-10
updated: 2026-12-11
source_count: 4
---

> Part of [[marketing-subscribers]]. See the hub for related aspects (list view, bulk actions, detail modal, channels, import, lifecycle).

# Subscribers — settings, RFM, and plan limits

## Purpose

The settings modal is where the merchant configures cross-store behaviour for the audience: the GDPR-marketing flip on checkout, which order statuses count toward subscriber revenue, the bestseller lookback used in emails, and the RFM analysis interval. The limits modal shows where the store stands against its plan-feature caps and offers per-feature upgrade CTAs.

## Where to find it

- **Settings** button on the [[subscribers-list-view]] page header (icon `fa-gear`) → opens `SubscribersSettingsModal`. Route: `admin.subscribers.settings`.
- **Limits** button on the same header (icon `fa-container-storage`) → opens `SubscribersLimitsModal`. Route: `admin.subscribers.limit`. Title shows `Limits · {used} / {limit}`.

## What the merchant can do here

- Toggle the "Second marketing" GDPR-checkout rule (auto-flips marketing-off when the customer doesn't re-confirm at checkout).
- Pick which order statuses count toward subscriber revenue calculations.
- Set the bestseller lookback period (days back from now).
- Set the RFM-analysis interval (plan-gated).
- See plan-feature limits per Subscribers feature with an Upgrade CTA per feature.

## Settings & fields

### `SubscribersSettingsModal` — 4 cards

The Settings modal (size `lg`) is grouped into 4 `CcCard`s:

| Card title | Control | Settings key | Default | Validation |
|---|---|---|---|---|
| **GDPR marketing** | `CcSwitch` *"GDPR marketing"* with help block *"If a subscriber has accepted marketing and has not marked it when ordering (if it is not mandatory) to be marked as Does not accept marketing"* | `second_marketing` | `false` | Boolean. |
| **Statuses** | `CcSelect` *"Revenue statuses"* (multi-select `mode=tags`) with help text *"Order statuses that will be considered for a turnover of orders made by a user"* | `revenue_statuses` | Empty; while empty the platform uses `paid`, `completed`, `fulfilled`, `pending` | Required; valid status keys. |
| **Bestsellers** | `CcInput` *"Bestseller interval"* (type=number, min=7, max=360, step=1) with help text *"Select an interval of days for best selling products in emails"* | `bestseller_period` | 7 | `required\|numeric\|int\|min:7\|max:360`. |
| **RFM Analysis** | `CcInput` *"RFM interval (days)"* (type=number, min=30, max=3652, step=1; the field's limits now match what the save accepts, 30 to 3652 days) **only shown when the plan supports `subscribers-rfm`**; otherwise the card shows an upgrade message *"This feature is not enabled for your plan…"* + **Upgrade** button routing to `{name: 'plans'}` | `rfm_interval` | 90 | `required\|numeric\|int\|min:30\|max:3652`. |

Errors are surfaced inline under each control. On save success, the modal closes and the form state syncs to the backend response.

### `SubscribersLimitsModal`

A `CcCard`-titled list of plan features for the Subscribers domain. For each feature where `current !== true` (i.e., the feature isn't unlocked or has a numeric cap):

- **Boolean features** (e.g., `subscribers-rfm` access) render as a badge (`Enabled` / `Disabled` — green / grey).
- **Numeric features** (e.g., subscriber cap) render as `{used} / {current}` with `current === null` → *"Unlimited"*.
- Each feature with a defined `plans_supported` list (currently RFM) appends *"Plans that support this functionality are: {plans}"* below the name.
- An **Upgrade** button per-feature emits the `upgrade` event → opens the `PlanFeature` checkout modal for that specific feature.

If no feature data is available, the modal shows *"No limits data available"*.

### RFM Analysis card

The RFM interval is the lookback window for the 17 RFM buckets. Which orders count, how the scores are set, the 12-hour recompute and the plan gate are on [[subscribers-rfm]].

## Business rules

### "Second marketing" — the GDPR checkout rule

The default is `false` (off). The switch applies to the marketing notice a checkout form raises for the order's customer: with it on, a "does not accept marketing" notice is copied to the linked subscribers' channels; with it off, only a "yes" notice is. A ticked box records the opt-in whether the switch is on or off. An unticked checkout marketing box or GDPR marketing policy is not sent with the order and raises no notice, and a change saved to the Customer flag itself is copied to the channels whatever the switch says ([[subscriber-vs-customer-consent]]).

### Revenue statuses drive subscriber turnover

The `revenue_statuses` multi-select picks which order statuses count toward `subscriber.totalIncome` / `subscriber.totalOrdersCount` and the per-subscriber stats on the [[subscribers-detail-modal]]. The same setting decides what counts as revenue in campaign statistics ([[campaigns-stats-full-revenue-statuses]]), on the Marketing dashboard and in the amount per bucket of the RFM heatmap. While it is empty, the platform counts `paid`, `completed`, `fulfilled` and `pending` orders.

### Bestseller period drives email templates only

The **bestseller period** (default 7 days, range 7–360) is the lookback for the products ranked by quantity sold in emails: the `{$best_sellers}` variable of store emails (four products, see [[omnichannel-mails-variables]]) and the best-sellers product block of campaign emails. It does not affect the storefront's own bestsellers module.

### Raising the subscriber cap

The numeric `subscribers` cap is the plan's value plus the units of every subscribers feature pack the store holds. Both routes raise it: a plan with a higher limit, or a feature pack bought with the **Upgrade** button in the Limits modal (or the **Buy package** button of [[segments-editor-plan-gates]]). A pack's units count while the pack is paid; a Canceled pack counts until its next billing date. The cut-off that segments and campaigns use follows on the next 10-minute recompute ([[subscribers-lifecycle]]). RFM access (`subscribers-rfm`) is a plan feature, not extended by packs.

### Statistics & background sweeps

In addition to RFM, several background jobs maintain subscriber-related stats:

- `subscribers_statistics` — every 6 hours, single-flighted. Recomputes aggregate counters.
- `populate_campaigns_channels_statistic` — every 4 hours, single-flighted. Updates per-channel campaign statistic snapshots.
- `set_subscriber_to_view_event` — every 24 hours, single-flighted. Maintains the view-event index.
- `clear_subscriber_view_event` — every 12 hours, single-flighted. Cleans up stale view events.
- `merge_subscribers` — every 24 hours, single-flighted. Background duplicate-merge sweep (separate from the user-triggered merge — see [[subscribers-channels]]).
- `get_set_max_id_for_subscriber` — every 10 minutes, single-flighted. Computes the plan-cap `subscribers.max_id` — see [[subscribers-lifecycle]] for the chronological-cap rule.
- `subscribers_rfm` — every 12 hours. RFM recompute, see [[subscribers-rfm]].

See [[background-queue-inventory]] for the full process catalogue.

## Related

- [[marketing-subscribers]] — hub.
- [[subscribers-list-view]] — page header that opens the Settings + Limits modals.
- [[subscribers-lifecycle]] — plan-cap rule (`subscribers.max_id`) that the Limits modal surfaces.
- [[subscribers-rfm]] — how the RFM buckets are computed.
- [[subscribers-detail-modal]] — RFM badge in the header.
- [[marketing-segments]] — `subscriber.rfm` + revenue-based segment conditions consume these settings.
- [[settings-statuses]] — the order-status taxonomy `revenue_statuses` is picked from.
- [[background-queue-inventory]] — all the background sweeps listed above.

## Open questions

None.
