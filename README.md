# n8n projects

Workflows I built on my own self-hosted n8n instance (Docker Compose). My day job is running customer operations for controlled substances at a pharma wholesaler, so most of these come from problems I know from work: documents that need checking, data that has to match across systems, and steps where a person has to sign off before anything changes.

These are private projects. The case studies use made-up data, and company names are replaced with neutral descriptions. They show how I plan processes, failure cases and human review.

Some of these are a few weeks older than others, and I'd build them differently now. Each project has a short "What I'd change today" section.

## Projects

| Project | What it shows |
|---|---|
| [Lead intake](#1-lead-intake-with-privacy-built-in) (3 workflows) | Webhooks, validation, deduplication, GDPR retention, error handling |
| [Certificate of Analysis check](#2-certificate-of-analysis-coa-check) | AI extraction from PDFs, with a fallback to manual review |
| [Marketplace support and fraud triage](#3-marketplace-support-and-fraud-triage) | Routing by risk, access checks, AI answers limited to stored policy text |
| [Delivery volume check](#4-delivery-volume-check) | Rule-based variance check with an AI summary on top |
| [De-listing follow-up](#5-de-listing-follow-up) | Matching four data sources and logging why a case was skipped |

## How to import

1. In n8n: **Workflows → Import from file**, then pick a JSON file from `workflows/`.
2. Add your own credentials (Google Sheets, Telegram, OpenAI). The files don't contain any.
3. Replace the placeholders, e.g. spreadsheet, Telegram chat ID and allowed website origin.
4. For the lead workflows: in the settings of `lead-intake` and `lead-retention-purge`, set **Error workflow** to the imported `lead-error-alerts`. That link points to an internal ID, so it doesn't survive the export.

---

## 1. Lead intake with privacy built in

`lead-intake.json`, `lead-error-alerts.json`, `lead-retention-purge.json`

A website form sends leads to a webhook. The workflow cleans and validates the input, drops spam, recognises returning leads, and stores everything in Google Sheets. A second workflow catches errors, and a third deletes leads once their retention date has passed.

**Why it's built this way**

- The website gets its answer before the Telegram alert goes out. If Telegram is down, the visitor doesn't see an error and send the form again.
- A hidden honeypot field catches bots. They get a normal "ok" back, so they have no reason to try something else.
- Every lead is stored with its consent status, the version of the privacy notice it saw, and a `delete_after` date.
- Alerts never contain names or email addresses. The error workflow also strips emails and phone numbers out of error messages, because those messages sometimes repeat the input.
- The purge job starts in dry-run mode. It only reports what it would delete until I switch it to live. It deletes from the bottom up, so the row numbers stay correct while it runs.

**What I'd change today**

- Use a real database instead of Google Sheets. Two requests arriving within about a second can both miss the duplicate check and create two rows. A unique key in a database would fix that, and the purge wouldn't depend on row numbers either.
- Move the settings (client ID, retention period) out of the code node into a config table, so one workflow can serve several clients.
- Record every deletion in a log, not just as a count in Telegram. If someone asks whether their data was deleted, I want to be able to show it.

---

## 2. Certificate of Analysis (CoA) check

`coa-intake-check.json`

A lab report (PDF) is uploaded through a form. An OpenAI model reads THC, CBD and moisture values and returns them as JSON. A code node checks that all values are there. Batches that fail become a supplier complaint. Batches that pass become a prepared goods receipt for the ERP. Anything incomplete goes to a person.

**Why it's built this way**

- The AI only extracts values. Before anything else happens, a separate step checks the result, because a model can return broken or half-empty JSON.
- If the AI output can't be used, the case lands with a person. It never goes into the ERP.

**What I'd change today**

- Right now the model also decides whether the batch failed (`quality_failed`). I'd let it extract the numbers only and compare them against the product specification in a rule. That way the pass/fail decision stays traceable.
- Add plausibility checks, e.g. moisture can't be 80 %, so extraction errors don't pass as real values.
- Move the moisture limit (10 %) out of the IF node into a config, ideally per product.
- Add an error workflow and an audit log: which document, which values, which decision, when.

---

## 3. Marketplace support and fraud triage

`marketplace-support-triage.json`

A case study for a second-hand marketplace. Incoming customer messages get sorted into three paths: possible fraud (e.g. "pay me via WhatsApp"), order status questions, and general policy questions. Fraud cases go to the team for approval. Policy questions are answered by an AI that may only use the stored policy texts.

**Why it's built this way**

- Order details are only shown if the order belongs to the logged-in user. Otherwise anyone could look up other people's orders with an order number.
- The AI must say whether its answer is backed by a policy text. If it isn't, or nothing matching was found, a person takes over. It doesn't guess.

**What I'd change today**

- Risk is recognised with keyword lists. That breaks as soon as someone writes "WA" instead of "WhatsApp". I'd let a model classify the message and keep the hard rules as a safety net on top.
- The approval step is only simulated. In a real setup I'd use a Wait node with a timeout and a link the team clicks to approve or reject.
- Policy search is keyword matching too. With more documents, I'd switch to proper semantic search.
- Case IDs come from the current time, so two messages in the same millisecond would clash. I'd use proper unique IDs.

---

## 4. Delivery volume check

`delivery-volume-check.json`

A grower uploads a delivery report (PDF). The workflow reads expected and actual volume, works out the difference, and assigns a risk level. If more than 10 % is missing, an AI writes a two-sentence summary for the operations team. Otherwise a schedule confirmation for the ERP is prepared.

**Why it's built this way**

- The numbers come from fixed text patterns, not from AI. Everything that's arithmetic stays deterministic. The AI only writes the summary.
- If a value is missing or isn't a number, the workflow stops instead of carrying on with a wrong value.

**What I'd change today**

- It stops, but nobody hears about it. It needs an error workflow that tells someone.
- The text patterns only work for one report layout. A second supplier with a different PDF would break it.
- Only shortfalls are flagged. Large overdeliveries can matter too, e.g. for narcotics stock records.
- The 10 % threshold is checked in two places (code and IF node). It should be defined once.

---

## 5. De-listing follow-up

`delisting-follow-up.json`

A pharmacy stops listing a product in its shop. The workflow compares two weekly snapshots of shop listings with the customer list, stock levels and order history. Where a follow-up makes sense (active customer, product in stock, no returns), it drafts an email to the responsible sales rep with a suggested quantity. Every other case goes to a log with the exact reason it was skipped.

**Why it's built this way**

- Every case lands on one of two lists. Nothing disappears silently, and you can always see why someone wasn't contacted.
- The suggested quantity is the customer's last order, and only if the stock covers it.

**What I'd change today**

- All the logic sits in one big code node. I'd split it so each rule can be tested on its own.
- The snapshot dates are written into the field names (`snapshot_31_08`). It should compare any two snapshots.
- If it ran every week, the same rep would get the same email again. It needs a record of what was already sent.
- The emails are only drafted, not sent. That was on purpose for the case study, but it would be the next step.
