---
type: feature
nav_path: "Marketing → Campaigns → Edit → Step 1 (Main settings) → Start delay"
route_name: campaigns-edit
route_path: /admin/marketing/campaigns/edit/:type(regular|automated)/:id
aliases: ["Scheduled campaign", "Schedule a campaign", "Campaign start time", "Start delay minimum time", "Start time in the past", "Cancel a scheduled campaign", "Stop a scheduled campaign", "Campaign did not start at the scheduled time", "Campaign stays Delayed", "Who receives a scheduled campaign", "Планирана кампания", "Отложено изчакване", "Отложено стартиране", "Стартирай кампанията"]
tags: [marketing, campaigns, edit, schedule, start-delay, regular]
plan_gates: ["campaigns"]
created: 2026-11-18
updated: 2026-12-11
source_count: 1
---

> Part of [[marketing-campaigns-edit]]. See the hub for the other aspects (main settings, trigger, actions, conditions, exit, message modals, launch flow, validation rules).

# Edit campaign — scheduled start of a Regular campaign

## Purpose

A **Regular** campaign can be started now or at a chosen moment (**Start delay**). This page covers everything between the click on **Start campaign** and the first message of a scheduled campaign: how early or late the moment may be, how the start fires, who receives the campaign, how to cancel it, and what makes a scheduled campaign never start.

## Where to find it

- Setting it: Sidebar → **Marketing** → **Campaigns** → a Regular campaign in Draft → Step 1 **Main settings** → **Start delay** ([[campaigns-edit-step-1-info]]).
- Watching it: **Marketing** → **Campaigns** → **Active** tab → the **Status** column badge ([[campaigns-list-tabs-and-filters]]).

## What the merchant can do here

- **Schedule**: tick **Start delay**, pick the date and time, click **Start campaign** and confirm in the **Review and launch campaign** modal (its **Start date** row repeats the chosen moment, or reads *"Immediately"*).
- **See the scheduled moment**: open the campaign from the **Active** tab (Step 1, view-only). The list shows only the badge *"Waiting delayed"*.
- **Cancel a scheduled start**: archive the campaign before the moment (the **Archive campaign** icon, [[campaigns-archive-actions]]).

## What the merchant cannot do here

- **Pause or stop a started Regular campaign with a switch.** The on/off switch in the list exists for Automated campaigns only. The nearest way is **Archive campaign**.
- **Change the time, the segment or the message after Start.** A started campaign opens view-only. Archive it, **Copy** it ([[marketing-campaigns-copy]]), set the new time on the copy and start the copy.

## Settings & fields

| Control | What it does |
|---------|--------------|
| **Start delay** checkbox | Off: the campaign starts right after **Start campaign**. On: the date-time field becomes active. |
| **Start delay** date-time field (placeholder *"Select date and time"*) | Date and time, with minutes in steps of five. Every moment can be picked, past ones included. Shown and read in the store's time zone. |
| **Start date** row in the review modal | The chosen moment, or *"Immediately"*. |
| **Status** badge in the list | *"Waiting delayed"* until the moment, then *"Delayed"* until the launch runs, then *"Executing"*, finally *"Completed"*. |

## Business rules

### No minimum lead time

The platform sets no minimum time between the click on **Start campaign** and the scheduled moment. A start five minutes ahead is accepted the same way as one a month ahead.

### A moment that is already past

A past moment is accepted too, with no warning: the campaign starts at once, exactly as with **Start delay** unticked. This also happens to a Draft whose saved Start delay has passed by the day it is finally started.

### How the start fires

On **Start campaign** the platform queues one start task and holds it until the scheduled moment. Nothing checks the campaign on a timer in between, so there is no polling interval. When the moment comes the task waits for a free background worker and then runs three things in a row:

1. the trigger segment is recalculated;
2. the eligible members are enrolled;
3. the messages are prepared and sent, recipient by recipient ([[campaigns-list-execution-internals]] has the batch sizes).

There is no fixed or guaranteed delay before the first message: it is the wait for a free worker plus the segment's recalculation, which grows with the subscriber base and, during a subscriber import, retries every 5 minutes ([[segments-rebuild-mechanics]]). These tasks are not shown on the store's queue view.

### Who receives it: the audience is fixed at the start moment

Nobody is enrolled at the click. At the scheduled moment the segment is recalculated and its members eligible on the step's channel are enrolled ([[campaigns-subscribers-enrolment]]).

- Joining or leaving the segment, or a change to its conditions, before the moment counts; after the start nobody is added (a Regular campaign enrols once).
- The **Subscribers** number in the review modal is the count at the click and can differ from the final audience.

### Archiving before the start cancels it; unarchiving in time restores it

- **Archived before the moment**: when the moment comes the start finds the campaign archived and drops itself. Nothing is sent.
- **Unarchived before the moment**: the queued start is still waiting, so the campaign starts on time as if nothing happened.
- **Unarchived after the moment**: the start has already been dropped and is not created again. The campaign returns to the **Active** tab with the badge *"Delayed"* and never sends. Copy it and start the copy.

What unarchive does to a campaign that was already sending is on [[campaigns-archive-unarchive-restore]].

### What else makes a scheduled campaign never start

At the scheduled moment the start is dropped, silently and for good, when:

- the campaign was made inactive, which for a Regular campaign happens when its channel is switched off on the Channels screen ([[marketing-channels-cross-lifecycle]]);
- its trigger segment is inactive or deleted, including a segment that disabled itself in the meantime ([[segments-inactive-errors]]);
- the store's plan has expired.

The campaign then stays on its tab with the badge *"Delayed"*. Putting the cause right later does not start it: copy the campaign and start the copy.

Two things do **not** cancel it:

- **The store's own Maintenance status** ([[settings-general-maintenance]]) only closes the storefront; campaigns start and send as usual.
- **Technical work by CloudCart on the store** (a restore from a backup, a move of the store's data): the start is put back and tried again an hour later.

### "Delayed" is normal for a moment, a problem when it stays

Right after the moment *"Delayed"* is the normal short gap before the launch runs. Long after the moment it means the start was dropped (the cases above).

### Changing the store's time zone afterwards

The moment is an absolute instant: a later change of time zone in [[settings-general-locale]] changes only the clock time shown in Step 1, not the send.

## Related

- [[marketing-campaigns-edit]] — hub.
- [[campaigns-edit-launch-flow]] — the Start campaign button, the review modal and the toasts.
- [[campaigns-edit-validation-rules]] — what Start checks before the campaign is accepted.
- [[campaign-entity-lifecycle]] — the states of a campaign.
- [[campaign]] — Campaign entity.

## Open questions

- How many times a start postponed by CloudCart's technical work is retried before it is given up: the retry limit of the background workers is not in the application code.
- The campaign language file names the start-time field *„Отложено стартиране“* and the start button *„Стартирай кампанията“*. Bulgarian labels not in the code: *"Select date and time"*, *"Start date"*, *"Immediately"*, *"Delayed"*, *"Completed"*. The admin's translations are kept outside the code; only *„Отложено изчакване“* (Waiting delayed) and *„Изпълнение“* (Executing) were read on a live screen.
