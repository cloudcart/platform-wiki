---
type: concept
nav_path: "Concept → Shipping calculation → Checkout cascade"
aliases: ["Shipping checkout cascade", "Shipping method filter chain", "Why don't I see shipping at checkout", "Zero matching shipping methods", "Auto-select shipping if only one", "Касетка за филтриране на доставки", "Защо не виждам метод за доставка"]
tags: [shipping, checkout, debugging, cascade, concepts]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 5
---

> Part of [[shipping-calculation]]. See the hub for the other aspects (rate models, geo gating, carrier integrations, COD surcharge, discounts + Cart Rules, persistence).

# Shipping — the checkout cascade

## Definition

The **shipping cascade** is the deterministic 8-step pipeline the platform walks at checkout to decide which shipping methods the customer sees and which is pre-selected. Every method on [[settings-shipping]] is evaluated against every gate; any failure silently drops the method. The customer sees only the survivors.

```
Step 1 Collect candidate methods (active = yes)
Step 2 Filter by geographic scope (target = restofworld OR matching geo_zone)
Step 3 Compute the quote per method (custom rate-row lookup OR carrier getQuotes)
Step 4 Pick the category rate (per-category rate rows, when enabled)
Step 5 Apply COD surcharge (when payment = COD)
Step 6 Allowed-payment pairing (chosen method's list limits the payment step)
Step 7 Category, COD-only and point gates (category shipping restriction; COD-only store; chosen office / locker)
Step 8 Present matching methods (auto-select / collapse if only one)
```

Steps 9 and 10 — Discounts + Cart Rules, and persistence — happen AFTER the cart's method is chosen and are documented on [[shipping-calc-discounts-rules]] and [[shipping-calc-persistence]] respectively.

## Scope

Covered: the Step 1–8 sequence and what each step drops. The zero-matching-methods debug walk is on [[shipping-calc-cascade-zero-match-debug]].

Not covered here:

- The arithmetic of Step 3 (custom rate-row lookup) — see [[shipping-calc-rate-models]].
- The arithmetic of Step 3 (carrier `getQuotes`) — see [[shipping-calc-carrier-integrations]].
- The geo-gating details of Step 2 — see [[shipping-calc-geo-gating]].
- The COD surcharge mechanics of Step 5 — see [[shipping-calc-cod-surcharge]].
- Discount + Cart-Rule layering of Step 9 — see [[shipping-calc-discounts-rules]].
- Cart / order persistence of Step 10 — see [[shipping-calc-persistence]].

## Contrasts

- **Silent drop vs. explicit error** — every cascade gate fails silently; the merchant has no log of which gate dropped which method. The cascade's biggest support-ticket source.
- **"Match" vs. "auto-select"** — survival means the method shows at checkout. Auto-selection means it's the pre-selected radio. The default-shipping-type on [[settings-cart]] picks the auto-select among survivors.
- **Active gate vs. installed-but-misconfigured** — `active = no` (Step 1) drops cleanly; **installed-but-misconfigured carrier integration** drops at Step 3 because `getQuotes` rejects the request. Both look identical to the customer.
- **Allowed-payment list vs. category shipping restriction** — the payment list limits the payment step once a method is chosen; a category's shipping restriction removes methods from the list. Shipping methods have no customer-group filter ([[shipping-provider-checkout-filters]]).

## Where it applies

### Step 1: collect candidate methods

The platform reads every method on [[settings-shipping]] with `active = yes`. Inactive methods are hidden from the customer at checkout.

The list includes both **custom merchant-defined methods** AND **carrier-integration methods** the merchant has installed AND configured. An installed-but-misconfigured carrier integration survives Step 1 but fails Step 3 — see below.

### Step 2: filter by geographic scope

Each candidate is checked against the customer's shipping address. See [[shipping-calc-geo-gating]] for the full details (`target = restofworld` always passes; `target = geo_zone` requires at least one zone-rule match).

### Step 3: compute the quote per method

