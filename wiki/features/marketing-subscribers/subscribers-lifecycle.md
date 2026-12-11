---
type: feature
nav_path: "Marketing → Subscribers → Lifecycle"
route_name: subscribers.list
route_path: /admin/marketing/subscribers
aliases: ["Subscriber lifecycle", "Subscriber sources", "Subscriber webhooks", "Subscriber GDPR erasure", "Subscriber plan cap", "Subscriber marketing consent"]
tags: [marketing, subscribers, lifecycle, gdpr, webhooks, plan-cap, sources]
plan_gates: ["subscribers"]
created: 2026-06-10
updated: 2026-12-11
source_count: 6
---

> Part of [[marketing-subscribers]]. See the hub for related aspects (list view, bulk actions, detail modal, channels, import, settings).

# Subscribers — lifecycle, sources, consent, and GDPR

## Purpose

Subscribers are created, changed and erased from many directions. This aspect covers sources, marketing-consent capture, webhooks, the erasure cascade, the permission gate and the chronological plan cap.

## Where to find it

Mostly invisible UI — cross-cutting business rules, reached through the screens listed below.

## What the merchant can do here

- See the source attribution per subscriber (the "Subscribed from" column on [[subscribers-list-view]]).
- See and override the marketing-consent state per channel ([[subscribers-detail-modal]], [[subscribers-bulk-actions]]).
- Receive `subscriber.created` / `updated` / `deleted` webhook events in their hook receiver.
- See the plan-cap status via the Limits modal (see [[subscribers-settings]]).
- Grant the `marketing.subscribers` permission to a moderator from [[settings-staff]].

## Settings & fields

### Source tracking — "Subscribed from" (`subscribed_from`)

Every subscriber has a `subscribed_from` field (the segment condition is `subscriber.from`) set at creation. The 13 sources, with merchant-facing label:

| Constant | Label |
|----------|-------|
| `customer_login` | Customer login |
| `subscribe_form` | Popup and Form builder |
| `subscribe_from_missing_product` | Subscribe to an in-stock product |
| `import` | Import |
| `system` | From system |
| `customer_address_creating` | Customer address creating |
| `customer_address_deleting` | Customer address deleting |
| `customer_creating` | Customer creating |
| `order_creating` | Order creating |
| `messenger` | Facebook messenger |
| `contacts_form` | Contacts form |
| `web_push` | Web push |
| `API` | API |

The `subscriber.from` segment condition and the "Subscribed from" filter on [[subscribers-list-view]] offer only **9** of them: not `subscribe_form`, `subscribe_from_missing_product`, `web_push` or `API`. For form sign-ups use the `subscriber.from_form` condition ([[capture-source-attribution]]).

### Webhook events ([[settings-hooks]])

A subscriber's lifecycle fires three webhooks, processed by the standard retry pipeline:

- `subscriber.created` — new subscriber row created.
- `subscriber.updated` — channel data, marketing consent, tags, or custom fields changed.
- `subscriber.deleted` — subscriber removed.

### Permission gate

A moderator needs either the broad **Marketing** permission OR the specific **Subscribers** (`marketing.subscribers`) grant from [[settings-staff]] to list, view, edit, delete, import, tag, segment, or bulk-act on subscribers. Owners always pass. There is **no subscriber file export** ([[customers-export]] is Customers only); the `marketing.subscribers_export` grant only counts for the import's 2FA step.

## Business rules

### Subscriber identity model — distinct from Customer

A subscriber is a marketing-only record. Differences from a [[customer]]:

- A subscriber can exist with no customer account (signed up via popup, never registered).
- A single subscriber can map to multiple customers (same email reused across registrations, or merged later). This shows in the Customers tab on the [[subscribers-detail-modal]].
- A customer who registers without explicitly subscribing is still auto-created as a subscriber (source: `customer_creating`) but their channel may default to marketing-off.

See [[subscriber-vs-customer]] for the full contrast.

### Delete cascade — what's wiped

When the merchant deletes a subscriber (single row or bulk), the platform wipes the subscriber's channels, device IDs, tags, segment memberships, tracked events, custom-field values, and campaign history / campaign-action logs. **Linked orders and carts get their `subscriber_id` nulled** (the order / cart itself stays). A `subscriber.deleted` webhook fires.

### Marketing-consent capture — paths in

The `accept_marketing` flag is per-channel, set in one of these ways:

