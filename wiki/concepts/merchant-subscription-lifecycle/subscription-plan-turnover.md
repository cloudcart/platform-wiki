---
type: concept
nav_path: "Concept → Merchant subscription lifecycle → Plan turnover (automatic move to a higher plan)"
aliases: ["Plan turnover", "Turnover limit", "Revenue limit of the plan", "6-month revenue limit", "Automatic plan upgrade", "Automatic move to a higher plan", "Why was my plan changed", "Plan changed without my click", "Upgrade discount code", "Your store is approaching its plan limit", "Your store has exceeded its plan limit", "Your plan has been changed", "Your store's revenue for the last 6 months exceeds the limit of this plan", "This subscription has an unfinished plan change", "Оборот на плана", "Лимит на оборота", "Автоматично преминаване към по-висок план", "Защо ми смениха плана", "Магазинът ви наближава лимита на плана си", "Магазинът ви надхвърли лимита на плана си", "Планът ви беше променен"]
tags: [billing, subscription, plan, turnover, plan-change, lifecycle, concepts]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 1
---

> Part of [[merchant-subscription-lifecycle]]. See the hub for the other aspects (plan-change credit, renewal, cancellation, feature packs).

# Plan turnover (automatic move to a higher plan)

## Definition

A paid store plan can carry a **limit on the store's revenue over the last 6 months**. When the store's revenue grows towards that limit, CloudCart e-mails the owner an offer to move up with a discount code. When the revenue reaches **110% of the limit**, CloudCart moves the store's plan subscription to the higher plan itself. The move **charges nothing on the day**: the paid days become days of the new plan, and the next payment date moves earlier.

This carries out the turnover rule of the Terms of Use (§11.6, [[terms-of-use-billing-renewal]]), and has been running since 30 November 2026.

## Scope

**The revenue measured.** The total of the store's orders placed in the last 6 months, in every status except Cancelled, Refunded, Voided, Failed, Timed out, Chargebacked and Disputed, converted to EUR, recalculated every night. The percentage is that revenue divided by the plan's limit, rounded to a whole number.

**When it runs.** Once a night: first the warnings, then the moves.

**Which subscriptions are covered.** The store's plan subscription, when all of these hold:

- the plan has a revenue limit and a higher plan to move to, in the same currency;
- the subscription is not `Expired`, its renewal date is still ahead, and its renewal has not failed three times;
- its next renewal amount is above zero (free, staff and contract-priced plans are outside the rule);
- CloudCart has not taken the store off the rule.

Feature packs, apps, services and themes are not touched. Packs keep running on the new plan ([[subscription-feature-packs]]).

## Contrasts

- **Automatic move vs a plan change the merchant buys.** A change bought at checkout charges a full new cycle of the new plan minus a credit for the unused days ([[subscription-plan-change-credit]]). The automatic move charges nothing: the same credit becomes days of the new plan.
- **6-month revenue vs the all-time order value.** The turnover rule counts the last 6 months only. The `orders_amount` plan feature counts the value of every order ever taken ([[orders-list-api-plan-gates]]).
- **The Terms' wording vs the platform.** §11.6 speaks of a monthly recalculation and a pro-rata price difference. The platform checks nightly, moves at 110%, and settles through the earlier payment date.

## Where it applies

### The steps

| Revenue reaches | What happens |
|---|---|
| **80%** of the plan's limit | E-mail with a **20%** discount code for the higher plan. |
| **90%** | E-mail with a **10%** code. The unused 20% code is withdrawn. |
| **110%** | The subscription is moved to the higher plan, at least **5 days after the last warning**. A third e-mail confirms the move. |

A store gets one e-mail per night, for the highest step it has reached. Skipped steps are not mailed later. Between 100% and 110% the store keeps its plan.

A store that is already at 110% or more when it is first warned gets the e-mail for that case. It names the date after which the store is moved, 5 days later. A store is never moved without a warning e-mail that reached it.

### The discount code

- Valid for **5 days**, for **one use**, only for the higher plan's prices up to the yearly one, in the store's currency. Once used, it is refused as *"Invalid discount code"*. The merchant cannot add uses; CloudCart can raise them or issue a new code.
- Entered in the discount code field at checkout ([[plans-purchase-discount-codes]]). The e-mail's link opens that plan's page, where it can be bought even if the plan list hides it.
- Buying the plan this way is an ordinary plan change. The code lowers the new plan's price first, then the credit for unused days is deducted ([[subscription-plan-change-credit]]).
- After the automatic move, every unused code of that subscription is withdrawn.

### The move itself

- The target is the **first higher plan whose own limit the store has not passed** by 10%. A store far over its limit skips the plans in between.
- The billing period and currency stay the same. A store on a **two-year** price is moved to the **yearly** price of the higher plan.
- The new plan's limits apply at once.
- **Credit**: the price paid for the current period ÷ the days of the period × the unused days, as in [[subscription-plan-change-credit]].
- **Days of the new plan**: the credit ÷ (the new plan's price ÷ the days of its cycle), rounded down. The new payment date is today plus those days, and never earlier than tomorrow.
- Nothing is charged and no invoice is issued at the move. On the new date the ordinary renewal charges the new plan's full price ([[subscription-renewal-retry]]).
- The status does not change. A `Canceled` plan stays cancelled and ends on the new, earlier date.

**Example.** Paid: 120.00 EUR for 1 March 2026 to 1 March 2027. On 17 November 2026 the store is moved to a plan that costs 300.00 EUR a year. Credit: 120.00 ÷ 365 × 104 = 34.19 EUR. Days: 34.19 ÷ (300.00 ÷ 365) = 41. Next payment: 300.00 EUR plus VAT on 28 December 2026.

### The e-mails

| Subject (EN / BG) | Sent |
|---|---|
| *"Your store is approaching its plan limit"* / „Магазинът ви наближава лимита на плана си“ | At 80% and 90%: the revenue, the percentage of the limit, the plan the store will be moved to at 110%, the code and its last day. |
| *"Your store has exceeded its plan limit"* / „Магазинът ви надхвърли лимита на плана си“ | First warning at 110% or more: the date after which the store is moved, and a 10% code. |
| *"Your plan has been changed"* / „Планът ви беше променен“ | After the move: *"Nothing has been charged today"* and the new date of the next payment. |

### Buying a plan the store has outgrown

Checkout refuses a plan whose limit the store's revenue has passed by 10%, with: *"Your store's revenue for the last 6 months exceeds the limit of this plan. Please choose a higher plan."* This applies to a downgrade as well. Plans without a revenue limit, and stores CloudCart has taken off the rule, are never refused.

### An unfinished move

If a move was started but not completed, **Cancel** on that plan subscription is refused with *"This subscription has an unfinished plan change. Contact your account manager!"* **Renew**, where the subscription offers it, completes the move and charges nothing ([[subscription-cancellation]], [[subscriptions-feature-actions]]).

## Related

- [[merchant-subscription-lifecycle]] — hub.
- [[terms-of-use-billing-renewal]] — the turnover rule in the Terms (§11.6).
- [[plans]] / [[plans-purchase]] — the plan list and the purchase where the code is used.
- [[subscriptions]] — where the new plan and payment date show.

## Open Questions

- The revenue limit of each plan is set by CloudCart and is not shown on the plan cards. The e-mails state the limit of the store's plan (verify where else a merchant can read it).
