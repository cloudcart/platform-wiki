---
type: entity
nav_path: "Entity → Customer → Lifecycle"
aliases: ["Customer lifecycle", "Customer states", "Guest to registered", "Customer states transitions", "Customer deletion cascade"]
tags: [entity, customers, lifecycle, states]
plan_gates: ["customers"]
created: 2026-06-10
updated: 2026-12-11
source_count: 4
---

> Part of [[customer]]. See the hub for the other aspects (attributes, status flags, relationships, auth + email, API + webhooks).

# Customer — Lifecycle

## Identity

The complete state machine a [[customer|Customer]] record can pass through — from guest creation at checkout, through pending-confirmation, active, inactive, banned, marketing-suppressed, all the way to hard-delete. Also documents the save-time transitions (email change, address default, guest-to-customer promotion) and the deletion cascade.

## Aliases

- **Customer states** — the six (+ deleted) named states a customer can occupy.
- **Customer lifecycle** — the transitions between them.
- **Guest-to-registered promotion** — the `convertGuestToCustomer` flow.

## Key Attributes

The seven named states:

| State | How to recognise | What it blocks |
|-------|------------------|----------------|
| **Guest** | `group_id = <guests-group-id>`, no password | No storefront login (no password). Later guest orders with the same email attach to the same Guest record. |
| **Pending confirmation** | `email_confirmed = no`, registered (non-guest group) | Depending on `unconfirmed_accounts_restrict`, login or checkout may be restricted. See [[customer-entity-auth]]. |
| **Active** | `active = yes`, `banned = no` | Nothing — standard live state. Can log in, place orders, manage addresses, change password. |
| **Inactive** | `active = no` | Storefront login throws `'sf.err.account.inactive'`. Past orders remain intact. The merchant can re-enable by toggling `active = yes` (inline toggle on [[customers]]). |
| **Banned** | `banned = yes`, `banned_reason` filled, `date_banned` set | Login AND order placement. Detail page shows a red **Banned** chip. Storefront: sign-in, social sign-in, the checkout access code, forgotten password and checkout answer *"Account has been suspended due to {reason} on {date}"*; only setting a new password from a reset link answers *"This customer is banned from this online store"* ([[customers-ban]]). See [[customer-entity-status-flags]]. |
| **Marketing-suppressed** | `marketing = no` | Excluded from marketing campaign sends (newsletters, promo blasts). Does NOT block transactional emails (order confirmation, password reset, etc.). |
| **Deleted** | Record removed (hard delete) | All `Cart` rows are cascade-deleted; a queued job then deletes the linked Subscriber(s). `customer.deleted` webhook fires. **Orders survive** with their own copy of name and email; no delete path blocks on orders. |

The three operational flags — `active`, `banned`, `marketing` — are **independent** (see [[customer-entity-status-flags]]). Banning does NOT auto-deactivate, deactivating does NOT auto-clear marketing consent, and clearing marketing consent does NOT deactivate the account.

### Save-time transitions

- **Registered guest event** — when a customer is created with `group_id = <guests-group-id>`, the platform fires a special `RegisterGuest` event (distinct from the normal `Registered` event). Listeners use this to skip welcome emails for guests.
- **Email change** — the customer's own change on the storefront and a JSON-API v2 PATCH keep the current `email`, put the new value in `email_for_confirmation`, set `email_confirmed` to `no` and send a confirmation email ([[customer-entity-auth]]). An edit in the admin panel, and the order-level customer edit, write the new `email` at once, with no confirmation email ([[customer-details-email-verification]]).
- **Address create / delete** — first-created address auto-becomes the default; deleting the default address requires picking a new default (or clears the default). See [[customer-entity-relationships]].
- **Ban / unban** — bulk ban and per-customer ban share the same path (accepts single ID or array). Unban clears `banned`, `banned_reason`, AND `date_banned` in one call. Ban preserves the reason for audit. **No history of past bans is retained** — only the most recent reason.

### Convert-guest-to-customer flow

With **Convert guests into members** on ([[settings-cart]]), every guest order placed while the setting is on promotes its guest record at that order — so a guest becomes a member at the **first** order placed after the setting was turned on. The promotion:

1. Moves the customer from the Guests group to the **Default group**.
2. Generates a random **8-char password**.
3. Marks the email as `confirmed`.
4. Logs the customer in and fires both `Login` and `CustomerCreated` events.

### Guest records and registered emails — one record per email

- **Guest checkout** looks up the guest record (Guests group) by email: an existing one is **reused** and the order attached to it; otherwise one is created. Its order counts and revenue therefore include every earlier guest order with that email.
- **A registered email cannot check out as a guest**: typing it opens the code popup, and the order is placed on the account once the shopper signs in ([[checkout-code-popup]]).
- **Registering later with a guest's email** (storefront registration, social sign-in) turns the guest record into the account: same record, moved to the default group, earlier orders kept. No second profile is created.
- There is no "Promote guest to customer" admin action.

### `add` vs `addGuest` factory entry points

The platform exposes two factory entry points with different defaults:

- **Checkout** finds or creates the Guests-group record by email; **`addGuest`** (used by [[apps-fast-order]]) sets the Guests group, forces `marketing = no`, `banned = no`, `imported = no`, and skips the welcome email.
- **`add`** (used by the admin "Add customer" form on [[customers]]) — goes through full validation, group resolution, and triggers the welcome / confirmation emails per the store's `unconfirmed_accounts_restrict` setting.

Both fire `customer.created` (see [[customer-entity-api-and-webhooks]]).

### No protection against deleting a Customer with orders

The `isEmpty` check (no addresses, no orders) is used only at checkout: when a shopper who started as a guest logs in or registers, the empty guest record is deleted. Single and bulk delete on [[customers]] do not check for orders. To keep the history while stopping activity, use **Ban** or **Deactivate** instead of Delete.

### Ban does NOT email the customer

A ban takes effect silently from the customer's perspective. There is **no automated email** or any other notification telling them the account was banned. The customer only discovers the ban when they next try to log in or place an order (the storefront returns a generic block message). Merchants who need to communicate the ban must email the customer separately.

### Guest customers — special-case lifecycle

Guests share most of the lifecycle but with carve-outs:

- Have **no password**; cannot log in.
- Are still subject to `banned`, but `active` toggles are irrelevant since there's no login.
- Can still receive **transactional** emails (order confirmation, etc.).
- Are listed and exported with all Customers on [[customers]]; filter by the **Guests** group to see or exclude them.
- Become registered Customers at the first order placed while **Convert guests into members** is on ([[checkout-flow-guest-vs-registered]]).

## Where it appears

- [[customers]] — list view; bulk Ban / Deactivate / Delete actions; the Active toggle inline.
- [[customers-details]] / [[customers-details-overview]] — per-customer header shows the chips (Active / Inactive / Banned / Marketing-suppressed).
- [[checkout-flow]] — guest dedup and guest-to-customer promotion happen here.
- [[settings-cart]] — `unconfirmed_accounts_restrict` and "Convert guests into members" toggles drive lifecycle transitions.

## Related

- [[customer]] — hub.
- [[customer-entity-status-flags]] — the three independent flags.
- [[customer-entity-auth]] — email confirmation + password mechanics.
- [[settings-cart]] — the toggles that drive guest conversion and unconfirmed-account restriction.
- [[checkout-flow]] — guest dedup happens at checkout.

## Open Questions

None.
