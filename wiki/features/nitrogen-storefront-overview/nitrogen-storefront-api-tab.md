---
type: feature
nav_path: "Design → Nitrogen → (storefront) → Storefront API"
route_name: nitrogen.storefront.api
route_path: /admin/nitrogen/:storefrontId/api
aliases: ["Storefront API tab", "Nitrogen Storefront API tab", "Access scopes", "Access scopes card", "Public access token", "Private access token", "Generate new token", "Generate new private token", "Server only", "Access scopes saved", "Токени на витрината", "Права на токените"]
tags: [nitrogen, storefronts, headless, tokens, scopes]
plan_gates: []
created: 2026-12-11
updated: 2026-12-11
source_count: 2
---

> Part of [[nitrogen-storefront-overview]].

# Nitrogen storefront page — Storefront API tab

## Purpose

The **Storefront API** tab of a Nitrogen storefront: its public and private access tokens, a new private token when one is needed, and the **Access scopes** card, where the merchant chooses what each token may read and change.

## Where to find it

**Design → Nitrogen** → a storefront's box ([[nitrogen-storefronts]]) → **Storefront API** (`/admin/nitrogen/:storefrontId/api`).

## What the merchant can do here

- Copy the public access token.
- Generate a new private access token.
- Turn each scope on or off for the public token and for the private token, and save both sets together.

## Settings & fields

### Public access token

*"Sent with every Storefront API request, from the browser too. It is the PUBLIC_STOREFRONT_API_TOKEN variable."* Shown in full, with a copy button. It has no replace button.

### Private access token

*"Sent only from the storefront's server, never to a browser. It is the PRIVATE_STOREFRONT_API_TOKEN variable."* Shown masked, or *"Not generated"*. A link opens **Environments and variables**.

**Generate new token** asks first: *"The new token replaces the current one at once. A storefront on Nitrogen 2 sends it with every Storefront API request: one deployed with the old token is refused until it is deployed again. Deploy right after, and run cloudcart nitrogen env pull where you develop."* The new token then shows once, in a **New private token** window, with the warning *"Copy this value now. You won't be able to see it again."* and a **Done** button.

### Access scopes

*"What each token may read and change. Anyone can read what the public token reads: it reaches browsers. Stock counts are for the server only."*

The scopes are listed in groups (**Products**, **Reviews**, **Content**, **Cart and checkout**, **Customers**, **Orders**, **Marketing and analytics** and others). Each row gives the scope's name and a short description, and two columns:

| Column | What it holds |
|---|---|
| **Public** | A switch for the public token. For **Read product inventory** it shows **Server only** instead: stock counts are never given to the public token. |
| **Private** | A switch for the private token. |

**Save** works once a switch has changed, and saves both sets; the admin then says *"Access scopes saved"*. Each scope, its default and the fields it opens are on [[headless-storefront-api-scopes]].

## Business rules

### A change applies from the next request

The Storefront API reads the saved sets on its next request. Unlike a variable, a scope change needs no deploy.

### A scope that may not be public is refused

A public set with a scope that may never be public is refused: *"The %s scope cannot be given to the public token: whatever it reads, anyone can read."* A name the catalogue does not know is refused with *"Invalid storefront scope: %s"*.

### What an unchecked switch does

A field outside the caller's set answers null, with an `ACCESS_DENIED` error naming the scope; the rest of the page's query still runs. A storefront that needs stock counts, product tags or discount dates in the browser either reads them on its server with the private token, or gets the scope turned on here for the public token (stock counts excepted). See [[headless-storefront-api-scopes]].

### Storefronts made before 10.12.2026

When the scopes started to be checked, each existing storefront's private set got every scope and its public token's set dropped to the defaults. The card shows those sets.

### Permission

Like every tab of the storefront, it needs the **Nitrogen Storefronts** permission ([[nitrogen]]).

## Related

- [[nitrogen-storefront-overview]] — the storefront page and its other tabs.
- [[headless-storefront-api-scopes]] — the scope catalogue, its defaults and refusals.
- [[headless-storefront-api]] — the endpoint, the headers and the token rules.
- [[headless-environment-variables]] — `PUBLIC_STOREFRONT_API_TOKEN` and `PRIVATE_STOREFRONT_API_TOKEN`.

## Open questions

_None._
