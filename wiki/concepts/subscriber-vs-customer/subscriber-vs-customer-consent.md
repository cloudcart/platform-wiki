---
type: concept
nav_path: "Concept → Subscriber vs Customer → Consent gate"
aliases: ["Two-layer marketing consent", "Customer marketing flag", "Per-channel marketing flag", "Second marketing rule", "GDPR marketing switch", "Marketing-flag propagation", "Accepts marketing", "Приема маркетинг", "Does the checkout marketing box subscribe", "Repeat order marketing consent"]
tags: [customers, subscribers, marketing, consent, gdpr, concepts]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 4
---

> Part of [[subscriber-vs-customer]]. See the hub for the other aspects (records, channels, linkage, privacy, plan limits, admin surfaces).

# Subscriber vs Customer — the two-layer consent gate

## Definition

Marketing consent lives in two places:

1. **Customer-level `marketing`** — one yes/no on the Customer record (the **Marketing** toggle on the row of the [[customers]] list).
2. **SubscriberChannel-level `marketing`** — one yes/no per channel row of the Subscriber (Email, Phone, Web Push, Messenger), shown as *Accepts marketing* on the subscriber's Channels card.

**A campaign send reads only the channel rows.** A channel receives a campaign when its row has `marketing = yes`, `unsubscribed = no`, `bounced = no` and, for Email while the Email channel's *send to unconfirmed* setting is off, `verified = yes` ([[subscriber-deliverability]]). The Customer-level flag reaches a send through the **cascade**: every change of it is copied to the channel rows of the subscribers linked to that customer.

## Scope

Covered:

- The two flags and how the Customer flag reaches the channels.
- What sets each flag, including the checkout's marketing box and the GDPR app's marketing policy.
- The **GDPR marketing** switch in the Subscribers settings.
- Marketing sends vs transactional sends.

Not covered:

- Per-channel deliverability flags beyond `marketing` — see [[subscriber-vs-customer-channels]].
- Unsubscribe / GDPR deletion — see [[subscriber-vs-customer-privacy]].
- Which actions create which record — see [[subscriber-vs-customer-records]].

## Contrasts

- **Customer flag vs channel flag** — the Customer flag is a person-level record of consent; the channel flags are what a campaign checks. Changing the Customer flag rewrites every linked channel's flag; changing one channel's flag leaves the Customer flag and the other channels alone.
- **Marketing send vs transactional send** — consent gates **marketing** sends (campaigns). Order confirmations, password resets and the back-in-stock alerts a customer asked for are not gated by these flags. A provider-level suppression of an address is a separate matter ([[subscriber-vs-customer-privacy]]).

## Where it applies

### The cascade from the Customer flag to the channels

Whenever a customer's `marketing` flag changes, from any source, a background task (within a few minutes) sets `marketing` on **every channel row of every Subscriber linked to that customer** to the same value. It works **both ways**: an opt-in turns every linked channel on, an opt-out turns every one off. It does not touch `unsubscribed`, `verified` or `bounced`, so a channel the person unsubscribed from stays unreachable. The task then re-evaluates segments and writes a marketing-change entry to the subscriber's log.

### What sets the Customer-level flag

- The merchant's per-row **Marketing** toggle on the [[customers]] list ([[customers-flags]]), or a JSON-API write. The customer details page and the list's bulk actions have no marketing control.
- The storefront's consent boxes (below).
- A bulk *Accept marketing* / *Not accept marketing* on [[marketing-subscribers]]: it sets the chosen channels **and** the linked customers' flag.
- An unsubscribe from a campaign, once none of the subscriber's channels still accepts marketing: the linked customers' flag goes to `no`.

### The checkout's marketing box

- **Without the GDPR app** (or with it switched off), the *"I accept marketing"* box of the Cart and checkout settings ([[settings-cart-marketing-consent]]): ticked, it sets the order's customer to `marketing = yes`, which cascades to the linked channels. Unticked, it changes nothing: earlier consent stays. The CloudCart Pay express buttons apply the same box. When the merchant hides the box, a guest who enters an e-mail at checkout is set to `marketing = no`.
- **With the GDPR app on** and a marketing policy chosen in it ([[apps-gdpr-overview]]): accepting that policy on a storefront form (checkout, registration, subscribe form, contact form) logs the acceptance and sets the customer to `marketing = yes`, with the cascade. Leaving it unticked changes nothing.

Each order therefore re-applies only a ticked box. A repeat order without the tick leaves both the Customer flag and the channel flags as they were.

### The GDPR marketing switch

[[subscribers-settings]] has a switch *"GDPR marketing"* with the help text *"If a subscriber has accepted marketing and has not marked it when ordering (if it is not mandatory) to be marked as Does not accept marketing"* (key `second_marketing`, off by default). It applies to the marketing notice a checkout form raises for the order's customer: with it on, a "does not accept" notice is copied to the linked channels; with it off, only a "yes" notice is. Neither the checkout's marketing box nor the GDPR marketing policy raises a "does not accept" notice when left unticked (an unticked box is not sent with the order), and a change saved to the Customer flag itself is copied to the channels whatever the switch says.

### What sets a channel's flag directly

- Its creation path ([[subscriber-vs-customer-channels]]): a subscribe form, contact form or back-in-stock form gives `yes` only with marketing consent given in that form; an order, registration or new address gives the customer's consent (on a store with a GDPR marketing policy, whether the customer accepted it; otherwise the Customer flag).
- An explicit opt-in on that channel again (`yes`, and it clears `unsubscribed`). A customer's sign-in counts as one: on a store with a GDPR marketing policy only when the customer accepted it, on a store without one at every sign-in.
- The merchant's toggle on the subscriber's Channels card, or a bulk toggle.
- An unsubscribe from a campaign (`marketing = no`, `unsubscribed = yes`).
- A [[subscribers-import|CSV import]] row, which overwrites it with the file's value.

A passive re-identification of a person already on file (a new order or visit) keeps an existing channel's flag.

## Related

- [[subscriber-vs-customer]] — hub.
- [[subscriber-vs-customer-channels]] — the per-channel deliverability flags this gate sits on top of.
- [[subscriber-vs-customer-privacy]] — unsubscribe and GDPR semantics that interact with the gate.
- [[subscriber-vs-customer-records]] — how the checkout consent box maps to the initial flag values.
- [[marketing-subscribers]] — Subscribers list; [[subscribers-settings]] holds the **GDPR marketing** switch.
- [[customers-flags]] — the Customer-side Marketing toggle on the list.
- [[marketing-campaigns]] — broadcasts; subject to the gate.

## Open Questions

None.
