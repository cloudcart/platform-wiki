---
type: concept
nav_path: "Concept → Order processing pipeline → Known edge cases → Background jobs & email kill switch"
aliases: ["Discount counter race", "Uses counter wrong", "Customer total spent stale", "Lifetime spend lag", "SITE_PLAN_EXPIRED", "Plan-expired side-effect", "test_mail kill switch", "Customer did not get order confirmation free trial", "Брояч на употреби на отстъпка", "Клиентът не получава имейл за поръчка"]
tags: [orders, lifecycle, edge-cases, background-jobs, notifications, troubleshooting, concepts]
plan_gates: []
created: 2026-11-17
updated: 2026-12-11
source_count: 5
---

> Part of [[order-processing-pipeline]] — split from [[order-pipeline-known-edge-cases]], which keeps the "what can fail silently" symptom table.

# Order pipeline — Known edge cases: Background jobs & email kill switch

## Definition

The order-pipeline edge cases that come from queued background work and from the plan: the discount-usage counter race, the lag in a customer's lifetime spend, background jobs that exit when the plan has expired, and the hidden test-mode kill switch that drops customer emails on plans without `test_mail`.

## Scope

Covered: the discount-counter race (15× retry); customer lifetime-spend lag; plan-expired background jobs; the `test_mail` kill switch for customer emails.

Not covered here: the full per-stage chains — see [[order-pipeline-stage-1-place]] / [[order-pipeline-stage-2-status]] / [[order-pipeline-stage-3-payment]] / [[order-pipeline-stage-4-fulfillment]] / [[order-pipeline-stage-5-edit]]; the other edge-case groups — see [[order-pipeline-known-edge-cases]].

## Contrasts

- **Designed silent failure vs surprise** — Steps 4–11 of Stage 1 and most of Stage 2 swallow exceptions by design. The merchant sees nothing in the admin UI; CloudCart support sees the error in the platform's log. The merchant calls this "failed silently"; the platform calls it "did not block the customer".

## Where it applies

### Discount-counter race (15× retry)

Stage 2 step 8 recounts `uses` for every [[discount]] on the order (a recount of the orders in counted statuses, not a +1; see [[discount-stacking-uses-counter]]), plus a fallback queued recount 10 seconds later. That job retries up to 15× on duplicate-key errors before giving up. If all 15 fail (very rare), the *"Uses"* column on [[marketing-discounts]] stays behind reality — open a support ticket; CloudCart can manually reconcile.

### Customer lifetime-spend lag

The customer-income recalculation is **queued with no delay** but processes per platform load. Brief lag (seconds to a minute under normal load) is expected. A merchant reading [[customers-details]] *"Total spent"* right after a status change may see a stale number until the queue catches up — see [[background-queue-inventory]].

### Plan-expired background jobs

If the store plan is expired when a queued background job runs, the job exits with `SITE_PLAN_EXPIRED` and does NOT execute — so a customer-income recalculation queued just before expiry won't run after it. The order is preserved; only the downstream calculations don't update. On renewal, recalculations resume on **new** events — missed updates don't auto-replay.

### Hidden test-mode kill switch for customer emails

Stores on plans **without** the `test_mail` plan-feature have a built-in **kill switch**: a customer email is sent only when its recipient is the store's contact email (`site_email`, [[settings-general-store-details]]); every other one is silently dropped, not redirected. This stops free-trial / dev stores emailing real customers. The complaint *"my customer didn't get the order confirmation email"* on a free-trial plan is almost always this. On a plan that includes `test_mail`, emails reach the customer; which plans include it is set in the plan catalogue (verify).

## Related

- [[order-pipeline-known-edge-cases]] — parent page + merchant-symptom table.
- [[order-processing-pipeline]] — hub.
- [[background-queue-inventory]] — queue per deferred side-effect.
- [[marketing-discounts]] — *"Uses"* counter surface.
- [[customers-details]] — *"Total spent"* surface.
- [[settings-general-store-details]] — the store contact email the kill switch lets through.
- [[marketing-omnichannel-mails-list]] — customer-email master switch.

## Open Questions

- **`SITE_PLAN_EXPIRED` replay on renew** — is there any backfill / replay for background jobs that exited with `SITE_PLAN_EXPIRED` after renewal (verify).
