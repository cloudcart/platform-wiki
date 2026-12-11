---
type: feature
nav_path: "Marketing → Channels → Channels setup → Email"
route_name: campaigns-channels
route_path: /admin/marketing/campaigns/channels
aliases: ["Email channel", "Email setup", "Elastic Email", "Email marketing channel", "Имейл канал", "Настройка на имейл"]
tags: [marketing, channels, email, elastic-email, dkim, spf]
plan_gates: ["campaign.channel.email"]
created: 2026-05-23
updated: 2026-12-11
source_count: 12
---

# Email channel

## Purpose

The **Email channel** is the merchant's main outbound bulk-email delivery pipe — used for newsletters, promotional campaigns, drip sequences, and any other marketing message sent via [[marketing-campaigns|Campaigns]]. The automatic abandoned-cart reminder does not go through it ([[abandoned-cart-channels]]). Behind the scenes, CloudCart connects to **Elastic Email** and creates a dedicated **sub-account** per store, isolating each merchant's sender reputation, bounce list, and statistics.

Only campaign mails and the subscriber confirmation mail (not the customer account's *Email confirmation*) use this channel. They go From the sender address set in the wizard's last step, with the store's name as display name and the same address as Reply-To; neither has a field of its own ([[email-channel-setup-wizard]]). Order and system notifications ([[marketing-omnichannel-mails-list|Email notifications]]) go through the platform's notification mailer: the store's [[apps-smtp|SMTP app]] when active and fully set up, otherwise CloudCart's shared sending account (From noreply@cloudcart.com with the store's name, Reply-To the store's email) — [[notification-delivery-email-accounts]]. No setting routes them here, so a broken Email channel does not stop order notifications.

To send campaigns, the merchant completes a **four-step setup**: profile, domain, DNS verification (SPF / DKIM / Tracking CNAME / DMARC), then sender mailbox. The channel cannot be activated for campaign use until all four steps are green — see [[email-channel-setup-wizard]] for the full wizard and [[email-channel-dns-records]] for the four DNS records.

## Where to find it

Sidebar → **Marketing** → **Channels** → **Channels setup** (route `campaigns-channels`, `/admin/marketing/campaigns/channels`) → click the **Email** channel card → **Configuration** (Actions band) opens the email setup as a modal over the channels page. There is no separate address per step: the modal advances internally through `profile` → `domain` → `verify` → `email`. Once installed, the card carries a second badge, *"Not configured"* until Step 4 is saved, then *"Configured"*.

**Saved email templates** live on `campaigns-email-saved-templates` (`/admin/marketing/campaigns/configuration/channel/email/saved`), which redirects to `campaigns-channels` until the email channel is configured (Step 4 saved): saved templates belong to the configured channel.

## Sub-pages (in this cluster)

- [[email-channel-setup-wizard]] — the 4-step Configuration modal (Profile / Domain / Verify / Sender email) + Completed review pane + Edit Profile / Edit Domain / Edit Email re-entry.
- [[email-channel-dns-records]] — the four required DNS records (SPF / Tracking CNAME / DKIM / DMARC); auto-CNAME on Cloudflare-managed zones; the verify flow and the webhook registered after it.
- [[email-channel-dns-changes]] — merging with an existing SPF / DMARC, when Verify sees a new record, records removed or DNS moved after verification.
- [[email-channel-elastic-email-account]] — CloudCart-owned master account + per-store sub-account model; `{service-name}@cloudcart.net` convention; credentials persistence + audit; **Reset configuration** flow (with preserved settings).
- [[email-channel-reconnect]] — a rejected Elastic Email key: campaigns stop silently; the **Reconnect** repair.
- [[email-channel-webhook-feedback]] — the delivery-status webhook; status mapping; per-event subscriber-side effects; what an Unsubscribed event does not undo.
- [[email-channel-send-pipeline]] — per-recipient send job; subscriber pre-flight checks; variable substitution + UTM injection; the two Email-only merge tags; demo / test sends; saved vs predefined templates; template validation.
- [[email-channel-suspend-thresholds]] — the spam, bounce and open-rate thresholds; reputation ≥ 99 exemption; suspend recovery (no self-service unsuspend).
- [[email-channel-settings-pane]] — the **Settings - Email** modal + the single `unconfirmed_send` switch (default OFF); the per-recipient *"No message will be sent to this email because it has not been verified."* log when OFF.

## What the merchant can do here

- **Configure** the Email channel via the 4-step wizard — see [[email-channel-setup-wizard]].
- **Edit Profile / Edit Domain / Edit Email** to change any step after completion. Changing the domain neither re-runs verification nor changes the sender — see [[email-channel-setup-wizard]].
- **Reconnect**, or the **Reset** wipe — offered on the card when Elastic Email rejects the key — see [[email-channel-reconnect]].
- Toggle **Sending emails to unverified subscribers** (`unconfirmed_send`) — see [[email-channel-settings-pane]].
- View **Reputation** — live spam, bounce, open, click and reputation percentages from Elastic Email; the auto-suspend thresholds are on [[email-channel-suspend-thresholds]].
- Manage **Saved templates** — merchant-curated reusable HTML email layouts. See [[email-channel-send-pipeline]].
- View **Logs** — per-message delivery history with full content preview (iframe). Status values are written by the feedback webhook — see [[email-channel-webhook-feedback]].

## Settings & fields

### Wizard step endpoints (base `/admin/api/core/marketing/campaigns/channels`)

| Step | Step key | Endpoint | Aspect page |
|---|---|---|---|
| Profile | `profile` | `POST /email/configuration/profile` | [[email-channel-setup-wizard]] |
| Domain | `domain` | `POST /email/configuration/domain` | [[email-channel-setup-wizard]] |
| Verify | `verify` | `GET /email/configuration/verify-domain` (+ `/verify-domain/info`) | [[email-channel-dns-records]] |
| Sender email | `email` | `POST /email/configuration/email` | [[email-channel-setup-wizard]] |
| (state load) | — | `GET /email/configuration` | [[email-channel-setup-wizard]] |

### Per-channel setting

`unconfirmed_send` (default off) — [[email-channel-settings-pane]].

## Business rules

What every merchant must know at this level (detail on each aspect page):

- **CloudCart owns the Elastic Email account; per-store sub-accounts.** The merchant doesn't bring their own Elastic Email contract — CloudCart pays Elastic Email centrally and bills the merchant via the plan-cap `campaign.channel.email`. See [[email-channel-elastic-email-account]].
- **The sender domain is the merchant's, not CloudCart's.** The domain is picked from [[settings-domains]]; the store's `*.cloudcart.net` address can't pass verification. See [[email-channel-dns-records]].
- **Auto-suspend triggers.** Spam, bounce and open-rate thresholds run against each reputation pull and suspend the channel with the matching reason. See [[email-channel-suspend-thresholds]] and [[marketing-channels#The four auto-suspend triggers]].
- **No merchant-self-service unsuspend.** After an auto-suspend, the merchant fixes their list / content and contacts support to clear `suspended_by` or set `manual_allowed_suspended` — see [[email-channel-suspend-thresholds]].
- **Step 4 completion also activates the channel.** Saving the sender mailbox marks the channel configured and active at once. Campaigns send only when the channel is active, configured and installed, so normally an unverified domain cannot send them. See [[email-channel-setup-wizard]].
- **Test sends bypass the store's own account.** Demo sends go through CloudCart's shared notification account, don't count against the plan-cap, don't increment statistics, and don't appear in the campaign log — see [[email-channel-send-pipeline]].
- **The provider keeps its own unsubscribed and bounced statuses.** Elastic Email refuses campaign email to an address it holds as Unsubscribed, Invalid or Complaint in the store's account, whatever the store's flags say — see [[notification-delivery-provider-suppression]].

## Related

- [[marketing-channels]] — parent hub (multi-channel framework + auto-suspend triggers).
- [[marketing-campaigns]] — campaigns use this channel as the most common delivery medium.
- [[marketing-omnichannel-mails-list]] — notifications; they do not use this channel.
- [[apps-smtp]] — notifications via the store's own SMTP server instead of CloudCart's shared account.
- [[apps-mailchimp]] — sync subscribers to a Mailchimp list (different system; doesn't use this channel).
- [[settings-domains]] — sender domains must be defined here first.
- [[settings-hooks]] — `subscriber.*` events fire on email-driven subscribe/unsubscribe state changes.
- [[marketing-subscribers]] — subscribers with their per-channel `SubscriberChannel` rows, including the Email channel's `verified` / `bounced` / `unsubscribed` flags that gate sending.
- [[marketing-campaigns-policy]] — anti-spam policy.
- [[notification-delivery-email-accounts]] — which sending account carries which email.
- [[notification-delivery-provider-suppression]] — the provider's recipient statuses.
- [[channel]] — Channel entity reference.

## Open questions

No outstanding questions.
