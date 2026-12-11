---
type: feature
nav_path: "Design → Nitrogen → (storefront)"
route_name: nitrogen.storefront.overview
route_path: /admin/nitrogen/:storefrontId, /admin/nitrogen/:storefrontId/general, /admin/nitrogen/:storefrontId/environment, /admin/nitrogen/:storefrontId/nova, /admin/nitrogen/:storefrontId/api, /admin/nitrogen/:storefrontId/domains
aliases: ["Nitrogen storefront page", "Storefront detail", "Storefront settings", "Copy this and give it to your AI agent", "Copy the setup instruction", "Agent instruction", "Инструкция за агента", "Develop locally", "Production address", "Delete storefront", "Environments and variables", "Deployment tokens", "Storefront API tab", "Access scopes", "Domains tab", "Route to this storefront", "Back to the store theme", "Настройки на витрината"]
tags: [nitrogen, storefronts, headless, domains, tokens, staff-permission]
plan_gates: []
created: 2026-05-21
updated: 2026-12-11
source_count: 4
---
# Nitrogen storefront page

## Purpose

This is the page of one Nitrogen storefront. From it the merchant develops and deploys the storefront, renames or deletes it, manages its variables, deployment tokens, Storefront API tokens and their access scopes, and routes a store domain to it.

## Where to find it

A storefront's box on [[nitrogen-storefronts]], under **Design → Nitrogen**. New storefronts open here after [[nitrogen-create-storefront]].

The header shows the storefront's name, its address, an **Active** or **Paused** badge, and the buttons **View storefront** (once it has an address) and **All deployments** ([[nitrogen-deployments]]).

## What the merchant can do here

- Copy one instruction for an AI agent or, under **Advanced**, the commands to develop locally and deploy (**Overview**).
- Rename the storefront, copy its address, delete it (**General**).
- Add, delete and copy custom variables, and read the read-only ones (**Environments and variables**).
- See the deployment source, connect or disconnect a GitHub account, create, turn off and on, and delete deployment tokens (**Deployments**).
- Copy the public token, generate a new private one, and choose each token's access scopes (**Storefront API**).
- Route a store domain to the storefront, or send it back to the theme (**Domains**).

## Aspect pages

- [[nitrogen-storefront-overview-tab]] — the **Overview** tab: the AI-agent setup instruction, the develop-locally and deploy commands, and the Production card's states.
- [[nitrogen-storefront-api-tab]] — the **Storefront API** tab: the two tokens and the **Access scopes** card.
- [[nitrogen-storefront-domains-tab]] — the **Domains** tab and routing a store domain to the storefront or back to the theme.

## Sub-screens

| Tab | Route name | Path |
|-----|------------|------|
| Overview | `nitrogen.storefront.overview` | `/admin/nitrogen/:storefrontId` |
| General | `nitrogen.storefront.general` | `/admin/nitrogen/:storefrontId/general` |
| Environments and variables | `nitrogen.storefront.environment` | `/admin/nitrogen/:storefrontId/environment` |
| Deployments | `nitrogen.storefront.nova` | `/admin/nitrogen/:storefrontId/nova` |
| Storefront API | `nitrogen.storefront.api` | `/admin/nitrogen/:storefrontId/api` |
| Domains | `nitrogen.storefront.domains` | `/admin/nitrogen/:storefrontId/domains` |

The old `/admin/nitrogen/:storefrontId/customer-account` address opens **General**: sign-in by email code needs nothing set up (see [[headless-customer-accounts]]).

## Settings & fields

### Overview

The **Overview** tab gives one instruction to copy for an AI agent (**Copy the setup instruction**), the **Advanced** commands to develop locally and deploy, and the **Production** card with the current deployment's state. Full text and states on [[nitrogen-storefront-overview-tab]].

### General

