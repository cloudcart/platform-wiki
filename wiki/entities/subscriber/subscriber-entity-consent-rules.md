---
type: entity
nav_path: "Entity → Subscriber → Consent rules"
aliases: ["Subscriber consent rules", "Two-layer consent", "Marketing consent gate", "Per-channel consent", "Second marketing rule", "GDPR marketing switch", "Customer marketing cascade"]
tags: [entity, marketing, subscribers, consent, gdpr, compliance]
plan_gates: ["subscribers"]
created: 2026-06-10
updated: 2026-12-11
source_count: 3
---

> Part of [[subscriber]]. See the hub for the other aspects (attributes, channels, lifecycle, relationships, API + plan).

# Subscriber — Consent rules

## Identity

How marketing consent is captured, stored, and **enforced at send time** for a [[subscriber|Subscriber]]. Consent is held on two levels: a Customer-level marketing flag (when the Subscriber is linked to a [[customer|Customer]]) and a per-channel marketing flag on each [[subscriber-entity-channels|SubscriberChannel]] row. **A campaign send checks the channel rows**; the Customer flag reaches them because every change of it is copied to the linked channels. The full mechanism is on [[subscriber-vs-customer-consent]].

## Aliases

- **Two-layer consent** — the Customer flag and the per-channel flags.
- **Per-channel consent independence** — Email opt-in does NOT mean SMS opt-in.
- **Customer → Subscriber cascade** — a Customer flag change is copied to every linked channel, in both directions.
- **GDPR marketing switch** — the `second_marketing` setting in the Subscribers settings.

## Key Attributes

### What a campaign checks

A channel receives a campaign when its row has:

- `marketing = yes`
- `unsubscribed = no`
- `bounced = no`
- for Email, `verified = yes`, unless the Email channel is set to send to unconfirmed addresses.

Bounced and unsubscribed recipients are dropped **silently** — no error to the merchant per send. The Customer-level flag is not read at send time; it acts through the cascade below.

### Per-channel state is independent

A Subscriber CAN be opted-in on Email and opted-out on SMS at the same time (or vice versa). Each SubscriberChannel row has its own `marketing`, `verified`, `unsubscribed`, `bounced`. Clicking "Unsubscribe" in a campaign e-mail flips the Email channel only; the Phone channel keeps its flags. To suppress a person from all marketing, the merchant either:

- Flips every per-channel `marketing` to `no`, OR
- Flips the linked Customer's `marketing` to `no` (cascades — see below), OR
- Deletes the Subscriber row (cascades all channels — see [[subscriber-entity-lifecycle]]).

### Orders and registrations create a Subscriber

The platform creates (or updates) a Subscriber when a Customer registers, adds an address or places an order. The new channel rows take the customer's consent: on a store with a GDPR marketing policy, whether the customer accepted that policy; otherwise the Customer's `marketing` flag. An existing channel keeps its own flag.

The store's marketing policy is the GDPR policy marked with the **Marketing** toggle in the policy editor ([[apps-gdpr-policy-editor]]); it counts only while the GDPR app is installed and active. Whether ticking it is required on a given form is set per form ([[apps-gdpr-acceptance]]).

A **guest order** follows the same rule: the e-mail entered at checkout creates a guest Customer record, so a ticked marketing policy (or, without the GDPR app, the ticked marketing box) sets that guest Customer's flag and switches its channels on ([[subscriber-vs-customer-records]]).

### Customer marketing flag → channel cascade

When a linked Customer's `marketing` changes, in either direction, a background task sets `marketing` on every channel of every Subscriber linked to that customer to the same value. `unsubscribed`, `verified` and `bounced` are not touched, so an unsubscribed channel stays unreachable after an opt-in.

### Checkout consent on repeat orders

The checkout's marketing box, and the GDPR app's marketing policy at checkout, act only when ticked: they set the customer to `yes`, which cascades. An order placed without the tick changes neither the Customer flag nor the channel flags. The **GDPR marketing** switch in [[subscribers-settings]] applies only to a "does not accept" notice raised by a checkout form, which an unticked box does not raise; a change saved to the Customer flag is copied to the channels whatever the switch says.

### Email verification gates sends

When a Subscriber's Email channel has `verified = no`, most campaigns refuse to send — even if every consent flag is `yes`. Verification is a separate gate from consent. See [[subscriber-entity-channels]] for the three verification paths (verification email, "Mark all as verified" on import, manual toggle).

### Webhook receivers must respect the same gate

External CRM / ESP integrations syncing via `subscriber.created` / `subscriber.updated` ([[settings-hooks]]) receive the full per-channel marketing state. Receivers apply consent themselves when re-sending: the per-channel `marketing`, `unsubscribed` and `bounced` flags are what CloudCart's own campaigns check. Third-party sends are the merchant's responsibility.

## Where it appears

- [[marketing-campaigns]] — every campaign send applies the channel check before queueing.
- [[marketing-campaigns-subscribers]] — per-campaign delivery report shows the gating outcome (delivered / suppressed / bounced / unsubscribed).
- [[subscribers-settings]] — the GDPR marketing switch.
- [[checkout-flow]] — where the marketing-consent checkbox at checkout sets the order's customer to accept marketing.
- [[abandoned-cart-recovery]] — the abandoned-cart email's own consent check.

## Related

- [[subscriber]] — hub.
- [[subscriber-entity-channels]] — per-channel state (the second layer).
- [[subscriber-entity-attributes]] — the Subscriber's own fields.
- [[subscriber-entity-relationships]] — multi-Customer linkage.
- [[subscriber-entity-lifecycle]] — record lifecycle and deletion.
- [[subscriber-vs-customer]] — the canonical Customer-vs-Subscriber distinction.
- [[notification-delivery]] — the platform-wide consent / deliverability check applied at send time.
- [[checkout-flow]] — checkout consent capture.
- [[subscriber-vs-customer-consent]] — the consent mechanism in full.
- [[apps-gdpr-overview]] — the GDPR app's marketing policy.

## Open Questions

None.
