---
type: concept
nav_path: "Concept → CloudCart Admin mobile app → Home, analytics and help"
aliases: ["App home screen", "App insights", "App analytics", "App support", "Customer Service Center in the app", "Account manager in the app", "App notifications inbox", "Начало", "Статистики", "Анализи", "Top products in the app", "Customer value", "Return rate", "Настройки на анализите", "Топ продукти по продажби", "Стойност на клиента", "Процент връщания", "Център за обслужване", "Вашият акаунт мениджър", "Създай тикет", "Резервирай среща", "Обади се", "Известия", "Някои системи са недостъпни", "Platform status", "Network error", "Справката не може да бъде заредена"]
tags: [mobile-app, dashboard, analytics, support, notifications, concepts]
plan_gates: []
created: 2026-10-06
updated: 2026-12-11
source_count: 3
---

# CloudCart Admin app — home, analytics and help

> Part of [[mobile-admin-app]]. See the hub for what the app is and how to get it.

## Definition

Besides orders, the CloudCart Admin app has a **Home** screen with the store's figures, an **Analytics** view, an in-app list of the store's **Notifications**, and a menu with CloudCart's **support contacts**.

## Scope

### Home (Начало)

A greeting by time of day ("Good morning", "Good afternoon", "Good evening"), then:

- **Insights** (Статистики) — **New orders**, **Abandoned orders**, **Out of stock products** and **Total customers**.
- **Sales** and **Store performance** — **Total order income** and **Total orders** for a chosen period, against the **Previous period**.
- Periods: Today, Yesterday, Last 7 days, Last 30 days, Last 90 days, This month, Previous month, Last 3 months, Last year, or **Custom range…**. "No data for this period" when there is nothing to show.
- **Platform status** — "All systems operational" (Всички системи работят нормално) or "Some systems down" (Някои системи са недостъпни), with **View status** (Виж статуса) for details, and "Checking status…" while it loads. Which status source the card reads is set in the app's own code (verify).

### Analytics (Анализи)

**Total sales**, **Conversion rate** and **Sessions** for the chosen period, with **Comparison** (or **No comparison**) and **Custom range**. **Analytics settings** (Настройки на анализите) is in the same section.

The reports include **Top products by units sold** (Топ продукти по продадени бройки), **Top products by sales** (Топ продукти по продажби), **Customer value** (Стойност на клиента), **Average order value**, **Returns over time**, **Net revenue** (Нетни приходи), **Return rate** (Процент връщания) and **Taxes**. The note "Data is displayed according to the default statuses defined in the settings and cannot be changed" applies to them. The full reports are in the web admin's [[analytics]].

### When data does not load

A report that cannot be loaded shows "Could not load this report." (Справката не може да бъде заредена.). The red "Network error. Please check your connection and try again." is not among the app's translated texts, so it appears in English whatever the language (verify). What triggers it, and which addresses the app calls for its figures, is decided in the app's own code, which the wiki does not cover. The web admin in the phone's browser shows the same data meanwhile ([[mobile-admin-app]]).

### Notifications (Известия)

The list of what the store reports to its staff, the same as the bell in the web admin ([[notification-delivery-admin-alerts]]). They are grouped as Important, Success, Errors, Warning, Alerts and Info, and can be marked read one by one or with **Mark all as read**. An empty list reads "Nothing here yet — this is where the store tells you what happened."

These are separate from the **push notifications** that make the phone ring on new orders and status changes; those have their own switches ([[mobile-admin-app-notifications]]).

### Help and contacts

The menu holds CloudCart's support contacts:

| Card | What it offers |
|---|---|
| **Customer Service Center** (Център за обслужване) | "For technical issues and questions related to the CloudCart platform." — **Create ticket** (Създай тикет), **Help center** (Помощен център), and **Book a meeting with the technical support team** (Резервирай среща с екипа за техническа поддръжка). |
| **Your Account Manager** (Вашият акаунт мениджър) | "For questions and inquiries related to sales of services, and new features." — name, **Call** (Обади се), and **Book a meeting with** *name* (Резервирай среща с *name*). When none is assigned: "Currently no Success Manager assigned to your store" (В момента няма назначен акаунт мениджър към вашия магазин). |

The menu also has **Switch store**, **Open admin panel**, **Account** (with **Delete account**), **Privacy policy** and **Sign out** — see [[mobile-admin-app-sign-in]] and [[mobile-admin-app-account-deletion]].

## Contrasts

- **App Home vs. web Dashboard.** The app shows a compact set of figures. The web [[dashboard]] adds widgets and recommendations that are not in the app.
- **In-app notifications vs. push notifications.** The in-app list mirrors the admin's bell and is read when the app is opened. Push notifications reach the phone's lock screen and cover orders only.

## Where it applies

- The app's **Home**, **Analytics**, **Notifications** and **Menu**.
- A feature the store's plan does not include shows "Not included in your current plan" (Не е включено в текущия ви план). On iPhone the app offers no upgrade link; plans are changed in the web admin ([[plan-gates]]).

## Related

- [[mobile-admin-app]] — hub.
- [[dashboard]] — the web admin's dashboard.
- [[analytics]] — the web admin's analytics.
- [[notification-delivery-admin-alerts]] — the bell notifications the app's list mirrors.
- [[mobile-admin-app-notifications]] — push notifications on the phone.
- [[plan-gates]] — features that depend on the plan.

## Open Questions

- Which report shows which figure (verify): the report names come from the app's strings.
- Whether the Insights tiles open the matching lists (for example, out-of-stock products) or are figures only.
- Which period the Home screen opens on.
- What makes the app show "Network error", and which host and endpoints it calls for Home and Analytics.
- Whether the app shows its two **Book a meeting** entries only on plans with the meeting features, as the web [[dashboard]] does: that choice sits in the app's own code.
