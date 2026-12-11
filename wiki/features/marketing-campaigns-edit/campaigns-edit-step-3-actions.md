---
type: feature
nav_path: "Marketing → Campaigns → Edit → Step 3 (Actions)"
route_name: campaigns-edit
route_path: /admin/marketing/campaigns/edit/:type(regular|automated)/:id
aliases: ["Campaign action step", "Action type", "Execute after", "Set message", "Change campaign step channel", "Per-channel state preservation", "Funnel builder", "Channel credit banner"]
tags: [marketing, campaigns, edit, action-step, step-3]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 1
---

> Part of [[marketing-campaigns-edit]]. See the hub for the other aspects (main settings, trigger, conditions, exit, message modals, launch flow, validation rules).

# Edit campaign — Step 3 action steps

## Purpose

Step 3 is the funnel builder. The merchant builds an ordered list of **action steps** — each step is one delivery (Email / SMS / Viber / Web Push) or one in-line operation (tag set/remove, customer-group change, campaign exit). For Automated campaigns, steps can be chained and branched via **condition blocks** (see [[campaigns-edit-step-3-conditions]]).

This page covers the action step itself. The card is titled *"Campaign actions"* with the description *"Setup the main logic of the campaign"*.

## Where to find it

Third box on the **Edit campaign** screen ([[marketing-campaigns-edit]]). The biggest card on the page.

## What the merchant can do here

