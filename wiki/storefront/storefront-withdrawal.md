---
type: storefront-page
route_name: apps.aftercare.withdrawal
route_path: /withdrawal
themes_using: [all]
aliases: ["Отказ от договора", "Отказът е подаден", "Withdrawal submitted", "Върнати продукти", "Сума за връщане", "Нов отказ от договора"]
tags: [storefront, withdrawal, aftercare, compliance, eu, returns]
created: 2026-06-24
updated: 2026-12-11
source_count: 2
---

# Withdrawal page (withdraw from contract)

## Purpose

The **customer-facing withdrawal page** — the online "withdraw from contract" statement required by **EU Directive 2023/2673, Art. 11a**, provided by the [[apps-aftercare]] app. Any buyer (no login required) identifies the order, verifies ownership by an emailed code, picks the items (Pro) and confirms. The store then records the request in the admin inbox, emails the customer an acknowledgement and notifies the merchant.

The page exists only while the [[apps-aftercare]] app is installed and active; otherwise the route returns 404.

## URL & route

- Page: **`/withdrawal`** — route `apps.aftercare.withdrawal`.
- The customer reaches it from the floating **"withdraw from contract here"** button ([[aftercare-settings-setup]]) or from a menu link the merchant adds under **Design → Navigation** with the store section **Withdraw from contract** / „Отказ от договора“ ([[design-navigation-item-types]]).
- **My account → Withdrawals** (`/account/withdrawals`) — logged-in customers also get a paginated **history** of their own withdrawal requests (available on any plan; the live countdown + one-click CTA on that page is a Pro extra, and the merchant can hide the countdown — see [[aftercare-free-vs-pro]]).

## How it loads

Wrapped in the active theme; a **multi-step AJAX wizard**. The page opens on **whichever step the session is at**, so a reload mid-flow keeps the customer where they were. The meta title / description are the storefront texts `sf.aftercare.heading` / `sf.aftercare.intro`.

## What the customer sees

Four sequential steps inside one page:

Page heading *Отказ от договора* / *Withdraw from contract*; the steps are labelled Поръчка / Order, Потвърждение / Verify, Продукти / Products, Готово / Done.

1. **The statement** — **Име** / *Name*, **Номер на поръчка** / *Order number*, **Имейл** / *Email*, then **Продължи** / *Continue*. The order is looked up by the email (any letter case) together with the order number or the order's hash; the name is recorded but not matched.
2. **Verification** — **Код за потвърждение** / *Confirmation code* (6 digits, emailed), **Потвърди** / *Verify*, and **Изпрати кода отново** / *Resend code*; **Назад** / *Back* and **Откажи** / *Cancel* leave the step.
3. **Items** — on Pro, the order's eligible lines, each with a **checkbox** and (where allowed) a **quantity** field. On the free tier no lines are listed: the **whole order** is withdrawn and the customer may describe the items in the optional note (*"Опишете артикулите, от които искате да се откажете."*). Optional **Забележка (по желание)** / *Note (optional)*. Then the official Art. 11a confirmation control *"потвърждавам отказа"* / **"I confirm the withdrawal"**.
4. **Done** — heading **Отказът е подаден** / *Withdrawal submitted* and *"Заявката ви е приета под номер …"* with the request's reference; then **Върнати продукти** / *Withdrawn products* (each line × the withdrawn quantity) and the refund figures: **Междинна сума** / *Subtotal*, **Отстъпка** / *Discount* when there was one, the VAT row (*С включен ДДС (20%)* when the order's prices include VAT) and **Сума за връщане** / *Refund amount*. For chosen lines (Pro) the figures are the goods only, frozen at confirmation; for a whole-order withdrawal they are the whole order with shipping and fees, read when the screen is shown. Links **Продължи да пазаруваш** / *Continue shopping* and **Нов отказ от договора** / *New withdrawal*. The screen survives a reload.

On **[[aftercare-free-vs-pro|Aftercare Pro]]** the same items screen also carries the **refund-method** choice: **bank transfer** (name + IBAN / BIC) or, when the order was paid by a supporting card gateway, a **card refund**. The free tier collects no refund details; the merchant handles the refund from the admin inbox.

## Storefront behaviour

- **Neutral responses.** Submitting the statement **always** answers „Ако поръчката съществува, изпратихме ви код за потвърждение по имейл.“ and shows the code step. A code is emailed **only when an order with that email and number exists**; nothing about the order's status, payment or invoice is checked, before the code or after it.
- **The code email** is the store's customer two-factor code email, carrying a withdrawal message — see [[aftercare-withdrawals-admin]] for when it does not go out.
- **Eligible-item rules (Pro picker).** Lines already fully withdrawn show **Вече върнато** / *already withdrawn* and can't be re-selected; a line that can only be withdrawn whole shows its remaining quantity with no quantity input; partially-withdrawable lines expose a quantity field capped at the remaining amount. The picker is **bundle-aware** (bundle lines are grouped).
- **Confirmation creates the request.** Confirming builds the withdrawal request (status `pending`), freezes the per-line refund total, stores the **immutable terms snapshot** the customer accepted, **emails the acknowledgement** (durable medium), and **notifies the merchant**. The lifecycle then continues in the admin inbox — see [[aftercare-withdrawals-admin]]. The merchant also sees the request on the order itself, in the **Отказ от договора** box of the order page's sidebar ([[orders-details-returns]]).

## JavaScript behaviour

- Each step posts via AJAX (`js-form-submit-ajax`) and the next step swaps in without a reload.
- **Verification limits** — a code is valid for **10 minutes**; each resend issues a new code (the old one stops working). Resending is limited: too soon shows the wait (*"Изчакайте … сек., преди да поискате нов код."*), too often *"Достигнахте лимита за повторно изпращане на код. Опитайте по-късно."*
- A wrong or expired code shows „Кодът е невалиден или изтекъл.“ and keeps the customer on the step; after repeated wrong entries the flow is cleared and must be started again.

## Customisations available to the merchant

On [[aftercare-settings-setup]]: the floating button, the **terms** and **return-policy** pages ([[page]]) the customer must accept, and the **withdrawal window** (14–365 days). The page texts, its title and description included, are storefront translations (`sf.aftercare.*`).

The merchant cannot change the step sequence, the wording of the Art. 11a confirmation, or the email-code verification — those are fixed by the compliance requirement.

## Theme variations

The page is a module view wrapped in the active theme, so it renders on **all themes**. The item rows reuse the shared return/order-details template; a theme may override the module's templates. On Motivation (`knowledge-freedom`), the account's withdrawals table titles its status column *Status* / *Статус*.

## Known issues / by-design vs bug

- **Guest-accessible — by design.** The Art. 11a statement must be available without an account; ownership is proven by the emailed code instead of login.
- **404 when the app is inactive — by design.** The route only exists while [[apps-aftercare]] is installed and active.

## Related

- [[apps-aftercare]] — the app (hub).
- [[aftercare-settings-setup]] — button, terms pages, window.
- [[aftercare-withdrawals-admin]] — where the resulting request is received and resolved.
- [[aftercare-compliance]] — legal basis, window, terms snapshot.
- [[customer-orders]] — the customer's order history.
- [[headless-storefront-limits]] — the return flow through the Storefront API.
- [[design-navigation-item-types]] — the menu entry that links here.

## Open questions

None — the logged-in shortcut (`/withdrawal/order/{hash}`, Pro, skips the lookup and the code) is on [[aftercare-free-vs-pro]].
