---
type: feature
nav_path: "Marketing → Segments → Rebuild mechanics"
route_name: segments.core_new.list
route_path: /admin/marketing/segments
aliases: ["Segment rebuild", "Segment cadence", "set_subscriber_to_segment", "set_subscribers_to_single_segment", "subscribers.max_id", "SegmentExists cache"]
tags: [marketing, segments, background-jobs, queues, events]
plan_gates: ["segments", "subscribers"]
created: 2026-06-10
updated: 2026-12-11
source_count: 5
---

> Part of [[marketing-segments]]. See the hub for related aspects (list page, types, conditions, inactive errors).

# Segments — rebuild mechanics

## Purpose

This aspect documents the **background cadence** that keeps segments in sync: the 5-minute Automated sweep, the on-save rebuild, the per-event incremental job, the subscriber cap, and the output events.

## Where to find it

Mostly invisible to the merchant — surfaced indirectly via the **Last generated at** column on [[segments-list-page]], the orange spinner during `processing = true`, and the marketing-app notifications when a segment changes state.

## What the merchant can do here

- Trigger a rebuild of one segment, One-time or Automated, by saving it on [[marketing-segments-editor]]. The segments list has no separate Generate button ([[segments-list-page]]).
- Wait for the 5-minute sweep to catch Automated segments (no merchant action needed).
- Observe the **Last generated at** column to know when the last rebuild completed.

## Settings & fields

This aspect has no direct settings/fields — it documents background behaviour. The user-facing controls that influence rebuild cadence are:

- **Type** (One-time vs Automated) — see [[segments-types]].
- **Active** switch — inactive segments are excluded from sweeps.

## Business rules

### Automated-segment cadence — every 5 minutes

The recurring background sweep rebuilds every **active Automated** segment every **300 seconds (5 minutes)**. **One-time segments are excluded from this sweep entirely**. This single recurring task is the full-rebuild cadence of Automated segments.

When a single subscriber-side event fires (signup, order, opt-in change, etc.), an incremental job re-evaluates all active Automated segments for that one subscriber rather than waiting for the next sweep. This is what makes Automated segments feel "live" for individual subscribers.

Confirming the email address (double opt-in) marks the Email channel as verified; an Automated segment that depends on it reflects the change at the latest at the next 5-minute sweep, a One-time segment when it is saved again.

### One-time rebuild — triggered explicitly on save

When the merchant saves a segment (Create or Update), a rebuild of that segment runs **regardless of type**. For a One-time segment, saving it again is the way to refresh its membership.

### Subscriber attach is anti-duplication-aware

The attach step will NOT re-add a subscriber that is already in the segment with `manual = 0` AND `resend = 0` — only new (or `resend = 1`) subscribers go through. Attach is also batched in **500-subscriber chunks**, and the `SubscribersAddedToSegment` event fires once per chunk with the IDs that were actually added (not all that were attempted).

### Membership counts any marketable channel

A subscriber is a member when at least one channel of any type (Email, Phone, Web Push, Messenger) is marketable: marketing on, not bounced, not unsubscribed. So a segment can count people an Email campaign cannot reach: phone-only people (an order adds its phone as a Phone channel), or people whose email bounced or was unsubscribed but whose phone is marketable (unsubscribing from an email marks only the Email channel). Campaigns enrol only members reachable on their channel — see [[campaigns-subscribers-enrolment]].

### Pause-on-import — auto-restart with delay

If a CSV subscriber import is in flight (the bulk-import job on the `subscribers` queue), the segment-evaluator job **delays itself by 300 seconds** and restarts. Rationale: don't churn segments during a bulk insert. The merchant doesn't see this in the UI — it manifests as "Last generated at" not updating until the import finishes.

### Subscriber-cap implementation — `subscribers.max_id` setting

The plan's `subscribers` cap is enforced through a stored cut-off. Every 10 minutes a background job walks the marketable subscribers in signup order and stores the id of the Nth one (N = the cap). Every segment rebuild then only considers subscribers up to that id. Consequences:

- The first N **chronologically-earliest** opt-ins are eligible; later signups are silently excluded from segment evaluations until the merchant upgrades.
- If a merchant prunes old subscribers (bulk-delete bounced/unsubscribed), the next 10-minute job re-runs the max-id calculation and admits previously-blocked newer subscribers.
- A member above the cut-off leaves the segment at its next rebuild (the 5-minute sweep for an Automated segment, the next save for a One-time one), like anyone who stops matching.

### Cached "are there any segments using condition X?" checks

The platform caches an aggregate per condition family (`SegmentExists`) for **24 hours**. The cache keys it tracks: `cart`, `order`, `cart_order`, `last_active`, `payment`, `shipping`, `form`. Used to short-circuit downstream pipelines — e.g., a subscribe-form submission queues the per-subscriber evaluation only if at least one segment, active or not, uses the `form` condition; the evaluation itself then covers active Automated segments only. When a segment is created or deleted, the cache for any condition family it references is invalidated immediately.

### Output events — exactly when each fires

- **`SubscribersAddedToSegment`** — fires inside the attach step once per 500-subscriber batch, carrying the actual added subscriber IDs (not all attempted). Feeds the segment log ([[marketing-segments-log]]).
- **`SubscribersRemovedFromSegment`** — fires once per 500-subscriber batch of removals. Same log-write pipeline.
- **`SubscribersResendFromSegment`** — fires when subscribers' `resend` flag is reset (after a campaign send completes); does NOT write to the segment log store by default.
- **`SegmentCreated`** / **`SegmentUpdated`** — fire after the save commits, before the rebuild job is enqueued.
- **`SegmentPopulated`** — fires after a rebuild completes (success OR mid-rebuild auto-disable — see [[segments-inactive-errors]]).
- **`SegmentDeleted`** — fires after the segment is permanently deleted (after a soft-delete first); deletion also detaches every subscriber's segment membership. The segment log store is cleared only when the segment is permanently deleted (when its `deleted_at` timestamp is set).

These events feed [[marketing-campaigns]] (re-trigger sends), the subscriber's marketing-change log ([[segments-subscribers-modals]]), and any installed app listening for them.

### Allowed-combinations check at evaluation time, not just save

When the evaluator runs, it ALSO calls the disable-check. If the result is non-empty, the segment self-disables mid-rebuild — see [[segments-inactive-errors]] for the full flow.

### Cache placeholder while filtering

For large stores, recomputation is chunked (500-row batches). The merchant sees the placeholder *"Your subscribers are currently being filtered, please check again later"* while a job is in flight; the **Last generated at** timestamp updates on completion. The [[segments-list-page]] orange-spinner indicator is driven by the same `processing = true` flag.

## Related

- [[marketing-segments]] — hub.
- [[segments-types]] — One-time vs Automated decides cadence.
- [[segments-list-page]] — shows the spinner / **Last generated at** that this aspect drives.
- [[segments-inactive-errors]] — the mid-rebuild self-disable path.
- [[segments-api-and-plan-gates]] — the `subscribers` cap.
- [[marketing-segments-log]] — the segment log.
- [[marketing-campaigns]] — consumes the output events for re-sends.
- [[background-queue-inventory]] — full catalogue of background processes; covers the 300-second automated-segment rebuild and 10-minute subscriber-cap recomputation.

## Open questions

- 📡 **Subscriber-side events that trigger incremental rebuild.** The exact list of events that enqueue `set_subscriber_to_segment_execute` for a single subscriber (verify).