- **Add an action step** via the **Next action** dropdown (`step` option) at the bottom of the funnel.
- **Pick the action type** from the channel dropdown — configured channels and the tag / customer-group actions appear. A new campaign opened through a link with `?action_type=email` / `sms_nth_message` / `viber_message` / `web_push` (e.g. `/admin/marketing/campaigns/create/regular?action_type=viber_message`) starts with the first step's channel already chosen (since 13.11.2026); an existing campaign ignores it.
- **Set the execute-after delay** — *Immediately* or *After N hours/days/weeks/months*, counted from when the previous step ran for that subscriber (for the first step, from when the subscriber entered the campaign, which is never before the campaign's start time). Regular campaigns are always immediate (picker disabled).
- **Attach a message template** via **Set message** — opens the per-channel editor ([[campaigns-edit-message-modals]]) or the Email template picker ([[marketing-campaigns-message-template]]).
- **Edit / delete** a saved message via the links on the saved-template card.
- **Save the step** — runs validators and collapses to saved state.
- **Edit / delete** a saved step (confirm dialogs warn when downstream steps would be lost).

## Settings & fields

### Action types available per step

| Action key | Label | Notes |
|-----------|-------|-------|
| `email` | Email | Unlayer designer — see [[marketing-campaigns-message-template]] |
| `sms_nth_message` | SMS (NTH) | NTH SMS editor |
| `sms_msghub_message` | SMS (MsgHub) | MsgHub SMS editor |
| `viber_message` | Viber message | Viber editor |
| `web_push` | Web Push | Web Push editor |
| `set_tags` / `remove_tags` | Set / Remove tags | Tag picker inline |
| `remove_from_campaign` | Remove from campaign | Hard-exits subscriber |
| `remove_from_campaign_and_set_tags` | Set tags and remove from campaign | Tag + exit |
| `set_customer_group` | Set customer group | Moves the customer accounts linked to the subscriber into the chosen [[customer-group]]; a subscriber with no customer account is skipped |

**The dropdown lists every configured channel** — the message channels set up in [[marketing-channels]] plus the actions that need no setup: **Set tags**, **Remove tags** and **Set customer group**. A message channel that is configured but switched off is still listed; the campaign then fails to start with *"Channel ':name' is not active"* ([[campaigns-edit-validation-rules]]). `remove_from_campaign` and `remove_from_campaign_and_set_tags` are not in the dropdown; they appear only on steps that come from a predefined template. The Action type can be changed while the step has a message (since 23.11.2026; before, it stayed locked until the message was deleted).

### Action step fields

Each step is a card with a **Step N** badge.

| Field | Notes |
|-------|-------|
| **Execute after** | **Immediately** OR **After N hours/days/weeks/months** (number + unit). Disabled for Regular. |
| **Action type** | Configured channels plus Set tags / Remove tags / Set customer group. Can be changed while a message is set. |
| **Configuration column** | Varies by action type — see below. |

### Configuration column per action type

- **Email / Viber / SMS / Web Push** (`requiresMessageTemplate`):
  - **No message set** → **Set message** button. Opens the Email template picker or the channel's message editor.
  - **Message saved** → a card with the channel icon, internal title and **Edit** / **Delete** links. Delete removes the step's own message (toast *"Template deleted successfully."*), never the template in the saved-templates library.
- **Set tags / Remove tags**: a customer-tag picker.
- **Set customer group**: a customer-group picker. A group is required (since 30.11.2026): saving the campaign without one shows *"Field is required"* under the picker.

### Credit / channel-limit banner

A red banner shows below the row when the action type's last save returned a credit / limit error:

| Action type | Banner title |
|-------------|--------------|
| `viber_message` | *"You have reached your Viber limit"* |
| `sms_nth_message` | *"You have reached your SMS limit"* |
| `email` | *"You have reached your email sending limit"* |
| `web_push` | *"You have reached your web push limit"* |

Carries a **Purchase credits** button to the channels page; for Viber it opens the plan-feature purchase modal instead.

### Save step validators

Clicking **Save step** runs: *"Please select an action type."* / *"Please specify the time interval."* (interval mode) / *"Please select a message template."* (message channels) / *"Please select tags."* / *"Please select a customer group."* (Set customer group).

On pass the card collapses and **Next action** appears below.

### Edit / delete affordances + "Next action" skeleton

- **Edit step overlay**: dark backdrop with **Edit step** button on hover/tap. For steps with downstream steps, confirm reads *"Are you sure you want to edit the step? If you change the action type, or delete the step, the next steps will be deleted!"*.
- **Delete step**: trash icon → confirm *"Remove step?"*.
- **"Next action"**: *"Action step"* or *"Condition"* (only after an action step — see [[campaigns-edit-step-3-conditions]]). Hidden while any block is being edited.

### Switching channel on a step with a message

When the merchant switches **Action type** between Email / SMS / Viber / Web Push, the editor keeps the previous channel's message, so switching back before saving a new one restores it. The new channel starts with no message. Once the new channel's message is saved, it replaces the old one on the server and the kept copies are dropped: switching back then starts a fresh message. The kept copies do not survive a page reload.

### Dynamic-tags toggle

Automated campaigns whose segment uses *Segment triggered products* can toggle **Dynamic generated tags from segment condition**, so templates can show the segment-matched products (e.g. the abandoned-cart product). Hidden, and saved off, when the segment has no such condition — see [[campaigns-edit-validation-rules]].

## Business rules

- **One message per step.** Switching channel and saving the new channel's message replaces the old message; the step sends on the channel it shows.
- **Max action steps cap** — Regular: **1**, Automated: **5**. See [[campaigns-edit-validation-rules]].
- **Deleting a step cascade-deletes downstream steps.** Confirm dialog warns explicitly.
- **The channel credit check runs on every save, Save draft included** — see [[campaigns-edit-validation-rules]].
- **A template picked from the [[marketing-campaigns-message-template|saved templates library]] is copied into the step on save**; a step that already has its own copy keeps its customised content. See [[campaigns-edit-validation-rules]].

## Related

- [[marketing-campaigns-edit]] — hub.
- [[marketing-campaigns-message-template]] — Email template picker + Unlayer designer.
- [[marketing-channels]] — where merchants configure channels so they appear in the dropdown here.
- [[customer-group]] — entity referenced by the `set_customer_group` action.

## Open questions

No outstanding questions.
