---
type: feature
nav_path: "Settings → Payment methods → Smart UCF → Financing"
route_name: apps.smart_ucf.financing
route_path: /admin/payment-providers/smart_ucf/financing
aliases: ["Check with SMART and save", "SMART has no code", "SMART does not offer months", "Could not reach SMART", "Some credit offers no longer work", "not offered by SMART", "Smart UCF code withdrawn", "Провери в SMART и запази"]
tags: [paymentproviders, payment-providers, smart-ucf, ucfin, credit, installments, unicredit, bulgaria]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 1
---

> Part of [[payment-providers-smart-ucf]]; an aspect of the [[smart-ucf-financing|Financing tab]].

# Smart UCF — Financing tab: the SMART check and dropped codes

## Purpose

How the **Financing** tab checks its codes and terms against what UniCredit Consumer Financing's system (SMART) offers the store: the errors a save can return, and the warnings shown when SMART has dropped a code or term the store still uses.

## Where to find it

Settings → **Payment methods** → **Smart UCF** → **Financing** tab (`/admin/payment-providers/smart_ucf/financing`), on **Check with SMART and save** and on every load of the tab.

## What the merchant can do here

- Read why a save was refused, and fix the code or terms named.
- See which default, promotional and scheme settings SMART no longer accepts, and open the schemes with **Open the schemes**.

## Settings & fields

The fields themselves are described on [[smart-ucf-financing]]. This aspect covers the messages around them.

## Business rules

### The save is checked with SMART

The codes and terms are checked against what SMART offers the store right now. If anything does not match, nothing is saved and the field shows why, for example *"SMART has no code "{cop}" for this merchant."*, *"SMART does not offer {terms} months for code "{cop}". It offers {offered}."*, *"Terms {terms} are outside the allowed {min}–{max} months."*. If SMART cannot be reached: *"Could not reach SMART to check the configuration. Nothing was saved. Try again in a minute."*

A code with **no terms picked** is checked as every term SMART offers for it within the platform limits, and stays saved as "no terms picked". (Earlier, a converted store with empty terms could not save the tab and got *"Choose at least one term."*)

### Codes SMART no longer offers

UCF withdraws codes and terms over time. A product whose code is gone gets no credit offer on the storefront, with no error for the shopper. Every time the tab opens, the saved settings and all scheme rows are checked against SMART:

- A warning **Some credit offers no longer work** lists what is wrong with the default and promotional codes, and how many standard and promotional scheme rows need attention, with an **Open the schemes** button.
- The code pickers list only codes SMART offers. A code SMART dropped stays on its field marked *"(not offered by SMART)"*, with *"SMART no longer offers this code, so products that use it get no credit offer. Choose another code."*
- The term pickers list only the code's SMART terms, and changing the code drops the terms it does not offer.

Only codes the store has as **active** on [[smart-ucf-codes]] can be chosen.

## Related

- [[payment-providers-smart-ucf]] — hub.
- [[smart-ucf-financing]] — the Financing tab's fields.
- [[smart-ucf-codes]] — the codes that can be chosen, and which SMART still offers.
- [[smart-ucf-schemes]] — scheme rows flagged by the same check.

## Open questions

- None specific to this aspect; see [[smart-ucf-financing]] and the hub.
