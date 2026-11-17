---
type: concept
nav_path: "Profile menu → Appearance"
aliases: ["Appearance", "Външен вид", "Admin dark mode", "Dark mode", "Dark theme", "Night mode", "Тъмна тема", "Тъмен режим", "Нощен режим", "Light theme", "Светла тема", "System theme", "Светла", "Тъмна", "Система", "Admin theme", "Тема на админ панела", "Цветова тема", "How do I turn on dark mode in the admin"]
tags: [admin, appearance, theme, dark-mode, profile-menu, accessibility, concepts]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 1
---

# Admin appearance (light / dark theme)

## Definition

Since 12.11.2026 the admin panel can be shown in a **light** or a **dark** colour theme. Each person picks it for themselves in the profile menu, under **Appearance** (**Външен вид**), with three choices:

| Choice | Icon | Bulgarian (older screens' menu) | What it does |
|---|---|---|---|
| **Light** | sun | **Светла** | The usual light admin. **This is the default.** |
| **Dark** | moon | **Тъмна** | Dark backgrounds, light text, on every admin screen. |
| **System** | monitor | **Система** | Follows the computer's or phone's own light / dark setting, and changes with it while the admin is open. |

The switch shows the three icons only; the names appear as a tooltip on hover. It changes only how the admin panel looks: nothing about the store, its storefront or its data changes, and nothing is saved on the store.

On the same day the light theme's grey text, links and purple text were made slightly darker so they read more easily (they meet the WCAG AA contrast level, a common accessibility standard).

## Where to find it

Click your name and picture at the bottom of the left menu (in a narrow window, at the top of the screen) → row **Appearance** (**Външен вид**) → click the sun, the moon or the monitor. The theme changes at once, without reloading. The older admin screens that still have their own menu carry the same row.

Everyone who signs in to the admin sees it: the Owner and every Moderator. It needs no permission and no plan.

## Scope

### The choice belongs to the browser, not to the person

The choice is remembered **in this browser** for this store's admin address, for a year. It is not stored on the administrator's account, so:

- another browser, another computer or phone, a private window, or a browser whose site data was cleared starts on **Light** again;
- two people who share one browser on the same store share the choice;
- another store's admin, at its own address, keeps its own choice.

Other admin tabs open in the same browser follow the change at once (the older screens reload themselves to do so). The theme is applied before the page draws, so a dark admin does not flash white while loading.

### What follows the theme

Every admin screen, the modern ones and the older ones (for example the orders list and the order details), including menus, tables, forms, side panels and pop-up windows, charts, date pickers, the text editor's toolbar, the code editor and the Google maps (delivery zones, addresses). A few maps change only after the page is reloaded. Logos of third-party apps sit on a light plate in dark so they stay visible. The Dashboard's **Backup banner** ([[dashboard]]) is readable in both themes: its description is light text on the purple banner like its title (since 16.11.2026; it used to be purple on purple).

### What stays as it is

- **The admin sign-in page** (and the password pages): always light.
- **The writing area of the text editor** stays white, because it shows the content the way the storefront shows it.
- **Previews of the storefront and of e-mails**, and the drag-and-drop **page builder**: they show the store and the message as customers see them.
- **Invoices, credit notes, shipping documents** and every **e-mail** the store sends: unchanged documents.
- **The invoice preview** in Settings → Invoicing (the template preview and the window that opens when a section of it is clicked, [[settings-invoicing-template-editor]]): white with dark text in the dark theme too, because the invoice is printed and sent as it looks in light. Since 16.11.2026; before, the preview turned dark and its logo and text could disappear.
- **Product photos and other images** are not recoloured; featured-app banners keep their own colours.
- **The storefront** itself: the admin theme never reaches it. A storefront's look is set in its design ([[design-theme-editor]]).
- **The CloudCart Admin phone app** ([[mobile-admin-app]]): a separate app, not governed by this switch.

## Contrasts

- **Admin theme vs storefront design** — this switch is personal and admin-only. Colours and fonts customers see are the store's design settings ([[design-theme-editor]]); some storefront widgets have their own "dark" style, which is unrelated.
- **Admin theme vs admin language** — the language of the admin is a store setting ([[settings-general]]); the theme is a per-browser choice.

## Where it applies

- [[account]] — the profile menu that holds the switch.
- [[admin-sidebar-navigation]] — the left menu at whose bottom the profile menu sits.
- Every admin screen.

## Related

- [[account]] — Admin profile and the profile menu.
- [[admin-sidebar-navigation]] — left menu structure.
- [[merchant-roles]] — Owner and Moderators both have the switch.
- [[mobile-admin-app]] — the separate phone app.
- [[design-theme-editor]] — the storefront's own colours.

## Open Questions

- The Bulgarian words on the modern admin screens. The older screens' menu reads **Външен вид**, **Светла**, **Тъмна**, **Система** (the platform's own texts). The modern screens look up *Appearance*, *Light*, *Dark* and *System* in the admin's translation store, which CloudCart keeps in its database, not in the code; the copy checked on 2026-11-17 has no entry for them. A word with no entry shows in English. Only a Bulgarian admin shows which words the live store holds.
