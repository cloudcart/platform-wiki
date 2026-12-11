---
type: feature
nav_path: "Apps → GDPR → Cookies → Google Consent Mode"
route_name: apps.gdpr.cookies
route_path: /admin/apps/gdpr/cookies
aliases: ["Google Consent Mode", "Google Consent Mode v2", "Advanced mode", "Consent Mode Advanced", "Consent Mode Basic", "consent_mode_advanced", "cookieless pings", "consent_mode_for_traffic", "Consent Mode subscription gating", "gdpr:activate-gc"]
tags: [apps, gdpr, compliance, cookies, consent, google, storefront]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 4
---
# GDPR — Cookies: Google Consent Mode v2

> Part of [[apps-gdpr-cookies]]. See the hub for the other aspects (bar & wall, groups, definitions, consent state).

## Purpose

This aspect documents CloudCart's **first-class support for Google Consent Mode v2** — the dedicated `consent_mode_for_traffic` cookie group that, when activated, emits consent signals to Google's tags (Ads / Analytics / Floodlight). It covers what the group does, why it defaults to off, and the subscription gating that restricts activation to recurring plans. The group sits alongside the standard taxonomy on [[apps-gdpr-cookies-groups]]; the script-firing consequences of a consent signal are on [[apps-gdpr-overview-script-gating]].

## Where to find it

Sidebar → Apps → GDPR → **Cookies tab** (`/admin/apps/gdpr/cookies`). The **Google Consent Mode** group (`consent_mode_for_traffic`) appears among the cookie groups. It is only exposed when the GDPR app is active AND the group is activated. Help URLs (EN / BG / EL / RO) for setting up Consent Mode are surfaced in the settings UI.

## What the merchant can do here

- Activate the `consent_mode_for_traffic` group to enable Google Consent Mode v2 signalling.
- Choose Basic or Advanced mode with the group's **Advanced mode** switch.
- Edit its customer-facing label and description like any other group.
- Acknowledge the implications when activating (a confirmation flow gates the toggle).

## Settings & fields

### The `consent_mode_for_traffic` group

| Property | Value |
|---|---|
| Group key | `consent_mode_for_traffic` |
| Default state | **no** as shipped — explicit opt-in required (unlike the other 4 groups, which ship as yes); the merchant can change it |
| Customer-facing label | Google Consent Mode |
| Purpose | Emits Consent Mode v2 signals to Google Ads / Analytics / Floodlight tags when the visitor accepts |

With the Default state off, until the visitor explicitly accepts, the consent state for this group is "no consent": Google's signals stay denied. In Basic mode the Google tags wait for this group and stay silent; in Advanced mode they run with consent denied (below). If the merchant saves the group's **Default state** on, it counts as accepted before the visitor answers, in the storefront's consent settings and in the store's server checks, so Google reporting is no longer held back on the first page (since 09.11.2026; before, this group always started refused). Merchants who need opt-in consent keep it off. See [[apps-gdpr-cookies-consent-state]].

### Advanced mode

The group's edit form shows an **Advanced mode** switch while the group is active, and the Cookies tab shows its state beside **Default state**. Help text: *"Load the Google tag before the visitor answers. While consent is refused or not yet given, Google receives cookieless signals for conversion modelling, and no Google Analytics or Google Ads cookies are set."*

| Mode | Google tag (Google Analytics 4, Google Ads) before the visitor accepts |
|---|---|
| **Basic** (switch off) | Not loaded. It loads, and its events start, once the visitor accepts the group. |
| **Advanced** (switch on) | Loaded on the first page with every consent type denied. Google receives cookieless pings and sets no Analytics or Ads cookies; ad click identifiers are redacted while ad storage is denied. |

Advanced mode is **on** for stores that install the GDPR app from 03.12.2026; stores that had the app before stay on Basic until the merchant switches it on. It applies only while the Google Consent Mode group is active. The older Universal Analytics tag does not support Consent Mode and always waits for consent.

## Business rules

### Activation requires acknowledgement

When the merchant activates the group, the cookie-group validation applies a special check: the `field 'consent_mode_for_traffic.active'` validation surfaces a confirmation flow requiring the merchant to acknowledge the implications before the group goes live.

### Activation is gated by subscription type (402 for one-time purchases)

When the merchant tries to activate `consent_mode_for_traffic`, the platform checks the GDPR app subscription. **One-time purchase (legacy `billing_period == 'once'`) subscriptions get a `402 Payment Required` response** prompting the merchant to upgrade to a recurring plan — Consent Mode is available only on recurring-subscription plans. There is also a CLI command `gdpr:activate-gc` that bulk-activates Consent Mode for all sites whose subscription qualifies.

### Storefront signalling

When the group is activated, every page first sets all Google consent types to denied. When the group counts as accepted at page load (an earlier acceptance, or a **Default state** saved on before any answer), the same page load then sends the update granting every type, so Google sees the denied default followed at once by granted. After that the consent update follows each answer the visitor saves on the page: accepting the group grants consent, and refusing it or later withdrawing it sends denied again, so a tag already running stops using cookies. The downstream effect on whether tracking scripts fire is documented on [[apps-gdpr-overview-script-gating]]. A headless storefront reads the mode from the Storefront API (`CookieConsent.googleConsentMode`: `BASIC` / `ADVANCED`, null without the group) — see [[headless-analytics-consent]].

## Related

- [[apps-gdpr-cookies]] — hub.
- [[apps-gdpr-cookies-groups]] — the standard cookie groups taxonomy this group belongs to.
- [[apps-gdpr-cookies-consent-state]] — how the default-off state is stored in the consent cookie (referenced inline above).
- [[apps-gdpr-overview-script-gating]] — how a consent signal gates Google's tracking scripts (referenced inline above).
- [[apps-google-analytics]] / [[apps-google-tags]] / [[apps-google-dynamic]] — Google integrations that respond to Consent Mode signals.

## Open questions

None.
