---
type: concept
nav_path: "Concept → Shipping calculation → Checkout cascade"
aliases: ["Shipping checkout cascade", "Shipping method filter chain", "Why don't I see shipping at checkout", "Zero matching shipping methods", "Auto-select shipping if only one", "Касетка за филтриране на доставки", "Защо не виждам метод за доставка"]
tags: [shipping, checkout, debugging, cascade, concepts]
plan_gates: []
created: 2026-06-10
updated: 2026-11-17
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
Step 4 Apply category-rate split (custom methods only, when enabled)
Step 5 Apply COD surcharge (when payment = COD)
Step 6 Allowed-payment pairing (chosen method's list limits the payment step)
Step 7 Filter by customer-group (per-customer-group restrictions)
Step 8 Present matching methods (auto-select / collapse if only one)
```

Steps 9 and 10 — Discounts + Cart Rules, and persistence — happen AFTER the cart's method is chosen and are documented on [[shipping-calc-discounts-rules]] and [[shipping-calc-persistence]] respectively.

## Scope

Covered:

- The full Step 1–8 sequence with the responsibility of each step.
- What "silently dropped" means at each step.
- The auto-select-if-only-one rule on [[settings-cart]] (recap on [[shipping-calc-cascade-zero-match-debug]]).
- The zero-matching-methods debug procedure (on [[shipping-calc-cascade-zero-match-debug]]).
- Why the cascade is order-sensitive (rate computation must precede COD surcharge; allowed-payment filter must precede final presentation).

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
- **Allowed-payment filter vs. customer-group filter** — both are explicit allow-lists per method, but they apply at different steps (6 and 7). A method can pass one and fail the other.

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

### Step 4: apply category-rate split (custom methods only)

If the method has "Different price for categories" turned on, the platform computes the rate from the category-specific table for matching lines and sums it with the default-table rate for the other lines. See [[shipping-calc-rate-models]] for the details.

### Step 5: apply COD surcharge

When the customer's payment method is **Cash on Delivery**, some shipping methods add a COD surcharge to the quote. Custom methods add a flat fee; carrier integrations have the surcharge baked into the carrier's quoted price. See [[shipping-calc-cod-surcharge]] for the mechanics and the 10,000 BGN cap for BG carriers.

### Step 6: filter by allowed-payment-method pair

Each method can have a list of allowed payment methods (on a courier: **Define payment methods**). It works the other way round: once a method is chosen, the payment step offers only its listed payment methods; an empty list allows all. The shipping method is not dropped by the payment choice ([[shipping-provider-checkout-filters]]).

**Special case — when COD is the store's ONLY payment method.** A courier's settings warn: *"{app} is not available for cash on delivery orders, and cash on delivery is the only active payment method in your store. Customers will not see {app} at checkout until you enable another payment method."* On top of the per-method allow-list, the checkout applies one more filter: if the store has **exactly one configured payment provider and it is Cash on delivery**, only shipping methods that **actually support COD survive**. "Support COD" here is the *integration's own COD capability*, not the per-method allow-list — and **every** carrier integration gates that on its own *"Activate cash on delivery"* (`cd`) toggle plus the COD cap. So in a COD-only store, **any courier whose COD toggle is off is dropped entirely**, taking its destination types (locker / office) with it. This applies to all couriers (Econt, Speedy, DPD, Sameday, GLS, Cargus, BoxNow, …) — [[apps-boxnow|BoxNow]] is just the most visible because it is locker-only, so the symptom reads as "my lockers vanished". See [[shipping-provider-mech-cod]] for the per-provider toggle and the full rule. When the store also offers card / bank transfer / etc., this extra filter does **not** run.

### Step 7: filter by per-customer-group restrictions

If the merchant has configured customer-group restrictions (e.g., wholesale customers see a different set of shipping methods), those gates run here. Standard customers see one set, VIPs see another. Configured via [[customers-custom-groups]] — the per-method allowed-customer-groups multi-select (verify per-method UI).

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
- [[customers-custom-groups]] — customer-group restrictions (Step 7).
- [[checkout-flow]] — customer-facing screen presenting the surviving methods.

## Open Questions

None.
