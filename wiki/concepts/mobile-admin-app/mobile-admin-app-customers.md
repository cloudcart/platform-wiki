---
type: concept
nav_path: "Concept → CloudCart Admin mobile app → Customers"
aliases: ["Customers in the app", "Customers on the phone", "Add customer from the app", "Import customers from the phone", "Export customers from the phone", "Wallet in the app", "Approve wallet credit in the app", "Address lookup in the app", "Клиенти в приложението", "Добави клиент", "Импортирай клиенти", "Експортирай клиенти", "Портфейл", "Блокирай", "Смени група", "Съпоставяне на колоните"]
tags: [mobile-app, customers, import, export, wallet, concepts]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 3
---

# CloudCart Admin app — customers

> Part of [[mobile-admin-app]]. See the hub for what the app is and how to get it.

## Definition

The CloudCart Admin app has a **Customers** (Клиенти) section for the store's customers: the list, a customer's details, adding and changing customers, their wallet, and import and export of the customer list. It works on the same customers as the web admin's [[customers]], through the [[admin-graphql-api]], so the staff permissions are the same.

Described from the app's screen texts and the operations it calls, both added to the platform on 02–04.11.2026. The app version that first shows the section is not known from the platform: see Open Questions.

## Scope

### The list

- Sort (**Sort customers**, *Сортирай клиентите*): among them **Most orders** (*Най-много поръчки*) and **Most spent** (*Най-много похарчени*). The admin API behind the list can sort by date added, last change, name, e-mail, number of completed orders and their value, either way.
- **Select customers** (Избери клиенти), then act on all of them: **Add tags** (Добави тагове, existing tags are kept), **Change group** (Смени група, moves all into one group), **Block** / **Unblock** (Блокирай / Деблокирай, the web admin's ban), **Change password** (all selected customers get the same new password) and **Delete**. Customers the action cannot change are counted in the message.
- **Add customer** (Добави клиент): name, e-mail, **Accept marketing** (Приемане на маркетинг), customer tag and group. The password may stay empty: *"If left empty, the customer gets an email to set their own."*

### A customer's details

- **Addresses** (Адреси): add, edit, delete, and **Set as default** (Задай по подразбиране). Address lookup, below, fills the fields.
- **Custom fields** (Допълнителни полета) and **Metafields** (Метаполета). With no customer metafield definitions the app points to Settings → Metaobjects in the web admin.
- **Note**: *"Only your team sees this. The customer never does."*
- **Products** the customer bought, **Payments** (Плащания), the order breakdown, and **Reviews** (Ревюта) when the Product Review app is installed: publish, hide or delete a review.
- **Wallet** (Портфейл), for a customer who is not a guest: the balance and every credit, with **Approve** (Одобри) and **Reject** (Отхвърли, a reason is required) for pending credits, and delete for a credit added by hand that is not spent. These follow the rules of [[virtual-wallet-transactions]] and need the **Orders** permission.
- **Open in admin panel** (Отвори в админ панела) opens the same customer in the web admin.

### Address lookup

While typing an address, the app suggests matching addresses from Google and fills country, region, city, street, number and postcode from the one picked. It uses the store's own Google Maps key from [[settings-cart]], which stays on CloudCart's server. Without a key, or when Google refuses the key, there are no suggestions and the address is typed by hand. Suggestions come in the admin's language.

### Export

**Export customers** (Експортирай клиенти) makes the same file as the web admin's [[customers-export]], including the metafield columns and the formula guard ([[csv-exports]]). It can be limited to blocked or not blocked customers and to one group.

1. When CloudCart's code step is on, the app asks for a code: *"Enter the code we sent to:email."* or *"Enter the code from your authenticator app."* Ten wrong codes within ten minutes answer *"Too many attempts. Please try again in a few minutes."*
2. A small export comes back at once and is saved or shared from the phone (*"File saved: :name"*). A large one goes to the queue: *"The export is being processed. You will receive an email with the download link."*

### Import

**Import customers** (Импортирай клиенти) runs the same import as [[customers-import]]:

1. The code, as for the export.
2. **CSV file**: choose the file, tick *"The first row contains column names"* when it has a header, and pick the group imported customers join. A file over **10 MB** is refused: *"The file is too large. Please import it from the admin panel."*
3. **Match the columns** (Съпоставяне на колоните): for each field, the column of the file that fills it, or *Not imported*. E-mail is required.
4. **Start import** (Започни импорта). The app shows *":complete of:total rows"*; *"You can leave this screen. The import continues in the background."*
5. **Cancel import** (Отмени импорта) stops it: *"Customers already imported stay in your store."*

Only one import runs at a time in a store, whatever its kind ([[customers-import-concurrency]]): *"Another import is already running. Please cancel it before starting a new one."*

## Contrasts

- **App vs web admin** — the same customers, rules and permissions. The web admin has more: custom field and group definitions, and imports over 10 MB.
- **Export permission** — the app checks the same boxes as the web admin: **Customers**, the **Customers** → **Customers** group, or **Customers Export** / **Customers Import** ([[customers-export-plan-permissions]]).

## Where it applies

- [[customers]] — the web admin's customer list.
- [[customers-details]] — a customer's page in the web admin.
- [[customers-export]] and [[customers-import]] — the same export and import.
- [[virtual-wallet-transactions]] — approving and rejecting wallet credits.

## Related

- [[mobile-admin-app]] — hub.
- [[mobile-admin-app-sign-in]] — signing in, for owners and Moderators.
- [[admin-graphql-api]] — the API the app works through.
- [[csv-exports]] — the code step and the cells of the export.
- [[settings-staff]] — the permissions a Moderator needs.

## Open Questions

- The app version that first has the Customers section, and its release to the App Store and Google Play. Version numbers and releases are in the app's own code and store listings, not in the platform's code, and the admin API has no minimum app version or feature switch for the section (checked 2026-11-17).
- The full list of sort orders the app offers on the customer list. The app's text catalogue names only **Most orders** and **Most spent** for customers; the list itself is in the app's own code.
