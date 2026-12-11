---
type: concept
nav_path: "Concept → Admin GraphQL API → Permissions and token scopes"
aliases: ["Admin GraphQL permissions", "Admin GraphQL token scopes", "GraphQL staff permissions", "Custom Permissions token on GraphQL", "Full Access for token management", "Права на модератор през API"]
tags: [api, graphql, admin, permissions, pat-token, concepts]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 6
---

> Part of [[admin-graphql-api]]. Which staff permission a signed-in admin needs, and which scope a personal access token needs, for each kind of work on the Admin GraphQL API.

# Admin GraphQL API — permissions and token scopes

## Definition

Every query and mutation on the Admin GraphQL API states what it needs. A signed-in admin is held to their staff permissions; a personal access token acts as the store owner and is held to its access level.

## Scope

### Permissions

Staff permissions apply on Admin GraphQL. The permissions are the ones set in [[settings-staff-permissions-tree]], and each operation follows one of four rules:

- **Permission sections.** The operation lists the sections the matching admin screen uses. Holding any one of them is enough.
- **Store owner only.** Listing, creating, changing, switching off and deleting personal access tokens. A token doing this needs **Full Access** (below).
- **Any signed-in admin.** The admin's own account, notifications and saved filters, reference lists such as countries, and the status of a background job.
- **Checked by the operation itself.** Metafields and metaobjects ([[metafields-permissions]]), smart collections ([[smart-collections-admin-api]]), and the Nitrogen private token.

The store owner passes every check.

The common sections:

| Work | Staff permission (any one) |
|---|---|
| Orders | **Orders** |
| Customers, including export and import | **Customers** |
| Products | **Products**, or Products → **Products** |
| Shipping setup | **Settings**, or Settings → **Shipping** |
| Email templates | **Marketing** |
| Staff accounts | **Settings**, or Settings → **Staff** |
| API keys | **Settings**, or Settings → **API keys** |
| Store logos | **Settings**, or Settings → **General** |
| Clearing cached storefront pages (`purgeStorefrontCache`) | **My store**, or My store → **Themes** |
| Theme Editor variables (`themeSettings`, `updateThemeVariables`, `resetThemeVariables`) | **My store** |
| Switching the active theme (`changeStorefrontTemplate`) | **My store**, or My store → **Themes** |
| Nitrogen storefronts: listing, private token, variables | **Nitrogen** |

A moderator allowed only Products can work on products through the API, and is refused discounts and orders. To have a script or agent work within a part of the store, use a token with **Custom Permissions**, or a browser sign-in of a staff member whose permissions cover only those sections.

Plan limits apply as well: an operation whose feature the plan restricts is refused ([[plan-gates]]).

### Token scopes

A personal access token acts as the owner, so it passes the permission check, and is then held to its access level ([[settings-pat-tokens-scopes]]):

- **Full Access** reaches everything.
- **Read Only** reads everything and changes nothing.
- **Custom Permissions** reaches what was selected. A read accepts the scope or its read form, such as `products:read`. A change needs the scope itself, and a token with only read scopes changes nothing.

| Work | Scope |
|---|---|
| Orders | `orders` |
| Products | `products` |
| A product's stock | `inventory` |
| Customers and subscribers | `customers` |
| Discounts | `discounts` |
| Blog | `blog` |
| Store webhooks | `webhooks` |
| Settings, store, apps, reports, Nitrogen and the rest of marketing | `settings` |
| Dashboard | None |

Clearing cached storefront pages takes `settings`; it is a change, so a Read Only token is refused. Theme Editor variables and switching the theme take `settings` as well. Every Nitrogen call takes `settings` too: a Read Only token can list storefronts, while reading or replacing the private token and setting variables need Full Access or a Custom Permissions token with `settings` ([[headless-storefront-api]]). Custom Permissions has no separate Nitrogen area.

An operation whose sections span two areas, such as shipping (orders and settings), takes either scope. An operation with no section, such as the admin's own account, is held only to the rule on changes. Operations that check themselves apply their own scopes: [[metafields-permissions]].

**Token management needs Full Access**, reads included: the token list, one token, the scope list, and creating, changing, switching off and deleting tokens. A narrower token is refused, so it cannot make itself a wider one or read the other tokens. Deleting the owner's account through the admin's REST API, which closes every store the owner has ([[mobile-admin-app-account-deletion]]), needs Full Access as well. Until 3 November 2026 any token could do both.

The token list answers `isValid` (switched on and not expired) and `isExpired` for each token; until 3 November 2026 both were always empty.

## Contrasts

- **Staff permission vs token scope** — a browser or app sign-in is checked against the admin's staff permissions; a personal access token passes the permission check as the owner and is then checked against its scopes.
- **Read Only vs Custom Permissions with read scopes** — neither changes anything; Custom Permissions reaches only the selected areas.

## Where it applies

- [[settings-staff-permissions-tree]] — where the staff permissions are set.
- [[settings-pat-tokens-scopes]] — a token's access level.
- [[metafields-permissions]] — operations that check themselves.
- [[plan-gates]] — plan limits on top of permissions.

## Related

- [[admin-graphql-api]] — the API overview and sign-in types.
- [[admin-graphql-api-limits-refusals-jobs]] — the refusal a missing permission or scope returns.
- [[settings-staff]] — where permissions are granted.
- [[settings-pat-tokens]] — the owner's tokens.
- [[mobile-admin-app-account-deletion]] — account deletion, which needs Full Access.

## Open Questions

None.
