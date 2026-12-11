---
type: concept
nav_path: "Concept → Merchant subscription lifecycle → Changing plan mid-period (credit for unused days)"
aliases: ["Plan change credit", "Proration on plan change", "Prorated plan change", "Credit for unused days", "Credit for all unused days", "Upgrade mid-period price", "Downgrade mid-period", "Switch billing cycle mid-period", "What do I pay when I change plan", "Extra days from remaining credit", "Billing date moves", "Смяна на план по средата на периода", "Кредит за неизползваните дни", "Колко плащам при смяна на план", "Преминаване към по-висок план", "Преминаване към по-нисък план", "Смяна на периода на плащане"]
tags: [billing, subscription, plan, plan-change, proration, credit, lifecycle, concepts]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 1
---

> Part of [[merchant-subscription-lifecycle]]. See the hub for the other aspects (states, renewal-retry, expiration, cancellation, feature packs, payment methods, invoices, support flow).

# Changing plan mid-period (credit for unused days)

## Definition

When a merchant moves to another plan, or to another billing cycle of the same plan, before the paid period has ended, the platform **credits the unused days of the old plan against the price of the new one**. The merchant buys a **full new cycle of the new plan starting that day** and pays its price minus the credit. If the credit is larger than the price, nothing is charged and the rest becomes **extra days** on the new plan.

## Scope

Plan subscriptions only. Feature packs, apps, services and themes are outside this rule.

Not covered: the purchase screens, a lower plan's limits ([[plans-downgrade-behavior]]), cancelling ([[subscription-cancellation]]).

## Contrasts

- **Plan change vs cancel.** Cancelling credits nothing, but the paid days of a `Canceled` plan are credited when another plan is bought before the renewal date.
- **Plan change vs early renewal.** Buying the same plan with the same cycle again is not a change; it is charged in full (see the table below).
- **Credit vs refund.** The credit lowers the new plan's price or becomes days. It is never paid out.
- **Upgrade vs downgrade.** Same rule; a late move to a cheaper plan can still cost money.

## Where it applies

### When the credit applies

All of these must hold:

- The store's plan subscription is `Active`, or `Canceled` with a renewal date still in the future.
- The purchase is another plan, or another billing cycle of the same plan.
- The old and the new plan are priced in the same currency.
- The renewal date is after today.
- The price paid for the current period is above zero.

### When the full price is charged instead

| Case | New period |
|------|-----------|
| Trial, or a current period that cost nothing (fully discounted, or granted free) | Starts today |
| Change on the renewal date itself | Starts today |
| `Past due` or `Expired` plan, or `Canceled` with the renewal date passed | Counted from the old renewal date; from today when that date is more than a month back |
| Different currency | New cycle added after the current renewal date |
| Same plan and same cycle (early renewal) | New cycle added after the current renewal date |
| Move onto the CC Freezing plan (leaving it is credited as usual) | New cycle added after the current renewal date |

### How the credit is calculated

1. **Days in the current period**: the calendar days of the cycle ending on the renewal date (28 to 31 monthly, 365 or 366 yearly, 730 or 731 two-yearly).
2. **Daily rate** = the price paid for the current period ÷ those days. It is not rounded.
3. **Unused days** = whole calendar days from today to the renewal date. The hour of the change does not matter.
4. **Credit** = daily rate × unused days, rounded to the nearest cent.
5. **Charged today** = the new plan's price for a full cycle − the credit, never below zero.

The price paid is the amount recorded for the current period, after any discount code or offer, not the list price. After a credited change it is the new plan's full-cycle price, not the smaller amount charged. A renewal date more than one cycle ahead credits every remaining day at the same daily rate.

### The new period

The new cycle starts **on the day of the change**. The old renewal date is not kept: the new one is that day plus the new cycle (1, 12 or 24 months). The subscription is `Active` again, also when it was `Canceled`. The same subscription record moves to the new plan, whose limits apply at once.

### When the credit exceeds the price

Nothing is charged and no invoice is issued. The rest of the credit buys extra days at the new plan's **regular renewal price** (an offer's agreed renewal price, otherwise the list price), not at a first-period or discount-code price: the rest ÷ (that price ÷ the days of the new cycle), rounded **down** to whole days and added to the renewal date. A remainder under one day's value is not carried over.

### Worked example

Paid: 120.00 EUR for 1 March 2026 to 1 March 2027 (365 days). On 17 November 2026 the merchant moves to a plan that costs 300.00 EUR per year.

- Unused days: 104.
- Credit: 120.00 ÷ 365 × 104 = 34.19 EUR.
- Charged today: 300.00 − 34.19 = **265.81 EUR**, plus VAT.
- New period: 17 November 2026 to 17 November 2027.

The reverse: 300.00 EUR was paid for the same period, and the new plan costs 25.00 EUR per month. Credit 85.48 EUR, charge 0.00. The remaining 60.48 EUR ÷ (25.00 ÷ 30 days) gives 72 extra days; 0.48 EUR is under one day. Renewal date: 17 December 2026 + 72 days = 27 February 2027.

### Discount codes and offers

A discount code or an offer price lowers the **new plan's price** first. The credit is then deducted from that lower price; a code is never applied to the amount left after the credit. The next renewal's amount follows the code's or the offer's own rules ([[plans-purchase-discount-codes]]), not the credit.

### VAT

Every amount above is without VAT. VAT is added to the amount charged, at payment and on the invoice.

### What the merchant sees at checkout

The plan line in the Order overview ([[plans-purchase-checkout-panel]]) shows the new period's dates and these rows:

- *"You're on {plan} until {date}, that's {days} days you haven't used"*
- *"Credit for all unused days"*, with the amount deducted.
- *"{days} days added from your remaining credit"*, when the credit exceeds the price.
- *"\* Your billing date moves to {date}"*

The cart is a preview: the amount is calculated again at payment, so it can differ when the checkout stays open past midnight.

### Where the change is made

The plan list, a plan's page and an offer opened from *Offers* lead to this checkout, for every store. The subscriptions list has no plan-change button (only Renew and Cancel). The admin has one checkout, at `/admin/checkout`; apps, feature packs, themes and promotions pay through it too.

### Other paths with the same calculation

- The automatic move to a higher plan by turnover, with the same credit, which buys days of the new plan instead of lowering a charge ([[subscription-plan-turnover]]).
- A plan change sold by a CloudCart colleague, when the credit is switched on for that sale; otherwise it is charged in full and the cycle is added after the current renewal date.

## Related

- [[merchant-subscription-lifecycle]] — hub.
- [[plans]] / [[plan-details]] / [[plans-purchase]] — where the merchant changes plan or cycle.
- [[plans-purchase-subscription-outcomes]] — the payment step.
- [[subscription-invoices]] — the invoice for the amount charged.

## Open Questions

- The Bulgarian wording of the four checkout rows (verify in the admin).