| Field | What it does |
|---|---|
| **Storefront name** | At most 255 characters, with a counter. *"How the admin and the CLI name this storefront: cloudcart nitrogen link --storefront takes it."* **Save** works once the name has changed. |
| **Production address** | *"Where Nova serves this storefront. A store domain can be routed to it under Domains."* Read-only, with a copy button. |
| **Delete storefront** | *"Removes the storefront from Nova with its address, deployments and tokens. A domain routed to it shows the store's theme again. This can't be undone."* The merchant types the storefront's name to confirm. *"The repository on GitHub is not touched."* |

### Environments and variables

- **Production** — the branch, or *"Deployed from the command line"*, and the address. *"The variables are bound to the storefront when it is deployed: a change takes effect with the next deploy."*
- **Custom variables** — *"Your storefront's own settings and keys. A secret's value stays hidden here; cloudcart nitrogen env pull writes it to.env."* Columns **Key**, **Value**, **Environment**, and a delete action. Clicking a value copies it; a secret shows as dots. **Add variable** asks for **Key** (*"Upper-case letters, digits and underscores, starting with a letter."*), **Value**, **Environment** (**All environments** or **Production**) and **Secret** (*"Its value is hidden in the admin once saved."*). Empty: *"No custom variables yet."*
- **Read-only variables** — *"Set by CloudCart for every environment of this storefront. Its secret values reach your project only through the CLI's env pull."* The platform's own secrets are not listed here. The public token is shown.

Key rules, the names and the limits are on [[headless-environment-variables]].

### Deployments

- **Source** — the repository and branch, with *"A push to the production branch builds the storefront on GitHub Actions and deploys it."*; or `cloudcart nitrogen deploy`, with *"The storefront is deployed from the command line, with a deployment token."*
- **GitHub account** (GitHub storefronts) — *"The admin reads the workflow's runs with it, to show how a deploy goes."* Shows *"No GitHub account connected"* with **Connect GitHub**, or the account's name with **Connected** and **Disconnect**. Disconnecting warns: *"Your GitHub account is removed from this admin: it stops reading the workflow's runs for you, and you can't make a storefront from a repository until you connect again. Deploys from GitHub go on: they use the token in the repository's secrets."*
- **Deployment tokens** — **Create token** asks for a **Token name** (at most 100 characters) and shows the new token once. Columns **Name**, **Token**, **Last used**, **Created**, **Active** (a switch that turns the token off and on), and a delete action. Up to 10. On a GitHub storefront, turning off or deleting **Default** stops the deploys from GitHub. Rules on [[headless-deployment-methods]].

### Storefront API

The public and private access tokens, **Generate new token**, and the **Access scopes** card with a **Public** and a **Private** switch per scope. Fields, messages and rules on [[nitrogen-storefront-api-tab]].

## Business rules

### Domains and routing

The **Domains** tab lists the store's domains and what each serves; **Route to this storefront** and **Back to the store theme** switch a domain between this storefront and the theme. Table, confirmations and warnings on [[nitrogen-storefront-domains-tab]].

### A variable change waits for a deploy

Saving or deleting a variable changes nothing on the live storefront until its next deploy. The delete confirmation says so: *"The deployed storefront keeps it until its next deploy."*

### The Nitrogen Storefronts permission is required

Every tab needs the **Nitrogen Storefronts** permission. The store owner always has it; a moderator has it only when it is granted in [[settings-staff]]. Without it the calls are refused with HTTP 403. See [[nitrogen]].

## Related

- [[nitrogen]] — Nitrogen hub.
- [[nitrogen-storefront-overview-tab]] — Overview tab.
- [[nitrogen-storefront-api-tab]] — Storefront API tab and access scopes.
- [[nitrogen-storefront-domains-tab]] — Domains tab and domain routing.
- [[headless-starter]] — the starter the commands on **Overview** work from.
- [[nitrogen-storefronts]] — the list of storefronts.
- [[nitrogen-deployments]] — deployment history.
- [[headless-storefront]] — the Nitrogen model.
- [[headless-storefront-api]] — endpoint, headers, tokens.
- [[headless-nova-platform]] — hosting, address, routing a domain.
- [[headless-environment-variables]] — variables.
- [[headless-deployment-methods]] — deployment tokens and GitHub.
- [[settings-domains]] — where a domain joins the store.

## Open questions

_None._
