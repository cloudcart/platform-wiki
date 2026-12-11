---
type: feature
nav_path: "Marketing → Channels → Channels setup → Email → Configuration wizard"
route_name: campaigns-channels
route_path: /admin/marketing/campaigns/channels
aliases: ["Email setup wizard", "Email configuration modal", "Email channel 4-step setup", "Profile step", "Domain step", "Sender email step", "Edit Profile", "Edit Domain", "Edit Email"]
tags: [marketing, channels, email, setup, wizard, elastic-email]
plan_gates: ["campaign.channel.email"]
created: 2026-06-10
updated: 2026-12-11
source_count: 5
---

> Part of [[marketing-channels-email]]. See the hub for the other aspects (DNS records, Elastic Email sub-account, webhook feedback, send pipeline, suspend thresholds, settings pane).

# Email channel — Setup wizard

## Purpose

The **Configuration** modal is the merchant's onboarding flow for the Email channel: a **4-step wizard** plus a "completed" review pane. Steps cannot be skipped, only completed in order.

## Where to find it

Sidebar → **Marketing** → **Channels** → **Channels setup** → click the **Email** channel card → **Configuration** (cog icon) in the Actions band. Title — *"Email configuration"*.

Footer button label is dynamic: *"Save"* on profile/domain/email steps, *"Verify"* on the verify step, hidden on the completed step. The cancel button reads *"Cancel"* on all live steps and *"Close"* on completed.

## What the merchant can do here

### Step 1 — Profile (`MarketingChannelsEmailConfigurationStep1`)

Card title *"Profile information"*; help text *"Please fill out the information below. We need this information to set up your marketing email account."* All fields required except Company.

Fields: **Name**, **Last name**, **Country** (searchable dropdown), **State**, **City**, **Zip code**, **Address**, **Phone** (country-code aware), **Company** (optional). Name, last name and phone are prefilled from the owner's account. Endpoint: `POST /email/configuration/profile`.

### Step 2 — Domain (`MarketingChannelsEmailConfigurationStep2`)

Card title *"Domain selection"*; help text *"You can select one of all the domains that have been added in the Settings > Domains section."* One field:

- **Domain** — a dropdown of every host attached to the store in [[settings-domains]], prefilled with the store's current host; it cannot be cleared or typed free-form, so a new sender domain is first added there.

Endpoint: `POST /email/configuration/domain`. Selecting the domain registers it with Elastic Email and (on Cloudflare-managed zones) auto-creates the tracking CNAME — see [[email-channel-dns-records]]. CloudCart runs no check of its own on the choice: when Elastic Email rejects the domain (for example *"This domain is associated with another Sub-Account"*), its message shows under the **Domain** field. The list includes the store's `*.cloudcart.net` address, which can't pass Verify because the store can't add DNS records for it.

### Step 3 — Verify (`MarketingChannelsEmailConfigurationStep3`)

Title — *Verification for domain "{domain}"* with help text *"You will need to add the following DNS records to your domain to send emails"*. Four DNS-record cards: *"SPF Record"*, *"Tracking CNAME"*, *"DKIM Record"*, *"DMARC Record"*, each with a copy icon (toast *"Copied to clipboard"*) and a "Status" badge. Below them, **Change Domain** returns to Step 2 without losing the entered profile.

Endpoint: `GET /email/configuration/verify-domain` (+ `/verify-domain/info`). The full record table and per-method verification calls live on [[email-channel-dns-records]].

The footer **Verify** runs all four checks; all must pass (none is warn-only). Success: toast *"Verified successfully"*, then Step 4. A failed check leaves the modal on Verify, and that card shows the badge *"Not verified"* and a *"Verification status"* row with Elastic Email's own wording. Only the overall verified flag is stored, and the checks never re-run after passing, so DNS that breaks later goes unnoticed.

### Step 4 — Send email (`MarketingChannelsEmailConfigurationStep4`)

Card title *"Send email"*; help text *"This is the email address from which marketing emails will be sent to your customers."* One field:

- **Email address** — the merchant types only the **mailbox local part** (e.g., `marketing`); the domain shows as a fixed suffix (e.g., `@example.com`). The field is required; the address is built as `{prefix}@{domain}`.

Endpoint: `POST /email/configuration/email`. The save asks Elastic Email to make the address the sub-account's default sender, then marks the channel **configured and active** at once: the Email channel is the only channel that setup turns ON automatically.

This address is the **From** of every campaign mail and of the subscriber confirmation, with the store's name (Settings → General, [[settings-general-store-details]]) as the display name; **Reply-To** is the same address. There is no separate sender-name or Reply-To field.

CloudCart does not receive or read replies, and it does not check that a mailbox exists for the address. Replies are delivered by the domain's own mail service (the domain's MX records, which are not among the four channel records) like any other mail to that address, so a mailbox or forward for it at the domain's mail provider is what receives them.

When Elastic Email refuses the address as default sender, its message shows under **Email address** (for example *"Domain without valid SPF or not associated with this Account cannot be set as default."*) and nothing is saved.

### Completed step (`MarketingChannelsEmailConfigurationPreview`)

After Step 4 succeeds the modal shows a review pane titled *"Verified domain '{domain}'"* (Save hidden, Cancel becomes *"Close"*), with three cards, each with a **pencil** icon: the **sender** (pencil → Step 4, *Edit Email*), the **profile** fields (pencil → Step 1, *Edit Profile*) and the **domain** shown as `{domain} ({sender})` (pencil → Step 2, *Edit Domain*).

## Settings & fields

The step shown is the first one not yet saved (profile, domain, verify, email), read from the server with `GET /email/configuration` each time the modal opens; the endpoint table is on [[marketing-channels-email]].

## Business rules

### Profile save goes to Elastic Email

Each required field is checked first (the phone as a valid international number, the country against Elastic Email's country list), and the message shows on that field. The profile is then sent to Elastic Email; a refusal there shows its message under **Name**.

### Changing the domain or the sender (current admin)

**Edit Domain** saves the new domain and registers it on the Elastic Email sub-account. On a verified, configured channel the modal then returns to the completed pane: verification is **not** re-run, the Verify step is not shown again, and campaigns keep going out from the existing sender on the old domain (the Domain card shows the new domain beside the old sender). The old domain stays registered on the sub-account — see [[email-channel-elastic-email-account]].

**Edit Email** builds the sender as `{prefix}@{the domain now saved}` and asks Elastic Email to make it the default sender; nothing else is wiped. After a domain change this is the step that moves sending to the new domain, and Elastic Email may refuse it (message under **Email address**, see Step 4).

Once the channel is verified the modal never shows Step 3 again, so a DNS record corrected later needs no Verify click: the checks are not re-run ([[email-channel-dns-changes]]).

### Campaigns need the finished setup

Campaigns send only when the channel is active, configured and installed, so normally an unverified domain cannot send campaigns.

## Related

- [[marketing-channels-email]] — hub.
- [[email-channel-dns-records]] — what Step 3 verifies + the four DNS records.
- [[email-channel-elastic-email-account]] — Step 1 provisions the sub-account; Reset configuration wipes the settings written by this wizard.
- [[email-channel-settings-pane]] — the **Settings - Email** modal (separate from this wizard).
- [[settings-domains]] — sender domains are picked from this list in Step 2.
- [[marketing-channels]] — multi-channel framework.

## Open questions

None.
