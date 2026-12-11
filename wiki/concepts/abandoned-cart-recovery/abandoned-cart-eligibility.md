---
type: concept
nav_path: "Concept → Abandoned cart recovery → Eligibility & consent"
aliases: ["Abandoned cart eligibility", "Seven-check filter", "Recovery eligibility", "Two-layer marketing consent", "whereAbandoned scope", "Identified subscriber check"]
tags: [orders, cart, abandoned, recovery, eligibility, consent, concepts]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 5
---

> Part of [[abandoned-cart-recovery]]. See the hub for the other aspects (threshold, restore link, channels, bulk send, attribution, plan quota).

# Abandoned cart — eligibility & consent gate

## Definition

Even when a cart has crossed the abandonment threshold (see [[abandoned-cart-threshold]]), the platform applies a **seven-check eligibility filter**, plus a **consent check on subscriber-only carts**, before any restore link is actually dispatched. Both the automated sweep AND the manual bulk **Send restore link** action on [[orders-abandoned]] run through the same filter. A cart that fails any check is skipped (auto-sweep) or silently deleted from the list (bulk action — see [[abandoned-cart-bulk-send]] for the per-path failure handling).

## Scope

Covered:

- The seven runtime eligibility checks the platform applies to every cart pre-send.
- The consent check, made only for carts with no customer record.
- The identified-subscriber-before-cart-update rule (cross-customer-leak guard).
- The `unconfirmed_send` interaction for subscriber-only recipients.
- Silent-failure semantics — why merchants don't see per-cart error messages.

Not covered here:

- The threshold and sweep cadence — see [[abandoned-cart-threshold]].
- The restore-link URL and click handler — see [[abandoned-cart-restore-link]].
- Bulk-send vs auto-sweep failure paths — see [[abandoned-cart-bulk-send]].

## Contrasts

- **Eligibility filter vs marketing consent** — the seven-check filter is a *plumbing* check (does this cart have an identifiable recipient with a non-expired token?). The consent check is a *permission* check, made only for a cart with no customer record: does the subscriber's Email channel accept marketing?
- **Anonymous guest vs identified subscriber** — only carts with a customer record (`user_id`: signed in, or a guest who entered an email at checkout) OR an identified email subscriber (`subscriber_id`) ever qualify. Fully anonymous carts (no captured email anywhere) are excluded from the list entirely.
- **Customer-owned cart vs Subscriber-owned cart** — a cart with a customer record (registered, or a guest who entered an email at checkout) goes to that email with no consent check. A subscriber-only cart needs an Email-channel address that accepts marketing, is not unsubscribed or bounced, and is verified unless `unconfirmed_send` is ON (default OFF).

## Where it applies

### The seven-check eligibility filter

Before any restore link is sent (auto-sweep or manual bulk action), the cart must pass **ALL** of these:

1. **Has line items** — the cart contains at least one product.
2. **Identifiable recipient** — the cart has either a customer record (`user_id`) OR an identified email subscriber (`subscriber_id`). Fully anonymous guests with no captured email are excluded.
3. **Non-empty email** — the customer's / subscriber's email is set.
4. **Valid cart token (`key`)** — the cart still has its session-token; expired tokens disqualify.
5. **No order placed against this cart yet** — `order.cart_id` doesn't reference this cart.
6. **No prior order's metadata references this cart** — guards against duplicate recovery on already-recovered carts.
7. **Cart is not soft-deleted** — the merchant hasn't already deleted it from the list.

Wallet top-up and gift card carts are never tracked ([[wallet-gift-instrument-checkout]]). A cart that fails any check is excluded from the abandoned list AND from auto-sweep sends AND from manual bulk sends. See [[abandoned-cart-bulk-send]] for the silent-delete behaviour on the bulk path.

### Consent check — subscriber-only carts

For the recovery EMAIL (Messenger has its own model — see [[abandoned-cart-channels]]), what decides is whether the cart has a customer record:

- **Cart with a customer record** — a signed-in customer's cart, and also a guest's cart once the guest entered an email at checkout (that creates a Guests-group customer record and ties the cart to it at once). **No consent check**: the reminder goes to that record's email whatever the marketing flags say.
- **Subscriber-only cart** — a cart with no customer record, known only through a subscriber (newsletter form, popup). The subscriber needs an Email-channel address with `marketing = yes`, `unsubscribed = no`, `bounced = no`, identified no later than the cart's last change, and `verified = yes` unless the Email channel's `unconfirmed_send` is ON ([[email-channel-settings-pane]]). The send uses the newest such address. Without one no reminder is sent, and the cart is dropped from the list when the send runs.

The address is checked against the time of the cart's last change because a subscriber can be linked to a second person later (a shared browser): the reminder goes only to an address the subscriber had while the cart was in use.

At the sending service the reminder goes out as promotional: Elastic Email adds its own unsubscribe link and skips addresses that unsubscribed through it ([[abandoned-cart-channels]]).

### Why merchants don't see per-cart error messages

The eligibility and consent gates fail **silently**:

- **Auto-sweep** — the cart simply isn't processed this tick. No log surface to the merchant.
- **Manual bulk send** — carts that fail are deleted from the list; merchant sees only the aggregate "X emails sent" toast.
- **Manual single-cart Send** — this path explicitly throws a a plan-restriction error ONLY on plan-quota exhaustion. Eligibility failures still happen silently.

So a merchant investigating "why didn't this cart get a recovery email?" has to manually verify each check against the cart's details before clicking Send. See [[abandoned-cart-bulk-send]] for the per-path failure UX.

### Example: newsletter visitor without marketing consent

1. A visitor signs up through a form without ticking marketing consent, adds items, and leaves before checkout.
2. The cart has no customer record; its subscriber's Email channel has `marketing = no`.
3. Cart goes abandoned and passes the seven checks, **but the consent check fails**: no reminder, and the cart is dropped from [[orders-abandoned]] when the send runs.
4. Had the visitor entered an email at checkout, the cart would carry a guest customer record and the reminder would go out with no consent check.

### Carts built while signed in to the admin

A cart built in a browser that is also signed in to the store's admin is an ordinary cart: it enters the abandoned list and gets the reminder by the same rules. While the admin session is open, that browser's storefront sign-ins, new customers and new addresses create or update no subscriber records.

## Related

- [[abandoned-cart-recovery]] — hub.
- [[abandoned-cart-threshold]] — what brings the cart to eligibility-check time in the first place.
- [[abandoned-cart-restore-link]] — what happens on the send path after eligibility passes.
- [[abandoned-cart-channels]] — Messenger channel has its own consent model.
- [[abandoned-cart-bulk-send]] — silent-delete behaviour on eligibility failure during bulk send.
- [[subscriber-vs-customer]] — the two consent layers; only the Email-channel layer is read here, and only for subscriber-only carts.
- [[marketing-channels-email]] — the Email channel deliverability flags (`marketing`, `unsubscribed`, `bounced`, `verified`, `unconfirmed_send`).
- [[email-channel-settings-pane]] — the `unconfirmed_send` switch.
- [[cart]] — the cart entity carrying `key`, `user_id`, `subscriber_id`, `updated_at`.
- [[customer]] — recipient when the cart belongs to a registered customer.
- [[subscriber]] — recipient when the cart belongs to an identified email subscriber.
- [[orders-abandoned]] — the list driven by `whereAbandoned` (threshold + eligibility filter applied at query time).

## Open Questions

None.