- **Custom methods** look up the matching rate row by subtotal / weight / both — see [[shipping-calc-rate-models]]. If no row matches, the method is **dropped**.
- **Carrier integrations** call `getQuotes` — see [[shipping-calc-carrier-integrations]]. If the carrier returns no price (rejected request, no selected service for the address), the method is **dropped**, unless the courier applies a **fallback price** (Econt, DHL, EuShipment, ACS Courier, Rapido — [[shipping-calc-rate-card-fields]]).

This is the step where installed-but-misconfigured carriers silently disappear.

### Step 4: pick the category rate

If the method has per-category rate rows turned on, a category row that matches the whole cart's value and a category of any product in the cart wins (the cheapest such row prices the whole method); otherwise the default table is used. The two tables are never summed or split per line. See [[shipping-calc-rate-models]].

### Step 5: apply COD surcharge

When the customer's payment method is **Cash on Delivery**, some shipping methods add a COD surcharge to the quote. Custom methods add a flat fee; carrier integrations have the surcharge baked into the carrier's quoted price. See [[shipping-calc-cod-surcharge]] for the mechanics and the 10,000 BGN cap for BG carriers.

### Step 6: filter by allowed-payment-method pair

Each method can have a list of allowed payment methods (on a courier: **Define payment methods**). It works the other way round: once a method is chosen, the payment step offers only its listed payment methods; an empty list allows all. The shipping method is not dropped by the payment choice ([[shipping-provider-checkout-filters]]).

### Step 7: category, COD-only and pickup-point gates

These gates remove methods from the list the customer sees:

- **Category shipping restriction** — when a cart product's **main** category has a shipping restriction, only the shipping methods allowed by that category stay. With several restricted products, a method must be allowed by every one of their categories; products whose main category has no restriction do not limit the list. An empty result leaves the checkout with no method ([[products-categories-cart-restrictions]]).
- **COD-only store** — if the store's only payment method is Cash on delivery, only shipping methods that support COD stay. For a courier that means its own **Enable cash on delivery** switch is on and the cart is within its COD limit, so a courier with that switch off disappears with all its delivery types (office, locker). See [[shipping-provider-mech-cod]].
- **Chosen office or locker** — once the customer has picked an office or locker, only that point's courier stays, and it stays only while the point still takes the cart ([[shipping-provider-mech-locker-fit]]).

Shipping methods have no customer-group filter ([[shipping-provider-checkout-filters]]).

### Step 8: present matching methods at checkout

The customer sees every method that survived Steps 1–7. Behaviour depends on [[settings-cart]]:

- The **default-shipping-provider** picks the initial selection among survivors.
- *"Automatically select shipping if only one is available"* — if ON and only one method survived, the platform pre-selects it and may collapse the picker entirely.
- If ZERO methods survived, the customer sees an error and cannot complete checkout — see the debug procedure on [[shipping-calc-cascade-zero-match-debug]].

## Aspect pages

- [[shipping-calc-cascade-zero-match-debug]] — the zero-matching-methods debug walk (incl. stale pickup point and locker fit) and the auto-select-if-only-one recap.

## Related

- [[shipping-calculation]] — hub.
- [[shipping-calc-rate-models]] — Step 3 arithmetic for custom methods.
- [[shipping-calc-carrier-integrations]] — Step 3 arithmetic for live-API carriers.
- [[shipping-calc-geo-gating]] — Step 2 in detail.
- [[shipping-calc-cod-surcharge]] — Step 5 mechanics.
- [[shipping-calc-discounts-rules]] — Step 9 layering after the cascade.
- [[shipping-calc-persistence]] — Step 10 cart / order save.
- [[settings-shipping]] — method-list + active toggle (Step 1).
- [[settings-cart]] — default-shipping-provider + auto-select-if-only-one (Step 8).
- [[products-categories-cart-restrictions]] — category shipping restriction (Step 7).
- [[checkout-flow]] — customer-facing screen presenting the surviving methods.

## Open Questions

None.
