---
type: feature
nav_path: "Settings → Payment methods → CloudCart Pay → Onboarding → Documents"
route_name: apps.cloudcart_pay.onboarding
route_path: /admin/payment-providers/cloudcart_pay/onboarding
aliases: ["CloudCart Pay documents upload", "KYC documents CloudCart Pay", "Which documents CloudCart Pay", "Bank statement CloudCart Pay", "Proof of residence", "Submit account for review", "Документи CloudCart Pay", "Банково извлечение на Юридическото лице", "Документ за местоживеене", "Изпращане на акаунта за преглед"]
tags: [paymentproviders, payment-providers, cloudcart-pay, onboarding, documents, uploads]
plan_gates: []
created: 2026-06-10
updated: 2026-12-11
source_count: 3
---

> Part of [[payment-providers-cloudcart-pay-onboarding]]. See the hub for the other aspects (wizard flow, fields, people, verification, bank, status, review and alerts, connect/disconnect).

# Onboarding — Documents (step 4)

## Purpose

Step 4 collects the documents the review needs: one set for the company and one set **for every person** added in step 3. It is also where the merchant **submits the account for review**, which is refused until every document is provided. Later requests from the compliance team are on [[ccpay-onboarding-document-requests]]. This is the page for "which documents do I need?" and "why can't I submit?".

## Where to find it

Settings → Payment methods → CloudCart Pay → **Onboarding** tab → step 4, **Documents** (Документи). Intro: *"Upload identity and business verification documents as required."*

## What the merchant can do here

- **See the documents already on file** and open each one.
- **Upload the company's documents** and **each person's documents**.
- **Answer extra document requests** from the compliance team — [[ccpay-onboarding-document-requests]].
- **Submit the account for review** (Изпращане на акаунта за преглед).

## Settings & fields

### Documents on file (Налични документи)

Each uploaded file with its upload date, name (opens in a new tab), type (**Identity document**, **Business document** or **Additional verification**) and size. The newest three are shown; **Show all** / **Show less** toggles the rest. Note: *"Upload a new file below and click Continue to add/replace."*

### Company documents (Документи на дружеството)

| Document | Required | Description on screen |
|---|---|---|
| **Legal entity bank statement** (Банково извлечение на Юридическото лице) | Yes | *"Банково извлечение - не по-старо от 3 месеца, с ясно видим титуляр и IBAN - необходимо за изплащане на сумите"* (no older than 3 months, account holder and IBAN clearly visible). |

Extra company documents by country:

| Country | Extra documents |
|---|---|
| Bulgaria | none |
| Romania | **Certificat constatator** — *"Company registration certificate issued by the Trade Register."* |
| Greece | **Company extract** (official registration extract), **Memorandum of association**, **UBO document** (identifies the ultimate beneficial owners). |

### One card per person

Above the cards: *"Please attach the required documents for each ultimate beneficial owner (UBO) holding more than 25% ownership of the company, and for every manager added in the Representative step."* Each card shows the person's name and roles and a counter such as "1 / 2". The Representative and Documents steps also say: *"If the company has more than one manager and/or more than one owner holding 25% or more, add every one of them in the Representative step and upload an identity document and proof of address for each of them. An application without the documents of all these people cannot be approved."*

| Document | Required | Description on screen |
|---|---|---|
| **Identity document type** (Вид документ за самоличност) | Yes | **ID card (front and back)** (Лична карта (лице и гръб)) or **Passport** (Паспорт). |
| With ID card: **ID card - front side** (Лична карта - лице), **ID card - back side** (Лична карта - гръб) | Yes, both | *"Copy of the front side of a valid ID card"* (Копие на лицевата страна на валидна лична карта), *"Copy of the back side of the same ID card"* (Копие на гърба на същата лична карта). |
| With Passport: **Passport** (Паспорт) | Yes | *"Copy of the photo page of a valid passport"* (Копие на страницата със снимка на валиден паспорт). |
| **Proof of residence** (Документ за местоживеене) | Yes | *"Сметка за комунални услуги, банково извлечение или друг официален документ, показващ адреса на местоживеене на лицето, не по-стар от 3 месеца"* (no older than 3 months). |

Below: *"Missing someone? Beneficial owners and managers are added in the Representative step."* with **Add or edit people** (Добавяне или редактиране на лица).

### Files

PDF, PNG, JPG or JPEG, up to **10 MB**. A picked file shows **Ready to upload** (*„Готов за качване“*); after upload, **Uploaded** (*„Качено“*).

## Business rules

### Submitting the account

The footer button reads **Submit account for review** until the account has been submitted, then **Continue**. The first submission is refused until every checklist document is provided: *"Upload every required document before submitting the account for review."* (Качете всички задължителни документи, преди да изпратите акаунта за преглед.), followed by a **Missing documents** (Липсващи документи) list naming each document and person, kept current as files are picked. Accounts submitted before this rule are not held back by the checklist.

With everything provided, clicking uploads the files picked this time, attaches each one to the company or to its person, and submits the account for review. The acceptance is recorded with the date, the IP address and the browser on CloudCart's side. Then the wizard moves to step 5, where the agreements appear. The identity documents uploaded here and the step 5 identity verification are separate: the verification is a live check the legal representative completes through a link, and an uploaded ID does not stand in for it.

If information is still missing: *"The account still has missing required information. Review the highlighted requirements and complete the previous steps, then submit again."* Clicking without picking new files uploads nothing again.

Note on the screen before submission: *"When your documents are ready, submit the account for review. Once review starts, you will accept the agreements and verify the representative's identity in the next step."*

### Submitted — waiting for review

Once a document answers something the review asked for, its slot shows **Submitted — waiting for review** instead of an upload box. The review is done by a person. **Replace document** and later requests are on [[ccpay-onboarding-document-requests]].

### Opening a document

File names open the document inside the admin panel; the file is never handed out through a public link.

### When step 4 counts as done

The step indicator marks it done when at least one document has been uploaded. Submitting has the stricter rule above: the indicator can show done while the account still cannot be submitted.

## Related

- [[payment-providers-cloudcart-pay-onboarding]] — hub.
- [[ccpay-onboarding-people-roles]] — the people whose documents are asked for.
- [[ccpay-onboarding-document-requests]] — requests from compliance after submission.
- [[ccpay-onboarding-verification-attestation]] — step 5, after submission.
- [[ccpay-onboarding-status-capabilities]] — rejected documents and pending requirements.
- [[ccpay-onboarding-review-alerts]] — waiting for review and approval time.
- [[ccpay-onboarding-wizard-flow]] — when steps count as done.

## Open questions

- The operator's field list shows the step 4 buttons as **Добавяне или редактиране на лица**, **Назад** and **Продължете**; on screen the main button reads **Submit account for review** (Изпращане на акаунта за преглед) until the account is submitted.
- The merchant help article still names a "business registration document" for every merchant; the screen asks Bulgarian companies only for the bank statement plus each person's ID and proof of residence.
