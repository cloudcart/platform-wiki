---
type: feature
nav_path: "Design → Nitrogen → (storefront)"
route_name: nitrogen.storefront.overview
route_path: /admin/nitrogen/:storefrontId, /admin/nitrogen/:storefrontId/general, /admin/nitrogen/:storefrontId/environment, /admin/nitrogen/:storefrontId/nova, /admin/nitrogen/:storefrontId/api, /admin/nitrogen/:storefrontId/domains
aliases: ["Nitrogen Overview tab", "Copy this and give it to your AI agent", "Copy the setup instruction", "Agent instruction", "Инструкция за агента", "Develop locally", "Deploy card", "Production deployment state", "No production deployments yet"]
tags: [nitrogen, storefronts, headless, ai-agent, deploy]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 4
---

> Part of [[nitrogen-storefront-overview]].

# Nitrogen storefront page — Overview tab

## Purpose

The **Overview** tab of a Nitrogen storefront: the one instruction the merchant copies for an AI agent, the commands a person runs by hand to develop locally and deploy, and the **Production** card showing the current deployment.

## Where to find it

**Design → Nitrogen** → a storefront's box ([[nitrogen-storefronts]]) → **Overview** (the first tab, `/admin/nitrogen/:storefrontId`). New storefronts open here after [[nitrogen-create-storefront]].

## What the merchant can do here

- Copy the setup instruction for an AI agent.
- Open **Advanced** for the develop-locally and deploy commands.
- Follow the current deployment and open **View all**.

## Settings & fields

### Overview

- After creation, a notice reads *"Storefront created and connected to GitHub."* or *"Storefront created."*
- **Copy this and give it to your AI agent** — *"It sets itself up, runs the commands and designs your storefront with you."* The button **Copy the setup instruction** copies a text the page does not show, then reads *"✓ Copied — now paste it into your agent"*. It can offer backups first, as described on [[ai-agent-connect]].
  - The text tells the agent to follow `design_prompt.md` from the toolkit ([[ai-agent-toolkit]]), lists this storefront's commands, and says how it deploys.
  - On GitHub, it starts from the storefront's own repository and says no deployment token is needed.
  - From the command line, the agent asks the merchant for a deployment token when asked to deploy. The merchant makes one on the **Deployments** tab.
- **Advanced** slides open what a person does by hand: the two cards below.
- **Develop locally** — the commands: `npm install -g @cloudcart/cli`; for a GitHub storefront `git clone` and `npm install`, for a command-line one `cloudcart nitrogen init`; then `cloudcart nitrogen link --storefront "<name>"`, `cloudcart nitrogen env pull`, `npm run dev`.
- **Deploy** — on GitHub: *"Every push to the {branch} branch of {repository} deploys to production."* with **View the runs on GitHub**. From the command line: *"Deploy from the command line with a deployment token, set as CLOUDCART_NOVA_TOKEN in.env."* and `cloudcart nitrogen deploy`. The card's button, **Deployment settings** or **Deployment tokens**, opens the **Deployments** tab.
- **Production** (aside) — the current deployment, with **View all**:

| State | What it says |
|---|---|
| Building | *"GitHub Actions is building and deploying your project."* with **View build logs** |
| Deploying (the upload is under way) | *"The storefront is uploaded. Its address can take a few minutes to answer the first time."* |
| Failed, GitHub | *"The build or deployment encountered an error. Push a new commit to try again."* with **View build logs** |
| Failed, command line | *"The upload was refused. Run the deploy again."* |
| Nothing deployed | *"No production deployments yet"*, then *"Push to the {branch} branch to deploy."* or *"Deploy from the command line to get started."* |
| Live | The badges **Live** and **Current**, a screenshot linking to the storefront, the commit message, the branch, the short commit and the address. |

## Business rules

A deployment token for command-line deploys is made on the **Deployments** tab ([[nitrogen-storefront-overview]]); rules on [[headless-deployment-methods]].

## Related

- [[nitrogen-storefront-overview]] — the storefront page and its other tabs.
- [[ai-agent-connect]] — the setup instruction and backups.
- [[ai-agent-toolkit]] — `design_prompt.md`.
- [[headless-starter]] — the starter the commands work from.
- [[nitrogen-deployments]] — deployment history.
- [[headless-deployment-methods]] — deployment tokens and GitHub.

## Open questions

_None._
