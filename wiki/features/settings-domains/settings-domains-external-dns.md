---
type: feature
nav_path: "Settings → Domains → DNS kept elsewhere"
route_name: domains.settings
route_path: /admin/settings/domains
aliases: ["Manage with CNAME", "Custom hostname", "CNAME record for my domain", "A record", "Static IP for domain", "Domain IP address", "Own Cloudflare account", "Move DNS away from CloudCart", "Change nameservers back", "Records copied on nameserver change", "DKIM lost after nameserver change", "Custom hostname management"]
tags: [settings, domains, dns, cname, custom-hostname, nameservers]
plan_gates: ["custom_hostname"]
created: 2026-11-09
updated: 2026-12-11
source_count: 1
---

> Part of [[settings-domains]]. See the hub for related aspects (add flow, DNS / Cloudflare, SSL, primary, deletion, plan gates, edge).

# Domains — DNS kept elsewhere, moving DNS, and what carries over

## Purpose

How a domain reaches the store when its DNS is **not** on CloudCart's nameservers (**Manage with CNAME**), why there is no A-record or IP method, what CloudCart copies when nameservers move to CloudCart, and what happens when they move away again (another DNS host or the merchant's own Cloudflare).

### Aspect pages

- [[settings-domains-dns-move-away]] — what stays and what breaks when nameservers leave CloudCart, and the zone after plan expiry.

## Where to find it

Settings → Domains → a row's **DNS Records** column: **Activate DNS Records** (the Activate Domain modal, [[settings-domains-dns-cloudflare]]), **Custom hostname** and **Manage DNS**.

## What the merchant can do here

- **Connect with CNAME:** **Manage with CNAME**, then one CNAME at their own DNS provider.
- **Move DNS to CloudCart:** **Enable DNS Record management**, then the nameserver change.
- **Move DNS away:** new nameservers, with the store kept reachable through the CNAME mode.

## Settings & fields

| Item | What it is |
|---|---|
| **CNAME name** | The domain exactly as it was added on this page (e.g. `shop.example.com` or `example.com`). |
| **CNAME target** | The store's own `*.cloudcart.net` address. The row's **Custom hostname** link opens *"Custom hostname management"*: *"Go to your domain registry (e.g. name.com), enter the domain management console and create a CNAME record pointing at your official CloudCart domain {domain}."*, {domain} being that address. |
| **CNAME slot** | Each CNAME-mode domain uses one `custom_hostname` slot — [[settings-domains-plan-gates]]. |

## Business rules

### Two ways to connect, no IP method

A custom domain is connected in exactly two ways: CloudCart's nameservers (a DNS zone in CloudCart's Cloudflare account, edited in **Manage DNS**) or **Manage with CNAME** (the domain attached as a custom hostname under CloudCart's own zone, DNS kept at the merchant's provider). There is **no A-record or static-IP method**: the admin shows no IP address, the old IP instructions were removed, and the store's own `*.cloudcart.net` address is itself an alias the platform repoints when it moves a store between hosting platforms. The IP list the Admin API returns for a domain is only what it resolved to when added.

### Manage with CNAME — what happens

1. **Manage with CNAME**: with a free slot the domain is attached at once; with none, the admin offers slots to buy, or a plan upgrade. A domain that already holds a custom hostname is already attached: the click uses no new slot, neither the purchase nor the upgrade prompt opens, and the instructions in step 3 follow.
2. The domain becomes a custom hostname on CloudCart's zone, and CloudCart asks Cloudflare to issue its edge certificate by HTTP validation.
3. Right after the activation, also when it follows a slot purchase, the window **Custom hostname management** opens with the instruction above: create a CNAME pointing at the store's `*.cloudcart.net` address. **Ok** or **Close** closes it; the same text stays under the row's **Custom hostname** link.
4. The merchant creates the CNAME at their DNS provider (name and target above).
5. A CloudCart certificate is still needed (**Install SSL**, [[settings-domains-ssl]]), and **Set as primary** still checks that the domain answers as CloudCart ([[settings-domains-primary]]).

- **Root domain:** a CNAME on the bare domain, next to its MX records, works only where the DNS provider offers a flattening or ALIAS-type record. That is the provider's rule, not CloudCart's.
- **The other form:** `example.com` and `www.example.com` are one domain on this page (the second cannot be added), and only the name that was added is attached at the edge (verify whether the other form is served in this mode).
- **Not for domains bought here:** the modal offers **Manage with CNAME** only for domains registered elsewhere.
- **A domain that already has a zone:** the CNAME activation neither checks for nor removes the zone; it stays in CloudCart's account with its records. The slot stays in use until the domain is removed. The other way round, **Manage DNS** on a store with CNAME slots first warns that switching needs CloudCart's nameservers ([[settings-domains-plan-gates]]).

### Moving nameservers to CloudCart — what is copied

The zone is created when the merchant clicks **Enable DNS Record management**, not when the domain is added. At that moment CloudCart:

- adds a proxied CNAME for the root pointing to the store's `*.cloudcart.net` address, and a proxied CNAME for `www` pointing to the root;
- copies the domain's current **MX** and **TXT** records **of the root name only** (SPF and verification TXTs included), and only while the domain is not yet on CloudCart's nameservers. It is a one-time snapshot;
- adds the Email channel's tracking CNAME when that channel is set up, while the zone is still Pending too ([[email-channel-dns-records]]).

**Not copied:** anything on a subdomain (DKIM at `<selector>._domainkey`, DMARC at `_dmarc`, `mail`, `autodiscover` and other hosts, SRV) and the root's A, AAAA and CNAME records. The records table of **Manage DNS** opens only once the zone is Active, that is after the nameserver switch has taken effect, so these records are re-created there right after the switch; until then mail authentication and those services do not resolve. Note them down at the old DNS host before switching. Later changes at the old DNS host are not copied either. Re-adding a domain whose zone still exists reuses that zone.

### Moving DNS away, and after the plan expires

Nothing is deleted when DNS moves away: the CloudCart zone stays with its records, and the store stays reachable through **Manage with CNAME** and a CNAME at the new host. At plan expiry the zone keeps resolving. What an outside proxy can break, where mail records go, and the expiry rules: [[settings-domains-dns-move-away]].

### CloudCart-purchased domains

Their nameservers are set to CloudCart's zone at purchase. The admin has no control to change them, and **Manage with CNAME** is not offered for them. The store owner can move such a domain to another registrar with its transfer (EPP) code ([[settings-domains-transfer-out]]); it keeps CloudCart's nameservers until the owner changes them at the new registrar, using the steps on [[settings-domains-dns-move-away]]. There is no inbound transfer ([[settings-domains-add-flow]]).

## Related

- [[settings-domains]] — hub.
- [[settings-domains-dns-move-away]] — moving DNS away and the zone after plan expiry.
- [[settings-domains-dns-cloudflare]] — the two methods, Manage DNS, proxy rules.
- [[settings-domains-plan-gates]] — CNAME slots.
- [[settings-domains-primary]] — the header check.
- [[settings-domains-ssl]] — certificates and their renewal.
- [[email-channel-dns-records]] — the Email channel's records.
- [[settings-domains-transfer-out]] — moving a CloudCart-bought domain to another registrar.

## Open questions

- Whether the edge serves the other form (www or root) of a CNAME-mode domain that was not added itself.
- The question on a domain whose zone is no longer active moved to [[settings-domains-dns-move-away]].