- **Storefront** — the "Accept marketing" box (label `marketing.yes` / `marketing.no`) in checkout, signup, or subscribe form. If GDPR is active the policy page is the GDPR `marketing_policy` setting, otherwise the store's `checkout_terms_page` setting.
- **Admin override** — the channel-edit form ([[subscribers-detail-modal]]) or bulk-marketing actions ([[subscribers-bulk-actions]]).
- **CSV import** — the **"Mark imported subscribers as accepting marketing"** switch (off by default) sets consent on for every imported row; otherwise the mapped Marketing column decides, and an empty cell or unmapped column counts as on ([[subscribers-import]]).
- **Customer sign-in** — a sign-in (source `customer_login`) writes the customer's e-mail and address phone as channels. On a store whose GDPR app has a marketing policy, it switches marketing on only when the customer has accepted that policy's current text; on a store without one, every sign-in switches it on. Without consent, an existing channel keeps its value and a channel the sign-in creates starts with marketing off.
- **Force-on / Force-off** — constants `FORCE_MARKETING_ON` / `FORCE_MARKETING_OFF` (`force-1` / `force-0`) carry an explicit override through the storefront subscribe flow even if the box wasn't ticked (legacy field, see [[checkout-flow]]).

The "Second marketing" setting ([[subscribers-settings]]) adds a rule: if a subscriber accepted marketing at signup but did NOT re-confirm at checkout (when marketing is optional), the system flips them to "Does not accept marketing."

### Customer marketing-flip propagates ONE WAY to subscriber

When a linked Customer's `marketing` flag flips `yes → no` (admin or storefront preferences), a background task flips each linked per-channel marketing flag off. **The REVERSE (`no → yes`) does NOT auto-flip per-channel back on** — the merchant must re-enable each channel explicitly.

The bulk admin action on [[subscribers-bulk-actions]] is symmetric: bulk-accept-marketing sets both directions.

### Plan cap is chronological, not random

When the store's `subscribers` cap is finite, a recurring background task (every 10 minutes) computes the **Nth subscriber id** (sorted ascending) among non-bounced, non-unsubscribed, marketing-on contacts — N being the plan's cap. This id is stored as the `subscribers.max_id` setting. Segment evaluation then silently excludes any subscriber newer than that id from campaigns and segments.

- The "active" subscribers are the **chronologically earliest** N opt-ins, global per store, not per segment.
- Bulk-deleting bounced / unsubscribed contacts opens slots at the next 10-minute recompute. The same holds when the cap changes: N is the plan's value plus the store's paid subscriber packs, and a pack stops counting when it expires or, once Canceled, when its next billing date passes; contacts above the new cut-off drop out of segments and campaigns at the next 10-minute recompute.
- The list shows ALL subscribers; only eligible ones appear in segment counts and campaign reach. RFM buckets are not limited by the cap ([[subscribers-rfm]]).
- On an unlimited plan the `subscribers.max_id` setting is removed.

When the store approaches the cap, the alert reads: *"You reached the limit of feature **Subscribers - :limit** — To continue you should purchase a feature pack or upgrade to a plan with higher limits!"* Ways out: prune bounced / unsubscribed via [[subscribers-bulk-actions]], buy a subscribers feature pack, or upgrade the plan ([[subscribers-settings]]). Every segment then works on the subscribers up to the cut-off; the segment editor shows the notice *"You have reached your subscriber limit. At the moment, the system can process the first {limit} subscribers from your list, the rest are not processed and are not included in your segments. The total number of subscribers you have is {total}."*

### GDPR — erasure and right-to-be-forgotten

The GDPR app records the request; the merchant erases. Deleting the Customer also deletes the linked Subscriber(s) through a queued job, with the full cascade above and nothing kept; a Subscriber with no Customer is deleted here. See [[subscriber-vs-customer-privacy]].

### Custom fields — per-subscriber attributes

Subscriber **custom fields** are defined at `/admin/marketing/subscribers/fields` ([[marketing-subscribers-custom-fields]]) and used in subscribe forms and the `subscriber.custom_field` segment condition; they are distinct from [[customer]] custom fields.

## Related

- [[marketing-subscribers]] — hub.
- [[subscribers-settings]] — Limits modal and raising the cap.
- [[subscribers-channels]] — channel identity and merge.
- [[subscriber-vs-customer]] — concept contrast.
- [[marketing-subscribers-subscribe-forms]] — storefront forms that create subscribers.
- [[background-queue-inventory]] — plan-cap recompute and consent-propagation tasks.

## Open questions

None.
