---
type: feature
nav_path: "Apps → Speedex"
route_name: apps.speedex.overview
route_path: /admin/shipping/speedex, /admin/shipping/speedex/settings, /admin/shipping/speedex/shipments, /admin/shipping/speedex/shipments-return
aliases: ["Speedex errors", "Speedex waybill error", "Speedex validation messages", "The order is not configured for Speedex delivery", "The order already has a waybill", "Speedex Invalid credentials", "Speedex грешка товарителница"]
tags: [apps, shipping, courier, greece, omniship, waybill, errors]
plan_gates: []
created: 2026-11-17
updated: 2026-11-17
source_count: 5
---

> Part of [[apps-speedex]]. See the hub for the settings form and business rules.

# Speedex — validation and waybill messages

## Purpose

Every message the Speedex settings form and the waybill form can show, verbatim, so a merchant's error can be matched to its cause.

## Where to find it

- Settings messages: Sidebar → Apps → **Speedex** → Settings.
- Waybill messages: the Speedex waybill form on an order (see [[orders-shipping-waybill]]).

## What the merchant can do here

- Read why a save or a waybill was refused, and fix the field or the order named.

## Settings & fields

The fields themselves are on [[apps-speedex]].

### Required-field validation messages
- *"Username is required"*, *"Password is required"*.
- *"Agreement number is required"*, *"Customer ID is required"*.
- *"Select shipping methods"* — appears when the merchant picks "Based on other delivery method" without selecting any source method.

### Waybill validation messages
- *"Please enter the shipment weight."* / *"The weight must be a number."* / *"The weight cannot be negative."*
- *"Please enter the number of packages."* / *"The number of packages must be a whole number."* / *"The number of packages must be at least 1."* / *"The number of packages cannot exceed 100."*
- *"When cash on delivery is selected, you must enter an amount."* / *"The cash on delivery amount must be a number."* / *"The cash on delivery amount must be a positive number."*
- *"When insurance is selected, you must enter an insurance value."* / *"The insurance value must be a number."* / *"The insurance value must be a positive number."*
- *"The order does not exist or has been deleted."*
- *"The order is not configured for Speedex delivery."*
- *"A waybill cannot be issued for an archived order."*
- *"The order has no shipping address. Please add an address before generating a waybill."*
- *"The order does not contain any physical products for which a waybill can be issued."*
- *"The order already has a waybill. Please cancel it first if you want to issue a new one."*
- *"Cash on delivery cannot be enabled on an order that is already paid or completed."*

## Business rules

A waybill that Speedex's API refuses shows the API's own error description on the waybill form ([[apps-speedex]], *Side effects*).

## Related

- [[apps-speedex]] — hub.
- [[apps-speedex-pricing]] — the pricing models behind "Select shipping methods".
- [[orders-shipping-waybill]] — waybill flow.

## Open questions

_None._
