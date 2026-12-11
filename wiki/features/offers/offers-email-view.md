---
type: feature
nav_path: "Profile → Offers → {offer}"
route_name: offers-details
route_path: /admin/offers/{number}
aliases: ["Offer shown as the e-mail", "Offer e-mail view", "Your offer box", "The offer is valid until", "Book a meeting with my account manager", "Offer from my account manager", "First period then price", "Оферта като имейла", "Офертата от акаунт мениджъра"]
tags: [account, billing, offers, subscriptions]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 1
---

# Offer shown as the e-mail

## Purpose

When CloudCart sends a store an offer by e-mail, usually from the store's account manager, the offer page in the admin shows that **same e-mail**: its text, a box with the offered items to tick, the validity date, the total and the manager's card. The merchant reads the offer as it was written and pays it from the same place.

> Part of [[offers]]. See the hub for the list, statuses, partner offers and messages.

## Where to find it

Profile menu → **Offers** → open an offer (`/admin/offers/{number}`), or **View offer** on the [[dashboard]].

This layout is used for a CloudCart offer that has a stored e-mail. These keep the usual layout described on [[offers]]:

- an offer from a CloudCart partner (it is the partner's own document);
- an offer tied to a long-term contract ([[contracts]]);
- an offer without a stored e-mail, or whose e-mail does not show its items.

## What the merchant can do here

- **Read the e-mail's text** in full, then the items, then the e-mail's sign-off. Links in the text open in a new tab.
- **Tick or untick items** in the **Your offer** box. The total follows the ticks.
- **Choose one plan.** Plans are a single choice: ticking one picks it, unticking it leaves no plan in the purchase.
- **Book a meeting.** A Calendly or HubSpot meeting link in the e-mail, or **Book a meeting** on the manager's card, opens a meeting window in the admin titled *"Book a meeting with {manager}"*, with the owner's name and e-mail filled in.
- **Proceed to checkout** or **Decline offer** under the e-mail, as on every offer ([[offers]]).

## Settings & fields

| Part | What it shows |
|---|---|
| Header | The CloudCart logo, **Offer**, the store's address and the e-mail's subject. |
| E-mail text | The text the manager wrote. |
| **Your offer** | One row per item, with a tick box: the item's heading and description from the e-mail, its period (*Monthly*, *Yearly*, *Every 2 years*, *One-time*), the old price struck through when it differs, and the offered price. A paid item reads **Paid** and cannot be unticked. Items the e-mail does not show follow at the end, with their own name and description. |
| Validity | *"The offer is valid until {date}."* |
| **Total:** | The sum of the ticked items, without VAT, with *"\* The quoted prices are exclusive of VAT"*. |
| Sign-off | The closing text of the e-mail. |
| Manager's card | The manager's name and e-mail; for an offer e-mail written in CloudCart's CRM also the photo, position, mobile and **Book a meeting**. Shown only when the e-mail's own text does not already name the manager. |

The sheet keeps its light look in the admin's dark theme, like the e-mail.

## Business rules

- **Paid, expired and declined offers** are shown the same way, read-only: nothing can be ticked or unticked.
- **The price after the first period.** When an item's renewals cost a different amount from the first period, the offer e-mail says so: *"{price} for the first period, then {next} / {period}"*.
- **A paid item keeps its offered price** on the offer. A discount code or a plan-change credit at checkout lowers what was charged, not the price shown on the offer ([[subscription-plan-change-credit]]).
- Paying opens the same admin checkout as every other purchase ([[plans-purchase-checkout-panel]]).

## Related

- [[offers]] — hub: the list, statuses, partner offers, messages.
- [[dashboard]] — the offer panel with **View offer**.
- [[subscription-plan-change-credit]] — a plan bought from an offer mid-period.
- [[subscriptions]] — recurring items after paying.

## Open questions

- The Bulgarian labels of this view (*Your offer*, the validity line, *Book a meeting with*) come from the production translation table (verify).
