---
type: concept
nav_path: "Concept → Shipping calculation → Persistence on cart and order"
aliases: ["Shipping quote persistence", "cart_shipping_quotes", "Shipping price saved on order", "Shipping quote saved on order", "Shipping re-quote on order edit", "When shipping is recalculated on an order"]
tags: [shipping, cart, order, persistence, recalculation, concepts]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 1
---

> Part of [[shipping-calculation]]. See the hub for the other aspects (rate models, geo gating, carrier integrations, the checkout cascade, COD surcharge, discounts + Cart Rules).

# Shipping — persistence on cart and order

## Definition

After the [[shipping-calc-cascade|cascade]] decides which methods are available, the customer picks one, and the [[shipping-calc-discounts-rules|discount + Cart Rule layer]] modifies the line, the platform saves the chosen method + its quote in two places: first on the **cart** (in the `cart_shipping_quotes` row), then on the **order** when the customer completes checkout. This is **Step 10** — the final step of the calculation pipeline.

The two persistence stages serve different purposes:

- **Cart-stage** — mutable. The customer can still change shipping method, address, or payment method; each change overwrites `cart_shipping_quotes` (a payment pick re-quotes only the chosen service). There can be multiple quote rows during the cart's lifetime as the customer iterates on the checkout form.
- **Order-stage** — saved, and from then on changed only by an edit of the order. The order records the method, the service, the price and its VAT part. A later change of the courier's tariff or of the method's rates does not touch existing orders. An edit that affects the shipment (a product line, the provider, the shipping address, the payment method, the payer) asks for a new price by itself, unless the order's shipping price is locked or its payment is completed.

There is no "Recalculate shipping" button on the order page and no field to type a shipping amount: see [[orders-details-shipping-price]].

## Scope

Covered:

- The mutable cart-stage `cart_shipping_quotes` row and what it saves.
- The cart-to-order copy at checkout completion, including currency snapshotting (see [[multi-currency]]).
- The order-side shipping record and what changes it afterwards.
- What the order detail page shows for the shipping line.

Not covered here: the cascade itself (Steps 1–8, see [[shipping-calc-cascade]]); discount + Cart-Rule layering (Step 9, see [[shipping-calc-discounts-rules]]); waybill generation, the downstream per-order action that turns the saved quote into a carrier-side dispatch (see [[orders-shipping-waybill]]); order-level FX conversion details (see [[multi-currency]]).

## Contrasts

- **Cart-stage vs. order-stage** — in the cart every form change re-runs the cascade and overwrites the saved quote. On the order the price moves only when the merchant edits the order, never on its own.
- **Saved price vs. the courier's current tariff** — the order keeps the price it was given. What the courier would charge today can differ; it reaches the order only through an order edit that re-quotes, or through the price-sync answer when a waybill is generated.
- **Quote persistence vs. waybill creation** — the saved quote is the agreed price; the waybill commits the parcel to the carrier and gets a tracking number (see [[orders-shipping-waybill]]). A quote can exist without a waybill (order paid but not yet shipped); a waybill cannot exist without a quote.

## Where it applies

### Cart-stage persistence

When the customer selects a shipping method at checkout, the platform saves a row on the cart's `cart_shipping_quotes` collection. The row captures:

- **Chosen method** — the shipping-method identifier (custom method or carrier integration).
- **Price** — the final shipping amount after discounts + Cart Rules.
- **Tax** — VAT on the shipping line, if applicable per [[tax-computation]].
- **COD amount** — when payment is COD, the amount the courier will collect on delivery.
- **Insurance amount** — when insurance is configured per-method or per-order.
- **Exchange rate** — for multi-currency [[shipping-calc-carrier-integrations|carrier integrations]], the FX rate converting the carrier's billing currency back to the store currency (see [[multi-currency]]).
- **Currency** — the store currency the customer sees.

A change of shipping method or address re-runs Steps 1–9 of the cascade and overwrites this row; a payment pick re-quotes only the chosen courier's service ([[shipping-calc-cod-surcharge]]). There can be multiple historical quote rows during the cart's lifetime (verify retention).

### Cart-to-order copy at checkout completion

When the customer completes the order, the cart's chosen shipping quote is **copied** to the order's shipping record. After the copy the order's currency is **snapshotted** (see [[multi-currency]] for the FX implications), the shipping line becomes visible on the order detail, and the cart's `cart_shipping_quotes` row may be cleared or kept for analytics (verify retention). The shipping quote is then frozen on the order.

### What changes the saved price on a placed order

Nothing changes it without an edit: a courier's new tariff, new rate rows on the method or a new free-shipping threshold apply to new carts only.

These edits ask for a new price (the courier's live quote, or the method's own rates) and write it to the order's shipping line:

- adding, editing or removing a product line ([[orders-products-courier-requote]]);
- **Change provider** ([[orders-details-shipping-provider-change]]);
- editing the shipping address, or changing the courier office or locker ([[orders-details-addresses]]);
- changing the payment method ([[order-pipeline-recalculation-payment-method]]);
- changing the payer in a courier's waybill form ([[waybill-payer-side]]).

Two things stop the replacement: the padlock next to the shipping amount in the order's totals, and a completed payment. In both cases the same edits keep the stored price. The courier is still asked, so a courier error can still stop the edit. Labels and details: [[orders-details-shipping-price]].

A courier waybill generated on an order that is not paid or completed asks **Do you want to sync the prices?** A Yes makes the waybill's price the order's shipping price ([[econt-waybill-save]], [[apps-sameday-waybill-price]]).

A failed re-quote cancels the edit that caused it: nothing is saved and the courier's message, or the "no matching rate" message, is shown.

### What the order detail page shows

The totals of the [[orders-details|order page]] carry one row **Shipping: <method name>**, with the delivery service (and the insurance, when the method has it) in brackets, and the price. Under it: the weight and, when known, the payer. A free-shipping discount is its own row with the same amount as a minus, next to the positive shipping row. The waybill and tracking number, once issued, are in the Shipping row below ([[orders-shipping-waybill]]).

## Related

- [[shipping-calculation]] — hub.
- [[orders-details-shipping-price]] — the shipping price on the order page, its padlock, what recalculates it.
- [[orders-shipping-waybill]] — downstream waybill issuance that uses the saved quote.
- [[multi-currency]] — currency snapshot mechanics on the order.
- [[tax-computation]] — VAT on the shipping line.
- [[order-processing-pipeline]] — broader order pipeline that surrounds shipping persistence.
- [[cart-vs-order-lifecycle]] — broader cart-to-order handoff semantics.

## Open Questions

- **Retention of earlier cart quotes.** Whether the platform keeps a cart's earlier quotes or clears them on each re-quote is not settled.
