---
type: feature
nav_path: "Settings → Payment methods → Smart UCF → Online product codes"
route_name: apps.smart_ucf.cops
route_path: /admin/payment-providers/smart_ucf/codes
aliases: ["UCF online product codes", "UCF COP", "UCFin codes", "Add codes from SMART", "Codes not offered by SMART", "Кодове на онлайн продукти", "КОП", "Добави кодовете от SMART"]
tags: [paymentproviders, payment-providers, smart-ucf, ucfin, credit, installments, unicredit, bulgaria]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 1
---

> Part of [[payment-providers-smart-ucf]]. See the hub for the other tabs.

# Smart UCF — Online product codes tab

## Purpose

The list of online product codes (КОП) UniCredit Consumer Financing issued to the store. A code is UCF's financing product: it decides which terms and interest the shopper gets. Only codes that are **active** here can be chosen on the [[smart-ucf-financing|Financing]] tab and in the [[smart-ucf-schemes|schemes]]. The tab also shows, for each code, whether UCF's system (SMART) still offers it and with which terms.

## Where to find it

Settings → **Payment methods** → **Smart UCF** → **Online product codes** tab (`/admin/payment-providers/smart_ucf/codes`).

## What the merchant can do here

- **Add codes from SMART**: adds every code SMART finances for the store that is not on the list yet. Nothing is removed or switched off.
- **Add code** by hand, exactly as in the UCF contract (for example *POS CEL 103*), with an optional name.
- Rename a code (the code itself cannot be changed after it is added).
- Switch a code **Active** on or off.

## Settings & fields

| Column / field | What it shows or does | Notes |
|---|---|---|
| **Code** | The code as UCF issued it. | Latin letters, digits and symbols only: *"The code may contain only Latin letters, digits and symbols."* A duplicate: *"This code is already in the list."* |
| **Name** | The merchant's own name for the code. | Optional. |
| **SMART** | **In SMART** or **Not in SMART**; a dash when SMART could not be asked. | |
| **Terms (months)** | The terms SMART offers for the code. | |
| **0% terms** | The terms SMART offers at 0% interest. | |
| **Active** | Whether the code can be chosen in the Financing and schemes tabs. | Codes are never deleted; switch off the ones UCF withdrew. |

## Business rules

### Codes SMART no longer offers

When an active code is not offered by SMART any more, the tab shows *"{count} active codes are not offered by SMART"*, naming them: they cannot be chosen any more, and products whose scheme or default uses one get **no credit offer** on the storefront. The fix is to replace the code on the [[smart-ucf-financing|Financing]] tab and in the [[smart-ucf-schemes|scheme rows]] that use it, then switch it off here. The Financing and scheme tabs mark the same problems on load.

### When SMART cannot be reached

The tab shows *"SMART could not be reached"*: the list is what the store has saved, and the SMART column fills in again once SMART answers. **Add codes from SMART** then fails with *"Could not reach SMART to check the configuration. Nothing was saved. Try again in a minute."*

## Related

- [[payment-providers-smart-ucf]] — hub.
- [[smart-ucf-financing]] — default and promotional codes.
- [[smart-ucf-schemes]] — codes per category and product.
- [[smart-ucf-storefront]] — what the shopper sees when a product has no code.

## Open questions

- The Bulgarian column labels: not in the code or any translation seed; the admin reads them from its production translation table. The Bulgarian names in the aliases (**Кодове на онлайн продукти**, **Добави кодовете от SMART**) are the wording of CloudCart's Bulgarian help article for the module, not confirmed against the screen.
