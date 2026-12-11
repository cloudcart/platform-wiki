---
type: feature
nav_path: "Marketing → Channels → Channels setup → Plan caps & credits"
route_name: campaigns-channels
route_path: /admin/marketing/campaigns/channels
aliases: ["Channel plan caps", "Channel send quota", "Usage alert", "Buy more credits", "Self-credentials", "Viber self-credentials", "Кредити канал", "Лимит канал"]
tags: [marketing, channels, plan-caps, credits, usage, self-credentials]
plan_gates: ["campaign.channel.email", "campaign.channel.sms_msghub_message", "campaign.channel.sms_nth_message", "campaign.channel.web_push", "viber_messages"]
created: 2026-06-10
updated: 2026-12-11
source_count: 4
---

> Part of [[marketing-channels]]. See the hub for related aspects (catalog, lifecycle, suspension, pre-flight, UI surfaces).

# Channels — plan caps, usage alerts & self-credentials

## Purpose

How a channel's send volume is metered against the merchant's plan, when the 80% usage-alert notification fires, what the merchant sees when a cap is reached, the Buy-more-credits flow that lets the merchant raise the cap, and the Viber-only **self-credentials** override (enabled only for specific stores) that bypasses CloudCart's metering entirely. This is the layer that turns "this channel is active" into "this channel is allowed to send the next message".

## Where to find it

Sidebar → **Marketing** → **Channels** → **Channels setup**. Each card shows:

- **Usage** button (every channel) → opens the [[marketing-channels-usage]] modal with the live counter vs cap.
- **Restrictions band** (yellow info-box) that appears only when the plan cap is exhausted or self-credentials are not configured.
- **Buy more** button on the Restrictions band → opens the [[plan-features]] PlanFeature purchase modal scoped to this channel's `plan_feature_key`.
- For Viber: the Settings modal exposes the **self-credentials** toggle ([[marketing-channels-viber]]).

## What the merchant can do here

- See the cumulative send count vs plan cap per channel.
- Receive an Admin Notification once sends reach 80% of the cap.
- Purchase additional credits (feature pack) to raise the cap.
- For Viber, on stores CloudCart has enabled for it, switch to their own InfoBip credentials to bypass CloudCart's cap entirely.

## Settings & fields

### Per-channel plan-feature keys

Every channel has the plan-feature key documented in [[marketing-channels-cross-catalog]]. The plan defines two layered allowances per key:

- A **one-time allowance** (the plan value of `<key>`, plus active feature packs for it) — e.g., emails included with the plan tier.
- A **subscription allowance** (the value of `<key>_subscription`, plus active packs for it).

**Effective cap** = one-time + subscription. Neither allowance is a monthly quota: nothing restarts at the start of a month. The send counter is cumulative (it never resets) and is metered against this combined cap; a pack adds its amount to the cap while it is active.

### Usage-alert threshold

Once usage is at or above `USAGE_ALERT_PERCENTAGE = 80`%, the **Usage alert notification** is evaluated before each dispatch (not when the channel sends on own credentials). The alert surfaces:

- In the [[settings-admin-notifications|Admin Notifications]] panel.
- Via the `campaign.channel.usage.{mapping}` notification group (configurable per channel under [[settings-admin-notifications]]).

It is one alert per channel, updated in place; the owner is emailed about it at most once per 24 hours. See [[channels-usage-alerts]].

### "Cap reached" merchant state

When the cap is reached and the merchant doesn't have self-credentials enabled (Viber only), the channel's `banned_reason` flips to the **feature-limit-reached** message. The Restrictions band on the card surfaces:

*"You have reached your channel limit. Your plan limit is {limit}. You need to purchase more to continue the use of this channel."*

With a **Buy more** button that opens the `PlanFeature` purchase modal scoped to this channel's `plan_feature_key`. At the cap, sends stop:

- **Email** — each campaign step is dropped with an admin alert (*"You have reached:feature limit. Your limit is:limit."* plus *"Purchase more credits"*) and no log row; the channel stays on and the campaign keeps showing as running.
- **SMS, Viber, Web Push** — the channel is also switched OFF with an important alert (*"… Campaign channel:channel is deactivated."*); later steps drop silently.

Steps are dropped, not paused. The counter never resets, so only raising the cap (upgrade or feature pack) restores sending — and buying credits does **not** re-activate a deactivated channel; the merchant must switch it back on (see [[marketing-channels-cross-lifecycle]]).

## Business rules

### Self-credentials override (Viber only)

For **Viber**, and only on specific stores CloudCart has enabled (not generally available), the merchant can supply their own InfoBip Viber Business Messages credentials (username, password, scenario key) instead of using CloudCart's shared pool. When `self_credentials_active = true`:

- Sends use the merchant's InfoBip contract → the merchant is **billed directly by InfoBip**, not by CloudCart.
- The CloudCart plan-cap for Viber **doesn't apply** — sends are unlimited (from CloudCart's perspective).
- The Viber Business sender ID is the **merchant's own**, not "CloudCart".

This requires the merchant to have a paid InfoBip account with a registered Viber Business sender — see [[marketing-channels-viber]] for the activation flow.

**SMS NTH and SMS MsgHub do not currently expose merchant-supplied credentials in the UI.** Email uses a CloudCart-managed Elastic Email sub-account per store (not a merchant-supplied API key), so there is no Email self-credentials path either — only Viber.

### Feature-pack purchase flow

Clicking **Buy more** on the Restrictions band opens the same [[plan-features|PlanFeature]] modal CloudCart uses across the admin for upsell purchases. The modal is scoped to the channel's `plan_feature_key` — only feature packs that increase THIS channel's cap are shown. The purchase takes effect immediately on confirmation: the cap rises, but a channel switched OFF at the cap stays off until the merchant re-activates it.

### The counter is cumulative and never resets

Each channel's send counter is cumulative; renewing the subscription does **not** reset it, and neither does a new month. The cap is the one-time allowance plus the subscription allowance, so headroom grows only when one of them is raised.

## Related

- [[marketing-channels]] — hub.
- [[marketing-channels-cross-catalog]] — the plan-feature key column tells you which key to look at per channel.
- [[marketing-channels-usage]] — the Usage modal that shows the live counter.
- [[marketing-channels-viber]] — the Viber self-credentials activation flow.
- [[plan-features]] — the PlanFeature purchase modal opened by Buy more.
- [[plan-gates]] — the feature-key registry used by the platform code.
- [[settings-admin-notifications]] — where the 80% usage alert appears.
- [[merchant-subscription-lifecycle]] — subscription renewals (they do not reset the send counter).

## Open questions

None.
